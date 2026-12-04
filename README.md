# Nathan Delenclos

Software engineer at [HoppR](https://github.com/HoppR-tech) in Lille, France. Epitech graduate.

I build tools that help teams work with AI coding agents, and I self-host most of what I make. At HoppR I work on Grace, a platform that gives AI agents an organization's engineering standards, project by project. On my own time I ship small, tested tools and write about how my job changed once agents could write code.

I care about domain-driven design, hexagonal architecture, BDD and tests written with the code.

## Recent projects

**[agent-stats](https://github.com/Nathandelenclos/agent-stats)** (Go). Shows which AI coding agents, models and projects account for your token usage and costs. It reads the local session logs of Claude Code, Codex and other agents, keeps its index on your machine, and outputs a terminal report, a browser dashboard or JSON. Released for macOS, Linux and Windows with signed build attestations, `.deb`/`.rpm`/`.apk` packages and a Homebrew formula.

```sh
brew install nathandelenclos/tap/agent-stats
```

**[WisperPlatform](https://github.com/Nathandelenclos/WisperPlatform)** (TypeScript, Python). Self-hosted transcription. Upload a media file, watch whisper's output arrive live over SSE, fix it in the browser, export SRT, VTT or TXT. NestJS with a hexagonal architecture, Postgres job queue with `FOR UPDATE SKIP LOCKED`, and remote workers that only make outbound calls and never learn who owns the file.

**[harmonie-montreuil-sur-mer](https://github.com/Nathandelenclos/harmonie-montreuil-sur-mer)** (Next.js). Website for the Harmonie de Montreuil-sur-Mer, a community wind band.

**[FirstBreath](https://github.com/FirstBreath)** (Epitech final project). Camera monitoring for horse breeders. RTSP streams go through YOLOv11 inference on TensorRT, motion metrics trigger real-time alerts on a mobile app.

## In progress

**[dbvision](https://github.com/Nathandelenclos/dbvision)** (TypeScript). A self-hosted database explorer for Postgres, MySQL, SQLite and SQL Server. Browse schemas and data, run SQL, and let AI agents such as Claude or Codex query your databases through an MCP server with OAuth. Read-only by default, enforced by the database with `READ ONLY` transactions.

## Stack

TypeScript, React, Next.js, NestJS, Node.js, Go, Java/Spring, Python. Postgres, Redis, Drizzle, Prisma. Docker, Terraform, GitHub Actions, Dokploy on my homelab.

## Elsewhere

[ndelenclos@hoppr.tech](mailto:ndelenclos@hoppr.tech) · [LinkedIn](https://www.linkedin.com/in/nathan-delenclos/) · [X](https://x.com/DelenclosNathan)
