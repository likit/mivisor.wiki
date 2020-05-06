### Install wxPython in virtualenv

Install wxpython with Home Brew

```Shell
brew install wxpython
```

Create a virtual environment.

```Shell
mkvirtualenv wx4
```

Add this line to postactivate:
```Shell
export PYTHONHOME="$VIRTUAL_ENV"
```

Add this line to predeactivate

```Shell
unset PYTHONHOME
```

And symlink python from the framework or brew

```Shell
cd .virtualenv/bin/wx4
mv python python.bak
ln -s /usr/local/Cellar/python/3.7.6_1/bin/python3 python
```
