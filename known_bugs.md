## Mouse support for the terminal
This is a neovim bug. Currently there is no mouse support for the terminal. Using your mousewheel on the terminal will make it irresponsible until pressing `i` to enter on insert mode again. This is not the expected behavior, and it will be fixed as soon as it is fixed in neovim.

You can check for workarounds in the meantime on the [toggleterm wiki](https://github.com/akinsho/toggleterm.nvim/wiki/Mouse-support).

## Semgrep shows an error alert
Currently, we use semgrep for formatting. There is a bug where it is showing an error alert notification when there are no rules defined in the semgrep config file, even if it works correctly. 

You can fix this annoying message by pasting [this](https://github.com/returntocorp/semgrep/blob/develop/semgrep.yml) at the end of `~/.semgrep/settings.yml`, or wathever your default semgrep settings location is.

If in the future this might not be necessary if [semgrep change the error message to info level](https://github.com/returntocorp/semgrep/issues/8497), so null-ls don't show it, or null-ls itself ignores the error (which is gonna be impossible now that the plugin has been archived).