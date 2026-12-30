# Packages from outside Homebrew need `trusted: true`, or a fresh machine refuses to load them.
tap "datadog-labs/pack"
tap "oven-sh/bun"

# Core Binaries (Cross-Platform)
brew "git"
brew "zsh"                     # Shell
brew "starship"                # Prompt
brew "fnm"                     # Node manager
brew "mise"                    # Per-project language versions
brew "direnv"                  # Per-project environment variables
brew "mcfly"                   # History search
brew "fzf"                     # Fuzzy finder
brew "zsh-syntax-highlighting" # Shell syntax highlighting
brew "coreutils"               # GNU versions of basic commands
brew "curl"                    # Newer than the system curl (first on PATH in .zshrc)
brew "watch"                   # Rerun a command on a timer

# Editor & Dependencies (LazyVim)
brew "neovim"
brew "ripgrep"                 # Fast grep (required by Telescope)
brew "fd"                      # Fast find (required by Telescope)
brew "go"                      # Required by the LazyVim Go tools

# Dev Tools
brew "gh"                      # GitHub CLI
brew "oven-sh/bun/bun", trusted: true # JS runtime & toolkit
brew "uv"                      # Python packages and versions
brew "docker"                  # Container engine
brew "docker-buildx"           # Docker build plugin
brew "docker-compose"          # Multi-container orchestration
brew "yq"                      # YAML/JSON processor
brew "typescript-language-server" # TypeScript LSP
brew "ast-grep"                # Search code by structure
brew "mkcert"                  # Local HTTPS certificates
brew "nss"                     # Lets mkcert certificates work in Firefox

# Linting & Testing
brew "actionlint"              # GitHub Actions linter
brew "bats-core"               # Shell script tests
brew "gitleaks"                # Secret scanner
brew "shfmt"                   # Shell formatter

# Cloud & Services
brew "awscli"                  # AWS
brew "datadog-labs/pack/pup", trusted: true # Datadog
brew "libpq"                   # Postgres client (psql)
brew "mark"                    # Publish Markdown to Confluence
brew "neonctl"                 # Neon databases
brew "vercel"                  # Vercel

# Agent Tools
brew "agent-browser"           # Browser automation
brew "ctx7"                    # Library documentation lookup

# Modern CLI Tools
brew "zoxide"                  # Smarter cd
brew "eza"                     # Modern ls
brew "bat"                     # Modern cat
brew "git-delta"               # Modern git diff

# Terminal UIs
brew "btop"                    # System Monitor
brew "yazi"                    # File Manager
brew "sevenzip"                # Archive support for Yazi

# Productivity & Safety
brew "trash-cli"               # Safe deletion (aliased to del)

# macOS Specifics
if OS.mac?
  tap "docker/tap"

  brew "colima"                  # Container runtime (Docker on macOS)

  # Terminal
  cask "ghostty"
  cask "font-jetbrains-mono-nerd-font"

  # Command-line tools
  cask "codex"                   # OpenAI coding agent
  cask "docker/tap/sbx", trusted: true # Docker sandboxes for agents
  cask "gcloud-cli"              # Google Cloud
  cask "session-manager-plugin"  # AWS sessions (add-on for awscli)

  # Apps
  cask "1password"
  cask "chatgpt"
  cask "claude"
  cask "claude-duet"
  cask "firefox"
  cask "google-chrome"
  cask "google-gemini"
  cask "granola"
  cask "obsidian"
  cask "pritunl"
  cask "raycast"
  cask "slack"
  cask "spotify"
  cask "zed"
  cask "zoom"
end
