# riceboot

A riced Arch Linux desktop in a browser tab, for people who have never used Linux and want to feel what an r/unixporn setup is like.

![Three tiled terminals: fastfetch, a Hyprland config and the help page](docs/images/desktop.jpg)

Hyprland-style tiling, a waybar-style bar and a kitty-like terminal, all in the browser. Your home directory is still there when you come back.

## Try it

```bash
pnpm install
pnpm dev
```

| Keys | Action |
|---|---|
| `Alt + Enter` | open terminal |
| `Alt + Q` | close focused window |
| `Alt + 1..0` | switch workspace |
| `Alt + Shift + 1..0` | move window to workspace |
| `Alt + V` | toggle floating (`Alt` + drag to move) |
| `Alt + F` | fullscreen |

In the terminal: `help`, `fastfetch`, `ls -a`, `cat ~/.config/hypr/hyprland.conf`, `hyprctl clients`.

Supported browsers: Chromium- and Firefox-based.

## A real Linux, if you want one

Each terminal can switch from the simulated `shell` to `linux`: Alpine running in the page through [v86](https://github.com/copy/v86), with Python, git and Neovim. Changes survive a reload. It has no network.

The disk image is not published yet, so build it first with `pnpm vm:build`.

## Checks

```bash
pnpm test        # unit tests (Vitest)
pnpm test:e2e    # Playwright, chromium + firefox
pnpm lint
pnpm build && pnpm size   # boot chunk must stay ≤ 450 KB gzip
```

## Deploy (Cloudflare Workers Static Assets)

```bash
pnpm exec wrangler login   # once
pnpm run deploy
```

CI deploys `main` automatically once the repo has `CLOUDFLARE_API_TOKEN` and
`CLOUDFLARE_ACCOUNT_ID` secrets. `public/_headers` sets COOP/COEP for
cross-origin isolation.

The design is described in [`docs/superpowers/specs/`](docs/superpowers/specs/2026-10-18-riceboot-design.md).
