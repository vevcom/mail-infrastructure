# Plans

Stalwart keeps its settings in its own database, so git holds them as *plans*: files that are applied to the running
server. **A change to the settings is a change to a plan.** A plan is applied again and again, so every line has to
give the same result the second time.

A plan is NDJSON for `stalwart-cli apply`, one JSON object on each line. The lines here are of four kinds:

- an `upsert`, which creates an object or updates the one there is, found by the fields in `matchOn`, which every
  `upsert` here has,
- an `update` of a singleton, a group of settings there is one of, such as `Http`,
- a `reconcile`, an `upsert` that also removes every object of that type the plan does not have. The base plan uses it
  for `Tracer`, the log, and nothing else does,
- a `create` of an `Action`, which does something once each time, such as reloading the settings.

A line can point at an object from a line before it by its key, as `"#dom"` does in `dev/plan.ndjson`.

## The base plan and the site plan

- **The base plan**, `deploy/base/plan.ndjson`, is what holds for every installation. Production and development both
  apply it.
- **The site plan** is what one installation adds: its domain, hostname, relay, certificate and sign in. In production
  it belongs to the overlay, and ours is `clusters/prod/mail/site.ndjson` in vivat, see
  [The plan](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/index.md#the-plan). In development it is
  `dev/plan.ndjson`. What one has to hold is under [The site plan](installation.md#the-site-plan).

The base plan is applied first.

## The base plan

| Object | What the line sets |
|---|---|
| `Tracer` | Logging to standard output, at level `info`, and [no other tracer](#removing-something) |
| `Http` | The [HTTP settings](what-runs.md#how-the-parts-talk) the webmail and a reverse proxy need |
| `NetworkListener` | The listener `application` on port 2525, see [How the application sends](sending.md) |
| `MtaStageAuth` | No login is asked for on ports 25 and 2525, and one is required on every other |
| `MtaStageRcpt` | Mail for any domain is relayed from port 2525 and for someone signed in, and for no one else |
| `SieveSystemScript`, `from-header` | The script that holds the From header to the sender, see [What someone signed in sends as](mailboxes.md#what-someone-signed-in-sends-as) |
| `MtaStageData` | When mail is DKIM signed, when the spam filter runs, and that `from-header` runs for someone signed in |
| `SieveSystemScript`, `refuse-recipient` | A script that refuses the recipient it is run for. The site plan says for which, see [The forwarding domain](mailboxes.md#the-forwarding-domain) |

**A script is only run when it is active**, `isActive` true, which it is not unless the plan says so.

## In production

The job `stalwart-provision` in `deploy/base/provision-job.yaml` runs on every Argo CD sync, in this order:

1. `wait` waits until Stalwart answers.
2. `apply-base` applies the base plan.
3. The step the overlay appends applies the site plan, see [The site plan](installation.md#the-site-plan).
4. `reload` has Stalwart reload its settings. Our site plan also ends in a reload of its own, before this one.

The plans are in the config map `stalwart-plan`, the base plan as `10-base.ndjson` and the site plan as
`20-site.ndjson`. A plan merged into the config map with no step that applies it does nothing.

## In development

Two services in `dev/compose.yaml` apply the plans on every `up`: `stalwart-provision-base` the base plan, and then
`stalwart-provision` `dev/plan.ndjson`, whose last line reloads the settings. See
[Changing the plan](development.md#changing-the-plan).

## What a reload does not do

**A reload does not open a listener**: Stalwart opens one when it starts, see
[Restart Stalwart once](sending.md#restart-stalwart-once).

The rules that run the scripts `from-header` and `refuse-recipient` do take effect on the reload, with no restart.

## Removing something

**Removing an `upsert` or an `update` does not remove the object from a running server**, nor does it set a setting
back. To undo a setting, write the value it should have. An object is removed on the server, in the admin ui. In
development you can [start over](development.md#starting-over) instead.

**A tracer is the exception, since the base plan's line for `Tracer` is a `reconcile`**: applying the base plan removes
every tracer that line does not have.

So a tracer belongs in that line. One made by hand on the server, or by another plan, does not stay.

## Checks

`.github/workflows/validate.yml` checks that every line of `deploy/base/plan.ndjson` and `dev/plan.ndjson` is JSON. It
does not check that Stalwart takes the line, so apply a changed plan in [development](development.md) first.
