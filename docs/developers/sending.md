# How the application sends

**The application sends through a listener of its own, `application` on port 2525, with no login.** It sends as its
aliases, to anyone, and it is not a person the [directory](signing-in.md) could sign in. So it has no account and no
password.

The base plan, `deploy/base/plan.ndjson`, sets up the listener and four rules that go by its port:

- no login is asked for there,
- mail for any domain is relayed from there,
- mail from a domain the server hosts is DKIM signed there, as it is for someone signed in,
- and the spam filter, which is for mail coming in, leaves it alone.

It is SMTP with STARTTLS.

## The port

**The port number is in several places, and they must agree:**

| Where | What it is there |
|---|---|
| `NetworkListener` in the base plan | The port Stalwart listens on |
| `MtaStageAuth`, `MtaStageRcpt` and `MtaStageData` in the base plan, as `local_port == 2525` | The four rules above |
| `deploy/base/stalwart.yaml`, as `application` | The container's port, and the port of the service `stalwart` |
| The overlay's NetworkPolicy | The port only the application may reach |
| `EMAIL_PORT` in the application | The port it sends to. omegaweb-next's `.env.default` has it for development |

## Who may reach the listener

**What reaches that port may send as any address, so who reaches it is the whole of its security.**

- It is on the service `stalwart` inside the cluster, and **never on `stalwart-public`**.
- **An overlay has to keep everything but the application away from it, with a NetworkPolicy.** Ours, in vivat,
  lets in everything in the application's namespace, `omegaweb-next`, and nothing outside it, see
  [Who reaches the listener](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/application.md#who-reaches-the-listener).
  What such a policy has to hold is under [The NetworkPolicy](installation.md#the-networkpolicy).
- In development it is only on the compose network: `dev/compose.yaml` publishes no port for it.

## The name on the certificate

The certificate is for the server's public name and not the service's, so the application is told that name to verify it
by, `EMAIL_TLS_SERVERNAME` in omegaweb-next, see [The server's public name](installation.md#the-servers-public-name).
The rest of the application's settings are under its
[Outbound mail](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/production/mail.md#outbound-mail).

## Restart Stalwart once

**Stalwart opens a listener when it starts, not when its settings are reloaded.** The first time the base plan is
applied to a server, the listener exists but nothing answers on 2525 until Stalwart has been restarted once. In
production, in the overlay's namespace:

```bash
kubectl rollout restart statefulset/stalwart
```

In development, see [Starting it](development.md#starting-it).
