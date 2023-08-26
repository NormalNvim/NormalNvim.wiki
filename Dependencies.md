You can check if you have all the required dependencies with the command `:checkhealth base`

```sh
ranger         # Necessary for Rnvimr.
pynvim         # Necessary for Rnvimr.
yarn           # Necessary for Markmap.
rust           # Necessary for any dependency that requires rust.
ripgrep        # Necessary for Spectre.
delta          # Necessary for telescope-undo.
grcov          # Necessary for test coverage.
jest           # Necessary for neotest-jest (installed as yarn global add jest).
pytest         # Necessary for neotest-python
cargo-nextest  # Nesessary for neotest-rust (installed as cargo install cargo-nextest)
dotnet         # Necessary for neotest-dotnet (this is the dotnet runtime)
dotnet-sdk     # Necessary for neotest-dotnet
nunit          # Necessary for neotest-dotnet (installed per project in dotnet C# with 'dotnet add package NUnit NUnit3TestAdapter')
```
The next installation commands include all this + [compiler.nvim dependencies](https://github.com/Zeioth/Compiler.nvim/wiki/how-to-install-the-required-dependencies) + [dooku.nvim dependencies](https://github.com/Zeioth/dooku.nvim#required-dependencies).

#### Arch linux
If you are on `arch linux`, you can just copy paste this on the terminal

```sh
paru -S ranger pynvim ripgrep git-delta grcov rustup yarn pytest dotnet-sdk && yarn global add jest typedoc jdoc && cargo install cargo-nextest && paru -S mingw-w64 dotnet dotnet-sdk mono jdk-openjdk go nasm r nuitka pyinstaller python ruby perl lua doxygen go && go install golang.org/x/tools/cmd/godoc@latest
```

#### Ubuntu / Windows WLS
If you are on `Ubuntu`/`Windows WLS`, you can just copy paste this on the terminal

```sh
sudo apt update && sudo apt install yarn ranger ripgrep && pip install pynvim pytest && yarn add global jest typedoc jdoc && curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh && cargo install git-delta grcov && wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh && chmod +x ./dotnet-install.sh && ./dotnet-install.sh && rm -f ./dotnet-install.sh && sudo apt install mingw-w64 dotnet-sdk-7.0 mono-complete default-jdk nasm r-base rustc golang-go python ruby perl lua5.3 make doxygen && pip install pyinstaller && pip install nuitka && go install golang.org/x/tools/cmd/godoc@latest

# If you need it, you must install manually
# dart/flutter
```

#### MacOS
If you are on `MacOS`, you can just copy paste this on the terminal

```sh
brew tap dart-lang/dart flutter/flutter homebrew/cask
brew install rustup-init yarn ranger pynvim pytest ripgrep rip-delta && cargo install grcov && yarn add global jest typedoc jdoc && brew install --cask dotnet-sdk flutter && brew install mingw-w64 dotnet mono openjdk rust go nasm r pyinstaller python perl lua dart make doxygen && pip install nuitka && go install golang.org/x/tools/cmd/godoc@latest
```

#### Termux
If you are on `Termux`, you can just copy paste this on the terminal

```sh
# Note: dotnet is not available yet on termux, see: https://github.com/termux/termux-packages/issues/516
pkg install -y ranger pynvim ripgrep yarn rust && pip install pytest && yarn add global jest typedoc jdoc && cargo install git-delta grcov && apk install -y mingw-w64 dotnet-sdk mono openjdk-17 rust golang nasm r nuitka pyinstaller python ruby perl lua dart make doxygen && go install golang.org/x/tools/cmd/godoc@latest

# Note: If a package is not available on the termux repos, you will have to install it manually (or ignore it, if you need it).
```


## Mason packages

Inside neovim press `:` to enter a command, and copy paste this

```sh
:MasonInstall lua-language-server debugpy prettierd eslint-lsp css-lsp asm-lsp netcoredbg json-lsp codelldb firefox-debug-adapter rust-analyzer clangd csharp-language-server bash-language-server python-lsp-server jdtls ruby-lsp taplo ktlint yaml-language-server neocmakelsp angular-language-server ansible-language-server dockerfile-language-server docker-compose-language-service helm-ls custom-elements-languageserver fsautocomplete fantomas perlnavigator kotlin-language-server svelte-language-server phpactor stylua csharpier bash-debug-adapter java-debug-adapter asmfmt java-test google-java-format dart-debug-adapter golangci-lint gofumpt golangci-lint-langserver kotlin-debug-adapter rubocop beautysh shellcheck gersemi cmakelint eslint_d markuplint php-cs-fixer phpcs delve r-languageserver matlab-language-server
```
This enables `LSP`, `formatters`, `linters`, and `debuggers` for the 13 most common programming languages. The download is `2GB`. Expect it to take a while.

## Treesitter parsers

Inside neovim press `:` to enter a command, and copy paste

```sh
:TSInstall all
```

This enable the new neovim motions and verbs.

## Tell me more

* Don't worry if `:LSPInfo` don't show a formatter enabled for all languages. `null-ls` can format most languages without installing a mason adapter. We only install formatters for the cases where is necessary.