# Visualization Graph and API

### Install the required packages

```bash
npm install vis-network
```

### Shared Types

```bash
code ./packages/shared/src/types/GraphVisData.ts
```

```ts
import { Node, Edge } from 'vis-network/standalone';

export interface GraphVisData {
  nodes: Node[];
  edges: Edge[];
}
```

```bash
code ./packages/shared/src/types/index.ts
```

```ts
export * from './GraphVisData';
```

### Graph

```bash
code ./packages/graph/src/visualization/queries/get.ts
```

```ts
export const get = `
  WITH toLower($search) AS search
  MATCH (person:Person)-[r]->(movie:Movie)
  WHERE
    search IS NULL
    OR search = ""
    OR toLower(movie.title) CONTAINS search
    OR toLower(person.name) CONTAINS search
  RETURN *
`;
```

```bash
code ./packages/graph/src/visualization/queries/index.ts
```

```ts
export * from './get';
```

```bash
code ./packages/graph/src/visualization/index.ts
```

```ts
import { Relationship, Session } from 'neo4j-driver';
import { Node, Edge } from 'vis-network/standalone';
import { GraphVisData, MovieNode, PersonNode } from '@neo4j-crud/shared';
import * as queries from './queries';

type GetGraphReturn = GraphVisData;

type GetGraphResults = {
  person: PersonNode;
  movie: MovieNode;
  r: Relationship;
};

export const visualization = (session: Session) => ({
  get: async (search = ''): Promise<GetGraphReturn> => {
    const result = await session.run<GetGraphResults>(queries.get, { search });

    const nodes: Node[] = [];
    const edges: Edge[] = [];

    result.records.forEach((record) => {
      const movie = record.get('movie');
      const person = record.get('person');
      const edge = record.get('r');

      if (!nodes.find((node) => node.id === movie.identity.toString())) {
        nodes.push({
          label: movie.properties.title,
          id: movie.identity.toString(),
          group: 'Movie',
        });
      }

      if (!nodes.find((node) => node.id === person.identity.toString())) {
        nodes.push({
          label: person.properties.name,
          id: person.identity.toString(),
          group: 'Person',
        });
      }

      if (edge) {
        edges.push({
          label: edge.type,
          id: edge.identity.toString(),
          from: edge.start.toString(),
          to: edge.end.toString(),
        });
      }
    });

    return {
      nodes,
      edges,
    };
  },
});
```

```bash
code ./packages/graph/src/index.ts
```

```ts
...
export * from './visualization';
```

### API

```bash
code ./packages/api/src/controllers/visualization.ts
```

```ts
import { NextFunction } from 'express';
import { AppResponse, GraphVisData } from '@neo4j-crud/shared';
import * as graph from '@neo4j-crud/graph';

export const visualizationController = {
  get: async (req, res: AppResponse<GraphVisData>, next: NextFunction) => {
    try {
      const search = req.query.search as string;
      const result = await graph.visualization(req.neo4jSession).get(search);
      res.send(result);
    } catch (err) {
      next(err);
    }
  },
};
```

```bash
code ./packages/api/src/controllers/index.ts
```

```ts
...
export * from './visualization';
```

```bash
code ./packages/api/src/routes/visualization.ts
```

```ts
import { Router } from 'express';
import { visualizationController } from '../controllers';

const router = Router();

router.get('/', visualizationController.get);

export default router;
```

```bash
code ./packages/api/src/routes/index.ts
```

```ts
...
import visualizationRouter from './visualization';

...

routers.use('/visualization', visualizationRouter);

export default routers;
```

### Test

```bash
open "http://localhost:3333/visualization?search=Top%20Gun"
```

```json
{
  "nodes": [
    {
      "label": "Top Gun",
      "id": "1",
      "group": "Movie"
    },
    {
      "label": "Tony Scott",
      "id": "2",
      "group": "Person"
    },
    ...
  ],
  "edges": [
    {
      "label": "DIRECTED",
      "id": "3",
      "from": "2",
      "to": "1"
    },
    ...
  ]
}
```

### Commit

```bash
git add .
git commit -m "Visualization Graph And API"
```

#### Next step: [Visualization Frontend](20-Visualization-Frontend)
