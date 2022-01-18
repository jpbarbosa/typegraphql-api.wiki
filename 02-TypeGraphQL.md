# TypeGraphQL

#### Add Apollo Server, TypeGraphQL and its dependencies

```bash
yarn add apollo-server class-validator graphql@^15.3.0 reflect-metadata type-graphql 
```

#### Create a basic sample GraphQL app

```bash
code ./src/index.ts
```

```ts
import { ApolloServer } from 'apollo-server';
import { createSchema } from './utils/createSchema';

const port = 4000;

const main = async () => {
  const schema = await createSchema();

  const server = new ApolloServer({
    schema,
  });

  server.listen(port, () => {
    console.log(`Server has started on port ${port}`);
  });
};

main();
```

```bash
code ./src/utils/createSchema.ts
```

```ts
import 'reflect-metadata';
import { buildSchema } from 'type-graphql';
import { ArticleResolver } from '../resolvers/ArticleResolver';

export const createSchema = () => {
  return buildSchema({
    resolvers: [ArticleResolver],
  });
};
```

```bash
code ./src/resolvers/ArticleResolver.ts
```

```ts
import { Query, Resolver } from 'type-graphql';

@Resolver()
export class ArticleResolver {
  @Query((returns) => String)
  helloWorld(): string {
    return 'Hello World!';
  }
}
```

#### Start server and call the resolver

```bash
yarn dev
```

```bash
open http://localhost:4000/graphql
```

```graphql
query HelloWorld {
  helloWorld
}
```

We should see "Hello World!" in the response.

#### Commit

```bash
git add .
git commit -m "TypeGraphQL"
```

#### Next step: [TypeORM](03-TypeORM)