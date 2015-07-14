## General upload and packaging docs

http://peterdowns.com/posts/first-time-with-pypi.html

## Pre-requisites

* Ensure you have pypandoc installed for converting the `README.md` to rst for pypi.
* Configure `.pypirc` to have appropriate credentials for upload. `@burrowsa` `@jamesblackburn` have access

```
pip install pypandoc
```

## Procedure

1. Confirm the version number is sane: `grep version= setup.py`
1. Ensure the working directory is clean: `git status`
1. Build the egg: 
1. Build the source-dist: 
1. Tag the package: `VERSION=v1.0.0 git tag -v $VERSION -m "Tagging $VERSION" && git push --tags`
1. Update the version number in setup.py and push master