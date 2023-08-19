Every time NormalNvim implements a new feature, we contribute to other open source projects. I want that every feature added to NormalNvim impacts possitively the whole vim and neovim community.


* NormalNvim is the first neovim distro to ship with [its own compiler](https://github.com/Zeioth/compiler.nvim).
* Code auto completion for comments for the 13 most used programming languages

    * typescript
    * javascript
    * c#
    * luadoc
    * python
    * rust
    * java
    * shell
    * c
    * c++
    * php
    * kotlin
    * ruby

* UI for Search and replace in buffer (spectre)
* UI for Search and replace in project (spectre)
* documentation generators → Auto generate documentation as you code!!!
* documentation generators → Open documentation in browser.
* markdown → preview an mental maps.
* Unit tests → write and run your unit tests from within nvim.
* E2e tess → write and run your e2e tests from within nvim.
* Compile and run your code in nvim (WIP)
* More powerful file exploring → Use neotree for your projects, and ranger for browsing filess across your computer with precission.
* Ask ChatGPT
* Save as sudo
* ENTER to teleport the cursor to any point of the visible screen.
* Optional ColemakDH mappings.
* STABLE and I mean, VERY stable. In fact stability is the main focus of the distro.

## Mason configs for

```
"asm"       ✅ Formatter works but there is no linter.
"bash"      ✅ All good
"comment"   ✅ All good
"c"         ✅ All good
"cpp"       ✅ All good
"cs"        ✅ All good, but only works for dotnet projects.
"css"       ✅ All god
"cmake"     ✅ All good
"go"        ✅ All good
"html"      ✅ All good
"java"      ✅ All good
"json/jsonc" ✅ All good
"lua"       ✅ All good
"make"      🔴 No parsers available
"markdown"  ✅ Formatter OK, but we don't want syntax highling by default.
"perl"      ✅ For perl only LSP is available
"python"    ✅ All good
"php"       ✅ All good
"ruby"      ✅ All good
"rust"      ✅ All good
"scss"      ✅ All good
"toml"      ✅ All good
"typescript" ✅ All good
"yaml"       ✅ All good, but errors on save cuz lsp
```

Currently, we use semgrep for formatting. This shows an alert when opening files due to semgrep showing an error when there is no config file even though it works correctly out of the box. Either semgrep change the error message for an info so null-ls don't show it, or null-ls itself manages it, which is gonna be impossible now that has been abandoned: https://github.com/returntocorp/semgrep/issues/8497
https://github.com/returntocorp/semgrep/issues/8497