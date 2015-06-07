## Install
1. Make sure you have ran `sh script/bootstrap`
2. Run `sh script/install`

I've create an install.sh script that will run whenever the main *script/install* script runs and basically installs all the Vim plugins via [Vundle](https://github.com/gmarik/Vundle.vim).

## Configuration
When I initially started using Vim, I was very concerned about my vimrc getting to be much to long and unwieldy. Since then, I've learned how to comment on vimrc lines well and to break them up into individual files.

How do you do that, you ask? If you look inside of my symlinked `.vim` folder, [dotfiles/vim/vim.symlink](https://github.com/mgbellaire/dotfiles/tree/master/vim/vim.symlink), then you'll see a `plugin` folder and a `settings` folder inside of it. Inside of that settings folder I have files with vimrc configuration lines. They run as if they were at the bottom of the vimrc file in my home folder. Pretty cool, huh? I try my best to break them up into one category per file.