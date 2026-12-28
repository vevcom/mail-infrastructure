# What an installation supplies

`deploy/base` works only with an overlay, a kustomize directory that includes it and fills in what belongs to one
installation. Ours is `clusters/prod/mail` in vivat, see
[its files](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/index.md#the-overlay). An overlay supplies:

- **The secret `mail-env`**, with the admin's password as `STALWART_ADMIN_PASSWORD`, see
  [The admin](what-runs.md#the-admin). Neither Stalwart nor the jobs start without it.
- **The hosts of the ingresses** `stalwart` and `bulwark`, and their TLS. The base has the placeholders
  `stalwart.placeholder.invalid` and `webmail.placeholder.invalid`.
- **The webmail's settings**, merged into the config map `bulwark-config`: `JMAP_SERVER_URL`, the address browsers
  reach Stalwart at, `OAUTH_ISSUER_URL`, [the issuer](signing-in.md#the-issuer), and `OAUTH_CLIENT_ID`,
  [the webmail's host](signing-in.md#the-webmails-host).
- **The site plan**, and the step that applies it, see below.
- **A NetworkPolicy** that keeps everything but the application away from port 2525, see
  [The NetworkPolicy](#the-networkpolicy).
- **The certificate**, as the secret `stalwart-tls`, see [Certificates](certificates.md).

The application is given its side of this in its own environment, see omegaweb-next's
[Mail in production](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/production/mail.md). The DNS
records are the installation's too, and ours are under vivat's
[DNS of the mail](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/dns.md).

On a new server, [restart Stalwart once](sending.md#restart-stalwart-once) after the first sync.

## The server's public name

**The name the server is reached by from outside is in several places, and they must agree:**

| Where | What it is there |
|---|---|
| `defaultHostname` in the site plan's `SystemSettings` | The name Stalwart has for itself |
| The host of the `stalwart` ingress, and the host under its TLS | The address of the admin ui and JMAP, and the name on the certificate |
| `JMAP_SERVER_URL` in `bulwark-config`, as an origin | Where the webmail in the browser reaches Stalwart |
| `EMAIL_TLS_SERVERNAME` in the application | The name it [verifies the certificate by](sending.md#the-name-on-the-certificate) |
| The DNS record | The address the name leads to |

In development these differ: the webmail reaches Stalwart at `http://localhost:8080`, and the application does not verify
the self-signed certificate.

Ours is `sanctus.omega.ntnu.no`. Its values in the application are under vivat's
[The application](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/application.md).

## The NetworkPolicy

The policy selects Stalwart's pod and lets only the application reach port 2525, see
[Who may reach the listener](sending.md#who-may-reach-the-listener). Two things about it:

- **A policy that selects a pod closes every port it does not name.** So it also names the ports that stay open to all:
  25, 465, 993 and 8080. A new port on Stalwart has to be added there, or nothing reaches it.
- **The cluster has to enforce NetworkPolicy**, or the port is open to every pod. Ours does, see
  [Who reaches the listener](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/application.md#who-reaches-the-listener).

Ours is `clusters/prod/mail/application-listener.yaml` in vivat.

## The site plan

The site plan holds:

- the server's own domain and its hostname,
- the certificate, from the files under `/etc/stalwart/tls`,
- the relay outbound mail goes through, if there is one,
- the webmail's host and the forwarding domain, as domains, see
  [Whose the domains are](mailboxes.md#whose-the-domains-are),
- the rule that refuses mail from outside for [the forwarding domain](mailboxes.md#the-forwarding-domain),
- the [directory](signing-in.md#the-directory) that signs users in,
- the cluster's pod network as an `AllowedIp`, when the ingress reaches Stalwart from it, as ours does.

**It takes two things to have it applied**, and both are in the overlay's `kustomization.yaml`:

1. The plan is merged into the config map `stalwart-plan` as `20-site.ndjson`.
2. An init container is appended to the job `stalwart-provision`, which applies `/plan/20-site.ndjson` the way
   `apply-base` in `deploy/base/provision-job.yaml` applies the base plan. It names the image `stalwartlabs/cli`
   itself, so its version is [changed along with the base's](what-runs.md#the-images).

The job reloads the settings once both plans are applied. What a plan is, and what applying one does not do, is under
[Plans](plans.md).
