# Relations

#### Define author entity

```bash
code ./src/entities/Author.ts
```

```ts
import { Field, ObjectType } from 'type-graphql';
import {
  BaseEntity,
  Column,
  Entity,
  OneToMany,
  PrimaryGeneratedColumn,
} from 'typeorm';
import { Article } from './Article';

@ObjectType()
@Entity()
export class Author extends BaseEntity {
  @Field()
  @PrimaryGeneratedColumn()
  id: string;

  @Field()
  @Column()
  name: string;

  @Field((type) => [Article])
  @OneToMany((type) => Article, (article) => article.author, {
    cascade: ['insert'],
  })
  articles: Article[];
}
```

#### Add authors to articles

```bash
code ./src/entities/Article.ts
```

```ts
import { ObjectType, Field, ID } from 'type-graphql';
import {
  Entity,
  BaseEntity,
  PrimaryGeneratedColumn,
  Column,
  ManyToOne,
  JoinColumn,
} from 'typeorm';
import { Author } from './Author';

@ObjectType()
@Entity()
export class Article extends BaseEntity {
  ...

  @Field((type) => Author)
  @ManyToOne((type) => Author)
  @JoinColumn({ name: 'authorId' })
  author: Author;

  @Field()
  @Column()
  authorId: string;
}
```

#### Define AuthorInput data

```bash
code ./src/resolvers/types/AuthorInput.ts
```

```ts
import { Field, InputType } from 'type-graphql';
import { Author } from '../../entities/Author';

@InputType()
export class AuthorInput implements Partial<Author> {
  @Field()
  name: string;
}
```

#### Add authorId to ArticleInput

```bash
code ./src/resolvers/types/ArticleInput.ts
```

```ts
import { Field, ID, InputType } from 'type-graphql';
...

@InputType()
export class ArticleInput implements Partial<Article> {
  ...

  @Field((type) => ID)
  authorId: string;
}
```

#### Define author resolvers

```bash
code ./src/resolvers/AuthorResolver.ts
```

```ts
import {
  Arg,
  FieldResolver,
  ID,
  Mutation,
  Query,
  Resolver,
  Root,
} from 'type-graphql';
import { Repository } from 'typeorm';
import { InjectRepository } from 'typeorm-typedi-extensions';
import { Article } from '../entities/Article';
import { Author } from '../entities/Author';
import { AuthorInput } from './types/AuthorInput';

@Resolver((of) => Author)
export class AuthorResolver {
  @InjectRepository(Author)
  private readonly authorRepository: Repository<Author>;
  @InjectRepository(Article)
  private readonly articleRepository: Repository<Article>;

  @Query((returns) => [Author])
  authors(): Promise<Author[]> {
    return this.authorRepository.find();
  }

  @Query((returns) => Author)
  async author(@Arg('id', () => ID) id: string): Promise<Author> {
    const author = await this.authorRepository.findOne(id);

    if (!author) {
      throw new Error(`Author with id ${id} not found`);
    }

    return author;
  }

  @Mutation((returns) => Author)
  createAuthor(
    @Arg('data', () => AuthorInput) authorInput: AuthorInput
  ): Promise<Author> {
    return this.authorRepository.save(authorInput);
  }

  @Mutation((returns) => Author)
  async updateAuthor(
    @Arg('id', () => ID) id: string,
    @Arg('data', () => AuthorInput) authorInput: AuthorInput
  ): Promise<Author> {
    const author = await this.authorRepository.findOne(id);

    if (!author) {
      throw new Error(`Author with id ${id} not found`);
    }

    this.authorRepository.merge(author, authorInput);
    return author.save();
  }

  @Mutation((returns) => Boolean)
  async removeAuthor(@Arg('id', () => ID) id: string): Promise<boolean> {
    const author = await this.authorRepository.findOne(id);

    if (!author) {
      throw new Error(`Author with id ${id} not found`);
    }

    await author.remove();

    return true;
  }

  @FieldResolver()
  async articles(@Root() author: Author): Promise<Article[]> {
    return this.articleRepository.find({
      where: { authorId: author.id },
    });
  }
}
```

#### Add author to Article Resolver

```bash
code ./src/resolvers/ArticleResolver.ts
```

```ts
import {
  Arg,
  FieldResolver,
  ID,
  Mutation,
  Query,
  Resolver,
  Root,
} from 'type-graphql';
import { Repository } from 'typeorm';
import { InjectRepository } from 'typeorm-typedi-extensions';
import { Article } from '../entities/Article';
import { Author } from '../entities/Author';
import { ArticleInput } from './types/ArticleInput';

@Resolver((of) => Article)
export class ArticleResolver {
  @InjectRepository(Article)
  private readonly articleRepository: Repository<Article>;
  @InjectRepository(Author)
  private readonly authorRepository: Repository<Author>;

  ...

  @FieldResolver()
  async author(@Root() article: Article): Promise<Author> {
    const author = await this.authorRepository.findOne(article.authorId);

    if (!author) {
      throw new Error(`Author with id ${article.authorId} not found`);
    }

    return author;
  }
}
```

#### 

```bash
code ./src/utils/createSchema.ts
```

```ts
...
import { ArticleResolver } from '../resolvers/ArticleResolver';
import { AuthorResolver } from '../resolvers/AuthorResolver';

export const createSchema = () => {
  return buildSchema({
    resolvers: [ArticleResolver, AuthorResolver],
    container: Container,
  });
};
```

#### Call author resolvers

```json
{
  "data": {
    "name": "Author Name"
  }
}
```

```graphql
mutation CreateAuthor($data: AuthorInput!) {
  createAuthor(data: $data) {
    id
  }
}
```

```graphql
mutation UpdateAuthor($data: AuthorInput!) {
  updateAuthor(id: "1", data: $data) {
    id
  }
}
```

```graphql
query Author {
  author(id: "1") {
    name
  }
}
```

```graphql
query Authors {
  authors {
    name
  }
}
```

```graphql
mutation RemoveAuthor {
  removeAuthor(id: "1")
}
```

#### Commit

```bash
git add .
git commit -m "Relations"
```

#### Next step: [Seeds](06-Seeds)