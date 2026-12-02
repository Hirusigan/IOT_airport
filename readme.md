# Airport luggage tracking

1. Start Docker and open a terminal in the project folder.
2. If `docker network inspect ingress` reports that the network is missing, run `docker network create ingress`. The Compose file uses this shared network for the Cloudflare tunnel on the hosted setup and expects it to exist for local runs too.
3. If you need a custom database password, copy `.env.example` to `.env` if you do not already have `.env`, then edit `POSTGRES_PASSWORD` in `.env`. For an existing database, use its current password.
4. Run `docker compose up -d`. Compose uses the local test password when `POSTGRES_PASSWORD` is unset or empty.
5. Open [http://localhost:8081](http://localhost:8081). In **Devtools**, choose a scenario and click **Start simulation**.
