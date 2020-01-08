1. Install virtualenvwrapper
```console
pip3 install virtualenvwrapper
```
2. Set environment variable
```console
export WORKON_HOME=~/ENV
source /usr/local/bin/virtualenvwrapper.sh
```
3. Create a virtual environment.
```console
mkvirtualenv example
```
In your ~/ENV folder, virtual environment named `example` should be created.

4. Activate
```console
workon example
```