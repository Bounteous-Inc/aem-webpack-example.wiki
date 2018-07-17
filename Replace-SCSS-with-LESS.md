This is how to run LESS files through Webpack instead of SCSS files:

# Install new dependencies

[Install LESS modules](https://github.com/webpack-contrib/less-loader#install) by running the following command from the directory where the `package.json` file is located:

```
npm install --save-dev less-loader less
```

# Update Webpack config

In `webpack.config.js`, update...

```diff
- test: /\.s?css$/,
+ test: /\.less$/,
```

```diff
- loader: 'sass-loader',
+ loader: 'less-loader',
  options: {
-   includePaths: [
+   paths: [
      CONFIG.aem.jcrRoot + '/apps/' + CONFIG.aem.projectFolderName + '/components/webpack.resolve/'
    ],
  },
```

```diff
- extensions: ['.js', '.scss'],
+ extensions: ['.js', '.less'],
```

# Cleanup

Remove the no longer relevant `postinstall` script from your package.json. It looks like this:

```diff
- "postinstall": "npm rebuild node-sass",
```

Remove no longer needed dependencies:

```
npm uninstall sass-loader node-sass
```