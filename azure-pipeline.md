# Context

Given that Matlab has paid license, we need to use a local server (located at Polytechnique Montreal), running Matlab, that will run:
- continuous integration (CI) for tests
- documentation build

# Getting started

## CI tests

## Docs build

The documentation is powered by [MkDocs](https://www.mkdocs.org/). It is built automatically on our local server for every push on the `master` branch. So, if you would like to update the docs and see how it looks before merging, you need to build the doc locally. See info below.

### Build via Azure pipeline

The website to control Azure pipelines for `shimming-toolbox` is [here](https://dev.azure.com/neuropoly/shimming-toolbox/_build).


### Build locally

Do only once
~~~
pip install mkdocs
~~~

Do each time you wish to build the doc
~~~
cd <to_shimming-toolbox_repo>
mkdocs serve
go to http://127.0.0.1:8000 on your browser
~~~

# Documentation

- https://qmrlab.org/2020/06/16/matlab-ci.html