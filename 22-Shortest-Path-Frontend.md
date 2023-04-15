# Shortest Path Frontend

### API Helper

```bash
code ./packages/web/src/api/shortestPath.ts
```

```ts
import axios from 'axios';
import { GraphVisData } from 'react-graph-vis';

const url = `${import.meta.env.VITE_API_URL}/shortest-path`;

export const shortestPath = {
  get: (person1: string, person2: string) =>
    axios
      .get<GraphVisData>(`${url}?person1=${person1}&person2=${person2}`)
      .then((res) => res.data),
};
```

```bash
code ./packages/web/src/api/index.ts
```

```ts
...
export * from './shortestPath';
```

### Page

```bash
code ./packages/web/src/pages/shortest-path/index.tsx
```

```tsx
import { useState } from 'react';
import { useQuery } from 'react-query';
import { Person } from '@neo4j-crud/shared';
import * as api from '../../api';
import { Content } from './Content';
import { SelectPerson } from './SelectPerson';

export const ShortestPath: React.FC = () => {
  const [person1, setPerson1] = useState<string>('Tom Cruise');
  const [person2, setPerson2] = useState<string>('Tom Hanks');

  const { data: people } = useQuery<Person[]>('select-people', () =>
    api.people.getAll()
  );

  return (
    <div className="page">
      <div className="actions-bar">
        <h2>Shortest Path</h2>
        {people ? (
          <div className="filter">
            <SelectPerson
              data={people}
              value={person1}
              otherValue={person2}
              onChange={(e) => setPerson1(e.target.value)}
            />
            <SelectPerson
              data={people}
              value={person2}
              otherValue={person1}
              onChange={(e) => setPerson2(e.target.value)}
            />
          </div>
        ) : (
          <span>Loading</span>
        )}
      </div>
      <Content person1={person1} person2={person2} />
    </div>
  );
};
```

```bash
code ./packages/web/src/pages/shortest-path/Content.tsx
```

```tsx
import { useQuery } from 'react-query';
import { GraphVisData } from 'react-graph-vis';
import { AxiosCustomError } from '@neo4j-crud/shared';
import * as api from '../../api';
import { AlertCombo, GraphVis } from '../../components';

type ContentProps = {
  person1: string;
  person2: string;
};

export const Content: React.FC<ContentProps> = ({ person1, person2 }) => {
  const { data, error, isLoading } = useQuery<GraphVisData, AxiosCustomError>(
    ['shortest-path', person1, person2],
    () => api.shortestPath.get(person1, person2)
  );

  const noData = !data || data.nodes.length === 0;

  if (error || isLoading || noData) {
    return <AlertCombo error={error} isLoading={isLoading} noData={noData} />;
  }

  return (
    <div
      style={{
        height: '100%',
      }}
    >
      <GraphVis graph={data} />
    </div>
  );
};
```

```bash
code ./packages/web/src/pages/shortest-path/SelectPerson.tsx
```

```tsx
import { Person } from '@neo4j-crud/shared';

type SelectPersonProps = {
  value: string;
  otherValue: string;
  onChange: (e: React.ChangeEvent<HTMLSelectElement>) => void;
  data: Person[] | undefined;
};

export const SelectPerson: React.FC<SelectPersonProps> = ({
  value,
  otherValue,
  onChange,
  data,
}) => {
  return (
    <span>
      <select value={value} onChange={onChange}>
        {data?.map((person) => (
          <option
            key={person.name}
            value={person.name}
            disabled={person.name === otherValue}
          >
            {person.name}
          </option>
        ))}
      </select>
    </span>
  );
};
```

```bash
code ./packages/web/src/pages/index.ts
```

```tsx
...
export * from './shortest-path';
```

```bash
code ./packages/web/src/app/app.tsx
```

```tsx
...
import { ..., ShortestPath } from '../pages';

export function App() {
  return (
    <>
      <Header />
      <Routes>
        ...
        <Route path="/shortest-path/*" element={<ShortestPath />} />
      </Routes>
    </>
  );
}

export default App;
```

### Update Header

```bash
code ./packages/web/src/components/Header.tsx
```

```tsx
...

export const Header: React.FC = () => {
  const navItems: NavItem[] = [
    ...
    { path: '/shortest-path', label: 'Shortest Path' },
  ];

  return ...;
};
```

### Test

```bash
open http://localhost:3333/shortest-path
```

<table>
  <tr>
    <td>Example 1</td>
    <td>Example 2</td>
  </tr>
  <tr>
    <td width="50%"><img src="./images/shortest-path-frontend-example-1.png"></td>
    <td width="50%"><img src="./images/shortest-path-frontend-example-2.png"></td>
  </tr>
</table>

### Commit

```bash
git add .
git commit -m "Shortest Path Frontend"
```

#### Next step: [End-To-End Tests](23-End-To-End-Tests)
