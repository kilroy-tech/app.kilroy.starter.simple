# kilroy.starter.simple

Minimal single-class Kilroy app starter template.

Use this as the starting point when building a background service, scheduled job,
server-side automation, or a simple control-panel app that does not need a custom
iframe UI or per-user state isolation.

---

## App Pattern

This app uses the **simple pattern**: a single `manager` pdClass with no secondary
agent classes, no iframe widgets, and no per-instance multi-user UI.

**Choose this pattern when your app:**
- Runs background work (polling, scheduled jobs, data sync, integrations)
- Presents a single status display or control panel shared by all users
- Does not need per-user or per-session state isolation
- Does not need to spawn child agent instances

**Choose a different pattern if you need:**
- Per-user iframe panels → use `kilroy.starter.widget`
- Conversation UI with message history → use `kilroy.starter.agent`

---

## Structure

```
kilroy.starter.simple/
  manifest.json                     — app identity, pdClass definitions
  process_diagrams/
    manager/
      diagram.json                  — process diagram: lifecycle webhooks
  workflows/
    manager/
      init_hook/payload/            — runs when the app starts
      resume_hook/payload/          — runs when the app resumes
      pause_hook/payload/           — runs when the app pauses
      stop_hook/payload/            — runs when the app stops
  public/
    info.html                       — app info page
    ABOUT.md
    HELP.md
    RELEASE_NOTES.md
    images/logo.png
```

Each `payload/` directory contains three files: `json.json` (workflow definition),
`xml.xml` (Blockly source), and `script.js` (JS hook stubs).

---

## Customizing This Template

1. **Replace the app id** — change every instance of `kilroy.starter.simple` to
   your new app id (dot-notation, e.g. `my.company.appname`). This must match:
   - `manifest.json` → `id` field
   - `manifest.json` → every `pdAlias` value
   - Every `workflow` path in `diagram.json`
   - Every `name` field in `workflows/.../payload/json.json`
   - The directory name itself under `platform_data/demo/apps/`

2. **Update manifest metadata** — set `displayName`, `desc`, and `author`.

3. **Add your workflows** — create additional webhook nodes in `diagram.json`
   and matching workflow directories under `workflows/manager/`.

4. **Replace assets** — update `public/images/logo.png`, `info.html`, `ABOUT.md`.

---

## Reference

- Pattern guide: `kilroy.sandbox/docs/02-apps/pattern-simple-app.md`
- App structure reference: `kilroy.sandbox/docs/02-apps/app-structure-reference.md`
- Workflow authoring: `kilroy.sandbox/copilot-notes/kilroy-workflow-reference.md`
