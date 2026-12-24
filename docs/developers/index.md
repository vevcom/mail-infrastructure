# Mail

mail-infrastructure holds the mail server of Sct. Omega Broderskab: [Stalwart](https://stalw.art), which
receives mail for the addresses [omegaweb-next](https://github.com/vevcom/omegaweb-next) manages, those of its
aliases and of its users, and forwards it to the people behind them, and the
[Bulwark](https://bulwarkmail.org) webmail for reading the mailboxes on it.

These pages are for people and agents who work on it. They call omegaweb-next *the application*. New here? Read
[What runs](what-runs.md) and [Plans](plans.md), then the page of what you are changing.

**Nothing in `deploy/base` names a domain, a certificate or a password.** Those belong to whoever runs an
installation, in an *overlay*: a kustomize directory of theirs that includes `deploy/base`. Ours is in
[vivat](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/index.md), which deploys `deploy/base` for
omega.ntnu.no.

## The repository

```
deploy/base/          # Stalwart and Bulwark for Kubernetes: the generic shape, which an overlay fills in
dev/                  # The same server for development, with Mailpit as its relay, as a compose file
docs/developers/      # These pages
.github/workflows/    # The checks, and the release that opens a pull request on vivat
```

## The pages

- [What runs](what-runs.md): the parts, the ports, how they reach each other, and what each file is for.
- [Plans](plans.md): how the server's settings are kept in git, and what applying a plan does and does not do.
- [How the application sends](sending.md): the listener on port 2525, and what protects it.
- [Signing in](signing-in.md): how users sign in to the webmail, and what happens to passwords.
- [Mailboxes and forwarding](mailboxes.md): what an address is on the server, whose the domains are, and what
  someone signed in may send as.
- [Certificates](certificates.md): the files Stalwart reads, and how a renewed one is picked up.
- [What an installation supplies](installation.md): everything an overlay fills in.
- [Development](development.md): running the server beside omegaweb-next.
- [Releasing](releasing.md): how a change reaches production.

## Before you change something

These are the things that break when they are missed. Each is explained on its page.

**Protects something**

- Port 2525 takes mail from any sender with no login, so who reaches it is the whole of its security. It is never on
  the service `stalwart-public`, and an overlay keeps everything but the application away from it: see
  [Who may reach the listener](sending.md#who-may-reach-the-listener).
- The script `from-header` keeps someone signed in from writing another's address in the From header: see
  [What someone signed in sends as](mailboxes.md#what-someone-signed-in-sends-as).
- The rule in the site plan that runs `refuse-recipient` keeps mail from outside away from the lists the mailboxes
  forward to: see [The forwarding domain](mailboxes.md#the-forwarding-domain).

**Must agree in several places**

- The webmail's host: see [The webmail's host](signing-in.md#the-webmails-host).
- The issuer, in the site plan, the webmail's settings and the application: see [The issuer](signing-in.md#the-issuer).
- The server's public name, in the overlay and the application: see
  [The server's public name](installation.md#the-servers-public-name).
- Port 2525, in the base plan, `deploy/base/stalwart.yaml`, the overlay's NetworkPolicy and the application: see
  [The port](sending.md#the-port).
- Every port of Stalwart, which the overlay's NetworkPolicy has to name: see
  [The NetworkPolicy](installation.md#the-networkpolicy).
- The image versions, in `deploy/base`, `dev/compose.yaml` and the overlay: see [The images](what-runs.md#the-images).
- The admin's password, on the server and in the application: see [The admin](what-runs.md#the-admin).

**Needs a restart, since a reload is not enough**

- A new listener, so also the first time the base plan is applied to a server, needs one of Stalwart: see
  [Restart Stalwart once](sending.md#restart-stalwart-once).
- A changed admin password needs one of Stalwart and one of the application: see [The admin](what-runs.md#the-admin).

**Is not undone by taking it out of git**

- A setting or an object from a plan, apart from a tracer: see [Removing something](plans.md#removing-something).

## When something does not work

- **The application's mail does not go out**: nothing answers on 2525 before
  [a restart](sending.md#restart-stalwart-once), only the application
  [may reach it](sending.md#who-may-reach-the-listener), and the application verifies
  [the name on the certificate](sending.md#the-name-on-the-certificate).
- **Nobody can sign in to the webmail**: compare the places of [the webmail's host](signing-in.md#the-webmails-host) and
  of [the issuer](signing-in.md#the-issuer).
- **A setting did not take effect**: see [What a reload does not do](plans.md#what-a-reload-does-not-do),
  [Removing something](plans.md#removing-something), and [the step](installation.md#the-site-plan) that applies the site
  plan.
- **Mail does not arrive**: for our installation, see vivat's
  [When mail does not arrive](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/index.md#when-mail-does-not-arrive).

## Writing docs

The same rules hold here as in omegaweb-next, see its
[Writing docs](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/writing-docs.md).
`.github/workflows/docs.yml` checks them on every pull request that touches the docs or a README.
