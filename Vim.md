## Commands

* `vimdiff <fil_1> <fil_2>` - will show diff in a colorful manner

## Vim config (`~/.vimrc`)

```
set expandtab
set tabstop=4
set shiftwidth=4

call plug#begin()
Plug 'junegunn/vim-plug'
Plug 'bfrg/vim-jq'
call plug#end()
```