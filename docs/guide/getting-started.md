# Getting Started

This guide will help you get Erfgoedzoeker up and running on your local machine.

## Prerequisites

::: info Integration Layer Dependency
Erfgoedzoeker gets its data from an **integration layer** endpoint. NDE is working on a [REST specification](https://docs.nde.nl/integration-layer-api/rest/) for these, with a reference implementation expected in Q1 2027. Until then, the GraphQL API of [Linked Open Limburg](https://linkedopenlimburg.nl/) (LOL) serves as an example integration layer. It comes preconfigured (`https://search.linkedopenlimburg.nl/graphql`), so you can start right away.

To run LOL locally instead, see [Running the search API](https://linkedopenlimburg.nl/search/running).
:::

- [Node.js](https://nodejs.org/) v20.19.0 (or newer) and [pnpm](https://pnpm.io/)
- An integration layer endpoint (see above)

## Installation

Clone the repository, install dependencies and build the shared workspace packages:

```bash
git clone https://github.com/Simon-Dirks/erfgoedzoeker.git
cd erfgoedzoeker
pnpm install
pnpm run build:packages
```

## Configuration

Erfgoedzoeker is configured through a single JSON file at `apps/erfgoedzoeker/public/config/erfgoedzoeker.config.json`. The easiest way to configure it is through the Configurator app:

```bash
pnpm run configurator:dev
```

Open `http://localhost:5173/`, adjust settings, download the generated JSON, and replace the config file. To configure it directly or learn about the schema, see [Configuration System](/guide/configuration-system).

## Running the Application

Start the development server:

```bash
pnpm run start
```

Navigate to `http://localhost:4200/` to see the application in action.
