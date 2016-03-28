Compatible loader features:

- [x] `this.emitWarning`
- [x] `this.emitError`
- [x] `this.addDependency`
- [x] `this.addContextDependency`
- [x] `this.clearDependencies`
- [x] `this.callback` style for yielding code + map
- [x] async `this.callback` style for yielding code + map
- [x] synchronous return style for yielding code
- [x] pitch loaders (see #15)
- [x] `this.cacheable` (no op, we're always caching)
- [ ] ~~`this.exec`~~ (can't support this)
- [x] `this.resolve`
- [ ] ~~`this.resolveSync`~~ (can't do this synchronously)

Loader context:

- [x] `this.context`
- [x] `this.query`
- [x] `this.resourcePath`
- [x] `this.resourceQuery`
- [x] `this.options` (somewhat working, we don't serialize the plugins though or anything with cyclic dependencies)
- [x] `this.data` (pitch)
- [x] `this.loaders`
- [x] `this.loaderIndex`
- [x] `this.values`
- [x] `this.inputValues`
- [ ] `this.debug`
- [ ] `this.minimize`
- [ ] `this.sourceMap`
- [ ] `this.target`
- [ ] `this.webpack`
- [ ] ~~`this._compilation`~~
- [ ] ~~`this._compiler`~~

Striked out stuff won't be done.