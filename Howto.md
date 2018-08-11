# Vim Howto
## Plugin Manager:

Will use Vundle

## Syntax Checking

    git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim

    ~/.vim/plugins.vim

    Plugin 'VundleVim/Vundle.vim'
    Plugin 'airblade/vim-gitgutter'
    Plugin 'editorconfig/editorconfig-vim'
    Plugin 'itchyny/lightline.vim'
    Plugin 'junegunn/fzf'
    Plugin 'junegunn/fzf.vim'
    Plugin 'mattn/emmet-vim'
    Plugin 'scrooloose/nerdtree'
    Plugin 'terryma/vim-multiple-cursors'
    Plugin 'tpope/vim-eunuch'
    Plugin 'tpope/vim-surround'
    Plugin 'w0rp/ale'

    call vundle#end()

    filetype plugin indent on

Vim and run 

    :PluginInstall.

### perl vimrc and plugins

### python vimrc and plugins
syntax for python -- pylint

    let b:ale_linters = ['pyflakes', 'flake8', 'pylint']

The current `.vimrc` file

`   set nocompatible              " be iMproved, required
    filetype off	                " required

    " set the runtime path to include Vundle and initialize
    set rtp+=~/.vim/bundle/Vundle.vim
    call vundle#begin()
    " alternatively, pass a path where Vundle should install plugins
    "call vundle#begin('~/some/path/here')

    " let Vundle manage Vundle, required
    Plugin 'VundleVim/Vundle.vim'
    " pep8 plugin
    Plugin 'andviro/flake8-vim'
    " jedi complete
    Plugin 'davidhalter/jedi-vim'
    " perl5
    Plugin 'vim-perl/vim-perl', { 'for': 'perl', 'do': 'make clean carp dancer highlight-all-pragmas moose test-more   try-tiny' }
    Plugin 'c9s/perlomni.vim'
    Plugin 'vim-scripts/perl-support.vim'


    " The following are examples of different formats supported.
    " Keep Plugin commands between vundle#begin/end.
    " plugin on GitHub repo
    Plugin 'tpope/vim-fugitive'
    " plugin from http://vim-scripts.org/vim/scripts.html
    " Plugin 'L9'
    " Git plugin not hosted on GitHub
    Plugin 'git://git.wincent.com/command-t.git'
    " git repos on your local machine (i.e. when working on your own plugin)
    " Plugin 'file:///home/gmarik/path/to/plugin'
    " The sparkup vim script is in a subdirectory of this repo called vim.
    " Pass the path to set the runtimepath properly.
    Plugin 'rstacruz/sparkup', {'rtp': 'vim/'}
    " Install L9 and avoid a Naming conflict if you've already installed a
    " different version somewhere else.
    " Plugin 'ascenator/L9', {'name': 'newL9'}

    " All of your Plugins must be added before the following line
    call vundle#end()            " required
    filetype plugin indent on    " required
    " To ignore plugin indent changes, instead use:
    "filetype plugin on
    "
    " Brief help
    " :PluginList       - lists configured plugins
    " :PluginInstall    - installs plugins; append `!` to update or just :PluginUpdate
    " :PluginSearch foo - searches for foo; append `!` to refresh local cache
    " :PluginClean      - confirms removal of unused plugins; append `!` to auto-approve removal
    "
    " see :h vundle for more details or wiki for FAQ
    " Put your non-Plugin stuff after this line
    syntax on
    " Use perl compiler for all *.pl and *.pm files.
    autocmd BufNewFile,BufRead *.p? compiler perl
    let g:syntastic_check_on_open = 0
    let g:syntastic_check_on_wq = 1
`