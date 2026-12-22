# denno for Mac

The finished denno app and the updates it fetches. Download it from [denno.kybernesis.ai/download](https://denno.kybernesis.ai/download).

There is no source code here. Every quarter of an hour `.github/workflows/release.yml` looks at what denno has put at `/mac/app.json`. When the app's contents are new, it packs, signs and notarizes them, checks that the app opens, publishes it, and checks that the version before it updates itself. `source.json` says what the newest version was made from.

A version that failed isn't tried again by itself: run the workflow by hand, or wait for the next change.

Questions: support@kybernesis.ai
