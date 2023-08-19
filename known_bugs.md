## Mouse support for the terminal
This is a neovim bug. Currently there is no mouse support for the terminal. Using your mousewheel on the terminal will make it irresponsible until pressing `i` to enter on insert mode again. This is not the expected behavior, and it will be fixed as soon as it is fixed in neovim.

You can check for workarounds in the meantime on the [toggleterm wiki](https://github.com/akinsho/toggleterm.nvim/wiki/Mouse-support).

## semgrep shows an error alert
Currently, we use semgrep for formatting. There is a bug where it is showing an alert when there is no config file even though it works correctly out of the box. Either semgrep change the error message for a info, so null-ls don't show it, or null-ls itself manages it, which is gonna be impossible now that has been abandoned: https://github.com/returntocorp/semgrep/issues/8497
