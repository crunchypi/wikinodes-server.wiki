# About.

This is the 'index' page which is mainly used for explaining how the wiki can be used as a reference manual.

## Using this documentation: How do?
On the right is a navigation bar which represents all Go packages, except for tests, ordered by how they appear in the repo (this also applies to different files within a module, since that's a thing in Go). The documentation/pages are generally structured like this:
- A brief explanation/reason for why the package was created (context).
- Types (if there are any in that pkg)
- Index of functions/methods.
- Expansion of of the previous point + examples.

## Why?
This repo is part of a larger project (links to other repos are in the README.md file), where the attempt is essentially to create a visual navigator of Wikipedia, using small graphs (backed by data in Neo4j). This code, specifically, is meant to serve content from a data layer (currently Neo4j) to the front-end.