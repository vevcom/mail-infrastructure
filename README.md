# mail-infrastructure

Mail for Sct. Omega Broderskab: [Stalwart](https://stalw.art), the mail server for the addresses
[omegaweb-next](https://github.com/vevcom/omegaweb-next) manages, and the [Bulwark](https://bulwarkmail.org) webmail for
reading the mailboxes on it.

```
deploy/base/       # Stalwart and Bulwark for Kubernetes: the generic shape, which vivat's overlay fills in
dev/               # The same server for development, with Mailpit as its relay, as a compose file
docs/developers/   # The documentation
```

Nothing in `deploy/base` names a domain, a certificate or a password. Those belong to whoever runs an installation; ours is
[vivat](https://github.com/vevcom/vivat), which deploys `deploy/base` for omega.ntnu.no.

## Documentation

The documentation is in [docs/developers](docs/developers/index.md). **Read
[Before you change something](docs/developers/index.md#before-you-change-something) first**: it lists what must agree in
several places, what needs a restart and what protects a port.

- [What runs](docs/developers/what-runs.md): the parts, the ports, and what each file of `deploy/base` is for
- [Plans](docs/developers/plans.md): how the server's settings are kept in git
- [How the application sends](docs/developers/sending.md)
- [Signing in](docs/developers/signing-in.md)
- [Mailboxes and forwarding](docs/developers/mailboxes.md), with whose the domains are and what someone signed in sends as
- [Certificates](docs/developers/certificates.md)
- [What an installation supplies](docs/developers/installation.md)
- [Development](docs/developers/development.md)
- [Releasing](docs/developers/releasing.md)

The docs follow the same rules as omegaweb-next's, see its
[Writing docs](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/writing-docs.md).
