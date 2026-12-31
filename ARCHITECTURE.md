# Publishing an authority declaration

A publisher describes the software artifacts it supports. The site gives readers both a human-readable explanation and a declaration they can download and evaluate themselves.

## One operation

The [preparation script](scripts/prepare.mjs) prepares the declaration and supporting inputs. Astro builds the pages from the [page sources](src/pages). The site exposes worked examples alongside the downloadable document.

## State and failure handling

The [declaration text](docs/declaration.md) is the reference for the published draft. Generated pages are build outputs. Publishing a declaration leaves the decision to trust a particular artifact with its consumer.

Use the [preparation tests](tests/prepare.test.mjs) to check input handling before publishing. The [site tests](tests/site.test.mjs) check what a visitor can retrieve. A failed build leaves the last published site as the reference for consumers.
