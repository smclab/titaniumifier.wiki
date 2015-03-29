<p align="center"><img width="256" height="256" src="https://dl.dropboxusercontent.com/s/6xrfo94wzv37uk4/logo.svg"></p>

<p align="center">Welcome to the <strong>titaniumifier</strong>, the build tool to author high quality <strong>Titanium SDK modules</strong> with all the power of <strong>npm</strong>.</p>

- - -

#### [[Getting Started]] • [[Recipes]] • [[Anatomy of a project]] • [[Testing]] • [[Distribution]] • [[Examples]] • [[Host mode (β)|Host mode]] • [[Node API]]

- - -

## Introduction

*Titaniumifier* is a tool which converts a **CommonJS package** into a **Titanium SDK CommonJS module**.

It does this by using a static analysis tool ([`browserify`](https://github.com/substack/node-browserify)) to identify the dependency graph of your package and bundling it into a single zipfile, ready to be installed through Titanium Studio or [`gitTio`](http://gitt.io/).

- A ***CommonJS package*** is a standard way of defining a distributable package. Its most known user is *Node.js* and its powerful repository, [*npm*](https://www.npmjs.org/). The definition of the package resides in the `package.json` file in the root of the project.

  It can have **multiple files** and **depend on other packages**.

- A ***Titanium SDK CommonJS module*** instead is just a zipfile with a `manifest` file which contains the metadata of the module and a `<module id>.js` file which is the actual module.

  It’s a **single file architecture**, with **no dependency management**.

*Titaniumifier* is a bridge between this two different architectures.
