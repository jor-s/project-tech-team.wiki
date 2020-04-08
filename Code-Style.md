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

## [Stylelint](https://stylelint.io)
```json
 	"stylelint": {
  		"extends": "stylelint-config-standard",
  		"rules": {
  			"indentation": "tab",
  			"number-leading-zero": "never",
  			"no-descending-specificity": null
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


# Database Model
```js
User = {
	name: String,
	email: String,
	age: Number,
	password: String,
	date: String,
	preferences: String,
	hobby: Array,
	picture: String,
	pickupline: String,
	likes: {
		type: [Schema.Types.ObjectId],
		ref: 'User',
		autopopulate: true
	},
	dislikes: {
		type: [Schema.Types.ObjectId],
		ref: 'User',
		autopopulate: true
	}
})
```

