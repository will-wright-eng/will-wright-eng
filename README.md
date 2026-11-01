# Will Wright

Software engineer building developer tooling, mostly CLIs in Go and Rust, and agent workflows for coding assistants.

✍️ I write about software, systems, and epistemics at **[cyberepistemics.com](https://cyberepistemics.com/)**.

## Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [hc](https://github.com/will-wright-eng/hc) | Hot/cold codebase analysis: git churn crossed with file complexity, annotated on pull requests | Go |
| [loch](https://github.com/will-wright-eng/loch) | Per-commit lines-of-code history for git branches, read straight from the object database via gix and tokei | Rust |
| [skills](https://github.com/will-wright-eng/skills) | Agent skills for Claude Code and other coding agents: design review, ADRs, refactoring, and autoresearch loops | Shell, Markdown |
| [g3](https://github.com/will-wright-eng/gists3) | Treats GitHub Gists as object storage, with aws-cli style `ls` and `cp` commands | Go |
| [mdcsv](https://github.com/will-wright-eng/mdcsv) | Convert between markdown tables and CSV in Unix pipelines, or realign a markdown table in place | Go |
| [sosig](https://github.com/will-wright-eng/social-signals) | Analyze GitHub repositories and calculate social-signal metrics | Python |
| [mgmt](https://github.com/will-wright-eng/media-mgmt-cli) | Search and manage media assets in S3 from the command line | Python |
| [homebrew-tap](https://github.com/will-wright-eng/homebrew-tap) | Homebrew tap for the CLIs above. Every formula builds from source | Ruby |

Install any of the CLIs with `brew tap will-wright-eng/tap && brew install <name>`.

### Contributing to

[AgentStack](https://github.com/agentstack-ai/AgentStack) · [prek](https://github.com/j178/prek) · [shell_gpt](https://github.com/TheR1D/shell_gpt)

## Am I going exponential?

I built **[Going exponential](https://exp.cyberepistemics.com/)** to find out. It charts GitHub contributions month by month, fits a curve to the last twelve complete months, and says whether the last six are trending up. Check any username at [exp.cyberepistemics.com](https://exp.cyberepistemics.com/).

[![will-wright-eng on Going exponential](https://github.com/will-wright-eng/will-wright-eng/blob/main/going-exponential-will-wright-eng.png?raw=true)](https://exp.cyberepistemics.com/will-wright-eng)

Inspired by [Are you going exponential?](https://areyougoingexponential.rhys.dev/)
