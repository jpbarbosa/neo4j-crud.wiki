# NX Setup

### Files structure

```
├── dist
├── node_modules
├── packages
│   ├── api (Express Backend)
│   │   ├── src
│   │   │   ├── config
│   │   │   ├── controllers
│   │   │   ├── middlewares
│   │   │   ├── routes
│   │   │   └── main.ts
│   ├── api-e2e
│   ├── graph (Neo4j Graph)
│   │   ├── src
│   │   │   ├── movies
│   │   │   ├── people
│   │   │   ├── shortestPath
│   │   │   ├── utils
│   │   │   ├── visualization
│   │   │   └── index.ts
│   ├── shared (Common Files)
│   │   ├── src
│   │   │   ├── lib
│   │   │   ├── sampleData
│   │   │   ├── types
│   │   │   ├── utils
│   │   │   └── index.ts
│   ├── web (React Frontend)
│   │   ├── src
│   │   │   ├── api
│   │   │   ├── app
│   │   │   ├── components
│   │   │   ├── hooks
│   │   │   ├── pages
│   │   │   ├── styles
│   │   │   ├── utils
│   │   │   └── main.tsx
│   └── web-e2e
├── tools
├── .gitignore
├── package.json
└── README.md
```

### Install NX Globally

```bash
npm install -g nx
```

### Create Workspace

```bash
npx create-nx-workspace@latest neo4j-crud --preset=ts
```

Obs.: Enable distributed caching to make your CI faster: No

### Install Packages

```bash
cd neo4j-crud
```

```bash
npm install --save-dev @nrwl/node @nrwl/express @nrwl/react
```

### Generate Packages

```bash
nx generate @nrwl/node:library shared
```

```bash
nx generate @nrwl/node:library graph
```

```bash
nx generate @nrwl/express:application api
```

```bash
nx generate @nrwl/react:application web
```

Obs.:

- Which stylesheet format would you like to use? SASS
- Would you like to add React Router to this application? Yes
- Which bundler do you want to use to build the application? Vite

### Set TS Target

```bash
code ./tsconfig.base.json
```

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    ...
    "target": "es2021",
    "module": "esnext",
    "lib": ["es2021", "dom"],
    ...
  },
  "exclude": ["node_modules", "tmp"]
}
```

### Start All Applications

```bash
nx run-many --target=serve --all
```

### Test API and Web Applications

```bash
open http://localhost:3333/api
open http://localhost:4200
```

<table>
  <tr>
    <td>API</td>
    <td>WEB</td>
  </tr>
  <tr>
    <td width="50%"><img src="./images/nx-setup-api.png"></td>
    <td width="50%"><img src="./images/nx-setup-web.png"></td>
  </tr>
</table>

### Commit

```bash
git add .
git commit -m "NX Setup"
```

#### Next step: [Graph Database](02-Graph-Database)
