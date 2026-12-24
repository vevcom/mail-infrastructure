# Mail in development

The mail server production runs, with Mailpit as its relay, so no mail leaves the machine. With omegaweb-next, from its
root:

```bash
npm run docker:dev -- --mail
```

On its own, from this directory:

```bash
docker compose up -d
```

The addresses, the credentials, the plan and the one restart a fresh volume needs are under
[Development](../docs/developers/development.md).
