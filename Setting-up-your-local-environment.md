## Setting up Dependencies

### Setup Docker

If you don't already have docker setup, follow the instructions provided [here](https://www.docker.com/get-started/).

`docker compose` utility is needed to execute the make commands, as the local application requires multiple containers to run simultaneously. Learn more about docker compose [here](https://docs.docker.com/compose/). To install `docker compose` follow the instructions provided [here](https://docs.docker.com/compose/install/).


### Setting up python

The applications are supported on python versions 3.11 or higher.

Utilities like [pyenv](https://realpython.com/intro-to-pyenv/) can be used for managing multiple python environments. 


The following should create a virtual environment with the current version of python. You learn more about virtual environments [here](https://docs.python.org/3/library/venv.html).


## Running the graphql API server locally

From the parent folder, run make on `api-init`.

```
make api-init
```

This should start up the local postgres database on port `5432`, and the GraphQL API server on port `8080`, and a local graphql's admin console on `9695`.

The local database is seeded with some initial data that you can explore, and play around with it by going to http://localhost:9695/


### Installing gq

The gq command line tool is very helpful for interacting with remote graphql servers. Installation instructions can be found [here](https://github.com/hasura/graphqurl/blob/main/README.md#installation). 

Once installed, you can interact with the production graphql server by following command:

```
 gq https://graphql-cryoet-api.cryoet.prod.si.czi.technology/v1/graphql -i
```


## Installing Dependencies for the ingestion tool

The ingestion tool uses [poetry](https://python-poetry.org/) to manage its dependencies. First, install poetry in your virtual environment. 

The following is a code snippet to install poetry in a virtual environment created by venv: 

```
python3 -m venv $VENV_PATH
$VENV_PATH/bin/pip install -U pip setuptools
$VENV_PATH/bin/pip install poetry
```

Inside the ingestion_tools directory, run the `poetry install` command to install all the required dependencies. 

```
cd ingestion_tools
poetry install 
```
