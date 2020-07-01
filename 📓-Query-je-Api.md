Misschien herken je jezelf hier een beetje in.
Je bent een toffe applicatie aan het maken, en je maakt gebruik van een rest api.
Dit betekend dat er erg veel endpoints zijn.

Daar hebben ze iets tofs voor gemaakt namelijk [GraphQL](https://graphql.org/).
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

Vervolgens laadt ik GraphQL in en maak in een schema aan die Graphql nodig heeft.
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

Door in het linker veld
```graphql
query{
  message
}
```
in te typen

## Api toevoegen
Ik heb ervoor gekozen om een simpele joke Api toe te voegen.
ik ben in de volgende stap tegen wat obstacles aangelopen maar het is toch gelukt.

Wat heb ik gedaan.
1. buildschema ingeladen.
`const { buildSchema } = require('graphql');`

2. een nieuwe schemagemaakt voor onze api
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

vervolgens resolve ik de getJoke met het volgende object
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


### Gebruikte bronnen
[https://www.youtube.com/watch?v=ZQL7tL2S0oQ](https://www.youtube.com/watch?v=ZQL7tL2S0oQ)\
[https://graphql.org/learn/](https://graphql.org/learn/)\
[https://www.youtube.com/watch?v=RDQyAcvmbpM](https://www.youtube.com/watch?v=RDQyAcvmbpM)\
[https://graphql.org/graphql-js/passing-arguments/](https://graphql.org/graphql-js/passing-arguments/)\
[https://sv443.net/jokeapi/v2/#try-it](https://sv443.net/jokeapi/v2/#try-it)