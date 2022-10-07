The pyfakefs package is [released on PyPi](https://pypi.python.org/pypi/pyfakefs).

This article shows how to prepare a release for pyfakefs (for pypi package maintainers or contributors only).

## PyPi Procedure

Decide on a new version "M.mm.pp" according to [semantic versioning](http://semver.org/).

On your local computer, clone or pull branch main of [pyfakefs](https://github.com/pytest-dev/pyfakefs).  Check out a new branch `version-M.mm`:

```
git checkout -b version-M.mm.pp
```

Edit `CHANGES.md` with descriptions of the new features and bug fixes.

Make sure that `pyfakefs/_version.py` attribute `__version__` is the correct version number:

``` python
__version__ = 'M.mm.pp'
```

Make sure that `pyfakefs/docs/conf.py` attributes `version` and `release` are set correctly:
``` python
version = 'M.mm.pp'
release = 'M.mm.pp'
```
If needed, also adapt the year in the `copyright` attribute.

Run the tests:

```
./all_tests.py
```

Git add, commit.

Push your branch to GitHub:

```
git push --set-upstream origin version-M.mm.pp
```

Wait until all tests in GitHub Actions are passed.

Go to the [pyfakefs project on github.com](https://github.com/pytest-dev/pyfakefs).  Create a _Pull Request_ for your release branch.

Wait for GitHub Actions to say your pull request passes the tests.

After the tests pass, accept the merge request.  Do not delete the branch.

Return to your local computer.

Make sure your ~/.pypirc file looks like this:

```
[distutils]
index-servers =
    pypi
    pypitest

[pypi]
username:<your username>
password:<your password>

[pypitest]
repository: https://test.pypi.org/legacy/
username:<your username>
password:<your password>
```

Make sure twine is installed and setuptools and wheel are up-to-date:
```
pip install twine
pip install -U setuptools
pip install -U wheel
```
Create a source package and a universal wheel package:
```
python setup.py sdist bdist_wheel
```
Release on TestPypi:
```
twine upload -r pypitest dist/*
```
Check that pyfakefs is now [live on Test PyPi](https://test.pypi.org/project/pyfakefs).  In particular, try downloading the tarball and examine the `CHANGES.md` file for the changes in this release.

If all is fine, release on PyPI:
```
twine upload dist/*
```
Check again [on PyPi](https://pypi.org/project/pyfakefs).

## GitHub Procedure

After releasing on PyPi, also create a release on GitHub so that we have a record of the exact commit that was released.

On GitHub, go to [Release](https://github.com/jmcgeheeiv/pyfakefs/releases).

Choose a version tag of the format `vM.mm.pp`, where M.mm is the version number.  Enter this name.

Choose the release branch `version-M.mm.pp`.  You may wonder why the tag and branch have different names that express the same thing.  This is because git tag names and branch names are often in the same name space.  With different names, _tag_ `vM.mm.pp` and _branch_ `version-M.mm.pp` are easily distinguished.

Explain the contents of the release, and release it!

## Adapt Documentation for released version

Make sure you have sphinx installed:
```
pip install sphinx
```
Create documentation:
```
cd pyfakefs/docs  # if pyfakefs is the main branch
make html
cd ../..
```
Check out the gh-pages branch of pyfakefs alongside the main branch if not done yet:
```
git clone https://github.com/pytest-dev/pyfakefs -b gh-pages pyfakefs-doc
```
Copy the generated documentation to the release directory:
```
cp pyfakefs/gh-pages pyfakefs-doc/release/
```
Adapt the versions in `pyfakefs-doc/index.html`.

## Prepare main for the next release

Return to branch main:
```
git checkout main
git pull
```
Edit `pyfakefs/fake_filesystem.py` attribute `__version__` with the new version number M.nn.dev0, where nn=mm+1:

``` python
__version__ = 'M.nn.dev0'
```
Edit `pyfakefs/docs/conf.py` attributes `version` and `release` accordingly:
``` python
version = 'M.nn'
release = 'M.nn.dev'
```
Edit `CHANGES.md`, add the template for the upcoming release:
```
## Version M.nn.pp (as yet unreleased)

#### New Features

#### Infrastructure

#### Fixes
```

## Adapt Documentation for development version
Create documentation:
```
cd pyfakefs/docs
make html
cd ../..
```
Copy the generated documentation to the main directory:
```
cp pyfakefs/gh-pages pyfakefs-doc/main/
```
Adapt the current version in `index.html` at the `gh-pages` branch root.
Make sure that new documentation files are added in git.
Check-in and push the changes to the `gh-pages` branch. 
Wait until the documentation is published on GitHub Pages and make sure it is rendered correctly. 