# New Mac checklist

## A. On the old Mac, before handing it in

Copy to an external disk, or `rsync` over SSH to the new Mac:

- `~/.ssh` (all keys plus `config`; skip `ssh_auth_sock`) and `~/.gnupg`
- `~/cf` whole (only some dirs are git repos):
  `rsync -a --exclude node_modules --exclude .venv --exclude .wrangler --exclude .next --exclude .astro --exclude target`.
  Includes `~/cf/.gitconfig`, which `gitconfig` includes for work repos.
- `~/sources`, `~/bin`, `~/Desktop`, `~/.local/bin/tools`
- `~/.npmrc` (internal `@cloudflare`/`@cf-internal` registry auth)
- `~/.config/opencode` (exclude `node_modules`)
- `~/.omp/agent/{config.yml,models.yml,APPEND_SYSTEM.md,commands,extensions,themes}`
- `~/Library/Application Support/xbar/plugins` (`cf-active-incidents.5m.sh`, `cf-colo.1m.sh`)
- In-app exports: Raycast (Settings → Advanced → Export) and Little Snitch rules
- **Not copied:**
  - `~/Pictures/Photos Library.photoslibrary`: check iCloud Photos is on, otherwise copy it
  - `~/Downloads`
  - Legacy: `~/.nvm`, `~/.pyenv`, `~/.vim`, `~/.vscode*`, `~/.cursor`, `~/.windsurf`, `~/.continue`, `~/.codeium`, `~/.config/fish`, `~/.config/nvim.bak.*`

## B. On the new Mac, in order

1. Sign in to the App Store (needed for UTM). Run `xcode-select --install`. Make sure WARP is connected.
2. Restore `~/.ssh`; `chmod 700 ~/.ssh` and `chmod 600` the private keys. Then
   `eval $(ssh-agent -s -a ~/.ssh/ssh_auth_sock) && ssh-add ~/.ssh/github_ed25519 ~/.ssh/gitlab_ed25519`
   (the `cloudflare/engineering` tap clones over SSH from `gitlab.cfdata.org`).
3. `git clone https://github.com/michielappelman/dotfiles.git ~/.dotfiles && ~/.dotfiles/script/setup`
4. `install-cloudflare-warp-certs`, then open a new shell.
5. Restore everything else from section A.
6. `mise install`, then `npm install -g cf @cloudflare/ai-reviewer-cli` (needs `~/.npmrc` first).
7. Install tools Homebrew does not manage:
   - `curl -fsSL https://bun.sh/install | bash`
   - `curl -fsSL https://opencode.ai/install | bash`
   - omp: reinstall to `~/.local/bin/omp` with its own installer (unverified; confirm the source first).
8. `ollama pull qwen2.5-coder:3b && ollama create cmdhelper -f ~/.config/ollama/cmdhelper.Modelfile`
9. Grant Accessibility and Input Monitoring to Karabiner-Elements, Raycast, Bartender and iStat Menus. Import the Raycast and Little Snitch exports.
10. If the cask's Bartender 7 rejects the Bartender 6 license: `brew uninstall --cask bartender` and install Bartender 6 from the vendor.
