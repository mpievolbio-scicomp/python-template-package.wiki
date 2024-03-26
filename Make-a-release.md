# 1. Merge all feature branches into main branch
# 2. Check syntax and formatting locally ([Check-syntax-and-code-formatting](Check-syntax-and-code-formatting), fix if needed.
# 3. Run tests locally ([Testing](Testing)), fix if needed
# 4. Edit CHANGELOG.md
# 5. Bump version:
```shell
$ bumpversion major|minor|patch
```
This will increment the version number in all files that define a version string, such as *\<package\>/\_\_index\_\_.py* and *docs/source/conf.py*, add and commit AND tag the commit with the new version.
# 6. Push the tagged version to github (no need to commit again!)
```shell
$ git push --follow-tags origin main
```