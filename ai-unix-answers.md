# Application answers

## UNIX-like operating systems experience

Linux is my daily driver. I'm writing a sched_ext scheduler, a BPF program the kernel loads at runtime, to keep my desktop responsive while agents run builds.

I'm also building sysfs-shim with a friend. FreeBSD has no /sys, so the shim intercepts file calls like open and read and answers /sys paths from the sysctl tree. Linux programs then work without relying on FreeBSD's partial linsysfs.

## How I use AI tools day to day

I run Claude Code, Codex, and pi through CLIProxyAPI and manage them in herdr and T3 Code. Long-horizon agents run on a standalone dev box I reach over Tailscale, and I wrote a herdr plugin that jumps to whichever agent needs me. CLAUDE.md files, skills, and hooks keep agents on my conventions.

Most work runs as loops. An agent gets a check it can run itself, like tests or a benchmark, and iterates until it passes. Bigger tasks go to an orchestrator agent that splits the work across subagents and checks their results.

## AI-native projects

My team is building an autorater, an LLM that predicts how much an RL environment will improve a model without paying for a training run. It flagged an environment where a slightly lenient verifier let reward climb while true accuracy fell from 38.5% to 7.5%, a flaw nothing in the tasks or reward gave away.

I built salt, which counts swearing in my agent sessions. It scans 16 GB locally in under 4 seconds and uploads only the counts.

At Finta I decoupled business logic from models and controllers so our MCP server shares the app's code path, including its permission checks. Agents can't touch data the user couldn't. The hard part was doing it on a live product without changing endpoint behavior.

## Evaluating AI quality and reliability

Bugs will ship, whether I write the code or an agent does, so I spend my effort catching them early and limiting the damage. At Shopify, Cloudflare API rate limiting caused an outage. I traced it in Prometheus, added kill switches to stop the damage, rewrote retries with backoff, and set up Grafana alerts so we'd see it coming next time.

Agent code gets the same treatment. Several agents review each change while others try to disprove their findings, and I only act on what holds up. The number I watch is how many findings survive, since a review that's mostly false alarms wastes more time than it saves. For performance work, an agent keeps a change only if a benchmark shows it helped.

## Staying current (position 1)

I follow blogs and Twitter and try anything useful on real work. If it makes me ship faster, it stays, which is how herdr, pi, and CLIProxyAPI joined my setup. The newest addition is a standalone dev box on Tailscale for long-horizon agents.

I've also moved into RL post-training. My team runs GRPO on small Qwen models with MLX, which meant writing a differentiable kernel for Qwen3.5's linear-attention layers, since MLX only ships an inference one. I've been reading the RL environment literature alongside it.

---

# Position 2

## Recent project using AI tools (3-5 sentences)

At Finta I had three weeks to build a collaborative financial-modeling spreadsheet with custom formulas, charts, templates, and version history. I ran Claude Code, Codex, and pi in parallel through herdr, each in its own worktree, iterating against tests until they passed. I architected the real-time collaboration myself, a revisioned operation log with optimistic concurrency over WebSockets, since that's where a subtle bug would corrupt a customer's model. It shipped in the three weeks, and finance teams use it to build live models from their accounting data.

## Catching an issue in AI output

I built a language server for Cforall, a research extension of C, mostly with agents. Using it daily in Neovim, I noticed it kept showing errors I'd already fixed, once for 14.6 seconds. Instead of letting the agent guess, I had it profile the compiler, and 9.1 of 9.7 seconds went to re-resolving library function bodies. Skipping those made checks 2 to 4.6x faster. The agent also proposed a preamble cache, but it could produce silently wrong diagnostics, so I chose a safer fix that drops results from stale checks and cancels a check when the file changes. Both fixes shipped with benchmarks in the PR.

## Keeping up, with a recent example

Mostly blogs and Twitter, and I try anything useful on real work right away. Recently I read about reward hacking in RL post-training, where a model learns to exploit its verifier instead of solving the task. My team tested it by running GRPO on a small Qwen model against a GSM8k verifier that accepted any response containing the right number. Within about 40 steps the model stopped committing to a final answer, and true accuracy fell to 7.5% while reward kept rising. We now log true accuracy from a separate verifier in every run.
