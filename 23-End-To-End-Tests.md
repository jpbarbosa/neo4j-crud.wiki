# End-To-End Tests

### API

```bash
code ./packages/api-e2e/src/api/api.spec.ts
```

```ts
import axios from 'axios';

describe('GET /movies', () => {
  it('should return a list of movies', async () => {
    const res = await axios.get(`/movies`);

    expect(res.status).toBe(200);

    const firstMovie = res.data[0];

    expect(firstMovie).toBeInstanceOf(Object);
    expect(firstMovie).toHaveProperty('id');
    expect(firstMovie).toHaveProperty('title');
    expect(firstMovie).toHaveProperty('tagline');
  });
});
```

### Frontend

```bash
code ./packages/web-e2e/src/e2e/app.cy.ts
```

```ts
import { getGreeting } from '../support/app.po';

describe('web', () => {
  beforeEach(() => cy.visit('/'));

  it('should display the correct title', () => {
    getGreeting().contains('Neo4j Fullstack CRUD');
  });
});
```

```bash
code ./packages/web-e2e/src/pages/movies/index.cy.ts
```

```ts
describe('movies', () => {
  beforeEach(() => cy.visit('/movies'));

  it('should display movies', () => {
    cy.get('.record-list li').should('have.length.at.least', 1);
  });
});
```

### Run Tests

```bash
nx run-many --target=e2e --all
```

```bash
✔  nx run api-e2e:e2e  [existing outputs match the cache, left as is]
✔  nx run web-e2e:e2e  [existing outputs match the cache, left as is]

>  NX   Successfully ran target e2e for 2 projects (95ms)

Nx read the output from the cache instead of running the command for 2 out of 2 tasks.
```

### Commit

```bash
git add .
git commit -m "End-To-End Tests"
```

#### Next step: [Readme](24-Readme)
