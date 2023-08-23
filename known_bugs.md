# Laggy user interface (22 aug 2023)
The cause of this bug is that `:TSInstall all` installs the parser `comment`, which since a recent update, requires `neovim-git`. To fix it you must either install neovim from github, or delete `~/.local/share/nvim/lazy/treesitter/parsers/comment.so`. Once neovim 0.10 is released, this bug report can be deleted.

## Mouse support for the terminal
This is a neovim bug. Currently there is no mouse support for the terminal. Using your mousewheel on the terminal will make it irresponsible until pressing `i` to enter on insert mode again. This is not the expected behavior, and it will be fixed as soon as it is fixed in neovim.

You can check for workarounds in the meantime on the [toggleterm wiki](https://github.com/akinsho/toggleterm.nvim/wiki/Mouse-support).

# Laggy user interface (22 aug 2023)
The cause of this bug is that `:TSInstall all` installs the parser `comment`, which since a recent update, requires `neovim-git`. To fix it you must either install neovim from github, or delete `~/.local/share/nvim/lazy/treesitter/parsers/comment.so`. Once neovim 0.10 is released, this bug report can be deleted.

## Mouse support for the terminal
This is a neovim bug. Currently there is no mouse support for the terminal. Using your mousewheel on the terminal will make it irresponsible until pressing `i` to enter on insert mode again. This is not the expected behavior, and it will be fixed as soon as it is fixed in neovim.

You can check for workarounds in the meantime on the [toggleterm wiki](https://github.com/akinsho/toggleterm.nvim/wiki/Mouse-support).