# Neo4j Fullstack CRUD Wiki

### Step-by-Step Tutorial

1. [NX Setup](01-NX-Setup)
1. [Graph Database](02-Graph-Database)
1. [API Structure](03-API-Structure)
1. [Graph Structure](04-Graph-Structure)
1. [Graph Testing](05-Graph-Testing)
1. [Graph Mutations](06-Graph-Mutations)
1. [API CRUD](07-API-CRUD)
1. [React Frontend](08-React-Frontend)
1. [Card And Search](09-Card-And-Search)
1. [Frontend Components](10-Frontend-Components)
1. [Frontend Mutations](11-Frontend-Mutations)
1. [People Types](12-People-Types)
1. [People Graph](13-People-Graph)
1. [People API](14-People-API)
1. [People Frontend Fetching](15-People-Frontend-Fetching)
1. [People Frontend Mutations](16-People-Frontend-Mutations)
1. [Movies People Graph](17-Movies-People-Graph)
1. [Movies People Frontend](18-Movies-People-Frontend)
1. [Visualization Graph And API](19-Visualization-Graph-And-API)
1. [Visualization Frontend](20-Visualization-Frontend)
1. [Shortest Path Graph And API](21-Shortest-Path-Graph-And-API)
1. [Shortest Path Frontend](22-Shortest-Path-Frontend)
1. [End-To-End Tests](23-End-To-End-Tests)
1. [Readme](24-Readme)

### Files Structure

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
