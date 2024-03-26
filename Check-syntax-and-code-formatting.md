# flake8 check (code formatting according to [PEP8](https://pep8.org/))
```shell
$ flake8 <package>/
$ flake8 tests/
```

# black (code formatting according to PEP8 and self-defined style conventions)
```shell
$ black --check <package>/
$ black --check tests/
```
**NOTE**: Running `black` without `-c` will change the files inplace.

More on `black`: https://pypi.org/project/black/

# Sort imports
```shell
$ isort -c <package>/
$ isort -c tests/
```
**NOTE**: Running `isort` without `-c` will change the files inplace.

