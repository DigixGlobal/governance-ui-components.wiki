## Data Sources

Currently, the DAO fetches data from three sources: `dao-server`, `info-server`,
and `GraphQL`.

New endpoints should be implemented in `GraphQL` since this is the de facto
standard for data fetching in the DAO. Legacy endpoints that are still in use
are fetched from the `dao-server` and `info-server`. Each has its own redux
store to keep the data separate and easy to handle.

### dao-server (legacy endpoints)

Data fetched from the `dao-server` include non-blockchain-related data such as
proposal likes, comments, etc. See
[here](https://github.com/DigixGlobal/governance-ui-components/tree/develop/src/reducers/dao-server)
to view the redux store for it.

A special case is created for **comments** data. These are fetched directly and
are not stored in the redux. The relevant code for this can be found in
[src/api/comments.js](https://github.com/DigixGlobal/governance-ui-components/blob/develop/src/api/comments.js)
and [src/api/users.js](https://github.com/DigixGlobal/governance-ui-components/blob/develop/src/api/users.js).

### info-server (legacy endpoints)

Data fetched from the `info-server` include blockchain-related data such as
address details, proposal details, etc. See
[here](https://github.com/DigixGlobal/governance-ui-components/tree/develop/src/reducers/info-server)
to view the redux store for it.

### gov-ui (UI Redux Store)

A separate redux store has been created to handle UI data such as setting the
language and toggling alerts and menus. See
[here](https://github.com/DigixGlobal/governance-ui-components/tree/develop/src/reducers/gov-ui)
to view the redux store for it.