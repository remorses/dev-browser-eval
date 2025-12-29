# Dev Browser Eval

Benchmarking suite for testing different browser automation methods with Claude Code against the game-tracker application.

## Setup

```bash
./setup.sh
```

This will:
1. Clone the game-tracker repository
2. Copy `.env.local` from `~/game-tracker/.env.local`
3. Install dependencies

## Running Benchmarks

Run all benchmarks (3 runs each):
```bash
bun run scripts/benchmark.ts
```

Run a specific method:
```bash
bun run scripts/benchmark.ts --method dev-browser
bun run scripts/benchmark.ts --method playwright-skill
bun run scripts/benchmark.ts --method playwright-mcp
bun run scripts/benchmark.ts --method playwriter
```

## Generate Report

After running benchmarks:
```bash
bun run scripts/generate-benchmark.ts
```

This generates `benchmark-comparison.md` with averaged results.

## Methods

| Method | Description |
|--------|-------------|
| `dev-browser` | Use the dev browser plugin |
| `playwright-skill` | Use the playwright skill plugin |
| `playwright-mcp` | Use playwright MCP server |
| `playwriter` | Use playwriter MCP (Chrome extension) |
| `claude-code-native-chrome` | Use Claude Code's native Chrome support |

### Playwriter Setup

Playwriter requires a Chrome extension to be installed and enabled before running the benchmark:

1. Install the [Playwriter extension](https://chromewebstore.google.com/detail/playwriter-mcp/jfeammnjpkecdekppnclgkkffahnhfhe) from Chrome Web Store
2. Open Chrome and click the Playwriter extension icon on any tab (icon turns green when connected)
3. The agent will create new pages as needed via `context.newPage()`

## Utility Scripts

- `bun run scripts/reset.ts` - Reset dev environment (kills ports, clears /tmp, resets DB)
