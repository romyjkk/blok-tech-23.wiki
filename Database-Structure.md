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

```
const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: [true, "Please provide a username!"],
    trim: true,
    unique: [true, "This username is already in use!"],
    min: [3, "Please make sure your username is 3 or more characters long!"],
    max: [
      20,
      "Please make sure your username doesn't have more than 20 characters!",
    ],
  },
  age: {
    type: Number,
    required: [true, "Please provide your age!"],
  },
  email: {
    type: String,
    required: [true, "Please make sure you provide an email address!"],
    trim: true,
    unique: [true, "This e-mail address is already in use!"],
  },
  password: {
    type: String,
    required: [true, "Please make sure to provide a password!"],
  },
});
```

Van zo'n schema kun je een `model` maken, daar kun je vervolgens wat mee.

Het is dus wat makkelijker om met data te werken. Een nadeel is wel dat het wat complexer is om te leren, maar dat is het wel waard.

In dit project heb ik gebruik gemaakt van `express`, hiermee kun je makkelijk routes aanmaken. Een voorbeeld van hoe je input van de gebruiker kunt behandelen:

```
app.get("/signup", (req, res) => {
   res.render("signup");
}

app.post("/signup", (req, res) => {
   const newUser = {
      username: req.body.username,
      email: req.body.email,
      age: req.body.age,
      password: req.body.password,
  }

   await User.create(newUser);
```

`app.get()` wordt voor GET requests gebruikt, `app.post()` voor POST requests. Zoals je kunt zien wordt de pagina eerst gerendered, en daarna wordt er een nieuwe gebruiker aangemaakt en wordt hij naar de database gestuurd:

![image](https://github.com/romyjkk/blok-tech-23/assets/98404201/09eb94d2-0f19-4a0a-9d2e-17259056ca45)

Het is ook mogelijk om data te verwijderen uit een database, dat doe je met `Model.findOneAndDelete();`.