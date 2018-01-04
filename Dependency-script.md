# Dependency script

This PR adds a dependency management script, `ribosoft.py`. It will download external packages (currently hosted on my Azure blob storage bucket) which are defined in the project's `deps.json` file.

**python>=3.5 is required.**

## Setup

It is suggested to set up a python virtualenv and run the script from within it:

```sh
$ python3 -m venv venv # creates a virtualenv called `venv`
$ source venv/bin/activate # activates the virtualenv
$ pip install -r requirements.txt # install the script requirements
```

## Project structure

A `deps.json` file looks like this:

```json
{
  "catalog-url": "https://ribosoftdeps.blob.core.windows.net/catalog/catalog.json",
  "packages": [
    {
      "name": "viennarna",
      "version": "2.4.2-606b6cd"
    }
  ]
}
```

It defines the catalog file location, and a list of packages and their desired versions.

## Running the script

The script can be ran according to its help documentation:

```
(venv) $ ./ribosoft.py
Usage: ribosoft.py [OPTIONS] COMMAND [ARGS]...

Options:
  -v, --verbosity LVL  Either CRITICAL, ERROR, WARNING, INFO or DEBUG
  --help               Show this message and exit.

Commands:
  deps  Manage package dependencies
```

`deps` subcommand:

```
(venv) $ ./ribosoft.py deps
Usage: ribosoft.py deps [OPTIONS] COMMAND [ARGS]...

  Manage package dependencies

Options:
  --help  Show this message and exit.

Commands:
  check    Check local package install status
  install  Install or update packages
```

Running `deps install` will attempt to pull the package for your OS from the catalog and install them into a `.deps` directory. A `deps.lock` file is created to keep track of your installed packages. It is not recommended to modify or delete this file yourself, as it is managed by the script.

```json
{
  "packages": [
    {
      "name": "viennarna",
      "version": "2.4.2-606b6cd"
    }
  ]
}
```