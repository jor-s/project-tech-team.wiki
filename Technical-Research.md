# Password security and hashing

## Hashing passwords, how does it work?

### Wat wordt er mee bedoel met het hashen van een password?
Met hashen van een password, wordt er eigenlijk bedoel dat je de wachtwoord die je van een gebruiker krijgt, wordt veranderd in een 'random' serie van characters. Als een gebruiker probeert in te loggen, wordt de wachtwoord van de gebruiker uit de database gepakt en wordt deze met het opgegeven wachtwoord vergeleken.

### Hoe werkt het hashen van een wachtwoord?
Omdat we het over wachtwoorden hebben, mogen hashes in de database vanuit veiligheids redenen nooit met elkaar overeenkomen. Wat daarvoor bedacht is, is dat wachtwoorden eerst gesalt worden en dan gehashed. Salt krijgt in deze context dus de rol om een bepaalde stuk informatie te combineren met het wachtwoord en deze dan wordt gehashed. Wat er vaak gebruikt wordt is dat bijvoorbeeld de username en password gesalt wordt en van daar uit alles gehashed wordt, waardoor er bijna altijd een unieke hash uit komt. Dit zorgt ervoor dat een hacker elke hash indivdueel moet hacken als er meerdere gebruikers zijn die bijv 123456 als wachtwoord gebruiken.

![fig1](https://user-images.githubusercontent.com/45426792/78803186-f89ce380-79be-11ea-8973-70a72a2e229a.JPG)


### Bronnen
* Hoe werkt encryptie en hashing? (z.d.). Geraadpleegd op 8 april 2020, van https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing



