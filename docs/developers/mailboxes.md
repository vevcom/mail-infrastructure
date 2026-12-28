# Mailboxes and forwarding

**The application decides what addresses there are, and the server holds what it says.** omegaweb-next talks to
Stalwart's management api, as the admin, and puts every address it has there: those of its aliases, and the one each
user has. Which address a user has is in its [Mail addresses](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/mail-addresses.md).

So the accounts, the groups, the lists and the scripts of these addresses are not in any plan, and are not changed by
hand on the server. How the application keeps them in step is in its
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
is left where it is, and sends nothing on. See the application's
[Users' mailboxes](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/mail-server-sync.md#users-mailboxes).

## How a mailbox forwards

A mailbox sends the mail on itself, with a script that keeps the mail and sends a copy on:

- **A user's mailbox** sends it to their private email.
- **An alias's** sends it to a list of the alias's members on [the forwarding domain](#the-forwarding-domain).

Whether an address forwards is set in the application, see its
[Forwarding to a private email](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/mail-server-sync.md#forwarding-to-a-private-email).
While it is on, the application's script is the one that runs. With it off, an alias's mailbox only keeps
the mail, and a user's runs no script of the application's, so one of their own may run.

## Who may open a mailbox

The account of a user is a member of the mailboxes of the aliases they receive, and of no other alias's. The application sets
the memberships. The token a user signs in with says nothing about them, see [The directory](signing-in.md#the-directory).

## Whose the domains are

| Domain | Who adds it to the server |
|---|---|
| The mail domains of the application's sites | The application, from its `sites.json`. So a new site with mail needs no line in a plan |
| The server's own domain | The [site plan](installation.md#the-site-plan) |
| The webmail's host, for the names users are signed in by | The site plan |
| `forward.<webmail host>`, for the lists the mailboxes forward to | The site plan |

**The application creates neither of the last two, and looks them up by name.** While the server lacks one, it leaves
every address as it was, and says so in its log, see its
[A change the server refuses](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/mail-server-sync.md#a-change-the-server-refuses).

## The forwarding domain

`forward.<webmail host>` is a domain for the lists the aliases' mailboxes forward to, and for those alone. It needs no
DNS. The site plan adds it, as the `Domain` line with the key `forward` in `dev/plan.ndjson` does.

**A list takes mail from anyone, so the site plan also refuses mail for that domain when the sender is not signed in.**
It runs the base plan's script `refuse-recipient`, which refuses the recipient it is run for. The `MtaStageRcpt` line of
`dev/plan.ndjson` is the example to copy, with the forwarding domain of the installation.

The copies a mailbox sends on never pass the RCPT stage, so nothing else has to reach those lists.

## What someone signed in sends as

**Someone signed in sends as the addresses that are theirs**: their own, and those of the mailboxes they are a member of.

Stalwart checks the envelope sender alone, so the base plan adds the check of the From header, with the system script
`from-header`. The DATA stage runs it on every mail from someone signed in, and it refuses a mail whose From header is
not the address the mail is sent as. So a member answers as the mailbox they answer from and as no one else. What the
application sends is not signed in and is left alone, see [How the application sends](sending.md).
