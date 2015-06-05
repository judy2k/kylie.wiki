# Cutting A Release

These are some rough notes to try to make cutting a release less error-prone:

    git checkout master
    git pull
    tox

* Update the docs
* Update the HISTORY.txt
* Check README is still okay
* Commit changes

    #bumpversion release
    bumpversion <part>
    python setup.py sdist bdist_wheel upload
    #bumpversion --no-tag patch
    git push origin master --tags

* Check [https://pypi.python.org/pypi/kylie](PyPI)
* Check [https://kylie.readthedocs.org/en/latest/](Read The Docs)
* Check the [https://github.com/judy2k/kylie](README)