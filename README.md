# Sydil Sohan (Md Sydil Ragib)

Founding engineer at PieLabs, based in Dhaka.

I build and run the infrastructure behind AI agents that test mobile apps and websites—Android emulator fleets, iOS simulators, browser fleets, and coding agents—along with the shared Go/TypeScript platforms our engineering team builds on.

## Selected write-ups ([sydilsohan.com](https://sydilsohan.com))

- **[Running Android emulators in the cloud without GPU nodes](https://sydilsohan.com/writing/android-emulators-in-kubernetes)** — KVM on CPU instances, `-gpu software`, S3-backed snapshots (~4 min → 7s boot), and Spot/on-demand queues.
- **[Building a Temporal platform for AI coding agents](https://sydilsohan.com/writing/temporal-platform-for-ai-coding-agents)** — One shared pipeline so teammates ship new agent tasks without touching Temporal; audited 12 days of failures to reach 99.4%–99.7% weekly completion.
- **[Scaling Temporal workers when the backlog metric runs minutes late](https://sydilsohan.com/writing/temporal-workers-scale-minutes-late)** — Bypassing delayed Temporal Cloud metrics with KEDA, Karpenter, and safe scale-down for busy workers.
- **[How one large tool output stalled our self-hosted LLM](https://sydilsohan.com/writing/one-script-output-stalled-our-gpus)** — Diagnosing 4% GPU utilization stalls in vLLM and cutting one test's token usage by 82% with a 4 KiB output guard.

## Contact

sohan@sydilsohan.com · [sydilsohan.com](https://sydilsohan.com) · [LinkedIn](https://www.linkedin.com/in/sydil-sohan)
