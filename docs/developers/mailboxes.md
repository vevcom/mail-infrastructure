# Mailboxes and forwarding

**The application decides what addresses there are, and the server holds what it says.** omegaweb-next talks to
Stalwart's management api, as the admin, and puts every address it has there: those of its aliases, and the one each
user has, which is their username on Omega's main domain, with a number after it when that is taken, until a user admin
moves it.

So the accounts, the groups, the lists and the scripts of these addresses are not in any plan, and are not changed by
hand on the server. How the application keeps them in step, every minute, is in its
[Mail server sync](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/mail-server-sync.md).
This page is what it looks like on the server.

## What an address is

An address is a mailbox or a mailing list on the server, not both. Which one depends on whether the application is told
of a webmail, with `EMAIL_WEBMAIL_URL`:

| | An alias's address | A user's address |
|---|---|---|
| **With a webmail** | A group account at the address. The people who receive the alias's mail see it as a shared folder in the webmail, under the alias's name, and answer as it | The account the user [signs in](signing-in.md) to, at their own address |
| **Without** | A mailing list with the members as recipients | A mailing list with the user's private email as recipient |

The application makes a user's account ahead of their first sign in, so mail to the address has somewhere to arrive, and
moves it when the address changes, so the mail stays.

**The account of a user who is deleted in the application is destroyed, with its mail.** The account of an archived user
is left where it is, and sends nothing on.

## How a mailbox forwards

A mailbox sends the mail on itself, with a script that keeps the mail and sends a copy on:

- **A user's mailbox** sends it to their private email.
- **An alias's** sends it to a list of the alias's members on [the forwarding domain](#the-forwarding-domain).

Whether an address forwards is set in the application, by the user for their own address and by the owners for an alias.
With it off the mailbox only keeps the mail, and a user's runs no script of the application's, so one of their own may
run. While it is on, the application's script is the one that runs.

## Who may open a mailbox

Every minute the application makes the account of each user a member of the mailboxes of the aliases they receive, and
of no other alias's. The token a user signs in with says nothing about it, see [The directory](signing-in.md#the-directory).

## Whose the domains are

| Domain | Who adds it to the server |
|---|---|
| The mail domains of the application's sites | The application, from its `sites.json`. So a new site with mail needs no line in a plan |
| The server's own domain | The [site plan](installation.md#the-site-plan) |
| The webmail's host, for the names users are signed in by | The site plan |
| `forward.<webmail host>`, for the lists the mailboxes forward to | The site plan |

**The application creates neither of the last two, and looks them up by name.** While the server lacks one, it leaves
every address as it was, and says so in its log every minute. All it still does then is add the domains of its sites
and, if the webmail's host is there, take people out of the mailboxes of aliases they no longer receive.

## The forwarding domain

`forward.<webmail host>` is a domain for the lists the aliases' mailboxes forward to, and for those alone. It needs no
DNS. The site plan adds it:

```
{"@type":"upsert","object":"Domain","matchOn":["name"],"value":{"forward":{"name":"forward.<webmail host>","description":"..."}}}
```

**A list takes mail from anyone, so the site plan also refuses mail for that domain when the sender is not signed in.**
It runs the base plan's script `refuse-recipient`, which refuses the recipient it is run for:

```
{"@type":"update","object":"MtaStageRcpt","value":{"script":{"match":{"0":{"if":"is_empty(authenticated_as) && rcpt_domain == 'forward.<webmail host>'","then":"'refuse-recipient'"}},"else":"false"}}}
```

The copies a mailbox sends on never pass the RCPT stage, so nothing else has to reach those lists.

## What someone signed in sends as

**Someone signed in sends as the addresses that are theirs**: their own, and those of the mailboxes they are a member of.

Stalwart checks the envelope sender alone, so the base plan adds the check of the From header, with the system script
`from-header`. The DATA stage runs it on every mail from someone signed in, and it refuses a mail whose From header is
not the address the mail is sent as. So a member answers as the mailbox they answer from and as no one else. What the
application sends is not signed in and is left alone, see [How the application sends](sending.md).
