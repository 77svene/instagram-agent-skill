# Local growth agent

Python 3.10+; install Ollama and pull `qwen3:8b`. No cloud inference.
Run from the repository root:

    python local_growth.py generate --brief "Original educational faceless reels about woodworking, using these verified facts: ..."
    python local_growth.py report

Review growth-out/<id>.json, including script, caption, visual direction and lint reports. The existing repository's heuristics are diagnostics, not virality predictions. Render with your own local video pipeline and publish only after review. Then record the publication:

    python local_growth.py published <id>

At 72 hours collect actual account insights and save a JSON file containing reach, shares, saves, follows, comments (nonnegative integers), and retention (average watched fraction, 0–1). Do not invent missing numbers. Use the same measurement window for every post.

    python local_growth.py observe <id> insights.json
    python local_growth.py report

The next experiment balances observed reward, uncertainty and outstanding drafts. Reward prioritizes follows, shares, saves and retention, not revenue. SQLite preserves evidence between runs. The four initial format arms are hypotheses, not proven winners. Use a single account per database.

## Scope
This is a first executable text-generation and learning core, not yet a complete autonomous video production system. No automatic rendering, publishing, trend collection, scheduling, or insight retrieval. Use authorized platform integrations for those later. Local GPU inference and Instagram publishing have not been tested. The heuristics are advisory, and all output requires editorial review. Never fabricate testimonials or copy competitor videos. Keep the database and output directory private and out of git.

## Benchmark
Compare both implementations using the same account, source material, local model and hardware. Randomize comparable posting slots, record 72-hour metrics, track follows and shares per reach plus total reach, rendering cost, failure rate, and human editing time. Avoid declaring a winner based on one viral outlier.
