# Linters

## [ESLint](https://eslint.org)

```json
 "eslintIgnore": [
    "*.ejs",
    "node_modules/"
  ],
  "eslintConfig": {
    "env": {
      "browser": true,
      "commonjs": true,
      "es6": true,
      "node": true
    },
    "extends": "eslint:recommended",
    "globals": {
      "Atomics": "readonly",
      "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
      "ecmaVersion": 2018
    },
    "rules": {
      "indent": [
        "error",
        "tab"
      ],
      "quotes": [
        "error",
        "single"
      ],
      "no-var": "error",
      "semi": [
        "error",
        "never"
      ]
    }
  }
```

# Folder Structure

    .
    ├── config
    │   ├── middleware
    │   │   └── **/*.css
    │   └── **/*.js
    ├── controllers
    │   └── **/*.js
    ├── models
    │   └── **/*.js
    ├── public
    │   ├── img
    │   ├── js
    │   │   └── *.js
    │   └── stylesheets
    │       └── *.css
    ├── routes
    │   └── *.js
    ├── views
    │   ├── partials
    │   │   └── *.ejs
    │   └── *.ejs
    ├── .editorconfig
    ├── .env
    ├── .gitignore
    ├── app.js
    ├── CODE_OF_CONDUCT.md
    ├── LICENCE
    ├── package.json
    └── README.md