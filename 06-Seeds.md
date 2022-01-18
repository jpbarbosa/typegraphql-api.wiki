# Seeds

#### Create seeds

```bash
code ./src/utils/seed.ts
```

```ts
import { getRepository } from 'typeorm';
import { Author } from '../entities/Author';

export const seed = async () => {
  return await getRepository(Author).save([
    {
      name: 'Why The Lucky Stiff',
      articles: [
        {
          title: 'Create Things',
          text: "When you don't create things, you become defined by your tastes rather than ability. Your tastes only narrow and exclude people. So create.",
        },
      ],
    },
    {
      name: 'Martin Fowler',
      articles: [
        {
          title: 'Code for Humans',
          text: 'Any fool can write code that a computer can understand. Good programmers write code that humans can understand.',
        },
      ],
    },
    {
      name: 'John Woods',
      articles: [
        {
          title: 'John Woods',
          text: 'Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live.',
        },
      ],
    },
  ]);
};
```

#### Run seeds at every start (for test purposes as DB is ephemeral in development)

```bash
code ./src/index.ts
```

```ts
...
import { seed } from './utils/seed';

...

const main = async () => {
  await createConnection();

  await seed();

  ...
};

main();
``` 

#### Commit

```bash
git add .
git commit -m "Seeds"
```

#### Next step: [Tests Setup](07-Tests-Setup)
