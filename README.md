# mattmcqueen.com

Matt McQueen's personal site: an interactive map of his work, writing and interests that is itself a small knowledge graph.

Everything here is static. There is no server, build step or tracking.

## What's in this folder

- `index.html`: the whole site. The graph is stored in it as Turtle: the ontology, the data, the timeline, the Now panel, the SHACL shapes and the public work summaries.
- `oxigraph/`: [Oxigraph](https://github.com/oxigraph/oxigraph) 0.5.13, the open-source RDF store that runs SPARQL in the visitor's browser. It loads only when someone asks a question or opens the data view. It is licensed MIT or Apache-2.0, and its MIT license is included.
- `fonts/`: Pixelify Sans and Atkinson Hyperlegible. They are hosted here so that no visitor data goes to a font service. Both are under the SIL Open Font License, and the license files are included.
- `CNAME`: tells GitHub Pages to serve the site at mattmcqueen.com.
- `.nojekyll`: tells GitHub Pages to serve these files as they are, without running Jekyll.

## Updating the site

The site is built from Turtle source files that are kept separately and are not published. Each build writes a new `index.html`. To update the live site, replace `index.html` in the repository.

Client work is anonymous. The only work content in the page comes from summaries that Matt has approved.
