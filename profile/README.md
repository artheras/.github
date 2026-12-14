# Arthera open source

Arthera builds tools for coding, research, and operations: calculations you can
check, data kept in the right workspace, and actions you can review before they
run.

| If you want to… | Start here |
| --- | --- |
| Try the coding experience before installing | [Aria Code browser walkthrough](https://aria-code-web.vercel.app/#demo). It is illustrative and does not call a model. |
| Work in your own repository | [Aria Code](https://github.com/artheras/aria-code). Start with a small change in a disposable project and review the diff before allowing writes. |
| Try quantitative research without a model key | [Aria Skills](https://github.com/artheras/skills) has offline fixtures; [Financial Service](https://github.com/artheras/financial-service) exposes local calculations via MCP. |
| Connect a tool or run a specialist workflow | [Choose a repository and run a local check](https://github.com/artheras/.github/blob/main/docs/repositories.md). It lists inputs, dependencies and what each example actually verifies. |

[See where evaluation, training data and public examples belong](https://github.com/artheras/.github/blob/main/docs/evaluation-data-boundaries.md).

## Run a small research example

This bundled sample compares period-end dating with filing-availability dating.
It uses synthetic data; its figures are not performance claims.

```sh
git clone https://github.com/artheras/skills
cd skills
python3 -m venv .venv
.venv/bin/python -m pip install numpy pandas
.venv/bin/python skills/point-in-time-research/scripts/information_set_compare.py --demo
```

Use Python 3.10+. Installing dependencies needs package access once; the demo
does not request live data or a model. For Finance MCP setup, supported clients
or other tools, use the [local service guide](https://github.com/artheras/.github/blob/main/docs/repositories.md).
