# Hamon

![Hamon — observe the temper line — do not steer](docs/hamon-hero.jpg)

**Hamon** — observe the temper line. Measure the agent fleet; do not steer.

Formerly **dioptra** / **hamon**.

## Status

Mock under [`mock/`](./mock/) — awaiting design approval before implementation.

```bash
python3 -m http.server 8787 --directory mock
```

## Surfaces

1. **Agent infra** — topology of GitHub / GitLab → Inferge → Cursor & Hermes → Kubernetes
2. **Kubernetes nodes** — Ready / pressure, coarse CPU · mem
3. **Agent health** — Cursor (Coder + cloud) and Hermes ([billet](https://github.com/DataKnifeAI/billet) / vLLM)
4. **Issue backlog** — GitHub and GitLab issues, top 10 by priority per platform, with total open counts

## Related

| Project | Role |
|---------|------|
| [tang](https://github.com/DataKnifeAI/tang) | Verify spine |
| [inferge](https://github.com/DataKnifeAI/inferge) | RSI intake, board, warm workers |
| **Hamon** | Observe-only status board |
| [bolster](https://github.com/DataKnifeAI/bolster) | Deploy + direct (command) |
| [dockfire](https://github.com/DataKnifeAI/dockfire) | Homelab health + admin deep links |

## License

TBD · DataKnifeAI
