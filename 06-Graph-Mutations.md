# Graph Mutations

### Movies Queries

```bash
code ./packages/graph/src/movies/queries/update.ts
```

```ts
export const update = `
  MATCH (movie:Movie)
  WHERE id(movie) = $id
  SET
    movie.title = $movie.title,
    movie.released = $movie.released,
    movie.tagline = $movie.tagline

  RETURN movie {
    .*,
    id: id(movie)
  }
`;
```

```bash
code ./packages/graph/src/movies/queries/remove.ts
```

```ts
export const remove = `
  MATCH (movie:Movie)
  WHERE id(movie) = $id
  DETACH DELETE movie
`;
```

```bash
code ./packages/graph/src/movies/queries/index.ts
```

```ts
...
export * from './update';
export * from './remove';
```

### Movies Graph

```bash
code ./packages/graph/src/movies/index.ts
```

```ts
...

export const movies = (session: Session) => ({
  getAll: async (search = '') => {
    ...
  },

  getById: async (id: number) => {
    ...
  },

  create: async (movie: Movie) => {
    ...
  },

  update: async (id: number, movie: Movie) => {
    const result = await session.run<MoviesQueryResult>(queries.update, {
      id,
      movie,
    });

    const records = result.records.map((record) => record.get('movie'));

    return records.pop();
  },

  remove: async (id: number) => {
    const result = await session.run<MoviesQueryResult>(queries.remove, {
      id,
    });

    const records = result.records.map((record) => record.get('movie'));

    return records.pop();
  },
});
```

### Test Movies

```bash
code ./packages/graph/src/movies/index.spec.ts
```

```ts
...

describe('graph.movies', () => {
  ...

  it('should update movie tagline', async () => {
    const [movie] = await graph.movies(session).getAll(sampleMovie.title);
    movie.tagline += ' updated';
    const updatedMovie = await graph.movies(session).update(movie.id, movie);
    expectMoviesToBeEqual(updatedMovie, movie);
  });

  it('should delete the movie', async () => {
    const [movie] = await graph.movies(session).getAll(sampleMovie.title);
    await graph.movies(session).remove(movie.id);
    const movies = await graph.movies(session).getAll(sampleMovie.title);
    expect(movies).toHaveLength(0);
  });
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
    ✓ should create a movie (31 ms)
    ✓ should get the previously created movie (8 ms)
    ✓ should update movie tagline (212 ms)
    ✓ should delete the movie (24 ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
Snapshots:   0 total
Time:        1.344 s
Ran all test suites.
```

### Commit

```bash
git add .
git commit -m "Graph Mutations"
```

#### Next step: [API CRUD](07-API-CRUD)
