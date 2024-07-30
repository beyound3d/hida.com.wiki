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

#### 5. how to solve this error:   Cannot stringify setting with name: preferred-network-condition, error: Unable to locate 'Fast 3G' in UIStrings object

#### Soluction:

- Reset DevTools Settings:

1. Open Chrome DevTools.
2. Click on the three-dot menu (⋮) in the top right corner.
3. Select "Settings" (or press F1).
4. Scroll down and click on "Restore defaults and reload".
- Verify Network Throttling Profiles:

1. Open Chrome DevTools.
2. Go to the "Network" tab.
3. Click on the "Throttling" dropdown.
4. Ensure that 'Fast 3G' is present. If not, add it manually or select another available profile.
- Update Chrome:

1. Make sure you are using the latest version of Chrome as updates may fix issues with DevTools.
2. Go to chrome://settings/help to check for updates.
-  Custom Throttling Profiles:

1. If you have custom profiles, make sure they are correctly defined.
2. Navigate to the "Network" tab in DevTools, open the "Throttling" dropdown, and select "Add custom profile" if needed.