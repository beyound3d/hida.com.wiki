#### Showing deprecated babel version in node modules:

{  opensslErrorStack: [ 'error:03000086:digital envelope routines::initialization error' ], 

  library: 'digital envelope routines', 

  reason: 'unsupported', 

  code: 'ERR_OSSL_EVP_UNSUPPORTED' 

} 

#### Solution:

Add Environment Variable in Package.json:
Modify the scripts section in your package.json to include the environment variable.

```
"scripts": {
  "start": "NODE_OPTIONS=--openssl-legacy-provider react-scripts start",
  "build": "NODE_OPTIONS=--openssl-legacy-provider react-scripts build",
  "test": "NODE_OPTIONS=--openssl-legacy-provider react-scripts test"
}
```
and Update Dependencies:
Ensure that all your project dependencies are updated, especially webpack and babel-loader.

```
npm update webpack babel-loader
```

also we did

```
rm -rf node_modules
npm install
```

```
nvm install --lts
nvm use --lts
```