# Hub notes: grafana-advisor-app

No schema shipped. The plugin has no `jsonData` or `secureJsonData` at all (`grep jsonData src` finds only test
fixtures). Its one settings surface, "Available Check Types" (`src/components/AppConfig/AppConfig.tsx`, registered at
`src/module.tsx:62`, page id `configuration`), toggles steps per check type through a JSON-Patch annotation
`advisor.grafana.app/ignore-steps-list` on the `CheckType` App Platform resource (`src/api/api.ts:236`). The list of
check types is server driven, which the schema vocabulary cannot express.

Recommended core manifest entry:

- `configPage`: pluginId `grafana-advisor-app`, configPageId `configuration`, title "Advisor", description
  "Choose which checks Advisor runs", icon `heart`, group `apps`, weight 10, keywords `checks`, `health`, `recommendations`.
- Fallback `link`: `/plugins/grafana-advisor-app?page=configuration` (the same URL the app's own button uses,
  `src/components/Actions/Actions.tsx:75`).
- The component needs no plugin meta, only the Advisor API of core (Grafana >= 13.2). Drop the core `navTweaks`
  move of the Advisor app page into General when this entry exists, so Advisor is not listed twice.
