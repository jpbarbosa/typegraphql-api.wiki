# Tests

#### Add and setup Jest

```bash
yarn add -D jest ts-jest @types/jest
```

```bash
code jest.config.js
```

```js
const config = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  modulePathIgnorePatterns: ['build/'],
  setupFilesAfterEnv: ['./src/testUtils/setup.ts'],
};

module.exports = config;
```

```bash
code package.json
```

```json
{
  ...
  "scripts": {
    ...
    "test": "jest ./src --watch --detectOpenHandles",
    "test:ci": "jest ./src --ci --detectOpenHandles"
  },
  ...
}
```

#### Create test utils

```bash
code ./src/testUtils/setup.ts
```

```ts
import { seed } from '../utils/seed';
import { Connection, createConnection, useContainer } from 'typeorm';
import Container from 'typedi';

let conn: Connection;

beforeAll(async () => {
  useContainer(Container);
  conn = await createConnection();
  await seed();
});

afterAll(async () => {
  await conn.close();
});
```

```bash
code ./src/testUtils/gCall.ts
```

```ts
import { graphql, GraphQLSchema } from 'graphql';
import { createSchema } from '../utils/createSchema';

export const gql = String.raw;

interface Options {
  source: string;
  variableValues?: {
    [key: string]: any;
  };
  contextValue?: any;
}

let schema: GraphQLSchema;

export const gCall = async ({ source, variableValues }: Options) => {
  if (!schema) {
    schema = await createSchema();
  }

  const result = await graphql({
    schema,
    source,
    variableValues,
  });
  if (result.errors) {
    console.error(result.errors);
  }
  return result;
};
```

#### Run Jest

```bash
yarn test
```

#### Commit

```bash
git add .
git commit -m "Tests Setup"
```

#### Next step: [Tests](08-Tests)