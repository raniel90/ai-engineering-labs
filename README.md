# ai-engineering-labs

Small, time-boxed proofs of concept on running LLM systems in production. Each lab asks one question, builds the smallest thing that can answer it, and reports the numbers, including what didn't work.

| # | Lab | Question | Status |
|---|---|---|---|
| 01 | [eval-release-gate](01-eval-release-gate/) | Can a small golden set plus an LLM judge, run in CI on every prompt change, catch real regressions without blocking harmless rewrites, and what does it cost per PR? | in progress |
| 02 | agent-risk-tiers | How do you govern agent tools by risk: free reads, policy-checked writes, human-approved money moves? | planned |
| 03 | ai-gateway | What do spend caps and identity-based access cost in latency and setup? | planned |
| 04 | mcp-tool-design | Which MCP tool designs make agents succeed more often? | planned |
| 05 | agentic-vs-plain-rag | When is agentic retrieval worth its extra calls? | planned |

Each lab folder has its own README with setup, method, results and limitations. All data is public or synthetic.

## License
MIT
