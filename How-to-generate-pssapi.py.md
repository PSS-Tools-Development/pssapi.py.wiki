# Requirements

* `make`
* `python3.11`

# Generate code

```bash
# get parser source code
git clone git@github.com:PSS-Tools-Development/pss-api-parser.git

# install dependencies
make init

# assuming pssapi.py repository is cloned next to pss-api-parser
make pssapi

# if you want to specify pssapi.py location
make PSSAPI_DIRECTORY=../pssapi.py/src/pssapi/ pssapi
```

# Format and check pssapi.py

In pssapi.py repository:

```bash
make format
make check
```

# Test

In pssapi.py repository:

```bash
make test
```

# Build new release

In pssapi.py repository:

```bash
# update version number
${EDITOR} pyproject.toml

# build the egg
make build
```

Release files are generated inside **dist/** directory.