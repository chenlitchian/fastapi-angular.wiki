Welcome to the fastapi-angular wiki!


python installer 



https://www.python.org/ftp/python/3.9.13/python-3.9.13-amd64.exe

Create a requirements.txt file:


```
pip freeze > requirements.txt
```

Create an offline package archive

```
pip wheel -r requirements.txt -w offline_packages
```

Copy the folder offline_packages to target machine


Install in target machine
```
pip install --no-index --find-links=offline_packages -r requirements.txt

```