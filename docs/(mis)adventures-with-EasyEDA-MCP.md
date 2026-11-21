# (Mis)adventures with the EasyEDA Pro MCP

Date range: 2026-11-20 session.
Project: `br8d-i-aux` (EasyEDA Pro project `a5132eb4575a501da097fd80719b3a545b30fcdc26b2dca081d1261fe40b4d96`).

## The objective

Build a reusable agent skill, `br8d-easyeda-project-sync`, that reconciles an open EasyEDA project against the source-of-truth catalogue `hardware/br8d-catalogue.json` (the "DB"):

1. Read the catalogue for one family and match each project board to a module.
2. Rename boards, schematics and PCBs to the full catalogue ID, using the MCP to apply changes.
3. Create missing boards and add missing components through the MCP, using prepare and confirm.
4. Verify after every change by re-reading the project.

The rules were: read-only until approved, never guess, never invent parts or values, never delete a board, and never touch the Panel document.

## Where we ended

The objective was not met, and the work pivoted several times.

- **Sync was not possible.** The bridge cannot rename files, create boards, swap parts, or reliably apply schematic changes to the PCB. Each of these needed a manual step in the EasyEDA UI.
- **The work became validation.** The agent checks the user's manual work against the DB and guides the user to fix anomalies.
- **The 4ts PCB was validated.** The bridge could read it, but it had no outline and four messy, rotated connectors. The user drew the outline by hand, at 800 × 900 mil, which is now the vyzBIT standard.
- **The part swap was done manually.** The experimental board was renamed to `AB` and the TRRS jack was swapped for a TS part, C2884945, by hand. The board is an experiment and will be deprecated.
- **The user is stopping the MCP work here.** The bottom line: the MCP server is not appropriate for this use case. The user plans to find another use for it and send feedback to the maintainer.

The skill was not created. The DB was not changed.

## Timeline of findings

### 1. Bridge connectivity

- `list_documents` failed with `EADDRINUSE` on port 8765. Something else held the port.
- Restarting EasyEDA and clicking MCP Bridge > Connect did not fix it.
- The fix was to start the `easyeda-pro` MCP server from VS Code (MCP: List Servers, then Start), then run EasyEDA MCP Bridge > Reconnect.
- `bridge_unavailable` means the server is down or the extension is disconnected.
- Recovery steps are in [how-to-fix-easyeda-mcp-not-running.md](./how-to-fix-easyeda-mcp-not-running.md).

### 2. Project visibility

- `list_documents` returns only Panel1 and open tabs. It does not show the project tree, so schematic and PCB names and their links can't be read.
- Renames can't be verified through the bridge. The user did them by hand.

### 3. Adding and syncing a part

- C431535 (PJ-320D, TRRS) was added to the schematic as `CN1`.
- The schematic-to-PCB sync needed a manual **Apply Changes** click. The bridge can't click it.
- The sync stayed `diverged` even though the designator (`CN1`) and unique ID (`gge1`) matched. This was logged as a bug. The cause is unknown.
- A manual **Update / Convert Schematic to PCB** made no difference.

### 4. Mutation pattern (prepare and confirm)

- `prepare_*` returns a `mutationId` and a confirmation phrase, `CONFIRM <domain>:<action> <mutationId>`.
- `easyeda_confirmed_action` takes `action: mutation`, `params: {mutationId}`, and `confirmation`.
- Mutations expire after about 5 minutes.
- `applied, verified: true` does not guarantee the change happened. The component only appeared after the manual Apply Changes click.

### 5. Rename

- The bridge has no rename tool. The user renamed the schematic and PCB in the UI.
- The bridge can't confirm the names, so the renames are unverified.

### 6. Part search and stock

- Keyword search for "3.5mm mono" returned nothing useful. The library search is noisy.
- `get_device_details` needs one of `designator`, `deviceUuid` or `lcscCode`. Passing none returns `missing_parameter`.
- For PJ-301BM (C5449358), SJ1-3533NG (C9900019346), and both connectors in the experiment, `pinsCount` and `padsCount` came back 0. TS contact counts could not be verified.
- C2884945 (PJ-325C5-B) returned `inStock: false`. The UI shows 601 in stock. **The MCP stock value is not reliable.**
- `compare_devices` gave "pinoutMatch: identical" and "compatible" for C431535 vs C2884945, but `dropInReplacement: false`. The packages differ: SMD for C431535, right-angle for C2884945. The compare tool also returned 0 pins and 0 pads for both parts, so its pinout result isn't backed by data.

### 7. Part swap

- The schematic tool has `create`, `move`, `update`, and `delete` only. There is no replace action, so a swap is a delete and a create.
- The user swapped the part manually. **Part swaps are not possible through the bridge.**
- `list_schematic_components` with filter "CN" returned only CN1 and CN2, not four. The tool reported total 3 components and low confidence, with no wires returned. The schematic did not match the PCB, which showed CN1 to CN4.

### 8. Board outline

- `prepare_board_outline` with `set_rectangle` placed the outline on **Bottom Assembly Layer** (layer 10). The tool has no layer parameter.
- `get_board_outline` reads only Bottom Assembly Layer. It reported `exists: false` even after the user drew an outline on **Board Outline Layer**.
- `clearExisting: true` clears only what the bridge can see, so it may not remove a manual outline.
- The bridge can't create, verify, or clean up a Board Outline Layer outline. The user drew the outline by hand.

### 9. Reading the PCB

- `list_pcb_components` returns designator, position, rotation, and pad coordinates in mil. This worked.
- `render_document_view` returns a PNG of the visible canvas. It was useful for visual checks, and it confirmed the jacks' orientation.
- `get_pcb_layers` returns a very large output, about 130 KB. Search it with grep rather than reading it whole.
- A targeted read can fail with `document_id_mismatch` if the active tab has changed. Pass `target` with `documentId`, `documentType` and `projectId`.

### 10. SolidCraft (vyzBOX dimensions)

- SolidCraft exposed only three parameters: `d1`, `d2`, `d3`. The `PCB_Length`, `PCB_Width`, and `Module_*` parameters were not visible through MCP. The user read the values from screenshots.
- `inspect_design` rejected `bodies: false` and `timeline: false`. Use `bodies: "names"` and `timeline: "summary"`.
- `check_parameters` requires at least one `set` entry.
- Measured PCB bodies were 61.02 × 145.50 mm, which matched the user's screenshot PCB for vyzPOD.
- The vyzBOX box values were derived from the formula Module = Rows × 1600 − 400 mil. The first version used the wrong base and gave 609.6 mm for vyzPOD.
- The outcome is in [vyzBOX-specs.md](./vyzBOX-specs.md). The vyzBIT PCB is 800 × 900 mil by user decision. The other PCB rows still use the vyzPOD inset, which does not fit vyzBIT, and they are unverified.

## What works and what doesn't

| Capability | Result |
|---|---|
| Check the bridge (`easyeda_live_status`) | Works once the server is running. |
| List PCB components and pad coordinates | Works. |
| Render the canvas to PNG | Works, visual only. |
| Read the board outline | Only Bottom Assembly Layer. Not the Board Outline Layer. |
| List schematic components | Returned an incomplete list (2 of 4) with low confidence. |
| Rename boards, schematics, PCBs | Not available. Manual UI only. |
| Create a board | Not available. |
| Replace a part (delete and create) | Not available through the bridge. Manual UI only. |
| Apply Changes (schematic to PCB) | Manual UI only. |
| Save | Works through `easyeda_confirmed_action` (`action: save`). |
| Library search and device details | Unreliable. Pins, pads, and stock values were wrong or missing. |
| Compare devices | Gave a compatibility verdict with no pin or pad data behind it. |

## Recommendations for the maintainer

1. Add a layer parameter to `prepare_board_outline` and make `get_board_outline` check every outline layer.
2. Expose the project tree, with schematic and PCB names and their links, from `list_documents`.
3. Add rename, create-board, and replace-component actions, or document clearly that they are unsupported.
4. Report when a schematic-to-PCB sync is incomplete or pending Apply Changes. Don't return `applied, verified: true` when the change did not reach the other document.
5. Return pin and pad counts for library devices, or report them as unknown instead of 0.
6. Return stock values that match the EasyEDA UI, or leave the field out.
7. Fix the sync `diverged` status when designators and unique IDs match.
8. Make `compare_devices` report unknown pinout when pin data is missing, instead of "identical".

## State left behind

- The experimental board `AB` (2026-11-20) is a test board. It will be deprecated after the experiment.
- The 4ts PCB has a manual 800 × 900 mil outline on Board Outline Layer. The bridge can't read it.
- `hardware/br8d-catalogue.json` was not changed. The 4ts module (`br8d-i-aux-4ts-br0-1u-ABCV`) has no DB entry.
- The skill `.github/skills/br8d-easyeda-project-sync/SKILL.md` was not created.
- Docs created: [how-to-fix-easyeda-mcp-not-running.md](./how-to-fix-easyeda-mcp-not-running.md), [vyzBOX-specs.md](./vyzBOX-specs.md), and this document.
