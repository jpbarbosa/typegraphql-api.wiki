# Setup

#### Create new directory for the project and enter into it

```bash
mkdir typegraphql-api
cd typegraphql-api
```

#### Git

```bash
git init -b main
```

```bash
code .gitignore
```

```bash
node_modules/
build/
.env

.DS_Store
db.sqlite3
```

#### Initialize node

```bash
yarn init --yes
```

#### Add TypeScript

```bash
yarn add -D ts-node ts-node-dev tsc typescript 
```

```bash
yarn tsc --init
```

```bash
code tsconfig.json
```

```json
{
  "compilerOptions": {
    "target": "ES2021",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "module": "commonjs",
    "rootDir": "./src",
    "outDir": "./build",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "strictPropertyInitialization": false,
    "skipLibCheck": true
  }
}
```

#### Set Node 16 and scripts

```bash
code package.json
```

```json
{
  ...
  "engines": {
    "node": "16.x"
  },
  "scripts": {
    "dev": "ts-node-dev ./src/index.ts",
    "build": "tsc",
    "start": "node ./build/index.js"
  },
  ...
}
```

#### Create application root file

```bash
mkdir ./src
code ./src/index.ts
```

```ts
console.log('Application is up and running!');
```

```bash
yarn dev
```

We should see "Application is up and running!" on terminal output (maybe a restart will be required for the first run).

#### Commit

```bash
git add .
git commit -m "Setup"
```

#### Next step: [TypeGraphQL](02-TypeGraphQL)