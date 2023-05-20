De database is waar het wat lastiger voor me werd. Ik heb daarom veel research moeten doen, tutorials moeten kijken en artikelen moeten lezen. Op deze pagina heb ik wat van dit research gedocumenteerd.

# Wat is een database?

Een database is een georganiseerde dataset binnen een computer.
Ze worden voor van alles gebruikt, zoals de overheid, bedrijven, in de wetenschap maar ook voor privé gebruik.
Voor dit project gebruik ik een database om gebruikersinformatie op te slaan. Als de gebruiker een account aanmaakt, wordt dat opgeslagen in de database en kan er met dat account ingelogd worden. Het is ook mogelijk om de informatie te veranderen, of het account te verwijderen.

## MongoDB

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/22f0bc16-84c3-41b3-8090-d9bea9773788)

MongoDB is een open-source database geschreven in C#. Het is een snelle database die veel capaciteit heeft.

Een aantal handige queries en functions:
* `$lt` -> Less than
* `$gt` -> Greater than
* `$and` -> And
* `$or` -> Or
* `insertMany()` -> Voegt verschillende data toe aan de database
* `updateMany()` -> Updated de data in de database
* `deleteMany()` -> Verwijdert items uit de database

### Mongoose

Ik gebruik MongoDB in combinatie met Mongoose. Met Mongoose kun je schema's schrijven voor de documenten in een collection. Een voorbeeld van zo'n schema:

```const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: true,
    trim: true,
    unique: true,
    min: 3,
    max: 20,
  },
  date-of-birth: {
    type: Number,
    required: true,
  },
  email: {
    type: String,
    required: true,
    trim: true,
    unique: true,
  },
  hashed_password: {
    type: String,
    required: true,
  },
});```


Van zo'n schema kun je een `model` maken, daar kun je vervolgens wat mee.

Het is dus wat makkelijker om met data te werken. Een nadeel is wel dat het wat complexer is om te leren, maar dat is het wel waard.