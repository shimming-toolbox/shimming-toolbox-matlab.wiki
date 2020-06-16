# Context

Given that Matlab has paid license, we need to use a local server (located at Polytechnique Montreal), running Matlab, that will run:
- continuous integration (CI) for tests
- documentation build

## CI tests

## Docs build

The documentation is powered by [MkDocs](https://www.mkdocs.org/). It is built automatically on our local server. 

### Build via Azure pipeline

### Build locally

Do only once
~~~
pip install mkdocs
pip install mkdocs-material
~~~

Do each time you wish to build the doc
~~~
cd <to_shimming-toolbox.org_repo>
mkdocs serve
go to http://127.0.0.1:8000 on your browser
~~~