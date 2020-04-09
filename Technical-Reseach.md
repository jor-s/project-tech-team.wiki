# Wat is een ratelimiter?

Een ratelimiter is een manier om verzoeken te limiteren. Je geeft aan hoe vaak een gebruiker mag proberen te verbinden. wanneer dit aantal wordt overschreden zorgt de ratelimiter ervoor dat de gebruiker niet meer kan verbinden voor een bepaalde tijd.

# Ratelimiter implementeren

In onze project hebben we gebruikt gemaakt van [express rate limiter](https://www.npmjs.com/package/express-rate-limit). De ratelimiter wordt gebruikt om het aantal login pogingen te limiteren. 

```javascript
const rateLimit = require('express-rate-limit')
// app.set('trust proxy', 1) Use this when you are going to deploy it on Heroku

exports.loginLimiter = rateLimit({
	windowMs: 15 * 60 * 1000, // 15 minutes
	max: 5,
	message:'you entered the wrong credentials a lot of times, now you will have to wait 15 minutes unfortunately'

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