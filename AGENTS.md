# AGENTS.md

Starter for local Node.js development in Docker: one Express server, reloaded by nodemon when a file changes.

## Commands

- Start: `docker compose up --build`, then open http://localhost:8000. It answers `home, sweet home`.
- Stop: `docker compose down`
- Without Docker: `npm install && npm start`

There are no tests, linter or CI checks for the code yet. Prove a change by starting the container and requesting the page.

## Layout

- `index.js`: the server, on port 8000.
- `Dockerfile`: Node 24 image. It installs dependencies but does not copy the source.
- `docker-compose.yml`: mounts the source into the container, so the image only works through Compose.

## Conventions

- Keep the port in `index.js` and `docker-compose.yml` the same.
- After changing dependencies, run `docker compose up --build -V`. Without `-V` the old `node_modules` volume is reused.
- `.agents/shared/`, `SECURITY.md` and `.github/workflows/fleet-automerge.yml` are managed by `oleg-koval/fleet`. Change them there.
- Conventional Commits for commit messages.
