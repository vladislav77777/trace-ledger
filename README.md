# ![Trace Ledger — SEPA payout investigations](docs/figures/cover.svg)

**[Open the case queue](https://vladislav77777.github.io/trace-ledger/)** · [Watch Temporal recovery (40s)](https://vladislav77777.github.io/trace-ledger/video.html) · [Architecture](#architecture) · [Run locally](#run-locally)

A driver in Porto is missing **€765**. The bank says the transfer settled. Would you send it again?

Trace Ledger brings the wallet debit, bank statement and agent findings into one view. The operator decides whether to reconcile the records or escalate the case.

[![Play Trace Ledger demo · Five agents and a failed bank lookup (40 seconds)](docs/video-cover.png)](https://vladislav77777.github.io/trace-ledger/video.html)

The first bank lookup fails. [Jump to the retry](https://vladislav77777.github.io/trace-ledger/video.html?t=17) to see the second attempt in Temporal history. The same run continues to operator review. [Reproduce the failure](#reproduce-a-failure).

[Download MP4](https://vladislav77777.github.io/trace-ledger/walkthrough.mp4?v=recovery1) · [Full screenshot](preview.png)

## Why the Porto case stays open

Open **TR-8039** and select **Investigate → Check statement**. The bank reference matches. The amount is €9 short.

![TR-8039 compares a €765 wallet debit and a €756 bank settlement with the same SEPA-9006 reference. The operator must escalate.](docs/figures/example.svg)

Expand **Compare records → Differences only** to isolate the mismatch. The API blocks reconciliation. Escalation keeps both records together for payment operations. No second payment is sent.

### Try a different outcome

Search the [60 synthetic reports](frontend/src/payouts.json) by city or transfer ID. Three more cases illustrate why each field matters.

| Case | What the bank reports | Operator action |
| --- | --- | --- |
| Lisbon · `TR-8042` | €1,284.50 settled in full, matching reference | Reconcile |
| Madrid · `TR-7999` | Correct amount, different reference | Escalate |
| Berlin · `TR-8011` | Payment returned, matching amount | Escalate |

## Reproduce a failure

1. Open [Porto · TR-8039](https://vladislav77777.github.io/trace-ledger/) and select **Run recovery demo** on a fresh case. Note the Run ID.
2. Open **History**. The first statement lookup deliberately fails. Temporal waits eight seconds and retries that activity. The completed wallet and document checks stay on record.
3. Refresh the tab during the retry. Check the Run ID and the second statement attempt. When the five agents finish, select **Escalate** to record your decision.

For a second experiment, interrupt a running agent with **Interrupt Ledger** while Ledger is active. The workflow cancels that activity, waits six seconds and schedules it again. **Pause** lets in-flight work finish and holds the next step until **Resume check**. Neither control stops the shared worker.

## Architecture

![React and FastAPI start a Temporal workflow. Parallel evidence checks feed Java reconciliation and agent review. The operator decision returns to Temporal.](docs/figures/architecture.svg)

The [React desk](frontend/src/pages/Trace.jsx) sends a transfer ID and case version to [FastAPI](demo/server.py). Each [Temporal workflow](demo/investigation.py) owns one investigation. PostgreSQL stores Temporal history. SQLite indexes sessions and caches desk snapshots. Refreshing the page reconnects to the same run.

- **Ledger and Documents** start in parallel. They inspect the wallet and a [synthetic remittance record](demo/remittances.json). The [worker](demo/worker.py) shares a single model slot across cases.
- **Statement** calls [Java](tools/fin/Reconcile.java) to compare integer cents, reference and settlement status. Only a settled match can be reconciled.
- **Bank, Risk and Case lead** receive prior findings and the statement. Each [agent](demo/agents.py) uses Qwen 2.5 1.5B to choose from bounded actions. Inspect the handoffs under **Investigation team**.
- **The operator** closes the case through a versioned workflow update. Stale decisions are rejected. **Export case JSON** includes the evidence and case log. Private notes stay in the browser.

> The public sandbox uses synthetic transactions. It has no bank connection, PDF extraction or money movement. Review a case within 24 hours. Inactive sessions can expire earlier at capacity.

## Read an exported case

Open the [synthetic TR-8039 export](docs/tr-8039.json) or check it locally with
`python -m json.tool docs/tr-8039.json`. The example uses local rules and placeholder
`workflow` and `run` identifiers.

- **Check the amounts.** Both values are integer euro cents. The wallet debit
  (`amount`, 76500) was EUR 765.00. The bank settled EUR 756.00 (`paid`, 75600).
  The matching reference and `SETTLED` status still leave a EUR 9.00 shortfall.
- **Trace the advice.** Follow each sender, recipient, tool and finding in
  `agent.steps`. The Java rules recommend `ESCALATE` in `recommendation`.
  The case lead suggests requesting the bank receipt in `agent.advice`.
- **Verify the decision.** At `stage` 3 the operator can still review the case.
  Stage 4 means reconciled. Here, stage 5 and the last `log` entry,
  “Operator escalated case”, confirm the operator chose escalation.

The case log summarizes events for the desk. For the full execution history,
inspect the original workflow run in Temporal using the IDs from your own export.

## Run locally

Install [uv](https://docs.astral.sh/uv/), Make and JDK 17+ with `java` and `javac` on PATH. From a checkout run one command.

```sh
make demo
```

Open **[the local desk](http://127.0.0.1:19302/)** when Uvicorn is ready. Select Porto (TR-8039) and choose **Run recovery demo**. After one retry the review should show a €9 shortfall. Escalate it, then try Lisbon (TR-8042) for a matching settlement.

- The first launch needs internet access for Python 3.13, locked dependencies and the Temporal CLI. If automatic CLI download stalls, install the [Temporal CLI](https://github.com/temporalio/cli/releases) on PATH and restart.
- **Local rules** uses the first permitted action for each of the five roles. It runs the Java check, Temporal worker and API on your machine with no model or API key. The bundled React desk uses the same local origin.
- **Local model** uses an existing llama.cpp server. Start it with a compatible Qwen model, then run `MODEL_URL=http://127.0.0.1:19301 make demo`. The endpoint must support grammar-constrained chat completions.
- Press Ctrl+C to stop the server. Local session and Temporal databases live under `.trace-local/`. To reset all local cases, stop the server and move this folder aside. Browser notes are separate.
- On systems without Make, run `uv run --locked --python 3.13 python -m demo.local`. For verification see [Contributing](CONTRIBUTING.md).

[Roadmap](ROADMAP.md) · [Contributor tasks](https://github.com/vladislav77777/trace-ledger/issues) · [Security policy](SECURITY.md) · [CI](https://github.com/vladislav77777/trace-ledger/actions/workflows/ci.yml)

<details>
<summary><strong>Sandbox API and local inference</strong></summary>

Install the repository dependencies with `uv sync` and put JDK 17+ on PATH. The hosted sandbox precompiles `tools/fin/Reconcile.java` with JDK 21. Local runs can use source-file mode. Start llama.cpp with a Qwen 2.5 Instruct GGUF on loopback port 19301. Set `MODEL_URL` to change the inference address. Start Temporal and PostgreSQL, then launch the worker and API in separate terminals from the repository root. The Compose server uses the default namespace. The hosted deployment uses a dedicated `trace` namespace.

```sh
docker compose up -d postgresql temporal
TRACE_NAMESPACE=default uv run python -m demo.worker
# In another terminal
TRACE_NAMESPACE=default uv run python -m uvicorn demo.server:app --host 127.0.0.1 --port 19302
```

The standalone hosted build targets the public sandbox. Use the one-command launcher above for a same-origin local UI. In production the proxy limits requests to 32 KB. Leave the worker running for background investigations.

</details>

<details>
<summary><strong>React frontend and GitHub Pages build</strong></summary>

The checked-in Pages bundle uses the hosted API. To rebuild it, use Node 24 and pnpm 11.25.0 from the `demo/` directory.

```sh
pnpm --ignore-workspace install --frozen-lockfile --ignore-scripts
pnpm --ignore-workspace run build
```

Serve `docs/` at `http://localhost:5173` so the API can validate the browser origin. For example, run `python -m http.server 5173 --bind 127.0.0.1 --directory docs` from the repository root.

</details>

<details>
<summary><strong>Temporal workflow, PostgreSQL and Java tests</strong></summary>

This project adapts [Temporal AI Agent at 215d555](https://github.com/temporal-community/temporal-ai-agent/tree/215d55570b45c00199959c0ec7635e6edc5f89e5). See the [original setup](UPSTREAM.md) and [license](LICENSE).

Copy `.env.example` to `.env`, configure your model and credentials, keep `AGENT_GOAL=goal_trace_payout`, then run `docker compose up --build`. Open the chat at http://localhost:5173 and ask it to trace TR-8042. Use http://localhost:5173/trace for the standalone desk.

The separate Temporal chat invokes the read-only [TracePayout activity handler](tools/fin/trace_payout.py). Java checks integer cents, the reference and the bank status against normalized statement data. The agent explains the result for human review. Temporal uses PostgreSQL for workflow history. The desk and worker share [fixtures](frontend/src/payouts.json), with independent state. No PDF extraction or bank integration is configured.

With JDK 17+ on PATH, run `uv run python -m pytest tests/test_trace_payout.py tests/test_review_team.py` from the repository root.

</details>

<details>
<summary><strong>Resource limits and streaming</strong></summary>

A normal run makes five model calls. The hosted demos share one slot. Before inference, the Linux worker checks for at least 25% idle CPU and 850,000 kB available memory. Temporal limits automatic retries to three attempts per activity. After exhaustion, **Retry step** reuses completed results. The desk follows progress over an authenticated event stream and reads workflow history on demand.

</details>

---

[Vladislav Grigorev](https://vladislav77777.github.io/) · [MIT license](LICENSE)
