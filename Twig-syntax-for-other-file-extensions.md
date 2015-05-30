Welcome to the vim-twig wiki!

In order to use other extensions than `.twig` for Twig templates eg. `.tpl` place following line in your .vimrc:

    " highlight syntax in .tpl files as Twig
    au BufNewFile,BufRead *.tpl set filetype=html.twig
