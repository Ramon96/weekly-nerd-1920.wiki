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

Door in het linker veld\
```graphql
query{
  message
}
```
in te typen