My ZSH Configuration is quite simple.

## Current Configuration
* Choose a theme
* Use one plugin for Git
* Echo out a banner
* Use default ZSH history timestamp
* Add Homebrew, RVM, PHP, Composer, and Node paths to $PATH
* Use one alias to source my .zshrc file.

## Options
### Themes
Look in ~/.oh-my-zsh/themes/ for other themes
Optionally, if you set ZSH_THEME to "random", it'll load a random theme each time that oh-my-zsh is loaded

### Settings
* `CASE_SENSITIVE="true"` (Uncomment the following line to use case-sensitive completion.)
* `DISABLE_AUTO_UPDATE="true"` (Uncomment the following line to disable bi-weekly auto-update checks.)
* `export UPDATE_ZSH_DAYS=13` (Uncomment the following line to change how often to auto-update (in days).)
* `DISABLE_LS_COLORS="true"` (Uncomment the following line to disable colors in ls.)
* `DISABLE_AUTO_TITLE="true"` (Uncomment the following line to disable auto-setting terminal title.)
* `ENABLE_CORRECTION="true"` (Uncomment the following line to enable command auto-correction.)
* `COMPLETION_WAITING_DOTS="true"` (Uncomment the following line to display red dots whilst waiting for completion.)
* DISABLE_UNTRACKED_FILES_DIRTY="true" (Uncomment the following line if you want to disable marking untracked files under VCS as dirty. This makes repository status check for large repositories much, much faster.

### Plugins
Which plugins would you like to load? (plugins can be found in ~/.oh-my-zsh/plugins/\*)
Custom plugins may be added to ~/.oh-my-zsh/custom/plugins/
Example format: plugins=(rails git textmate ruby lighthouse)

### Custom folder
Would you like to use another custom folder than $ZSH/custom?
ZSH_CUSTOM=/path/to/new-custom-folder