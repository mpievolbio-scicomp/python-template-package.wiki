# Build locally
## 1. Change dir to *docs/* and build documentation webpage
```shell
$ cd docs
$ make html
```
Will create the file *docs/build/html/index.html* and all static resources.

## 2. Show docs in browser
```shell
$ python -m http.server --directory build/html
```
Should open the documentation website at [http://localhost:8000](http://localhost:8000), or [http://127.0.0.1:8000](http://127.0.0.1:8000) or [http://YOUR.HOSTNAME:8000](http://YOUR.HOSTNAME:8000)

# Github pages
To create a real website with a proper https://... URL, some additional works is due:
## 1. Create *gh-pages* branch:
- On the repo's main page, click 
![image](https://github.com/mpievolbio-scicomp/python-template-package/assets/15476807/b815c4cb-f22c-422e-bf3f-b1583a6851de)

- create new branch, name "gh-pages"

## 2. Activate gh-pages
- In Settings -> Pages, settings should look like this:
![image](https://github.com/mpievolbio-scicomp/python-template-package/assets/15476807/f3dac494-2ec2-49c1-8f30-cba44ffae703)

## 3. Allow workflows to write to your repo:
- Setting -> Actions -> General should look like this:

![image](https://github.com/mpievolbio-scicomp/python-template-package/assets/15476807/a54420c4-3f82-48f3-80b6-b9a5d21bd0a4)

## 4. Link to your website
On the repo website, click the gear icon next to the "About" in the top right corner:

![image](https://github.com/mpievolbio-scicomp/python-template-package/assets/15476807/acff4163-ef8d-4807-9fab-6c7c81e1b9df)

Activate "Use your github pages website"

![image](https://github.com/mpievolbio-scicomp/python-template-package/assets/15476807/2dd5b3bd-e82c-4d81-ad7c-595055b7e447)


Now, when making a release (see [Make a release](Make-a-release)), the documentation website will appear as a separate stand-alone website. To get to it, follow the link listed in the "About" section in the top right corner of your repo page. 


