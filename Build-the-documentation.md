# 1. Change dir to *docs/* and build documentation webpage
```shell
$ cd docs
$ make html
```
Will create the file *docs/build/html/index.html* and all static resources.

# 2. Show docs in browser
```shell
$ python -m http.server build/html
```
Should open the documentation website in your browser.