# rcfiles
```
git clone https://github.com/demostenes/rcfiles.git ~/rcfiles
rm ~/.vimrc ~/.tmux.conf`
ln -s ~/rcfiles/vimrc ~/.vimrc`
ln -s ~/rcfiles/tmux.conf ~/.tmux.conf`
git clone https://github.com/gmarik/vundle.git ~/.vim/bundle/vundle`
vim +BundleInstall +qall
```

# Ubuntu

```
sudo apt-get -y install htop mc tmux vim-nox git && \
git clone https://github.com/demostenes/rcfiles.git ~/rcfiles && \
rm -f ~/.vimrc ~/.tmux.conf && \
ln -s ~/rcfiles/vimrc ~/.vimrc && \
ln -s ~/rcfiles/tmux.conf ~/.tmux.conf && \
git clone https://github.com/gmarik/vundle.git ~/.vim/bundle/vundle && \
vim +BundleInstall +qall
```

lub konfig vima https://github.com/gpakosz/.tmux

Tmux:
Ctr + a + % = split window
Ctr + a + Arrow Right = change windows