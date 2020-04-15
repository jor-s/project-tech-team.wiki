# Password security and hashing

## Hashing passwords, how does it work?

### Wat wordt er mee bedoel met het hashen van een password?
Met hashen van een password, wordt er eigenlijk bedoel dat je de wachtwoord die je van een gebruiker krijgt, wordt veranderd in een 'random' serie van characters. Als een gebruiker probeert in te loggen, wordt de wachtwoord van de gebruiker uit de database gepakt en wordt deze met het opgegeven wachtwoord vergeleken.

### Hoe werkt het hashen van een wachtwoord?
Omdat we het over wachtwoorden hebben, mogen hashes in de database vanuit veiligheids redenen nooit met elkaar overeenkomen. Wat daarvoor bedacht is, is dat wachtwoorden eerst gesalt worden en dan gehashed. Salt krijgt in deze context dus de rol om een bepaalde stuk informatie te combineren met het wachtwoord en deze dan wordt gehashed. Wat er vaak gebruikt wordt is dat bijvoorbeeld de username en password gesalt wordt en van daar uit alles gehashed wordt, waardoor er bijna altijd een unieke hash uit komt. Dit zorgt ervoor dat een hacker elke hash indivdueel moet hacken als er meerdere gebruikers zijn die bijv 123456 als wachtwoord gebruiken.

![fig1](https://user-images.githubusercontent.com/45426792/78803186-f89ce380-79be-11ea-8973-70a72a2e229a.JPG)

## Implementeren in het project

Hash en salt van een wachtwoord die door de gebruiker wordt opgegeven.
```javascript
	bcrypt.genSalt(saltRounds, (err, salt) => { //generate salt rounds
		bcrypt.hash(password, salt, (err, hash) => { //Hash the password from req.body.password

			let newUser = new User({
				name: req.body.name,
				email: req.body.email,
				password: hash
			})

			newUser.save((err) => {
				if (err) {
					return err(err)
				} else {
					console.log('registerd info: ' + newUser)
					console.log('has been added')
					res.render('login')
				}
			})
		})
	})
```

Compare de hashed wachtwoord vanuit de database en compare deze met de gebruiker opgegeven wachtwoord.
```javascript
UserSchema.methods.comparePassword = function (password) {
	return bcrypt.compareSync(password, this.password)
}
```

### Sources
* Hoe werkt encryptie en hashing? (z.d.). Geraadpleegd op 8 april 2020, van https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing

# Express-validator
Express-validator is een stukje middelware voor express op Node,js, je kan express-validator gebruiken om user input te valideren. Het gebruik van Express-validator zorgt ervoor dat je bijvoorbeeld bij het maken van een account zeker weet dat gebruikers geen andere dingen mee naar je database sturen die ervoor kunnen zorgen dat je database bijvoorbeeld gehacked wordt. 

## Alternatieven
Een alternatief die ik voor Express-validator govonden heb is 'Validator', maar ik heb toch gekozen voor Express-validator, omdat deze middelware bij express hoort en is daarom naar mijn mening beter om Express-validator te gebruiken bij een express app.

## implementeren van Express-validator
```javascript
const errors = validationResult(req).mapped()
	if (Object.keys(errors).length>0) {
		res.render('register', {
			user: req.user,
			errors: errors
		})
	} else {
		bcrypt.genSalt(saltRounds, (err, salt) => { //generate salt rounds
			bcrypt.hash(password, salt, (err, hash) => { //Hash the password from req.body.password
				console.log('Hashing')
				let newUser = new User({
					name: req.body.name,
					email: req.body.email,
					password: hash
				})

				newUser.save((err) => {
					if (err) {
						return err(err)
					} else {
						console.log('registerd info: ' + newUser)
						console.log('has been added')
						res.render('login')
					}
				})
			})
		})
	}
```

```javascript
router.post('/register', [
	check('name').isLength({ min: 1 }).withMessage('Please fill in your name'),
	check('email').isEmail().withMessage('This is not a valid email'),
	check('password').isLength({ min: 5 }).withMessage('Please use a minimum of 5 characters for your password'),
	check('passwordcheck', 'Password does not match').custom((value, {req}) => req.body.password2 === req.body.password)],
auth.doRegister)
```

# API
## Wat is een API?

API staat voor 'Application Programming Interface'. Een API bevat allerlei resources. Het kan afbeeldingen, tekst, data en nog meer bevatten. In onze project wil ik verbinding kunnen maken met een pickup-line API voor spicy pickup lines 🌶️. Na wat gegoogled te hebben, vond ik [deze website](https://pebble-pickup.herokuapp.com/). Dit is een website waar pickup lines worden opgeslagen.

![pickupline api web page](https://i.imgur.com/ZvKSuJi.png)

## Hoe pak ik data van een API?

Je kan data krijgen door dit aan te vragen op de site. Dit kan op meerdere manieren. Je kan met [node-fetch](https://www.npmjs.com/package/node-fetch) werken maar daar moet je een package voor downloaden dan. NodeJS heeft een eigen library waarmee je een verbinding kan maken met een API. In dit geval heb ik dus deze library gebruikt, want een package gebruiken is dan overbodig. 

Door een GET request te sturen naar de server kan je data verkrijgen. Alleen is deze data nog niet omgezet in een format dat te lezen is. Dus deze data moet je gaan omzetten in JSON. JSON staat voor JavaScript Object Notation. Dit is een makkelijk leesbaar formaat en ook vaak wordt gebruikt voor communicatie tussen de server en de webpagina die moet laden.

## API implementeren in onze project

Dit is hoe ik het eerst had gedaan:

```javascript
fetch(api_url)
        .then(function(response) {
	// console.log(response)
	return response.json()
	})
       .then(function(json) {
	//taking the list of json pickuplines and putting them in a variable
	let pickupLines = json
	//here I choose which pickupline I want to use. the list consists out of an array so I picked an object within    that array
	//random picker for array
	console.log('pickupline length is: ', pickupLines.length)
	let randomLine = Math.floor(Math.random() * pickupLines.length - 1)
	let myLine = pickupLines[randomLine]
	//here I take the key value from the object. tweet is the pickupline from that object
	let temp = myLine.tweet
	console.log('pickupline is ', temp)
```

Ik heb de code opnieuw geschreven, omdat ik eerst van [node-fetch](https://www.npmjs.com/package/node-fetch) gebruik maakte. Laurens had mij verteld dat er een standaard library was ingebouwd in NodeJS om data op te kunnen halen van een API. Gebruik maken van een package is dan overbodig.

Dit is hoe ik het heb gedaan:

```javascript
	//if checkbox has been checked, connect to api to choose random pickupline
	if (randomCheck) {
		//make connection with API
		https.get(options, resp => {
			resp.on('data', d => {

				//taking the list of json pickuplines and putting them in a variable
				let pickupLines = JSON.parse(d)

				// console.log('data is', pickupLines)

				//here I choose which pickupline I want to use. the list consists out of an array so I picked an object within that array
				//random picker for array
				console.log('pickupline length is: ', pickupLines.length)
				let randomLine = Math.floor(Math.random() * pickupLines.length - 1)
				let myLine = pickupLines[randomLine]
				//here I take the key value from the object. tweet is the pickupline from that object
				let temp = myLine.tweet
				console.log('pickupline is ', temp)

				User.findOneAndUpdate({
					_id: userId
				}, {
					$set: {
						pickupline: temp,
						name: name,
						picture: filePath,
						age: userAge,
						preferences: userPreference,
						hobby: userHobby
					}
				},
				function (err) {
					if (err) {
						console.log('something went wrong when i tried to update: ', err)
					} else {
						console.log('account has been updated')
					}
				})
				res.redirect('/profile')
			})
		})
```


# Ratelimiter
## Wat is een ratelimiter?

Een ratelimiter is een manier om verzoeken te limiteren. Je geeft aan hoe vaak een gebruiker mag proberen te verbinden. wanneer dit aantal wordt overschreden zorgt de ratelimiter ervoor dat de gebruiker niet meer kan verbinden voor een bepaalde tijd.

## Ratelimiter implementeren

In onze project hebben we gebruikt gemaakt van [express rate limiter](https://www.npmjs.com/package/express-rate-limit). De ratelimiter wordt gebruikt om het aantal login pogingen te limiteren. 

```javascript
const rateLimit = require('express-rate-limit')
// app.set('trust proxy', 1) Use this when you are going to deploy it on Heroku

exports.loginLimiter = rateLimit({
	windowMs: 15 * 60 * 1000, // 15 minutes
	max: 20,
	message:'you tried logging in too many times, now you will have to wait 15 minutes',
} ,console.log('SANITY CHECK FOR RATE LIMITER PLS DO IT'))
```

Hierboven geef ik aan hoe vaak de gebruiker mag in loggen. In dit geval is dat 5 keer. Als hij 5 keer verkeerd inlogt, krijgt hij het volgende bericht: 'you entered the wrong credentials a lot of times, now you will have to wait 15 minutes unfortunately'. De gebruiker zal dan 15 minuten moeten wachten voordat hij weer mag proberen om in te loggen.

Ik heb ratelimiter geïmplementeerd door het te requiren in mn index.js routes en dan als callback mee te geven.

```javascript
const express = require('express')
const router = express.Router()
const bruteforceCheck = require('../config/ratelimiter')
router.post('/login', bruteforceCheck.loginLimiter, auth.doLogin)
```

### Sources

JSON. (z.d.). JSON. Geraadpleegd op 13 april 2020, van https://www.json.org/json-en.html

# Deploying a Node.js App to Heroku		
> Heroku makes it easy to deploy and scale Node.js applications. Run any recent version of Node.js. Deploy apps in seconds using dependency caching.

## Benodigdheden
- Node.js & npm geïnstalleerd.
- Een bestaande Node.js app.
- Een gratis Heroku account
- De Heroku CLI

## package.json
Heroku heeft een `package.json` nodig om de dependencies te installeren die gebruikt worden door de app. 

### De versie van node
De documentatie van heroku geeft aan de versie van node in de `package.json` te devineren die overeenkomt met de runtime waarmee ontwikkeld en getest word.
```json
"engines": {
    "node": "10.x"
  },
```
### Start Script
Om te bepalen hoe de app moet starten zoekt heroku eerst naar een Procfile. Als deze niet aanwezig is zal heroku het proces te starten via het standaard start script in de `package.json`.		

Procfile:
```
web: node app.js
```

## Deployen naar Heroku
Het is nodig om naar de juiste folder te navigeren of te opnenen met de CLI.
Om de app te deployen naar heroku moet je ingelogd zijn op de heroku CLI:
```zsh
$ heroku login
```
Om een app aan te maken word de command `$ heroku create <app naam>` gebruikt.
Als de app naam niet word ingevuld gebruikt heroku een random naam voor de app.

Met het volgende command word de app naar heroku gepushed:
```zsh
$ git push heroku master
```
Om de app te openen in een browser word de volgende command gebruikt 
```
$ heroku open
```

### Sources
- [Getting Started on Heroku with Node.js](https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true) (z.d.). Geraadpleegd op 14 april 2020
- [Deploying Node.js Apps on Heroku.](https://devcenter.heroku.com/articles/deploying-nodejs) (z.d.). Geraadpleegd op 14 april 2020

