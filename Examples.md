#### [smclab/ti-superagent](https://github.com/smclab/ti-superagent)

> A porting of [@tj](https://github.com/tj)’s [superagent](https://github.com/visionmedia/superagent).

- Wraps a Node.js/browser package to add support for Titanium SDK.
- Exposes itself simply as `superagent` on Titanium SDK.
- Available in npm as `ti-superagent` to be used as a dependency.
- Continuous integration through Travsi CI ([see its `.travis.yml`](https://github.com/smclab/ti-superagent/blob/master/.travis.yml))

#### [dbankier/nano](https://github.com/dbankier/nano)

> A simple two-way data-binding library for Appcelerator's Alloy framework for Titanium.

- Exposes itself as `nano` on Titanium SDK.
- Available in npm as `ti-nano` to be used as a dependency.

#### [smclab/liferay-connector](https://github.com/smclab/liferay-connector)

> [Liferay](https://www.liferay.com/) JSON WS wrapper for Node.js and Titanium SDK.

- Written (once) for both Node.js and Titanium SDK.
- Uses `superagent` and replaces it with `ti-superagent` on Titanium SDK.
- Tests are written once and executed both on Node.js and Titanium SDK.