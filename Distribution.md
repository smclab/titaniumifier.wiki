### Distributing modules

The smartest idea is using GitHub releases. Just `git tag` your version when you bump it and place the resulting zipfile as an attachment to the release. Remember to [follow semver](http://semver.org/)!

```sh
# bump your version, e.g. to 1.0.3
$ vi package.json

# commit the change
$ git add package.json
$ git commit -m "Version bump"

# create a tag for this specific version
$ git tag 1.0.3

# push both the master branch and the version tag (gitTio will index it)
$ git push origin master 1.0.3

# publish it on npm (if required)
$ npm publish

# build a new zipfile (this example uses Grunt)
$ grunt titaniumifier

# if you’re lazy, and on OS X, open on GitHub the form for a new
# release, so you can attach the new zipfile
$ open https://github.com/USERNAME/REPO/releases/new?tag=1.0.3
```

Have a look at [how it is done for `ti-superagent`](https://github.com/smclab/ti-superagent/releases).

### Distributing through gitTio

<img src="https://s12.postimg.org/whz3enq5p/B66_Sx_NCIQAEMMkp.png" style="max-width:100%">

[gitTio](http://gitt.io) automatically [indexes](http://gitt.io/search?q=subtype%3Atitaniumifier) Titaniumified modules as long as you make sure your repo has a `package.json` file with `titaniumManifest`, `titaniumifier` or `titaniumified`. The first would be normally used in `titaniumManifest.guid`. If you specify the guid directly in the `package.json`, then use the keywords keywords.

```json
{
  "name": "my-awesome-module",
  "keywords": [ "titaniumified" ]
}
```

Read more at: [http://gitt.io/contributors](http://gitt.io/contributors)