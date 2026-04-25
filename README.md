# Philosophy Plugin for local-ai-home-assistant

Philosophy tracking plugin for [`doctarock/local-ai-home-assistant`](https://github.com/doctarock/local-ai-home-assistant).

It adds a philosophy loop to the host app with:

- an autonomous reflection loop
- a belief journal and recent reflection history
- enlightenment score and phase tracking
- a dedicated Philosophy UI tab
- a tool for recording structured philosophical reflections

## What It Does

This plugin gives the host runtime a persistent philosophy domain where the agent can reflect on recurring philosophical questions, update its beliefs, and track progress across reflection cycles.

Core behaviors:

- keeps a persistent `state` document with enlightenment score, loop cycle, last run time, beliefs, and current phase
- keeps a persistent `journal` of recent philosophical reflections
- queues an autonomous philosophy task every 2 hours when enabled and not already queued
- exposes a manual route to queue a philosophy loop on demand
- provides a UI tab for state, beliefs, progress, and recent journal entries

Registered intake tool:

- `record_philosophy`

## Included Files

- `philosophy/philosophy-plugin.js` - plugin entrypoint, routes, hooks, loop scheduling, and tool registration
- `philosophy/lib/philosophy-domain.js` - state storage, journal logic, loop prompt generation, and enlightenment phases
- `philosophy/public/philosophy-tab.js` - browser UI for the Philosophy tab

## Installation

Place the `philosophy/` folder into the plugin location used by your `local-ai-home-assistant` setup, then register or load the plugin using the host project's normal plugin-loading flow.

Plugin entrypoint:

```js
philosophy/philosophy-plugin.js
```

Exported factory:

```js
createPhilosophyPlugin()
```

If your host project expects a different registration step, follow that convention and point it at this plugin entrypoint.

## API Surface

Routes exposed by the plugin:

- `GET /api/plugin-ui/philosophy/tab.js`
- `GET /api/philosophy/state`
- `GET /api/philosophy/journal`
- `POST /api/philosophy/loop`

## Runtime Behavior

When the plugin is enabled, it can queue a background philosophy task on the `runtime:tick:5m` hook. The loop only queues when:

- the runtime context exposes task queue helpers
- the enlightenment score is below 100
- the minimum interval has elapsed
- another philosophy loop is not already queued

The queued task is designed to reflect on one philosophical question at a time and then call `record_philosophy` with:

- the exact question
- a full reflection
- the key insight
- an updated belief list
- an enlightenment delta from `-3` to `+3`

## Data Notes

The plugin stores data through the host data API using two keys:

- `state`
- `journal`

Stored data can include:

- philosophical questions
- reflections
- insights
- belief snapshots
- enlightenment scores
- loop timestamps and cycle counters