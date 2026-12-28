# Development

`dev/compose.yaml` runs the mail server production runs, with [Mailpit](https://mailpit.axllent.org/) as its relay and
the [Bulwark](https://bulwarkmail.org/) webmail. **Every mail for a domain the server does not host ends up in Mailpit's
inbox instead of leaving the machine.**

omegaweb-next has this repository as the git submodule `mail-infrastructure/`, and includes `dev/compose.yaml` in a
compose file of its own, `docker-compose.mail.yml`, which a developer adds when they want the mail server. The
application owns how it connects, such as the hostname and the credentials in its env, and this repository owns what the
server is. Dev secrets are dev values written in `dev/`, never read from the including repository's env.

## Starting it

With the application, which is what you need to sign in, from the root of omegaweb-next:

```bash
npm run docker:dev -- --mail
```

What to set in its `.env` first is in its
[Mail in development](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/getting-started/mail.md).

On its own, from `dev/`:

```bash
docker compose up -d
```

Not with `--wait`: Compose 2.24 counts the services that apply the plans as failures once they have exited.

**After the first start on a fresh volume, restart Stalwart once**, or nothing answers on port 2525, see
[Restart Stalwart once](sending.md#restart-stalwart-once). From `dev/`, when it runs on its own:

```bash
docker compose restart stalwart
```

Started with the application, the containers belong to the application's compose project, so the command names its files.
From the root of omegaweb-next:

```bash
docker compose --env-file .env --env-file deploy/base/postgres.env -f docker-compose.dev.yml -f docker-compose.mail.yml restart stalwart
```

The other `docker compose` commands on this page are written for the server on its own. With the application, give them
the same files, but read [Starting over](#starting-over) before you use `down -v`.

## Addresses

| | Address | Credentials |
|---|---|---|
| Webmail | `http://mail.omegaweb.localhost:8081` | your omegaweb-next account |
| Stalwart admin | `https://localhost:8443/admin` | `admin` / `omegaweb-dev-admin` |
| Stalwart's plain HTTP, which the webmail in the browser uses | `http://localhost:8080` | the same |
| Mailpit | `http://localhost:8025` | none |
| IMAPS, for a mail client | `localhost:1993` | an app password |
| Submission | `localhost:1465`, implicit TLS | an app password |

The certificates on 8443, 1465 and 1993 are [self-signed](certificates.md#in-development).

A mail client takes an app password, which you make in the webmail. The webmail itself takes no password. Apart from app
passwords, the server takes only the password of `admin`, see [Passwords](signing-in.md#passwords).
`postmaster@omegaweb.localhost` is where the server's reports go and has no login.

## Signing in

The webmail sends you to omegaweb-next, which is the provider on `http://auth.localhost:3000` when it runs with the
`sites.json` of its example. You come back signed in to your own mailbox, at the address you have in omegaweb-next,
`<username>@omegaweb.localhost` until a user admin moves it, with the mailboxes of the aliases you receive mail on beside
it. The name Stalwart signs you in by is `<username>@mail.omegaweb.localhost`, see
[The name a user is signed in by](signing-in.md#the-name-a-user-is-signed-in-by).

Stalwart and the webmail reach the provider through `auth.localhost`, which `dev/compose.yaml` points at the machine.

The webmail lets the browser connect to itself and to https hosts alone. `NO_THIRD_PARTY_TRAFFIC` in `dev/compose.yaml`
makes it list the hosts it is set up with, so the browser may reach Stalwart and the provider, which are plain http here.

## How an application connects

Over the compose network:

- to `stalwart` on port 2525 for sending, SMTP with STARTTLS and no login, see [How the application sends](sending.md),
- to the management api at `http://stalwart:8080`, as `admin`.

omegaweb-next's `.env.default` holds these values: setting `EMAIL_SERVER` and `EMAIL_ADMIN_URL` there is all it takes.

## Where a mail shows up

With `EMAIL_WEBMAIL_URL` naming the webmail above, every address has [a mailbox](mailboxes.md):

- **A mail to an alias** shows in the alias's mailbox in the webmail. While the alias forwards, there is also one delivery
  per member: in Mailpit for an external address, in a mailbox here for a local one.
- **A mail to `<username>@omegaweb.localhost`** shows in that user's mailbox, and a copy to their private email in Mailpit
  while their address forwards, which they set on their mail page in omegaweb-next.

## What the plan sets up

[The base plan](plans.md#the-base-plan) is production's. `dev/plan.ndjson` is applied after it, and sets up:

- The domain `omegaweb.localhost`, and `mail.omegaweb.localhost` as the server's name.
- A relay route to Mailpit, and the outbound strategy that sends everything not local through it.
- The `postmaster` mailbox.
- The domain `mail.omegaweb.localhost`, the webmail's host, and `forward.mail.omegaweb.localhost`, where the lists the
  mailboxes forward to live, see [Whose the domains are](mailboxes.md#whose-the-domains-are).
- [The directory](signing-in.md#the-directory) that signs users in through omegaweb-next, and that authentication uses it.
  The same lines as production's, with the development values.
- The rule that refuses mail from outside for [the forwarding domain](mailboxes.md#the-forwarding-domain).
- A reload of the settings.

Stalwart refuses single-label names such as `localhost`, so omegaweb-next's development domain is `omegaweb.localhost`,
which browsers resolve to the machine itself.

## Changing the plan

Edit `dev/plan.ndjson`, or `deploy/base/plan.ndjson` for what production gets too, and run `up` again. The plans
converge, so they can be applied any number of times. **Removing a line does not remove the object from a running
server**, with [one exception](plans.md#removing-something), so after that, start over.

### With the application

There the files are those of the submodule `mail-infrastructure/`, and you stop `npm run docker:dev -- --mail` and start
it again instead of running `up`. **Each start first runs `git submodule update --init mail-infrastructure`**, which
checks out the commit omegaweb-next records for the submodule, when another one is checked out:

- **An uncommitted edit survives** while the submodule is at the recorded commit. That is the simplest way to test a
  change.
- **A commit of your own, or a branch at another commit, does not stay checked out.** The submodule goes back to the
  recorded commit. A branch keeps its commits, so make one before you commit. If you also have uncommitted edits in the
  way, the update fails and nothing starts.

To test a commit, record it first, from the root of omegaweb-next:

```bash
git add mail-infrastructure
```

The recorded commit is the one staged there, so the start then leaves your commit checked out. Take it back with
`git restore --staged mail-infrastructure` if it is not to be part of your next commit.

### Asking the server

The `stalwart-provision` service is the CLI, so any other command runs through it:

```bash
docker compose run --rm stalwart-provision describe Domain
docker compose run --rm stalwart-provision query MailingList
```

## Starting over

The server is set up from the plans on every start, so its settings are in git, and its volumes can be thrown away. This
deletes the mail in it too:

```bash
docker compose down -v
```

**With the application's files, `down -v` deletes the application's volumes as well**, its database among them. To reset
the mail server alone, take the stack down, find the volume whose name ends in `stalwart-data` with `docker volume ls`,
and remove it with `docker volume rm`. A volume can only be removed once its containers are, which `docker compose down`
does and `docker compose stop` does not. `npm run docker:dev` runs `down` itself when you stop it.

After starting over, restart Stalwart once, as after [the first start](#starting-it).
