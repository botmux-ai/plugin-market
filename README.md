# Botmux Plugin Market

Static marketplace index for botmux plugins.

This repository does not host plugin code. Plugin packages are distributed via
npm or GitHub Releases (`.tgz` + `.tgz.sha512` SRI asset), usually under the
`@botmux-ai/plugin-<id>` naming convention for official plugins. The market maps
a short plugin id to package metadata that `botmux plugin search`, `info`,
`install`, and the Botmux Dashboard Plugin Market consume.

## Layout

```text
plugins/<id>.json              plugin entry submitted by authors
schema/plugin-entry.schema.json entry schema for docs and validation
scripts/validate.mjs           validates entries and regenerates index.json
index.json                     generated aggregate index
```

## Entry Examples

npm distribution (default when `distribution` is omitted):

```json
{
  "id": "agent-chrome",
  "package": "@botmux-ai/plugin-agent-chrome",
  "displayName": "Agent Chrome",
  "description": "Chrome browser control for botmux agents.",
  "repo": "https://github.com/botmux-ai/botmux-plugin-agent-chrome",
  "docs": "https://github.com/botmux-ai/botmux-plugin-agent-chrome#readme",
  "categories": ["browser", "mcp"],
  "compatibility": { "botmux": ">=0.0.0" },
  "official": true
}
```

GitHub Release distribution:

```json
{
  "id": "github",
  "package": "@botmux-ai/plugin-github",
  "displayName": "GitHub",
  "description": "Monitor GitHub pull requests and automatically create Botmux review groups.",
  "repo": "https://github.com/botmux-ai/botmux-plugin-github",
  "docs": "https://github.com/botmux-ai/botmux-plugin-github#readme",
  "categories": ["code-review", "github"],
  "compatibility": { "botmux": ">=0.0.0" },
  "official": true,
  "distribution": {
    "type": "github-release",
    "repo": "botmux-ai/botmux-plugin-github"
  }
}
```

## Submit A Plugin

1. Publish the plugin package to npm, or publish a GitHub Release with a `.tgz` tarball and matching `.tgz.sha512` SRI file.
2. Add `plugins/<id>.json`.
3. Run `npm run build && npm test`.
4. Open a pull request.

Validation checks id format, duplicate ids, package-name shape, URL fields,
optional `official` / `distribution` metadata, and regenerates `index.json`.
The botmux installer still performs archive integrity and manifest validation
after download; this market is discovery metadata, not a trust boundary.
