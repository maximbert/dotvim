dotvim
======

Vim config

Setup (so Vim picks up this config)
----------------------------------

Vim looks for `~/.vimrc` and uses `~/.vim` as your config directory. This repo is meant to *be* that directory, with `.vimrc` pointing at the repo’s `vimrc`.

**If this repo is already cloned** (e.g. at `~/dotvim`):

```bash
# 1. Link this repo as your Vim config directory (only if ~/.vim doesn’t exist or you want to replace it)
ln -snf "$(pwd)" ~/.vim

# 2. Point .vimrc at the repo’s vimrc
ln -sf ~/.vim/vimrc ~/.vimrc

# 3. (Optional) Use this repo's zsh config
ln -s ~/dotvim/zshrc ~/.zshrc
```

**If you’re cloning from scratch:**

```bash
git clone git@github.com:maximbert/dotvim.git ~/.vim
cd ~/.vim
git submodule init && git submodule update
ln -sf ~/.vim/vimrc ~/.vimrc
ln -s ~/dotvim/zshrc ~/.zshrc
```

After that, `~/.vimrc` is your config and Vim will load it and use `~/.vim` (this repo) for plugins and Pathogen.

Other
-----

1. Open the Menlo font and install on Mac OS (for the statusline font).

2. To (re)install submodules later:

   ```bash
   git submodule init && git submodule update
   ```
