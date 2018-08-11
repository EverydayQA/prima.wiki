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