# Code Style

Tijdens het teamproject hadden we besloten om geen gebruik te maken van semicolons. Als je wat in quotes wil plaatsen moet je gebruik maken van single quotes (''). Wanneer je een indentation plaatst in de code, doe je nu 2 spaties omdat het beter leest. Ook geeft de linter een error als je gebruik maakt van vars. We gebruiken geen vars, omdat het een probleem kan veroorzaken met betrekking tot globale scope. Als je gebruik maakt van decimalen zoals 0.5 en 0.36 etc. dan zal linter aangeven dat je .5 en 0.36 moet gebruiken.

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
    }
}
```

# Folder Structure
    .
    ├── config/
    │   ├── middleware/
    │   │   └── **/*.js
    │   └── **/*.js
    ├── controllers/
    │   └── **/*.js
    ├── models/
    │   └── **/*.js
    ├── public/
    │   ├── img/
    │   ├── js/
    │   │   └── *.js
    │   └── stylesheets/
    │       └── *.css
    ├── routes/
    │   └── *.js
    ├── views/
    │   ├── partials/
    │   │   └── *.ejs
    │   └── *.ejs
    ├── .editorconfig/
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

