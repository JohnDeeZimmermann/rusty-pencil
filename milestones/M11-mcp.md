# M11: Agent access (MCP)

**Goal:** an AI agent works in the open app next to the user. With agent access switched on
in the menu, the app runs a local MCP server. Through it an agent can see the open tabs, what
the user sees and what they selected, take screenshots of any part of a canvas, and edit
documents. Each agent edit is one undo step. The user can always see that an agent is
connected and where it is looking.

**Estimate:** 3–4 days, including about half a day to learn `rmcp`.

## Done when

- [ ] Menu → "Agent access" starts a local MCP server. The setting survives restarts, and a
      "Copy setup command" button puts a working `claude mcp add …` line on the clipboard.
- [ ] Claude Code, connected over Streamable HTTP, can list the tabs and read the active tab's
      view (visible rect, zoom, selection, revision).
- [ ] The agent gets PNG screenshots of the viewport, the selection, a frame, chosen elements
      or any world rect, from any tab, and can turn the pixels back into world coordinates.
- [ ] The agent can create, update, delete, select and connect elements, undo its own edits,
      and move the user's camera to a rect with an animation. Ctrl+Z undoes each agent call
      as one step.
- [ ] The agent can open a scene or `.excalidraw` file by path and create an empty tab. A file
      that is already open focuses its tab, as it does for the user.
- [ ] A write fails with `busy` while the user is mid-gesture or typing, and with `stale`
      when `if_revision` no longer matches. The user's drag or text edit is never
      interrupted.
- [ ] While an agent is connected, the chrome shows a pill with a Disconnect button. Each
      capture shows a dashed outline of the captured rect, and changed elements flash briefly.
- [ ] Without the token, or with a foreign `Origin`, the server refuses the request. It
      listens on `127.0.0.1` only.
- [ ] The web build compiles and shows no agent-access menu item.

## Decisions

| Question | Decision |
|---|---|
| Protocol library | `rmcp` (official Rust SDK) with Streamable HTTP. It brings tokio, kept on the server thread. |
| Transport | HTTP on localhost. With stdio the agent would start a new app process; it could never attach to the open window. |
| Agent presence | Yes. Dashed outline of each captured rect, flash on changed elements. |
| Camera | Agents may move the user's view (`reveal`), animated, never during a user gesture. |
| Push notifications | None. Agents poll `get_view` and compare `revision`. |
| Files and tabs | Agents may open files by path and create tabs. |
| Sessions | One agent at a time. A second session is refused with `already_connected`. |

## Architecture

The server runs on its own thread with a current-thread tokio runtime. A tool call becomes a
closure sent through `rune::AppHandle::update`. The closure runs on the UI thread with
`&mut State` and answers on a oneshot channel, so app state stays in one owned struct, with no
locks. If no answer arrives within 5 s, the call fails with `app_unresponsive`.

```
agent ──HTTP──▶ rmcp server thread ──AppHandle::update──▶ UI thread (&mut State)
                     ▲                                          │
                     └──────────── oneshot reply ◀──────────────┘
```

UI-thread closures must stay cheap (target under 1 ms). A screenshot clones only the draw
primitives that intersect the capture rect, plus the image files they use. The resvg render
and the PNG encode run on the server thread, so no frame waits for them.

Code follows the crate rules:

- **`pen-editor`** gains `InputEvent::Apply { command, label }` and a plain `ElementSpec` →
  `Element` builder that uses the editor's current style defaults and seeds. No serde: the
  crate depends only on `pen-core`.
- **`pen-render`** gains a capture rect in `export::Options`, so a PNG can show any world area
  rather than always the content bounds.
- **`app/rusty-pencil/src/mcp/`** holds the tool handlers on `State`, the serde request and
  response types and the presence overlay. It is the same on both targets.
- **`app/rusty-pencil/src/platform/`** holds the server: native runs `rmcp`, web has a no-op
  that reports "unavailable". This keeps `platform/` the only code that differs by target.

## Tools

Ids cross the wire as strings (`ElementId` and `TabId` are `u64`, past JSON's safe integer
range). Every read returns the tab's `revision`. Coordinates are world points, y down.

**Viewing**

- `list_tabs`: id, title, path, dirty, active.
- `get_view(tab?)`: visible world rect, zoom, selected ids with their bounds, revision.
- `get_elements(tab?, rect? | ids?)`: a compact JSON per element (kind, bounds, angle, text,
  colours, fill, frame, bindings). It costs far fewer tokens than an image.
- `screenshot(tab?, area, max_px?)`, with `area` one of `viewport`, `selection`,
  `rect {x, y, w, h}`, `elements [ids]` or `frame id`. It returns MCP image content plus
  `world_rect` and `px_per_world`. The longest side defaults to 1568 px and is clamped; the
  theme follows the user's.

**Tabs**

- `open_file(path)`: opens a scene or `.excalidraw` file in a new tab, through the same flow as
  the user's Open, and returns the tab id. A file that is already open focuses its tab.
- `new_tab(title?)`: an empty tab, made active.

**Editing** (each call is one undo step, labelled "Agent: …")

- `create_elements([spec])`: rectangle, diamond, ellipse, line, arrow, text, frame. The server
  picks ids and seeds. Text is measured with the app's fonts.
- `update_elements([{id, patch}])`: geometry, style, text, angle.
- `delete_elements([ids])`, `select([ids])`, `undo` (only the agent's own last step).
- `connect(from, to, {elbow?, label?})`: a bound arrow, using the M7 binding rules.
- `reveal(rect)`: animates the user's camera to fit the rect.

Every write takes an optional `if_revision`. A write fails with `busy` while the target tab has
a draft, a text session or a captured pointer.

## Tasks

### Phase 1: plumbing

1. [ ] Add `rmcp` (`server`, `macros`, `transport-streamable-http-server`) and the HTTP glue it
       needs (`hyper-util` or `axum`) under `cfg(not(target_arch = "wasm32"))`. Note the
       reason in `Cargo.toml`: it implements protocol versions, sessions and tool schemas.
2. [ ] Pass the `AppHandle<State>` into `State` at startup.
3. [ ] `Preferences.agent { enabled, port, token }`. Generate the token once from OS randomness.
       Add a "Regenerate token" action that also drops current sessions.
4. [ ] `platform` server: start, stop and restart on port change, bound to `127.0.0.1`.
       Check the bearer token, `Host` and `Origin`. A port already in use shows a status
       message rather than failing silently.
5. [ ] Menu → "Agent access" switch, the address and "Copy setup command". The web build hides
       them.
6. [ ] `list_tabs` and `get_view`, with tests that call the handlers on a headless `State`.

### Phase 2: viewing

7. [ ] `get_elements` with rect and id filters, in document order.
8. [ ] `export::Options` capture rect in `pen-render`, with pixel tests for exact size and
       cropping.
9. [ ] `screenshot` with all five areas, for active and parked tabs. Render off the UI thread.
       Return `world_rect` and `px_per_world`.

### Phase 3: editing

10. [ ] `InputEvent::Apply { command, label }` in `pen-editor`: one history entry, selection
        kept valid, a test that drives it through `InputEvent`s.
11. [ ] `ElementSpec` builder in `pen-editor`, tested for every kind.
12. [ ] `create_elements`, `update_elements`, `delete_elements`, `select`, `undo`, with the
        `busy` and `stale` guards. Writes to parked tabs mark that tab dirty.
13. [ ] `connect` via the existing binding code; `reveal` via the camera animation.
14. [ ] `open_file` and `new_tab` through the existing open and tab flows. Errors (missing
        file, bad format) come back as tool errors and as the usual status message.

### Phase 4: presence and polish

15. [ ] Connection pill with Disconnect, built from `design.rs` tokens. Show it in light and
        dark mode, and check it in a screenshot.
16. [ ] Dashed outline of each captured rect, fading out after about 3 s. Flash on elements
        the agent changed. Both are live overlay values only, with no scene rebuild.
17. [ ] Tool descriptions that teach the agent the coordinate model and the `busy` retry rule.
18. [ ] `docs/mcp.md`: setup, the security model and a short example session.
        Note that the agent can read any scene file the user can.
19. [ ] End-to-end proof: Claude Code connects, captures the viewport, draws a labelled
        flowchart, and Ctrl+Z removes it step by step.

## Notes
