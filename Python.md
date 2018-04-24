Instalacja virtualenva i virtualenvwrapper'a

```
sudo pip install virtualenv && sudo pip install virtualenvwrapper && sudo pip install --upgrade pip
```

***

```
whereis .bashrc
whereis .profile
```

***

```
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source /usr/local/bin/virtualenvwrapper.sh
```


***

Teraz trzeba przeładować plik rozruchowy, robimy to za pomocą komendy:
source ~/.bashrc


***

Żeby sprawdzić czy wszystko działa, wykonujemy polecenie:
workon

```
mkvirtualenv my_project
workon my_project
```

***

