This are prominent examples of usage of *titaniumifier*.

You can also explore all the [modules available through *gitTio*](http://gitt.io/search?q=subtype:titaniumifier).

### [smclab/ti-superagent](https://github.com/smclab/ti-superagent)

> A porting of [@tj](https://github.com/tj)’s [superagent](https://github.com/visionmedia/superagent).

- Wraps a Node.js/browser package to add support for Titanium SDK.
- Exposes itself simply as `superagent` on Titanium SDK.
- Available in npm as `ti-superagent` to be used as a dependency.
- Continuous integration through Travsi CI ([see its `.travis.yml`](https://github.com/smclab/ti-superagent/blob/master/.travis.yml))

### [dbankier/nano](https://github.com/dbankier/nano)

> A simple two-way data-binding library for Appcelerator's Alloy framework for Titanium.

- Exposes itself as `nano` on Titanium SDK.
- Available in npm as `ti-nano` to be used as a dependency.

### [smclab/liferay-connector](https://github.com/smclab/liferay-connector)

> [Liferay](https://www.liferay.com/) JSON WS wrapper for Node.js and Titanium SDK.

- Written (once) for both Node.js and Titanium SDK.
- Uses `superagent` and replaces it with `ti-superagent` on Titanium SDK.
- Tests are written once and executed both on Node.js and Titanium SDK.

### [FokkeZB/ti-html2as](https://github.com/FokkeZB/ti-html2as)

> HTML to Ti.UI.iOS.AttributedString parser for Titanium.

- Exposes itself as `nl.fokkezb.html2as` (standard extended format) on Titanium SDK.
- Available in npm as `ti-html2as ` to be used as a dependency.
- Used by [XP.UI](https://github.com/FokkeZB/UTiL/tree/master/xp.ui#tag-label) for Alloy to provide a polyfill between Android’s `Label#html` and iOS’ `Label#attributedString`.

### [jasonkneen/RESTe](https://github.com/jasonkneen/reste)

> Simple self-generating API layer for Titanium.

- Self-generates methods automatically from on a single config
- Integrate with a REST API with less code
- Validates and warns of missing parameters