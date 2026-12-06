# Artheras

Open-source tools for coding and research agents. Public code is at [github.com/artheras](https://github.com/artheras).

## Aria Code

[Aria Code](https://github.com/artheras/aria-code) is a terminal coding agent. Install the standalone CLI, then start it:

```bash
curl -fsSL https://raw.githubusercontent.com/artheras/aria-code/main/scripts/install.sh | sh
~/.local/bin/aria
```

The installer checks the release checksum. On Windows, use the PowerShell installer in that repository. With npm: `npm install -g @artheras/aria-code`.

A 75-second [keynote](https://arthera.xyz/#video-section) plays in the browser. An [in-browser walkthrough](https://aria-code-web.vercel.app/#demo) steps through a request, a diff, and approval. The walkthrough is illustrative and does not call a model.

## Skills

[Skills](https://github.com/artheras/skills) include checks you can run without an API key. This demo prints a look-ahead table: naive period-end dating against date-aligned dating.

```bash
git clone https://github.com/artheras/skills
cd skills
python skills/point-in-time-research/scripts/information_set_compare.py --demo
```

Use Python 3.10 or newer, with `numpy` and `pandas`. On the bundled sample, `earnings_change` is about 34.94% alpha in the naive row (A) and about 2.23% in the date-aligned row (D).

## Finance MCP

[financial-service](https://github.com/artheras/financial-service) is a local stdio MCP server. Calculations on data you supply do not need a language-model key.

```bash
git clone https://github.com/artheras/financial-service.git
cd financial-service
python3 -m venv .venv
.venv/bin/python -m pip install -e .
```

Python 3.11 or newer. Point your MCP client at `.venv/bin/arthera-financial-service` (on Windows, `.venv\Scripts\arthera-financial-service.exe`). In Aria Code, `/mcp finance install` takes the path of that environment's Python. Network access stays off until the host sets `FINANCIAL_SERVICE_NETWORK=1`.

Public evaluation tasks for Aria Code are in [evals](https://github.com/artheras/evals).
