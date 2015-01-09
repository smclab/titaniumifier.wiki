### Distributing modules

The smartest idea is using GitHub releases. Just `git tag` your version when you bump it and place the resulting zipfile as an attachment to the release.

Have a look at [how is done for `ti-superagent`](https://github.com/smclab/ti-superagent/releases).

### Distributing through gitTio

<img src="https://mediacru.sh/z/zkVj5nldOrAu.png" style="max-width:100%">

[gitTio](http://gitt.io) automatically [indexes](http://gitt.io/search?q=subtype%3Atitaniumifier) Titaniumified modules as long as you make sure your repo has a `package.json` file with `titaniumManifest`, `titaniumifier` or `titaniumified`. The first would be normally used in `titaniumManifest.guid`. If you specify the guid directly in the `package.json`, then use the keywords keywords.

```json
{
  "name": "my-awesome-module",
  "keywords": [ "titaniumified" ]
}
```

Read more at: [http://gitt.io/contributors](http://gitt.io/contributors)