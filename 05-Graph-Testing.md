# Graph Testing

### Required Packages

```bash
npm install --save-dev testcontainers jest-extended
```

### Basic Helpers

```bash
echo ".neo4jContainerConfig.json" >> .gitignore
```

```bash
code ./packages/graph/src/utils/neo4jConfigFile.ts
```

```ts
import * as fs from 'fs';

export type Neo4jContainerConfig = {
  url: string;
  username: string;
  password: string;
};

export const neo4jConfigFile = (filename = './.neo4jContainerConfig.json') => ({
  read: async (): Promise<Neo4jContainerConfig> => {
    const neo4jContainerConfigFile = fs.readFileSync(filename);
    return JSON.parse(neo4jContainerConfigFile.toString());
  },

  write: async (neo4jContainerConfig: Neo4jContainerConfig) => {
    fs.writeFileSync(filename, JSON.stringify(neo4jContainerConfig, null, 2));
  },
});
```

```bash
code ./packages/graph/src/utils/neo4jDriver.ts
```

```ts
import neo4j, { Driver } from 'neo4j-driver';
import { Neo4jContainerConfig } from './neo4jConfigFile';

export const neo4jDriver = async ({
  url,
  username,
  password,
}: Neo4jContainerConfig): Promise<Driver> => {
  const auth = neo4j.auth.basic(username, password);
  const driver = neo4j.driver(url, auth, {
    disableLosslessIntegers: true,
  });
  return driver;
};
```

### Jest Config

```bash
code ./packages/graph/jest.config.ts
```

```ts
export default {
  ...
  setupFilesAfterEnv: ['jest-extended/all'],
  globalSetup: './jestGlobalSetup.ts',
};
```

```bash
code ./packages/graph/jestGlobalSetup.ts
```

```ts
import { Neo4jContainer, StartedNeo4jContainer } from 'testcontainers';
import { neo4jDriver } from './src/utils/neo4jDriver';
import { neo4jConfigFile } from './src/utils/neo4jConfigFile';

const setup = async (): Promise<void> => {
  let container: StartedNeo4jContainer | undefined = undefined;

  try {
    const neo4jConfig = await neo4jConfigFile().read();
    const driver = await neo4jDriver(neo4jConfig);
    const serverInfo = await driver.getServerInfo();
    console.info(`\nNeo4j container found at ${serverInfo.address}`);
  } catch (e) {
    console.info(`\nNeo4j container is being created...`);

    container = await new Neo4jContainer().withReuse().withApoc().start();

    await neo4jConfigFile().write({
      url: container.getBoltUri(),
      username: container.getUsername(),
      password: container.getPassword(),
    });
  }
};

export default setup;
```

```bash
code ./packages/graph/src/global.d.ts
```

```ts
import 'jest-extended';
```

### Create recursive ignoreId helper

```bash
code ./packages/graph/src/utils/ignoreId.ts
```

```ts
type ObjectWithId = {
  id?: number;
  [key: string]: any;
}

export const ignoreId = <T extends ObjectWithId>(obj: T): T => {
  if (typeof obj !== 'object' || obj === null) {
    return obj;
  }

  const newObj: any = Array.isArray(obj) ? [] : {};

  for (const [key, value] of Object.entries(obj)) {
    if (key !== 'id') {
      newObj[key] = ignoreId(value);
    }
  }

  return newObj;
};
```

### Movies sample

```bash
code ./packages/shared/src/sampleData/movies.ts
```

```ts
import { Movie } from '../types/Movie';

export const movies: Movie[] = [
  {
    id: 1,
    title: 'The Shawshank Redemption',
    released: 1994,
    tagline: 'Fear can hold you prisoner. Hope can set you free.',
  },
  {
    id: 2,
    title: 'The Godfather',
    released: 1972,
    tagline: "An offer you can't refuse.",
  },
];
```

```bash
code ./packages/shared/src/sampleData/index.ts
```

```ts
export * from './movies';
```

```bash
code ./packages/shared/src/index.ts
```

```ts
...
export * from './sampleData';
```

### Test Movies

```bash
code ./packages/graph/src/movies/index.spec.ts
```

```ts
import { Driver, Session } from 'neo4j-driver';
import { Movie, movies as sampleMovies } from '@neo4j-crud/shared';
import * as graph from './';
import { neo4jDriver } from '../utils/neo4jDriver';
import {
  neo4jConfigFile,
  Neo4jContainerConfig,
} from '../utils/neo4jConfigFile';
import { ignoreId } from '../utils/ignoreId';

export const expectMoviesToBeEqual = (movie1: Movie, movie2: Movie) => {
  const movie1Parsed = ignoreId(movie1);
  const movie2Parsed = ignoreId(movie2);

  expect(movie1Parsed.title).toEqual(movie2Parsed.title);
  expect(movie1Parsed.tagline).toEqual(movie2Parsed.tagline);
  expect(movie1Parsed.released).toEqual(movie2Parsed.released);
};

describe('graph.movies', () => {
  jest.setTimeout(180_000);

  let neo4jConfig: Neo4jContainerConfig;
  let driver: Driver;
  let session: Session;
  const sampleMovie = sampleMovies[0];

  const clearDatabase = async () => {
    await session.run('MATCH (n) DETACH DELETE n');
  };

  beforeAll(async () => {
    neo4jConfig = await neo4jConfigFile().read();
    driver = await neo4jDriver(neo4jConfig);
    session = driver.session();
    await clearDatabase();
  });

  afterAll(async () => {
    await session.close();
    await driver.close();
    //await container.stop();
  });

  it('should create a movie', async () => {
    const movie = await graph.movies(session).create(sampleMovie);
    expectMoviesToBeEqual(movie, sampleMovie);
  });

  it('should get the previously created movie', async () => {
    const [movie] = await graph.movies(session).getAll(sampleMovie.title);
    expectMoviesToBeEqual(movie, sampleMovie);
  });

  it.todo('should update movie tagline');

  it.todo('should delete the movie');
});
```

### Run tests

```bash
nx test graph
```

```bash
Determining test suites to run...
Neo4j container found at localhost:32768
 PASS   graph  packages/graph/src/movies/index.spec.ts
  graph.movies
    ✓ should create a movie (18 ms)
    ✓ should get the previously created movie (9 ms)
    ✎ todo should update movie tagline
    ✎ todo should delete the movie

Test Suites: 1 passed, 1 total
Tests:       2 todo, 2 passed, 4 total
Snapshots:   0 total
Time:        0.978 s
Ran all test suites.
```

### Commit

```bash
git add .
git commit -m "Graph Testing"
```

#### Next step: [Graph Mutations](06-Graph-Mutations)
