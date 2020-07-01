Misschien herken je jezelf hier een beetje in; Je bent een toffe applicatie aan het maken, en je maakt gebruik van een rest api.
Dit betekent dat er erg veel endpoints zijn.

Daar hebben ze iets tofs voor gemaakt, namelijk: [GraphQL](https://graphql.org/).
In plaats van dat je 10 calls moet maken om de informatie van al je endpoints te krijgen, kan je dat met graphql in 1 call doen.

Ik wilde me hier in verdiepen tijdens mijn laatste project, maar ik was er niet helemaal aan toegekomen.
Dus ik zie me kans schoon tijdens de weekly nerd.

## De installatie

Ik begin met het opzetten met een hele basis express server.

### Dependencie's
* express
* express-graphql
* graphql
* nodemon

**server.js**
```javascript
const express = require("express");
const app = express();
app.listen(5000, () => console.log('Server is running...'));
```

Vervolgens laadt ik GraphQL in en maak een schema aan die Graphql nodig heeft.
```javascript
const express = require("express");
const expressGraphQL = require("express-graphql");
const {
    GraphQLSchema,
    GraphQLObjectType,
    GraphQLString
} = require('graphql')
const app = express();

const schema = new GraphQLSchema({
    query: new GraphQLObjectType({
        name: "HelloWorld",
        fields: () => ({
            message: {
                type: GraphQLString,
                resolve: () => 'Hello World'
            }
        })
    })
})

app.use('/graphql', expressGraphQL({
    schema: schema,
    graphiql: true
}))
app.listen(5000, () => console.log('Server is running...'));
```

Als we nu naar de `/graphql` route gaan in onze browser dan krijgen we de graphiql interface te zien waar we in kunnen spelen.
We kunnen nu in deze playground onze Hello world message ophalen.

Door in het linkerveld
```graphql
query{
  message
}
```
in te typen.

## Api toevoegen
Ik heb ervoor gekozen om een simpele joke Api toe te voegen.
ik ben in de volgende stap tegen wat obstacles aangelopen maar het is toch gelukt.

Wat heb ik gedaan:
1. buildschema ingeladen.
`const { buildSchema } = require('graphql');`

2. een nieuwe schema gemaakt voor onze api.
```javascript
const schema = buildSchema(`
  type Query {
    hello(name: String): String!
    getJoke(category: String!): Joke
  }

  type Joke {
    category: String,
    type: String,
    setup: String,
    delivery: String,
    id: Int,  
  }
`);
```

je ziet in de query een getJoke functie staan.
de category kunnen verschillende endpoints zijn.

vervolgens resolve ik de getJoke met het volgende object:
```javascript
const root = {
    hello: (_, { name }) => `Hello ${name || "World"}`,
    getJoke: async ({ category }) => {
      const response = await fetch(`https://sv443.net/jokeapi/v2/joke/${category}`);
      const handleRespons = await response.json()
      return handleRespons;
    }
}
```

Hiermee fetch ik de joke op basis van de eindpoint en handle ik de response af.

**Query**
```graphql
query{
  getJoke(category:"Any") {
    id,
    category,
    setup,
    delivery
  }
}
```

**Response**
```graphql
{
  "data": {
    "getJoke": {
      "id": 181,
      "category": "Miscellaneous",
      "setup": "Why do Jewish women prefer circumcised men?",
      "delivery": "Cause they won't take anything until it's atleast 10% off."
    }
  }
}
```

Top! nu kunnen we dit ophalen.

## Fetchen van de data.
De data ophalen is heel simpel.

Ik heb voor nu een nieuwe route aangemaakt met een paramater.
Daarin fetch ik naar de graphql route die ik eerder heb aangemaakt en handle ik de response af.

```javascript
app.get('/route/:category', async function(req, res, next){
    const joke = await fetch(`http://localhost:5000/graphql`,{
        method: 'POST',
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({
            query: `
            query{
                getJoke(category:"${req.params.category}") {
                  id,
                  category,
                  setup,
                  delivery
                }
              }`
        })
    })
    const handleJoke = await joke.json()
    res.send(handleJoke )
})
```

En dit is wat we terug krijgen als we `http://localhost:5000/route/programming` bezoeken:
```json
{
  "data": {
    "getJoke": {
      "id": 16,
      "category": "Programming",
      "setup": "Why did the programmer quit his job?",
      "delivery": "Because He didn't get arrays."
    }
  }
}
```

Dit is hoe de volledige code eruit ziet:
```javascript
const express = require("express");
const app = express();
const expressGraphQL = require("express-graphql");
const { buildSchema } = require('graphql');
const fetch = require('node-fetch');

const schema = buildSchema(`
  type Query {
    hello(name: String): String!
    getJoke(category: String!): Joke
  }

  type Joke {
    category: String,
    type: String,
    setup: String,
    delivery: String,
    id: Int,  
  }
`);

const root = {
    hello: (_, { name }) => `Hello ${name || "World"}`,
    getJoke: async ({ category }) => {
      const response = await fetch(`https://sv443.net/jokeapi/v2/joke/${category}`);
      const handleRespons = await response.json()
      return handleRespons;
    }
}


app.use('/graphql', expressGraphQL({
    schema: schema,
    rootValue: root,
    graphiql: true
}))

app.get('/route/:category', async function(req, res, next){
    const joke = await fetch(`http://localhost:5000/graphql`,{
        method: 'POST',
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({
            query: `
            query{
                getJoke(category:"${req.params.category}") {
                  id,
                  category,
                  setup,
                  delivery
                }
              }`
        })
    })
    const handleJoke = await joke.json()
    res.send(handleJoke )
})

app.listen(5000, () => console.log('Server is running...'));
```

Ik ben blij dat ik dit gedaan heb. Ik heb aan het einde iets nieuws geleerd wat super vet is 💪 .

### Gebruikte bronnen
[https://www.youtube.com/watch?v=ZQL7tL2S0oQ](https://www.youtube.com/watch?v=ZQL7tL2S0oQ)\
[https://graphql.org/learn/](https://graphql.org/learn/)\
[https://www.youtube.com/watch?v=RDQyAcvmbpM](https://www.youtube.com/watch?v=RDQyAcvmbpM)\
[https://graphql.org/graphql-js/passing-arguments/](https://graphql.org/graphql-js/passing-arguments/)\
[https://sv443.net/jokeapi/v2/#try-it](https://sv443.net/jokeapi/v2/#try-it)\
[https://www.youtube.com/watch?v=0ZJI4cBS4JM](https://www.youtube.com/watch?v=0ZJI4cBS4JM)