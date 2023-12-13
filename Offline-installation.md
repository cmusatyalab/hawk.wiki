This isn't really a Hawk issue and has more to do with the Poetry development environment.

Some of the following notes are taking from the following
[Poetry issue tracker discussion](https://github.com/python-poetry/poetry/issues/2184).
Other mentioned suggestions are purely speculative, nothing here has been tested because
so far we have had no need to install in a completely offline environment ourselves.

The following commands on a network connected system will download all the Python
packages that Hawk depends on. You do have to run this with the same python version as
you will be using in the off-line system or it might pull the wrong python wheels.

```bash
mkdir packages
poetry export -E home -E scout > requirements.txt
poetry run pip download -r requirements.txt -d packages/
```

Nothing below this line has been tested.

Actually installing these in a poetry development environment may be more
difficult. There is some discussion about setting up your own local PyPI
server, but that requires changing pyproject.toml which in turn makes the
poetry believe the poetry.lock is out of data.

An easier (but completely untested) method may be to build a pip installable
wheel for Hawk itself and then handle the virtualenv and pip installation
yourself.

```bash
poetry build
cp dist/hawk-*.whl packages/
pip install --no-index --find-links packages/ hawk[home,scout]
```

You can then move everything in the packages folder to the offline system and
install with 


It may also be possible to do an `editable pip install`, in which case we don't
need to use poetry to build a wheel although we do need to pull down an extra
poetry-core dependency.

```bash
# on the connected system download the additional poetry-core package
poetry run pip download -d packages/ poetry-core

# on the offline system
pip install --no-index --find-links packages/ -e .
```
Nothing below this line has been tested.

Actually installing these in a poetry development environment may be more
difficult. There is some discussion about setting up your own local PyPI
server, but that requires changing `pyproject.toml` which in turn makes the
poetry believe the `poetry.lock` file is out of data.

An easier (but completely untested) method may be to build a pip installable
wheel for Hawk itself and then handle the virtualenv and pip installation
yourself.

```bash
poetry build
cp dist/hawk-*.whl packages/
pip install --no-index --find-links packages/ hawk[home,scout]
```

It may also be possible to do an `editable pip install`, in which case we don't
need to use poetry to build a wheel although we may need to pull down an extra
poetry-core dependency.

```bash
# on the connected system download the additional poetry-core package
poetry run pip download -d packages/ poetry-core

# on the offline system
pip install --no-index --find-links packages/ -e '.[home,scout]'
```