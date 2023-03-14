# Requirements

* `make`
* `python3.11`

```bash
git clone git@github.com:PSS-Tools-Development/pss-api-parser.git
git clone git@github.com:PSS-Tools-Development/pssapi.py.git
```

# Generate code

```bash
cd pss-api-parser/

# install dependencies
make init

# generate code
make pssapi
```

# Format and check pssapi.py

```bash
cd pssapi.py/

make format
make check
```

# Test

```bash
cd pssapi.py/

make test
```

# Build new release

```bash
cd pssapi.py/

# update version number
${EDITOR} pyproject.toml

# build the egg
make build
```

Release files are generated inside **dist/** directory.