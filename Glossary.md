# Controller
A special type of service that handles http req/res

# DataSource
The named configuration of a connector instance

# Factories
Create services/values

# Repository
- A special type of service that handles access to DBs.
- Repository ~= Model (metadata & CRUD/KV)+ DataSource.
- Repository == Collection in @ritch’s diagram
  - I personally like `Repository` more @raymondfeng