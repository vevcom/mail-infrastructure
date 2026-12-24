# Signing in

**Users sign in with their account in the application.** It is an OpenID Connect provider, on the domain its
`sites.json` marks as the auth domain. Bulwark sends the browser there, and Stalwart takes the token that comes back.

## The directory

The [site plan](installation.md#the-site-plan) defines the directory and makes it the one authentication uses, with the
issuer and the webmail's host filled in:

```
{"@type":"upsert","object":"Directory","matchOn":["description"],"value":{"omegaweb":{"@type":"Oidc","description":"omegaweb-next signs users in","issuerUrl":"https://<auth host>","claimUsername":"preferred_username","usernameDomain":"<webmail host>","claimName":"name","claimGroups":null,"acceptedAudiences":{"<webmail host>":true}}}}
{"@type":"update","object":"Authentication","value":{"directoryId":"#omegaweb"}}
```

- **`acceptedAudiences` is a set, so it is written as an object with the host as key.** Stalwart refuses a list there,
  and with it the whole directory.
- **`claimGroups` is null, so that Stalwart reads no groups from the token.** With one it rewrites a user's memberships
  from the token at every sign in, and the memberships are the application's to keep, see
  [Who may open a mailbox](mailboxes.md#who-may-open-a-mailbox). No claim of the provider names groups either.

## The name a user is signed in by

The token only says who signed in. Stalwart builds the name it signs them in by from `preferred_username` and
`usernameDomain`, such as `kari@<webmail host>`, and signs them in to the account that has that address, as its own or
as an alias.

That is how a user's account can be at the address they have in the application: the application keeps the sign in name
as an alias of the account, and the address itself is the application's to move. So the sign in name is never an
address anyone writes to, and the webmail's host needs no MX record.

The application makes a user's account ahead of their first sign in. Someone who signs in before it has, a user created
within the last minute, is given an account by Stalwart at their sign in name, which the application then moves to their
address. The domain of the sign in names is in the site plan, so it is there by then. A new account sees its mailboxes
once the application has synced again, within the minute.

## The webmail's host

**The webmail's host is one value in many places, and they must agree.** It is the client the application issues tokens
to, the audience it names, and the domain of the sign in names:

| Where | What it is there |
|---|---|
| The host of the `bulwark` ingress, and the host under its TLS | The webmail's address |
| The DNS record, ours under vivat's [DNS of the mail](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/dns.md) | The same address |
| `OAUTH_CLIENT_ID` in `bulwark-config` | The client the webmail signs in as |
| `acceptedAudiences` in the site plan's `Directory` | The audience Stalwart takes tokens for |
| `usernameDomain` in the site plan's `Directory` | The domain of the sign in names |
| A `Domain` in the site plan | The same domain, on the server |
| `forward.<webmail host>` in the site plan, as a `Domain` and in the rule for it | [The forwarding domain](mailboxes.md#the-forwarding-domain) |
| `EMAIL_WEBMAIL_URL` in the application, as an origin, such as `https://<webmail host>` | The webmail's address, from which the application derives the rest |

In development it is `mail.omegaweb.localhost`, in `dev/compose.yaml` (`OAUTH_CLIENT_ID`), in `dev/plan.ndjson` (the
`Directory`, the two domains and the rule) and in omegaweb-next's `.env.default` (`EMAIL_WEBMAIL_URL`).

## The issuer

**The issuer is one value in three places, and they must agree.** It is the origin of the application's auth domain,
such as `https://<auth host>`:

| Where | What it is there |
|---|---|
| The domain marked `"auth": true` in the application's `sites.json` | The origin its tokens name as their issuer |
| `issuerUrl` in the site plan's `Directory` | The provider Stalwart takes tokens from |
| `OAUTH_ISSUER_URL` in `bulwark-config` | The provider the webmail signs in through |

In development it is `http://auth.localhost:3000`, in omegaweb-next's `sites.example.json`, `dev/plan.ndjson` and
`dev/compose.yaml`. What else names our auth domain is under vivat's
[The auth domain](https://github.com/vevcom/vivat/blob/main/docs/developers/omegaweb/domains.md#the-auth-domain).

## The webmail's settings

`bulwark-config` in `deploy/base/kustomization.yaml` has the webmail sign its users in through the provider:
`OAUTH_ENABLED`, `OAUTH_ONLY` and `AUTO_SSO_ENABLED` are true. The provider issues no refresh tokens, so there
is nothing to revoke on sign out, and `OAUTH_REVOKE_ON_SIGN_OUT` is false.

The webmail asks the provider for the mail scope on its own, since the provider lists it, and Stalwart refuses a token
without that scope. The provider is described in omegaweb-next's
[Authentication](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/authentication.md).

## Passwords

**Once the directory is active, Stalwart hands every login to it, and it only takes the provider's tokens**: a mail
client or the webmail signing in with a password is refused. There are two exceptions:

- App passwords, which a user makes in the webmail for their mail client. Stalwart checks those itself before asking
  the directory.
- The recovery admin, which keeps its own, see [The admin](what-runs.md#the-admin).
