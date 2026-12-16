# Go, Codex, go

**Go, Codex, go** is a [Codex skill](.agents/skills/go-codex-go/SKILL.md) for building a new project from a short description. You decide what the finished project should do and approve the design. Codex manages the work in a new Git repository, tests the result and arranges an independent review.

## Start your first build

[Install the skill](#installing-it), then open Codex in the folder where you keep your projects. Type `$go-codex-go` in **Codex chat** followed by what you want to make. Include any constraints you already know.

```text
$go-codex-go Build a browser app called Quilt_Designer. Let me arrange
colored squares on a grid and print a cutting list grouped by fabric.
It should work offline. Keep the repository local.
```

**A note on privacy.** By default, [Claude Opus reviews the work](#claude-reviews-for-codex-builds) through Claude Code. Even with a local repository, this sends selected project files to Anthropic and uses your Claude allowance. If you need a different reviewer or cannot share code externally, say so in your first message.

## How it works

1. **Set the scope.** Codex asks about choices that affect the design. Choose **Small** for a low-risk local tool with one implementer and a time limit, or **Full** for a larger project where agents can work in parallel. You can keep the repository local or have Codex push milestones to a private GitHub repo. Publishing is a separate decision.
2. **Approve the design.** Codex shows you what it will build, what it will leave out and how it will check the result. For example, a test for the quilt app could verify that a grid with six blue squares and three red ones prints those exact counts. Approve the plan, request changes or stop here.
3. **Let Codex build and check the work.** Codex commits completed tasks, tests the finished product and follows up on review findings. It handles routine fixes itself and comes back to you if the agreement needs to change or it needs permission.
4. **Try the result.** The final report tells you where the project is, how to run it, what passed and what remains unverified. A completed build includes a README and a detailed record in `docs/BUILD.md`.

If a session ends mid-build, open Codex in the same workspace and use the project folder name to continue. Codex picks up from the saved plans, run log and Git history.

```text
$go-codex-go resume Quilt_Designer
```

## Built with Go, Codex, go

Both projects include a 90-second film, an editable Blender scene and a record of how the build was verified.

### [Cyberpunk Apartments · Night Rain at Koi House](https://github.com/highsierralabs/Cyberpunk_apartments)

[![A pink holographic koi above a warm café and teal apartment stairs on a rainy corner](docs/screenshots/koi-house.jpg)](https://github.com/highsierralabs/Cyberpunk_apartments)

### [Cyberpunk Alleyway Market · Mercury Lane](https://github.com/highsierralabs/Cyberpunk_alleyway_market)

[![A luminous moth marks the entrance to a night market stretching toward a violet club](docs/screenshots/mercury-lane.jpg)](https://github.com/highsierralabs/Cyberpunk_alleyway_market)

## Requirements

Use Node.js 24, Git and `sh`. Codex can clone the [Git governance kit](https://github.com/highsierralabs/Git_Governance) during setup or use a local copy. Claude reviews require a signed-in Claude Code CLI.

## Installing it

Clone this repository and enter its directory.

```sh
git clone https://github.com/highsierralabs/Go_Codex_Go.git
cd Go_Codex_Go
```

On Windows, use PowerShell to link the skill into Codex home.

    $base = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
    New-Item -ItemType Directory -Force -Path (Join-Path $base 'skills') | Out-Null
    New-Item -ItemType Junction -Path (Join-Path $base 'skills/go-codex-go') -Target (Resolve-Path '.agents/skills/go-codex-go').Path

On macOS or Linux, from the repository root, use a symbolic link.

    mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
    ln -s "$PWD/.agents/skills/go-codex-go" "${CODEX_HOME:-$HOME/.codex}/skills/go-codex-go"

Keep the clone in place. The link points to the skill in this checkout. You can set defaults for your workspace, Git governance kit location and reviewer in `go-codex-go.local.md` under Codex home.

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
