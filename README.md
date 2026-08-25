# Hi, I'm Anirudh 👋

I build and maintain custom **Odoo 19** modules for production ERP deployments — from
first commit to the fix that goes out to a live business running on the system.

## What I do

- Design and build custom Odoo addons: access-control layers, invoicing workflows,
  delivery/logistics tooling, and custom reports.
- Debug directly against live production and staging Odoo instances — tracing an
  issue through server logs, reproducing it safely (rolled-back `odoo shell`
  sessions), and shipping a root-caused fix instead of a guess.
- Run a paired demo → prod branch workflow, so every fix that reaches production
  has already been proven out on demo first.

## Tech I work with

- **Odoo 19** — Python ORM, `ir.rule` / `ir.model.access` security, QWeb, OWL
- **Python**, XML views, PostgreSQL
- **Podman** for local Odoo + Postgres dev environments
- Git worktrees for isolating parallel feature branches
- Linux, systemd-managed Odoo services, SSH-based ops

## How I work

- Root cause before patch — reproduce it, don't guess at it.
- Every fix ships with a regression test.
- Version-bump discipline on every module release.

Feel free to reach out.
