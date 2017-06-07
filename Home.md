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
  * `buildall.sh` will rebuild documentation too

Just remember to give a `npm install` in the project root to install the tools you need.

## Adding new languages

Since all of the Bravey NLPs are based on bayesian filters, quite no language-specific work is needed for supporting new languages on intent recognizing. Anyway, a language-specific stemmer and entity recognizers can help Bravey NLPs on giving better and more complete results.

Language-specific objects are into the `src/languages` directory, named after `<lowercase language id>.js`.

Language files mostly contains:

  * A language namespace, in which language-specific helpers are (i.e. `Bravey.Language.EN = {};`)
  * A word stemmer, that can be used when creating NLP instances, helping on giving better results (i.e. `Bravey.Language.EN.Stemmer = function(word) { return stemmedWord; }`)
  * A number of entity language-specific recognizers (i.e. `Bravey.Language.EN.MyEntityRecognizer = ...`)
   * For now, there isn't any particular domain in which you can work, so feel free to add any entity you find useful (numbers, colors, addresses etc.)
   * We suggest to use `en.js` as inspiration on deciding which entities you should support first.

