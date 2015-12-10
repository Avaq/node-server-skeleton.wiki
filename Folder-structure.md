# Folder structure

This is how I personally envisioned structuring my folders when I created this skeleton. It might not be your preference, and it is just that.

So take this article as a suggestion, rather than a how-to.

```txt
root/
├─ src/
│  ├─ actions/     - Redux action creators
│  ├─ components/  - Dumb React component
│  ├─ containers/  - Smart React components
│  ├─ reducers/    - Redux state reducers
│  ├─ util.js      - Common utility functions, extensions on Ramda
│  └─ index.js     - Context-unaware entry point
├─ tests/
│  ├─ config/      - Unit test environment configuration files
│  ├─ integration/ - Test definitions run against a browser
│  └─ unit/        - Test definitions run against node
└─ build.js        - Browser-aware main entry point
```

## Action structure

I like to map the folder structure of my actions as closely as possible to the URLs that lead to calling them. For example: `GET /user/1/friends/1` would be [dispatched](#dispatch) to the action living in `actions/user/friends/read.js`. The name "read" is based on the fact that this is a `GET` request (cRud). Naming conventions I use for other types of requests are listed below.

## Action naming

method | url              | name     | description
------:|:-----------------|:---------|:-----------------------------------------
POST   | /collection      | create   | insert a new item into the collection
GET    | /collection      | index    | read get the entire collection
GET    | /collection/item | read     | read an item within the collection
PUT    | /collection      | replace  | replace an entire collection
PUT    | /collection/item | update   | replace an item within the collection
PATCH  | /collection      | upsert   | insert or update many items in the collection
PATCH  | /collection/item | patch    | modify an item within the collection
DELETE | /collection      | truncate | remove all items from a collection
DELETE | /collection/item | delete   | remove one item from the collection
```