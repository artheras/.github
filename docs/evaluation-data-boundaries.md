# Where evaluation and training assets belong

| Asset | Maintained by | Publication default |
| --- | --- | --- |
| Runner behavior, permissions and tool contract regression | [Aria Code](https://github.com/artheras/aria-code) | Public tests use disposable workspaces and mock inputs. An allowlist is not blanket approval. |
| Synthetic tasks, grading logic and comparable model summaries | [Aria Evals](https://github.com/artheras/evals) | Public examples are development regressions, not proof of unseen performance. Publish numeric aggregates only after checking they cannot identify users. |
| Specialist calculations and output schemas | The relevant service; see [repository map](repositories.md) | Public deterministic checks use synthetic or explicitly licensed inputs. Do not train a model to replace an approval gate or deterministic formula. |
| Portable workflow instructions and integration examples | [Aria Skills](https://github.com/artheras/skills) and [Aria Plugins](https://github.com/artheras/aria-plugins) | Include public sample data and placeholder settings only. No live account, key or write permission. |
| Release-gating unseen tasks and labels | Restricted evaluation store | Never publish or ingest into training; use public examples for development. |
| Raw task traces, screenshots, recordings and generated artifacts | Restricted, scoped workspace | No public export by default. Real user material is excluded from training by default. Only separately authorized, minimized and reviewed data may enter a private training pipeline. |
| Teacher outputs or external data | Approved source with recorded terms | Do not publish or train until the source's terms and permission cover that use. Public accessibility alone is not permission to redistribute. |
| Credentials, tokens or session cookies | Credential store, outside evaluation and training | Never collect into datasets or commit, including debug output. |

## Before moving a result between repositories

1. Verify the task with the repository that owns the behavior. Record the runner revision, model and evaluation scope. An exit code or model claim is not verified task completion.
2. Keep setup/provider errors, timeouts, safety blocks and failed outcomes separately visible. Only independently passed, authorized, traceable examples are candidates for positive training. Do not silently exclude incomplete runs from all-attempt summaries.
3. Assign train/validation/holdout by task family before generating variants. Keep holdout prompts and expected answers outside training and tuning.
4. Recheck the actual contents, commit or artifact visibility, linked files and credentials before sharing. Do not move restricted files into a public repo as part of maintenance.
