## Panels close when writing a buffer
Currently, [neovim do not allow excluding buffers](https://github.com/neovim/neovim/issues/12242) before saving a session. This means the only way neovim-session-manager has to ensure it doesn't save non restoreable buffers in the session file, is to auto-close the buffers that would cause issues. This affect anything with the filetype `nofile` like neotree, aerial, mergetool, and others. **9/10/2023** Now prevent you from auto save session while a `nofile` is opened, which is slightly less bad than having them auto-closed (you can still auto-close them by manually saving session.).

## Mouse support for the terminal
This is a neovim bug. Currently there is no mouse scroll support for the terminal. Using your mousewheel on the terminal will make it irresponsible until pressing `i` to enter on insert mode again. This is not the expected behavior, and it will be fixed as soon as it is fixed in neovim.

You can check for workarounds in the meantime on the [toggleterm wiki](https://github.com/akinsho/toggleterm.nvim/wiki/Mouse-support).