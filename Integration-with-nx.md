Since `typescript-transform-paths` version 4, no custom plugin is provided for nx integration. Please use the nx docs.

---

See https://nx.dev/technologies/typescript/api/executors/tsc

**Use with NX** — Add `typescript-transform-paths` to project config

`project.json`

```jsonc
{
  /* ... */
  "targets": {
    "build": {
      /* ... */
      "options": {
        /* ... */
        "transformers": [
          {
            "name": "typescript-transform-paths/nx-transformer",
            "options": { "afterDeclarations": true },
          },
        ],
      },
    },
  },
}
```