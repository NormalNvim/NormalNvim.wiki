You can check if you have all the required dependencies with the command `:checkhealth base`

```sh
ranger         # Necessary for Rnvimr.
pynvim         # Necessary for Rnvimr.
yarn           # Necessary for Markmap.
rust           # Necessary for any dependency that requires rust.
fd             # Necessary for Spectre.
delta          # Necessary for telescope-undo.
grcov          # Necessary for test coverage.
jest           # Necessary for neotest-jest (installed as yarn global add jest).
pytest         # Necessary for neotest-python.
cargo-nextest  # Nesessary for neotest-rust (installed as cargo install cargo-nextest).
dotnet-runtime # Necessary for neotest-dotnet (this is the dotnet runtime).
dotnet-sdk     # Necessary for neotest-dotnet.
```
The next installation commands include all this + [compiler.nvim dependencies](https://github.com/Zeioth/Compiler.nvim/wiki/how-to-install-the-required-dependencies) + [dooku.nvim dependencies](https://github.com/Zeioth/dooku.nvim#required-dependencies).

#### Arch linux
If you are on `arch linux`, you can just copy paste this on the terminal

```sh
paru -S ranger python-pynvim fd git-delta grcov rustup yarn python-pytest dotnet-sdk swift-bin && yarn global add jest typedoc jdoc && cargo install cargo-nextest && paru -S mingw-w64 dotnet-runtime dotnet-sdk mono jdk-openjdk dart kotlin elixir npm nodejs typescript make go nasm r nuitka pyinstaller python ruby perl lua doxygen && go install golang.org/x/tools/cmd/godoc@latest
```

#### Ubuntu / Windows WLS
If you are on `Ubuntu`/`Windows WLS`, you can just copy paste this on the terminal

```sh
sudo apt update && sudo apt install yarn ranger fd-find && pip install pynvim pytest && yarn add global jest typedoc jdoc && curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh && cargo install git-delta grcov && wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh && chmod +x ./dotnet-install.sh && ./dotnet-install.sh && rm -f ./dotnet-install.sh && sudo apt install mingw-w64 dotnet-sdk-7.0 mono-complete default-jdk nasm r-base rustc golang-go python ruby perl lua5.3 kotlin elixir make nodejs npm doxygen && sudo npm install -g typescript && pip install pyinstaller && pip install nuitka && go install golang.org/x/tools/cmd/godoc@latest && sudo snap install dart flutter --classic && wget https://swift.org/builds/swift-5.5-release/ubuntu2004/swift-5.5-RELEASE/swift-5.5-RELEASE-ubuntu20.04.tar.gz && tar -xzf swift-5.5-RELEASE-ubuntu20.04.tar.gz && sudo mv swift-5.5-RELEASE-ubuntu20.04 /opt/swift && export PATH=/opt/swift/usr/bin:"${PATH}"
```

#### MacOS
If you are on `MacOS`, you can just copy paste this on the terminal

```sh
brew tap dart-lang/dart flutter/flutter homebrew/cask && brew install rustup-init yarn ranger pynvim pytest fd rip-delta && cargo install grcov && yarn add global jest typedoc jdoc && brew install --cask dotnet-sdk flutter && brew install mingw-w64 dotnet mono openjdk rust go nasm r pyinstaller python perl lua dart kotlin elixir node typescript swift make doxygen && pip install nuitka && go install golang.org/x/tools/cmd/godoc@latest
```

#### Termux
If you are on `Termux`, you can just copy paste this on the terminal

```sh
pkg install -y clang ranger binutils fd yarn rust swift && pip install pynvim pytest nuitka pyinstaller && yarn add global jest typedoc jdoc && pkg install -y dotnet-sdk mono openjdk-17 kotlin rust golang nasm python ruby perl lua53 dart nodejs elixir make doxygen && npm install -g typescript && go install golang.org/x/tools/cmd/godoc@latest && cargo install git-delta grcov
```
You will have to manually install flutter, r, and dotnet as there is currently no termux package for them.

#### Other distros
* Copy/paste the arch dependencies into chatgpt.
* Then write: `"How can I install these dependencies on <distro>?"`.

## Mason packages

Inside neovim press `:` to enter a command, and copy paste this

```sh
:MasonInstall lua-language-server prettierd eslint-lsp typescript-language-server css-lsp asm-lsp netcoredbg json-lsp codelldb firefox-debug-adapter chrome-debug-adapter rust-analyzer clangd omnisharp bash-language-server pkgbuild-language-server shellcheck jedi-language-server pylama flake8 autopep8 autoflake debugpy ruby-lsp taplo ktlint yaml-language-server neocmakelsp angular-language-server ansible-language-server dockerfile-language-server docker-compose-language-service helm-ls custom-elements-languageserver fsautocomplete fantomas perlnavigator kotlin-language-server svelte-language-server phpactor stylua csharpier bash-debug-adapter asmfmt java-test google-java-format dart-debug-adapter gopls golangci-lint gofumpt golangci-lint-langserver kotlin-debug-adapter rubocop beautysh gersemi cmakelint eslint_d markuplint php-cs-fixer phpstan delve r-languageserver matlab-language-server zls elixir-ls php-debug-adapter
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