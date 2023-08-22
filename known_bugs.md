## Semgrep shows an error alert
Currently, we use semgrep for formatting. There is a bug where null-ls shows an error alert notification even if it's working correctly, unless the user manually define at least one rule in the semgrep settings.yml file.

You can fix this annoying message by pasting [this](https://github.com/returntocorp/semgrep/blob/develop/semgrep.yml) at the end of `~/.semgrep/settings.yml`, or wathever your default semgrep settings location is.

If in the future this will not be necessary when [semgrep change the error message to info level](https://github.com/returntocorp/semgrep/issues/8497), so null-ls don't show it, or null-ls itself ignores the error (which is gonna be impossible now that the plugin has been archived).

# Laggy user interface (22 aug 2023)
The cause of this bug is that `:TSInstall all` installs the parser `comment`, which since a recent update, requires `neovim-git`. To fix it you must either install neovim from github, or delete `~/.local/share/nvim/lazy/treesitter/parsers/comment.so`. Once neovim 0.10 is released, this bug report can be deleted.

## Mouse support for the terminal
This is a neovim bug. Currently there is no mouse support for the terminal. Using your mousewheel on the terminal will make it irresponsible until pressing `i` to enter on insert mode again. This is not the expected behavior, and it will be fixed as soon as it is fixed in neovim.

You can check for workarounds in the meantime on the [toggleterm wiki](https://github.com/akinsho/toggleterm.nvim/wiki/Mouse-support).