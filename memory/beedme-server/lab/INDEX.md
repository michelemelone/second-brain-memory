# Lab history: beedme-server

One file per task of the Lab for this application. Search it with Grep before you start a task: it may already be done, or have a decision you must keep.
Lessons register of the whole portal (every error and owner decision as a dated lesson with the rule it changes, R-001..., seeded from the whole history in MIC-699): `personal-assistant/programs/docs/lab-lessons.md`; read it with `programs/bin/bigmike-lab lessons list` or `lessons search <text>`, or in the Lab under Lessons (MIC-695).

| Key | Project | Status | Updated | Title | File |
|---|---|---|---|---|---|
| MIC-1316 | beedme-server | done | 2026-12-31 | Fix remaining Phase 2A cutover blockers: withAgentScope user-bus fallback + linger, /opt/big-agents… | MIC-1316.md |
| MIC-1313 | beedme-server | done | 2026-12-31 | Fix Phase 2A cutover blockers: /opt/big-agents opencode-real + playwright, systemd env overrides, an… | MIC-1313.md |
| MIC-1311 | beedme-server | done | 2026-12-31 | big-agents installer: OS user, bigdev workspace ACLs, shared tools and verification script | MIC-1311.md |
| MIC-1310 | beedme-server | done | 2026-12-31 | Move opencode-web.env to /etc/credstore and convert opencode-web to a system service | MIC-1310.md |
| MIC-1308 | beedme-server | done | 2026-12-31 | Phase 2A: Isolate AI agents under dedicated non-sudo OS user big-agents | MIC-1308.md |
| MIC-1307 | beedme-server | done | 2026-12-31 | Fix MIC-1304 install-configs.sh so it never moves bind-mounted Docker container configs | MIC-1307.md |
| MIC-1304 | beedme-server | done | 2026-12-31 | Docker container configs under ~/containers: readable only by bigdocker | MIC-1304.md |
| MIC-950 | beedme-server | done | 2026-12-19 | Deploy hardened FlareSolverr container in media-docker-compose.yaml | MIC-950.md |
| MIC-897 | beedme-server | done | 2026-12-13 | Security (MIC-891): restrict localserver Docker postgres_database (5432) and admin UIs to 127.0.0.1 | MIC-897.md |
| MIC-896 | beedme-server | done | 2026-12-13 | Security (MIC-891): bind opencode-web.service port 4096 to 127.0.0.1 and/or require auth | MIC-896.md |
| MIC-891 | beedme-server | done | 2026-12-13 | Security: investigate 2 outbound HTTPS findings and 48 exposed listening ports | MIC-891.md |
| MIC-890 | beedme-server | done | 2026-12-13 | Media Center: delete watched movies (Back to the Future, Free Guy) to free ~8.1 GB | MIC-890.md |
| MIC-805 | beedme-server | done | 2026-12-03 | Clean up safe-to-delete caches and stale files in /home/beedme | MIC-805.md |
| MIC-504 | beedme-server | done | 2026-11-26 | Update the Homepage (home.beedme.online) with all the apps | MIC-504.md |
| MIC-372 | beedme-server | done | 2026-11-20 | Services: a crash loop can never run silently for hours — systemd limits plus a visible alert | MIC-372.md |
| MIC-326 | beedme-server | done | 2026-11-19 | Server: delete Paperclip (the old external app) completely, never the bigMike Lab | MIC-326.md |
