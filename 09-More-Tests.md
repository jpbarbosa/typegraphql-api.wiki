# More Tests (Authors)

#### Queries for authors

```
code ./src/queries/authorsQueries.ts
```

```ts
import { gql } from '../testUtils/gCall';

const AUTHOR_FIELDS = gql`
  fragment AuthorFields on Author {
    id
    name
  }
`;

export const authorsQueries = {
  CREATE: gql`
    ${AUTHOR_FIELDS}
    mutation ($data: AuthorInput!) {
      createAuthor(data: $data) {
        ...AuthorFields
      }
    }
  `,
  GET: gql`
    ${AUTHOR_FIELDS}
    query ($id: ID!) {
      author(id: $id) {
        ...AuthorFields
      }
    }
  `,
  GET_WITH_ARTICLES: gql`
    ${AUTHOR_FIELDS}
    query ($id: ID!) {
      author(id: $id) {
        ...AuthorFields
        articles {
          id
        }
      }
    }
  `,
  GET_ALL: gql`
    ${AUTHOR_FIELDS}
    query {
      authors {
        ...AuthorFields
      }
    }
  `,
  UPDATE: gql`
    ${AUTHOR_FIELDS}
    mutation ($id: ID!, $data: AuthorInput!) {
      updateAuthor(id: $id, data: $data) {
        ...AuthorFields
      }
    }
  `,
  REMOVE: gql`
    mutation ($id: ID!) {
      removeAuthor(id: $id)
    }
  `,
};
```

#### Tests for authors

```
code ./src/__tests__/resolvers/AuthorResolver.test.ts
```

```ts
import { gCall } from '../../testUtils/gCall';
import { authorsQueries as queries } from '../../queries/authorsQueries';

const author = {
  name: 'Name',
};

const updatedAuthor = {
  name: 'Name Updated',
};

describe('authors', () => {
  let id: string;

  it('create', async () => {
    const response = await gCall({
      source: queries.CREATE,
      variableValues: {
        data: author,
      },
    });

    expect(response).toMatchObject({
      data: {
        createAuthor: author,
      },
    });

    id = response.data?.createAuthor.id;
  });

  it('retrieve', async () => {
    const response = await gCall({
      source: queries.GET,
      variableValues: {
        id,
      },
    });

    expect(response).toMatchObject({
      data: {
        author,
      },
    });
  });

  it('retrieve author with articles', async () => {
    const response = await gCall({
      source: queries.GET_WITH_ARTICLES,
      variableValues: {
        id: 1,
      },
    });

    expect(response.data?.author.articles.length).toBeGreaterThan(0);
  });

  it('update', async () => {
    const response = await gCall({
      source: queries.UPDATE,
      variableValues: {
        id,
        data: updatedAuthor,
      },
    });

    expect(response).toMatchObject({
      data: {
        updateAuthor: updatedAuthor,
      },
    });
  });

  it('remove', async () => {
    const response = await gCall({
      source: queries.REMOVE,
      variableValues: {
        id,
      },
    });

    expect(response).toMatchObject({
      data: {
        removeAuthor: true,
      },
    });
  });

  it('retrieve all', async () => {
    const response = await gCall({
      source: queries.GET_ALL,
    });

    expect(response.data?.authors).toHaveLength(3);
  });
});
```

#### Run Tests

```bash
yarn test
```

```bash
Test Suites: 2 passed, 2 total
Tests:       12 passed, 12 total
```

#### Commit

```bash
git add .
git commit -m "More Tests (Authors)"
```

#### Next step: [GitHub Actions](10-GitHub-Actions)