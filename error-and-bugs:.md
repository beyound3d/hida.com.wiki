#### 1. Showing deprecated babel version in node modules:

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
#### 2. error: 
 NODE_OPTIONS=--openssl-legacy-provider react-scripts start

'NODE_OPTIONS' is not recognized as an internal or external command,
operable program or batch file. when we apply : "scripts": {
  "start": "NODE_OPTIONS=--openssl-legacy-provider react-scripts start",
  "build": "NODE_OPTIONS=--openssl-legacy-provider react-scripts build",
  "test": "NODE_OPTIONS=--openssl-legacy-provider react-scripts test"
}

#### Solutions:

Modify package.json for Cross-Platform Compatibility:
Use the cross-env package to set environment variables in a way that works on both Unix and Windows systems.

First, install cross-env:
```
npm install cross-env --save-dev
```
Then, update your scripts section in package.json to use cross-env:

```
"scripts": {
  "start": "cross-env NODE_OPTIONS=--openssl-legacy-provider react-scripts start",
  "build": "cross-env NODE_OPTIONS=--openssl-legacy-provider react-scripts build",
  "test": "cross-env NODE_OPTIONS=--openssl-legacy-provider react-scripts test"
}
```
#### 3. "React must be in scope when using JSX" Error

#### 4. ./src/App.js
  Line 17:5:   'React' must be in scope when using JSX  react/react-in-jsx-scope
Compiled with warnings.

./src/App.js
  Line 1:24:  'Navigation' is defined but never used  no-unused-vars

./src/state/index.js
  Line 2:8:    'React' is defined but never used                        no-unused-vars
  Line 40:57:  Expected to return a value at the end of arrow function  array-callback-return

Search for the keywords to learn more about each warning.
To ignore, add // eslint-disable-next-line to the line before.