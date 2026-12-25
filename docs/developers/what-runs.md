# What runs

`deploy/base` runs two programs, Stalwart and the Bulwark webmail, and two jobs that set Stalwart up and keep its
certificate fresh. Development runs the same programs from `dev/compose.yaml`, see
[Development](development.md).

- **Stalwart** is the mail server: one instance, the StatefulSet `stalwart`, with its data on a volume at
  `/var/lib/stalwart`. Its settings are in that data too, and are written there by [plans](plans.md).
- **Bulwark** is the webmail: one instance, the Deployment `bulwark`. Its state, the session secret among it, is on
  the volume `bulwark-data`, so a restart keeps everyone signed in.
- **The provision job**, `stalwart-provision`, applies the plans on every sync and reloads the settings.
- **The certificate reload**, `stalwart-reload-certificates`, runs regularly, see [Certificates](certificates.md).

## How the parts talk

- **Other mail servers and mail clients** reach Stalwart's mail ports on the node's address, through the service
  `stalwart-public`.
- **A browser with the webmail open** talks to Stalwart itself: Bulwark serves the page, and the page calls
  Stalwart's JMAP api at the address in `JMAP_SERVER_URL`. The two are on different hosts, so the base plan
  has Stalwart allow every origin (`usePermissiveCors` in `deploy/base/plan.ndjson`).
- **HTTP from outside** goes through the ingress. Stalwart's host serves the admin ui under `/admin`, the management
  api and JMAP, and the webmail has a host of its own (`deploy/base/ingress.yaml`).
- **The application** calls the management api as the admin, to keep the addresses in step, see
  [Mailboxes and forwarding](mailboxes.md), and hands over its own mail on port 2525, see
  [How the application sends](sending.md). It does both through the service `stalwart`, inside the cluster.
- **Stalwart and Bulwark** both use the application's OpenID Connect provider, see [Signing in](signing-in.md).

## The ports

**Reached from outside are the mail ports on the service `stalwart-public`**: the one other mail servers deliver to, and
submission and IMAPS for mail clients. HTTP is reached from outside through the ingress alone, and
[the application's listener](sending.md) is **never** on `stalwart-public`. The ports are in `deploy/base/stalwart.yaml`, on
the container and on the two services.

`stalwart-public` has `externalTrafficPolicy: Local`, which keeps the senders' addresses. The rate limits and the
logs go by them. Behind the ingress the address comes from the `X-Forwarded-For` header instead, with one proxy
in front (`clientIpSource` and `forwardedHops` in the base plan).

## The admin

The admin is `admin`, with the password in the secret `mail-env` under the key `STALWART_ADMIN_PASSWORD`. The
overlay provides the secret. Stalwart takes it as its *recovery admin*, `STALWART_RECOVERY_ADMIN` in
`deploy/base/stalwart.yaml`, which is a full administrator for as long as the variable is set.

The provision job and the certificate reload log in with the same secret, and the application with the same password in
its own environment, `EMAIL_ADMIN_PASSWORD`. **So the two are changed together, and both Stalwart and the application
are restarted**: each gets the password as an environment variable, which a running container keeps as it was. How that
is done in our installation is under vivat's
[Secrets of the mail](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/secrets.md).

In development the password is under [Addresses](development.md#addresses). It is written in `dev/compose.yaml` for Stalwart
and for the two services that apply the plans, and in omegaweb-next's `.env.default` as `EMAIL_ADMIN_PASSWORD`.

## The images

| Image | Where its version is written |
|---|---|
| `stalwartlabs/stalwart` | `deploy/base/stalwart.yaml`, `dev/compose.yaml` |
| `ghcr.io/bulwarkmail/webmail` | `deploy/base/bulwark.yaml`, `dev/compose.yaml` |
| `stalwartlabs/cli` | `deploy/base/provision-job.yaml` twice, `deploy/base/reload-certificates.yaml`, `dev/compose.yaml` twice, and the step the overlay adds to the provision job |

**A version is changed in all its places at once**, so that what runs in development is what runs in production.

## The files of deploy/base

Each manifest says at its top what it is for. Two files hold no comments, since they are JSON:

- `config.json` says where Stalwart's data is. With the file present Stalwart skips its setup wizard. Development mounts the
  same file.
- `plan.ndjson` is [the base plan](plans.md#the-base-plan). Development applies the same file.
