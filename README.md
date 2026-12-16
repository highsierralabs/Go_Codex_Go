# Go, Codex, go

[Go, Codex, go](.agents/skills/go-codex-go/SKILL.md) takes a software brief through design approval, implementation, verification and review.

In Codex, invoke the skill explicitly or resume a build by folder name.

    $go-codex-go a quilt pattern designer that runs in the browser, with a printable cutting list
    $go-codex-go resume Quilt_Designer

## Built with Go, Codex, go

Both projects include a 90-second film, an editable Blender scene and a record of how the build was verified.

### [Cyberpunk Apartments · Night Rain at Koi House](https://github.com/highsierralabs/Cyberpunk_apartments)

[![A pink holographic koi above a warm café and teal apartment stairs on a rainy corner](docs/screenshots/koi-house.jpg)](https://github.com/highsierralabs/Cyberpunk_apartments)

### [Cyberpunk Alleyway Market · Mercury Lane](https://github.com/highsierralabs/Cyberpunk_alleyway_market)

[![A luminous moth marks the entrance to a night market stretching toward a violet club](docs/screenshots/mercury-lane.jpg)](https://github.com/highsierralabs/Cyberpunk_alleyway_market)

## Requirements

Use Node.js 24, Git, sh and the [Git governance kit](https://github.com/highsierralabs/Git_Governance). Claude reviews require a signed-in Claude Code CLI.

## Installing it

### Codex

From this repository in PowerShell, link the package into Codex home.

    $base = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
    New-Item -ItemType Directory -Force -Path (Join-Path $base 'skills') | Out-Null
    New-Item -ItemType Junction -Path (Join-Path $base 'skills/go-codex-go') -Target (Resolve-Path '.agents/skills/go-codex-go').Path

On macOS or Linux, from the repository root, use a symbolic link.

    mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
    ln -s "$PWD/.agents/skills/go-codex-go" "${CODEX_HOME:-$HOME/.codex}/skills/go-codex-go"

Put machine-specific settings in `go-codex-go.local.md` under Codex home. Start in
your workspace and type `$go-codex-go` with your brief. Opening questions and approval
use Codex's question tool or chat. The skill reads `AGENTS.md` directly and leaves the
one-line compatibility file in new builds.

### Claude reviews for Codex builds

Codex runs the [direct reviewer](.agents/skills/go-codex-go/references/claude-review.md)
through a signed-in Claude Code CLI. No plugin is needed. The probe resolves Opus
before design approval. To check it yourself, run the command below from this repository.

    node .agents/skills/go-codex-go/scripts/claude-review.mjs probe

Each review uses a fresh Claude process with read tools in a separate directory.
The review request and selected code go to Anthropic. Claude usage is separate from
Codex usage. Keep review files outside the build and specify any model pin or data
restrictions in the Codex local notes. The automated tests use simulated CLI responses.

## Development

Run `node --test` from the repository root to check usage accounting, reviewer integration, plan ownership and evidence handling.

## License

[MIT](LICENSE).
