Welcome to the Bravey wiki!

# FAQ

We're collecting some useful infos here. It's anything definitive - we will give a better shape to this once we've collected more stuff.

## Project directories

  * `build/` contains the latest bundled versions of Bravey. You can use them in your projects
  * `doc/` contains the latest generated documentation
  * `doc-static/` contains static contents for documentation, that is copied into the `doc/` directory once rebuilt
  * `samples/` contains a collection of stand-alone examples using Bravey
  * `src/` contains the whole Bravey codebase
  * `test/` contains unit tests and test data
  * `utils/` contains project utilities, like build scripts

## Rebuilding the project
You can rebuild documentation, cleanup the code and generate fresh bundled versions of Bravey with the scripts you can find into the `utils/build` scripts.

  * `build.sh` will clean, tidy and bundle up Bravey
  * `buildall.sh` will rebuild documentation too.

Just remember to give a `npm install` in the project root to install the tools you need.
