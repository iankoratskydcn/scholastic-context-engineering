# Experiment harness plan: scholastic method, variance, RAG

Status on 2026-11-23: plan only. No harness code exists.

## 1. Goal

- Send the same content to many models, at many temperatures, many times.
- Measure how much of the score variance each factor explains.
- Compare the scholastic method with a plain baseline and with the philosopher prompts of Harb et al. 2026.
- Compare RAG types behind one MCP server.

## 2. Decision: use Inspect AI and write no runner

Inspect AI already has each part of the runner. We write only the tasks, the conditions, and the analysis.

| Need | Inspect feature | Checked in the docs today |
|---|---|---|
| Local and cloud models | `ollama/`, `openai/`, `anthropic/` providers | no |
| One temperature for each model entry | `--model-spec` | yes |
| Many attempts | `epochs` | no |
| Parallel calls | `max_connections` | no |
| Batch calls | `--batch` for OpenAI and Anthropic | yes |
| Resume after a failure | `eval_set` with one log directory | yes |
| Persona file | system message from a file | no |
| Tools and MCP | `mcp_server_stdio`, `mcp_server_http` | yes |
| Agents | `react` agent as the solver | yes |
| Skills | `skill` tool, which needs a sandbox | yes |
| ChemBench | `inspect_evals/chembench` | yes |
| One row for each sample | `inspect_ai.analysis` | yes |

## 3. Design

| Factor | Pilot levels |
|---|---|
| Model | 3 local, 2 cloud |
| Condition | baseline, scholastic, 1 philosopher prompt |
| Temperature | 0, 0.2, 0.7, 1.0 with top_p 1 |
| Replicate | 5 |
| Item | 50 ChemBench numeric items, stratified by subdomain |

- Add one cell with temperature 0.2 and top_p 0.3. The paper used that setting.
- The pilot has 3,000 calls for each model. The full grid has 43,740 calls for each model with 243 items and 9 conditions: the baseline, the 7 agents of the paper, and the scholastic method.
- Each call gives one record with these fields: item, model digest, condition hash, temperature, top_p, seed, replicate, raw output, extracted answer, score, tokens, latency, error.

Variance accounting:

1. Use the law of total variance in pandas. Divide the score variance into item, model, condition, temperature, and the residual between replicates of one cell.
2. Fit a mixed model with item as a random effect only if step 1 shows a large interaction.
3. For each condition, report the mean difference from the baseline, paired by item, with a bootstrap interval that resamples items.
4. Control cell: temperature 0 with a fixed seed. A local model must give the same output on each replicate. If a cloud model does not, the residual is backend noise.

Reason for the experiment: the paper made one run for each cell. With 243 items and 86% accuracy, the sampling error of one accuracy value is 2.2 points. The GPT-5 gain with Kant is 4.5 points.

## 4. Conditions

A condition is one folder of files and one function that returns an Inspect solver. The harness hashes the folder and writes the hash into each log. An equal hash proves equal content.

Add the levels in this order:

1. Persona: a system prompt only. All models can run it. The paper used this design.
2. Skill as text: the body of `SKILL.md` in the system prompt. All models can run it.
3. Tools and MCP: the model must support tool calls.
4. Agent: the `react` loop, the `skill` tool, and a Docker sandbox.

Risk: small local models make poor tool calls. Levels 3 and 4 then mix tool ability with the effect of the method. Record the tool call count and the tool errors of each sample.

## 5. Datasets

| Dataset | Score | State on this machine |
|---|---|---|
| ChemBench numeric, 243 items | relative error at 1, 5, 10, 15, 20% | on Hugging Face, item list in the paper repository, not downloaded |
| Generated fake news | label match, macro-F1 | not found |
| Real news | label match, macro-F1 | not found |
| Collected fake news sets | label match, macro-F1 | only FEVER train found, 145,449 claims |

- Each dataset becomes one JSONL file with `id`, `input`, `target`, and `metadata`.
- For the fact-check corpus, `consolidation.md` gives two rules. The input is the claim text only. The target is the native verdict, not a GPT label.
- ChemBench answers: require a last line `ANSWER: <number>` and read it with a regex. Count extraction failures in their own column.

## 6. RAG behind one MCP server

- The server has one tool: `retrieve(query, k)`. It returns passages with ids.
- A start argument selects the variant: `none`, `bm25`, `dense`, `hybrid`, `scholastic`.
- The tool name and the schema do not change. RAG type is then one more factor in the grid.
- Mode `inject`: the harness calls the tool and puts the passages into the prompt. All models can run it.
- Mode `tool`: the model calls the tool. Use it after `inject` has results.
- Log the passage ids of each call. The log then shows that a deterministic retriever adds no variance.
- Leak rule: the index must not contain the fact-check article of the item or a benchmark answer.
- Start with `none` and `bm25`. The `scholastic` variant needs corpus retrieval, which `docs/task-list.md` shows as blocked.

## 7. Code location

- The pipeline package has no runtime dependency, and `AGENTS.md` requires approval for one.
- Put the harness in `experiments/` with its own `pyproject.toml`. The pipeline package does not change.
- Dependencies that need approval: `inspect-ai`, `inspect-evals`, `mcp`.

Files:

- `experiments/tasks.py` has the ChemBench task and the news task.
- `experiments/conditions/` has one folder for each condition.
- `experiments/sweep.py` runs `eval_set` on the grid.
- `experiments/analyze.py` reads the logs and writes the variance table.
- `experiments/rag_server.py` is the MCP server.
- `experiments/test_selfcheck.py` tests the scorer and the variance math on a synthetic table with known components.

## 8. Order of work

1. Smoke test: 5 items, 1 local model, baseline, temperature 0, 2 replicates. Pass: equal outputs and complete records.
2. Pilot grid on ChemBench with level 1 conditions. Pass: a variance table, tokens for each second for each local model, and the extraction failure rate.
3. Set the size of the full grid from the pilot numbers.
4. News adapters, after the dataset paths are known.
5. RAG server with mode `inject`.
6. Levels 3 and 4.

## 9. Open decisions

1. Where are the generated fake news set, the real news set, and the collected sets?
2. Which cloud models, and with which API keys? I found no provider key in the two `.env` files of Hermes. Some reasoning models refuse a temperature value, and such a model has one temperature level.
3. Which text is the scholastic method for level 1? The `socratic-scholastic-engineering` skill is for coding work. A question-answer persona does not exist.
4. Which local models? The Ollama host at 100.119.243.33 has 12 models. Proposal: `qwen3:14b`, `phi4-reasoning:plus`, `ministral-3:8b`.
5. Which corpus does RAG use for ChemBench?
6. Approval of `experiments/` and the three dependencies.
