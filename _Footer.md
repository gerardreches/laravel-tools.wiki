Oh-my-zsh will run soo slow in large repositories. You can set these git config variables to make it faster:

```
git config --add oh-my-zsh.hide-status 1
git config --add oh-my-zsh.hide-dirty 1
```
That works for a single repository, but you can use the `--global` flag to set these options for all your repositories.