Loader | Status | Notes | Since
------ | ------ | ----- | -----
[babel-loader](https://github.com/babel/babel-loader) | Full |
[sass-loader](https://github.com/jtangelder/sass-loader) | Full |
[style-loader](https://github.com/webpack/style-loader) | Full |
[css-loader](https://github.com/webpack/css-loader) | Full |
[cache-loader](https://github.com/webpack-contrib/cache-loader) | Full | | 4.0.0-beta.5
[ExtractTextPlugin](https://github.com/webpack/extract-text-webpack-plugin) | Works | You must invoke `extract()` on happyloader, NOT your style loaders!
[tslint-loader](https://github.com/wbuchwalter/tslint-loader) | Partial | If you're using cache, warnings are not re-emitted on subsequent runs.
[transform-loader](https://github.com/webpack/transform-loader) | Full |
[awesome-typescript-loader](https://github.com/s-panferov/awesome-typescript-loader) | Not supported (yet) |
[ts-loader](https://github.com/TypeStrong/ts-loader) | Works | As of [ts-loader@2.1.0](https://github.com/TypeStrong/ts-loader/blob/master/CHANGELOG.md#v210)
[json-loader](https://github.com/webpack/json-loader) | Unknown | The loader applies fine, but some people reported issues with the compiled data itself. See https://github.com/erikras/react-redux-universal-hot-example/pull/1090#issuecomment-208949994
[postcss-loader](https://github.com/postcss/postcss-loader) | Partial | - Breaks under certain situations where you pass plugins in the `postcss` configuration variable. See https://github.com/amireh/happypack/issues/84
[eslint-loader](https://github.com/MoOx/eslint-loader) | Partial | - Only works either without caching, or before the file is cached if caching is turned on. This is because happypack doesn't replay warnings/errors on files when read from cache. See https://github.com/amireh/happypack/issues/85 for progress on this issue.