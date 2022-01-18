# Resolvers

#### Additional resolvers for articles

```bash
code ./src/resolvers/ArticleResolver.ts
```

```ts
import { Arg, ID, Mutation, Query, Resolver } from 'type-graphql';
...

@Resolver((of) => Article)
export class ArticleResolver {
  @InjectRepository(Article)
  private readonly articleRepository: Repository<Article>;

  @Query((returns) => [Article])
  articles(): Promise<Article[]> {
    return this.articleRepository.find();
  }

  @Query((returns) => Article)
  async article(@Arg('id', () => ID) id: string): Promise<Article> {
    const article = await this.articleRepository.findOne(id);

    if (!article) {
      throw new Error(`Article with id ${id} not found`);
    }

    return article;
  }

  @Mutation((returns) => Article)
  createArticle(
    @Arg('data', () => ArticleInput) articleInput: ArticleInput
  ): Promise<Article> {
    return this.articleRepository.save(articleInput);
  }

  @Mutation((returns) => Article)
  async updateArticle(
    @Arg('id', () => ID) id: string,
    @Arg('data', () => ArticleInput) articleInput: ArticleInput
  ): Promise<Article> {
    const article = await this.articleRepository.findOne(id);

    if (!article) {
      throw new Error(`Article with id ${id} not found`);
    }

    this.articleRepository.merge(article, articleInput);
    return article.save();
  }

  @Mutation((returns) => Boolean)
  async removeArticle(@Arg('id', () => ID) id: string): Promise<boolean> {
    const article = await this.articleRepository.findOne(id);

    if (!article) {
      throw new Error(`Article with id ${id} not found`);
    }

    await article.remove();

    return true;
  }
}
```

#### Call resolvers

```graphql
query Article {
  article(id: "1") {
    title,
    text
  }
}
```

```json
{
  "data": {
    "title": "Edited Article Title",
    "text": "Edited Article Text"
  }
}
```

```graphql
mutation UpdateArticle($data: ArticleInput!) {
  updateArticle(id: 1, data: $data) {
    id
  }
}
```

```graphql
mutation RemoveArticle {
  removeArticle(id: 1)
}
```

#### Commit

```bash
git add .
git commit -m "Resolvers"
```

#### Next step: [Relations](05-Relations)