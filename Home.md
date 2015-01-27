#For .vimrc 

## How install NeoBundle
`mkdir -p ~/.vim/bundle`

`git clone https://github.com/Shougo/neobundle.vim ~/.vim/bundle/neobundle.vim`

`git clone https://github.com/Shougo/vimproc ~/.vim/bundle/vimproc`

mv ~/.vim ~/dotfiles/vimfiles

ln -Fis ~/dotfiles/.vimrc ~/.vimrc

ln -Fis ~/dotfiles/vimfiles ~/.vim

## vim install
sudo apt-get install vim

## Error
vimproc's DLL: "/home/yokoi/dotfiles/vimfiles/bundle/vimproc/autoload/vimproc_linux64.so" is not fou
nd.  Please read :help vimproc and make it.

 cd /yokoi/.vim/bundle/vimproc
 make

## NeoBundleInstall
:NeoBundleInstall

## neobundle#rc()がdeprecated functionになる場合

`call neobundle#begin(expand('~/.vim/bundle/'))`

`NeoBundleFetch 'Shougo/neobundle.vim'`

`call neobundle#end()`


## References

http://qiita.com/puriketu99/items/1c32d3f24cc2919203eb

http://qiita.com/musclemikiya/items/58edc801264aca151446

http://qiita.com/jnchito/items/5141b3b01bced9f7f48f

http://d.hatena.ne.jp/pospome/mobile?date=20140906

### For colorscheme
http://vimblog.hatenablog.com/entry/vimrc_colorscheme

# For Firefox with emacs

## References
https://github.com/mooz/keysnail/wiki/keysnail-japanese
