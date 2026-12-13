# mattmcqueen.com

Matt McQueen's personal site: an interactive map of his work, writing and interests that is itself a small knowledge graph.

Everything here is static. There is no server, build step or tracking.

## What's in this folder

- `index.html`: the whole site. The graph is stored in it as Turtle: the ontology, the data, the timeline, the Now panel, the SHACL shapes and the public work summaries.
- `oxigraph/`: [Oxigraph](https://github.com/oxigraph/oxigraph) 0.5.13, the open-source RDF store that runs SPARQL in the visitor's browser. It loads only when someone asks a question or opens the data view. It is licensed MIT or Apache-2.0, and its MIT license is included.
- `fonts/`: Pixelify Sans and Atkinson Hyperlegible. They are hosted here so that no visitor data goes to a font service. Both are under the SIL Open Font License, and the license files are included.
- `CNAME`: tells GitHub Pages to serve the site at mattmcqueen.com.
- `.nojekyll`: tells GitHub Pages to serve these files as they are, without running Jekyll.

## Publishing on GitHub Pages

1. Make a public repository and put the contents of this folder at its root.
2. In the repository, open Settings, then Pages. Set the source to "Deploy from a branch" and pick the main branch, root folder.
3. Under custom domain, enter `mattmcqueen.com`. Once the DNS check passes, tick "Enforce HTTPS".
4. In GoDaddy's DNS for mattmcqueen.com:
   - Add these A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
   - Optionally, add these AAAA records for `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153.
   - Add a CNAME record for `www` that points to `<your-github-username>.github.io`.
   - Remove any existing parking A record or forwarding for `@`.
5. Point mattmcqueen.me and matthewmcqueen.com at https://mattmcqueen.com using GoDaddy's domain forwarding.

GitHub recommends verifying the domain in your GitHub account settings, under Pages, before you add it to the repository.

## Updating the site

The site is built from Turtle source files that are kept separately and are not published. Each build writes a new `index.html`. To update the live site, replace `index.html` in the repository.

Client work is anonymous. The only work content in the page comes from summaries that Matt has approved.
