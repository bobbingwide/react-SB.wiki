`npm` supports global installation of components using the `-g` parameter. 
My question was "If I were going to have lots of different React apps, would I need to install each of these dependencies locally, or could I install them globally?" 

**Answer:** Some dependencies can be installed globally but most appear to be installed locally. There are known issues trying to use the global method.
 
I appear to have been able to get away with the `webpack-dev-server` being installed globally but not much else.
Here is an extract from my `package.json` file:
``` 
  "devDependencies": {
    "babel-cli": "^6.10.1",
    "babel-core": "~6.7.*",
    "babel-loader": "~6.2.*",
    "babel-preset-es2015": "~6.6.*",
    "babel-preset-react": "~6.5.*",
    "babel-preset-stage-2": "^6.13.0",
    "webpack": "~1.12.*"
  },
  "dependencies": {
    "react": "^15.0.0",
    "react-dom": "^15.0.0",
    "oauth-1.0a": "^1.0.1",
    "qs": "^6.2.0"
  },
  "_commented_devDependencies": {
    "webpack-dev-server": "~1.14.*",
    "wordpress-rest-api-oauth-1": "^1.0.8"
  },
  "babel": {
    "presets": [
      "es2015",
      "stage-2"
    ]
  }

```

Notes:

- I used "_commented_devDependencies" as a way of commenting out stuff
- I've copied and cobbled wordpress-rest-api-oauth-1 into my application code
- So I needed to add the libraries it needs: oauth-1.0a and qs.
- And add some additional babel logic

When trying to avoid including `webpack` in the `devDependencies` I got the following messages

```
+-- UNMET PEER DEPENDENCY webpack@1 || ^2.1.0-beta

npm WARN EPEERINVALID babel-loader@6.2.5 requires a peer of webpack@1 || ^2.1.0-beta but none was installed.
npm WARN EPACKAGEJSON react-SB@0.0.0 No repository field.
```

Since Googling didn't yet offer the perfect solution I've chosen the pragmatic solution.



