# TypeORM

#### Add TypeORM

```bash
yarn add dotenv sqlite3 typedi@0.8.0 typeorm typeorm-typedi-extensions
```

#### 

```bash
code .env.example
```

```env
PORT=4000

TYPEORM_CONNECTION=sqlite
# Ephemeral on :memory: for development purposes
TYPEORM_DATABASE=:memory:
TYPEORM_SYNCHRONIZE=true
TYPEORM_ENTITIES=./src/entities/*.ts
```

```bash
cp .env.example .env
```

#### Connect to database

```bash
code ./src/index.ts
```

```ts
import { config as configDotenv } from 'dotenv';
import { ApolloServer } from 'apollo-server';
import { createConnection, useContainer } from 'typeorm';
import { createSchema } from './utils/createSchema';
import Container from 'typedi';

configDotenv();

const port = process.env.PORT ? parseInt(process.env.PORT) : 4000;

useContainer(Container);

const main = async () => {
  await createConnection();

  ...
};

main();
```

```bash
code ./src/utils/createSchema.ts
```

```ts
import 'reflect-metadata';
import { buildSchema } from 'type-graphql';
import Container from 'typedi';
import { ArticleResolver } from '../resolvers/ArticleResolver';

export const createSchema = () => {
  return buildSchema({
    resolvers: [ArticleResolver],
    container: Container,
  });
};
```

#### Define article entity

```bash
code ./src/entities/Article.ts
```

```ts
import { ObjectType, Field, ID } from 'type-graphql';
import { Entity, BaseEntity, PrimaryGeneratedColumn, Column } from 'typeorm';

@ObjectType()
@Entity()
export class Article extends BaseEntity {
  @Field(() => ID)
  @PrimaryGeneratedColumn()
  id: string;

  @Field()
  @Column()
  title: string;

  @Field()
  @Column()
  text: string;
}
```

#### Define ArticleInput data

```bash
code ./src/resolvers/types/ArticleInput.ts
```

```ts
import { Field, InputType } from 'type-graphql';
import { Article } from '../../entities/Article';

@InputType()
export class ArticleInput implements Partial<Article> {
  @Field()
  title: string;
  
  @Field()
  text: string;
}
```

#### Use the ORM in the resolver

```bash
code ./src/resolvers/ArticleResolver.ts
```

```ts
import { Arg, Mutation, Query, Resolver } from 'type-graphql';
import { Repository } from 'typeorm';
import { InjectRepository } from 'typeorm-typedi-extensions';
import { Article } from '../entities/Article';
import { ArticleInput } from './types/ArticleInput';

@Resolver((of) => Article)
export class ArticleResolver {
  @InjectRepository(Article)
  private readonly articleRepository: Repository<Article>;

  @Query((returns) => [Article])
  articles(): Promise<Article[]> {
    return this.articleRepository.find();
  }

  @Mutation((returns) => Article)
  createArticle(
    @Arg('data', () => ArticleInput) articleInput: ArticleInput
  ): Promise<Article> {
    return this.articleRepository.save(articleInput);
  }
}
```

#### Call article resolvers

Variables:

```json
{
  "data": {
    "title": "New Article Title",
    "text": "New Article Text"
  }
}
```

Request:

```graphql
mutation CreateArticle($data: ArticleInput!) {
  createArticle(data: $data) {
    id
  }
}
```

We should see the created article ID in the response.

```graphql
query Articles {
  articles {
    id
    title
    text
  }
}
```

#### Commit

```bash
git add .
git commit -m "TypeORM"
```

#### Next step: [Resolvers](04-Resolvers)