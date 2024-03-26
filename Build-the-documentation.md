# 1. Change dir to *docs/* and build documentation webpage
```shell
$ cd docs
$ make html
```
Will create the file *docs/build/html/index.html* and all static resources.

# 2. Show docs in browser
```shell
$ python -m http.server --directory build/html
```
Should open the documentation website at [http://localhost:8000](http://localhost:8000), or [http://127.0.0.1:8000](http://127.0.0.1:8000) or [http://YOUR.HOSTNAME:8000](http://YOUR.HOSTNAME:8000)