Instalacja virtualenva i virtualenvwrapper'a

```
sudo pip install virtualenv && sudo pip install virtualenvwrapper && sudo pip install --upgrade pip
NEW wersion:
sudo pip3 install virtualenv && sudo pip3 install virtualenvwrapper && sudo pip3 install --upgrade pip3
```

***

```
whereis .bashrc
whereis .profile
```

***

```
export WORKON_HOME=$HOME/.virtualenvs \
export PROJECT_HOME=$HOME/Devel \
export VIRTUALENVWRAPPER_PYTHON='/usr/bin/python3' \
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



Python3.7
```
apt-get install python3.7
apt-get install python3-pip
pip3 install virtualenvwrapper
export WORKON_HOME=~/Envs
mkdir -p $WORKON_HOME
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
export WORKON_HOME=~/.virtualenvs
# source /home/proozack/.local/bin/virtualenvwrapper.sh
source /usr/local/bin/virtualenvwrapper.sh
```




python migrate.py db init
python migrate.py db migrate


run celery
celery -A tasks worker --loglevel=INFO