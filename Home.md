1. Install virtual environment
```console
pip3 install virtualenv
```
2. Create a virtual environment. For this create a separate directory and inside that directory create a virtual environment.
```console
mkdir environments
cd environments
virtualenv project1_env
```
if you want to use different python
```console
virtualenv -p /usr/local/bin/python3 project2_env
```
3. Activate the virtual environment
```console
source project1_env/bin/activate
```
4. Verify
```
$ which python
/Users/binodraj-pandey/environments/project1_env/bin/python
$ which pip
/Users/binodraj-pandey/environments/project1_env/bin/pip
$ pip list
Package    Version
---------- -------
pip        19.3.1
setuptools 44.0.0
wheel      0.33.6
```
5. Install some package and see the result.
```
$ pip install numpy
Collecting numpy
  Downloading https://files.pythonhosted.org/packages/7c/cd/5243645399c09bb5081e8d2847583f7a6b7cca55eb096a880eda0b602d4d/numpy-1.18.0-cp36-cp36m-macosx_10_9_x86_64.whl (15.2MB)
     |████████████████████████████████| 15.2MB 10.0MB/s
Installing collected packages: numpy
Successfully installed numpy-1.18.0
```

Now see the list again.
```
$ pip list
Package    Version
---------- -------
numpy      1.18.0
pip        19.3.1
setuptools 44.0.0
wheel      0.33.6
```
```
$ pip freeze
numpy==1.18.0
```

6. Create requirements.txt file and add dependency
```
pip freeze > requirements.txt
(project1_env) $ cat requirements.txt
numpy==1.18.0
```
7. add `psutil==2.2.1` in requirements.txt file
```console
pip install -r requirements.txt
```
Verify
```
pip list
$ pip list
Package    Version
---------- -------
numpy      1.18.0
pip        19.3.1
psutil     2.2.1
setuptools 44.0.0
wheel      0.33.6
```

7. deactivate
```console
deactivate
```
verify
```
$ which python
/usr/bin/python
```
