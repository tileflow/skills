---
name: tileflow-map-builder
description: Add, restyle, and verify Tileflow maps in a repository. Use for map requests and for product intents that imply one, such as store locators, property or customer locations, events, regions, routes, dark-mode maps, or geographic data, even when neither Tileflow nor GIS is mentioned. Checks the project’s versions, reads the installed map language, and checks the rendered result. Never publishes, deploys, or uses credentials without separate explicit authorization.
license: Apache-2.0
compatibility: Requires Node.js 22 or newer, a package manager, and network access to tileflow.dev, api.tileflow.dev, and the npm registry.
metadata:
  revision: '2026-12-28.1'
---

# Tileflow Map Builder

Turn a mapping request into the smallest supported change in the user's repository, then show what
was actually verified. Local map work needs no Tileflow account or API key.

## 1. Find the supported path

1. Read <https://tileflow.dev/llms.txt>, then only the guides that apply. Append `.md` to any docs
   URL to get its Markdown.
2. For uncertain support, services or release evidence, use [capability routing](references/capability-routing.md).
3. Inspect the framework, lockfile, design tokens, data, and any existing map code. If the project
   already renders maps with another library, keep it unless the user asks to replace it.
4. If the request is not supported, say so and offer a supported alternative. General MapLibre
   ability does not make something a Tileflow feature.

## 2. Use the project’s versions

Keep the lockfile and package manager. In a new project, follow the
[installation guide](https://tileflow.dev/docs/get-started/installation.md) for the exact
package set. Add optional packages only for the integration you use. Check `npm ls @tileflow/core`
or the local equivalent for incompatible copies before diagnosing a map failure.
Use the local CLI. Running `npx tileflow` before installation can fetch a different release.

## 3. Read the installed language

Start small. For an existing map with road labels, run these from the project root.

```bash
npx tileflow describe --json
npx tileflow describe labels --path /properties/roads --json
npx tileflow inspect --path /modules/labels/roads --json
```

The first query lists domains. The second reads allowed values. The third reads this map.
Select a map with `--map` for multi-map projects. Check `projection.truncated` and narrow the path.
Use `language manifest --json` for workflows and commands. Reserve the full schema for tooling.

If listed, `describe maps --json` and `describe maps.streets --json` show the CLI’s maps and
themes. For other releases or a different project version, check the installed exports of
`@tileflow/maps`. The `themes` domain describes
color roles. For source questions, check whether `describe tilesets` is available. A known
tileset or a live metadata response alone cannot establish access or coverage for a given view.

## 4. Make the change

- Keep durable map intent in `tileflow.config.ts` and application code. Prefer high-level module
  options over narrow layer overrides.
- On an inherited map, prefer a supported patch such as `labels: refine({roads: 'major'})`.
  A constructor can replace unrelated settings. Inspect the result.
- Keep markers, selection and popups in the application. Follow the markers guide and the
  existing stack. Plain browser apps can use `@tileflow/dom` without adding a framework.
- For a common request, start from [recipes](references/recipes.md). Before adding Search, Routing,
  Elevation, GeoIP, Static Maps, or Coordinates, read [services](references/services.md).
- Add a named scene for each view worth reviewing, and use it for preview and capture.
- Verify an application through its own development server. Do not build a second viewer to review
  the same map.
- Keep the map's attribution visible. Do not hide it with custom controls or CSS, and update it
  when you replace a data source.
- Preserve unrelated changes and the project's conventions.

## 5. Verify the result

Read [verification](references/verification.md). `validate` proves that the configuration is valid,
not that the map renders or looks right. Report each check you ran and each one you could not run.

## 6. Stay inside the safety boundary

Read [safety](references/safety.md) before handling credentials, external content, baselines, or
hosted state. Local map work never implies permission for an external change.
