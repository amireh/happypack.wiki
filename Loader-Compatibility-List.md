Loader | Status | Notes
------ | ------ | -----
[babel-loader](https://github.com/babel/babel-loader) | Works
[sass-loader](https://github.com/jtangelder/sass-loader) | Works
[style-loader](https://github.com/webpack/style-loader) | Works
[css-loader](https://github.com/webpack/css-loader) | Works
[cache-loader](https://github.com/webpack-contrib/cache-loader) | Works | Since 4.0.0-beta.5
[ExtractTextPlugin](https://github.com/webpack/extract-text-webpack-plugin) | Maybe | You must invoke `extract()` on happyloader, NOT your style loaders!
[tslint-loader](https://github.com/wbuchwalter/tslint-loader) | Works
[transform-loader](https://github.com/webpack/transform-loader) | Works
[awesome-typescript-loader](https://github.com/s-panferov/awesome-typescript-loader) | Nope
[ts-loader](https://github.com/TypeStrong/ts-loader) | Works | As of [ts-loader@2.1.0](https://github.com/TypeStrong/ts-loader/blob/master/CHANGELOG.md#v210)
[json-loader](https://github.com/webpack/json-loader) | Works
[postcss-loader](https://github.com/postcss/postcss-loader) | Works | You must define postcss config in a separate file if it contains plugins. See https://github.com/amireh/happypack/issues/84
[eslint-loader](https://github.com/MoOx/eslint-loader) | Works