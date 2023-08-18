## System dependencies

```sh
ranger        # Necessary for Rnvimr.
pynvim        # Necessary for Rnvimr.
ripgrep       # Necessary for Spectre.
yarn          # Necessary for Markmap.
delta         # Necessary for telescope-undo.
grcov         # Necessary for test coverage.
jest          # Necessary for neotest-jest (installed as yarn global add jest).
pytest        # Necessary for neotest-python
rustup        # Necessary for neotest-rust
cargo-nextest # Nesessary for neotest-rust (installed as cargo install cargo-nextest)
dotnet-sdk    # Necessary for neotest-dotnet
nunit         # Necessary for neotest-dotnet (installed as dotnet tool install --global nunit)
```

#### Arch linux
If you are on `arch linux`, you can just copy paste this on the terminal

```sh
paru -S ranger pynvim ripgrep delta grcov rustup yarn pytest dotnet-sdk && yarn global add jest && cargo install cargo-nextest && dotnet tool install --global nunit
```

#### Ubuntu / Windows WLS
If you are on `Ubuntu`/`Windows WLS`, you can just copy paste this on the terminal

```sh
sudo apt update && sudo apt install yarn ranger ripgrep && pip install pynvim pytest && yarn add global jest && curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh && cargo install git-delta grcov && wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh && chmod +x ./dotnet-install.sh && ./dotnet-install.sh && rm -f ./dotnet-install.sh && dotnet tool install --global nunit
```

#### MacOS
If you are on `MacOS`, you can just copy paste this on the terminal

```sh
brew install rustup-init yarn ranger pynvim pytest ripgrep rip-delta && cargo install grcov && yarn add global jest && brew install --cask dotnet-sdk && dotnet tool install --global nunit
```

#### Termux
If you are on `Termux`, you can just copy paste this on the terminal

```sh
# Note: dotnet is not available yet on termux, see: https://github.com/termux/termux-packages/issues/516
pkg install ranger pynvim ripgrep yarn rust && pip install pytest && yarn add global jest && cargo install git-delta grcov
```


## Mason packages

Inside neovim press `:` to enter a command, and copy paste this

```sh
:MasonInstall lua-language-server debugpy prettierd eslint-lsp css-lsp asm-lsp netcoredbg json-lsp codelldb firefox-debug-adapter rust-analyzer clangd csharp-language-server bash-language-server python-lsp-server semgrep jdtls ruby-lsp taplo ktlint yaml-language-server neocmakelsp angular-language-server ansible-language-server dockerfile-language-server docker-compose-language-service helm-ls custom-elements-languageserver fsautocomplete perlnavigator kotlin-language-server svelte-language-server phpactor stylua csharpier bash-debug-adapter java-debug-adapter asmfmt java-test google-java-format dart-debug-adapter golangci-lint gofumpt golangci-lint-langserver kotlin-debug-adapter rubocop beautysh shellcheck gersemi cmakelint eslint_d markuplint php-cs-fixer phpcs delve
```
This enables `LSP`, `formatters`, `linters`, and `debuggers` for the 13 most common programming languages. The download is `2GB. Expect it to take a while.

## Treesitter parsers

Inside neovim press `:` to enter a command, and copy paste

```sh
:TSInstall all
```

This enable all neovim motions and verbs.

## Compiler dependencies
To use [compiler.nvim](https://github.com/Zeioth/Compiler.nvim), you will need its dependencies too. [Check here](https://github.com/Zeioth/Compiler.nvim/wiki/how-to-install-the-required-dependencies)