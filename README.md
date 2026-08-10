# Hi, I'm Sandro

## DevOps Engineer · Infrastructure for Node.js services

I automate the path from a repository to a running service: containers, provisioning playbooks,
CI/CD and the monitoring that tells you it actually works. I came to infrastructure from three years
of backend development, so I read the applications I deploy — the stack traces, the connection
pools, the health endpoints — rather than treating them as black boxes.

- Based in Tbilisi, Georgia — open to remote roles and to positions here
- Learning Go, with a focus on testing
- Reach me on [LinkedIn](https://linkedin.com/in/sandro-vardosanidze-6174b1358)

### What I work with

- **Containers** — Docker, Docker Compose, multi-service topologies, health-gated startup
- **Provisioning & config** — Ansible, Debian, Nginx, shell
- **CI/CD** — GitHub Actions: build gates, matrix jobs, branch-scoped deploy stages
- **Observability** — Prometheus, node-exporter, Grafana
- **Backend** — Node.js, Express, TypeScript, PostgreSQL, REST, Socket.IO

### Selected work

**[clinic-project](https://github.com/AlexRose7/clinic-project)** — appointment management web app
built by a three-person team; I owned the infrastructure end.

- Seven services under Docker Compose, with `pg_isready` health gating so the API never boots
  against a database that isn't accepting connections
- An Ansible playbook that takes a bare Debian VM to a running stack in one command: installs Docker
  with the architecture resolved at runtime, ships the project, creates `.env` without clobbering an
  existing one, then polls `/health` and fails the run if the app never comes up
- GitHub Actions pipeline with the Ansible syntax check gated behind both application builds and
  scoped to `main`
- Prometheus, node-exporter and Grafana wired in, with dashboards persisted across restarts

**[family-budget](https://github.com/AlexRose7/family-budget)** — Electron desktop app on
PostgreSQL. Transactional writes across two tables with rollback, idempotent CSV import, monthly
spending reports per person and by category.

**[markdown-editor](https://github.com/AlexRose7/markdown-editor)** — Markdown editor with a live
preview that stays in sync across every connected client. Node.js, Express, Socket.IO.

**[weather-app](https://github.com/AlexRose7/weather-app)** — weather client in vanilla JavaScript,
structured by hand into separate API, rendering, storage and orchestration modules.
