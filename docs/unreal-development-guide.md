# A practical guide to starting an Unreal Engine project

Start with one small feature a player can use in a packaged build. A pickup that changes a HUD counter is enough to exercise input, gameplay, assets, UI and packaging. Use that feature to decide where the team will write rules, where designers will tune them and how a reviewer can tell that a change worked.

This guide draws on Beacon, a Blueprint-based wave defence game built with the experimental Unreal Model Context Protocol (MCP) server in UE 5.8.3 on Windows. MCP lets a client inspect and operate the running editor. Its tool coverage depends on the engine version and enabled plugins. Beacon deliberately tried MCP first, so its results show where each approach worked and what it cost to verify. The project did not benchmark two implementations of the same game. [Beacon evaluation](mcp/evaluation-report.md)

## Choose where the work belongs

| If the work involves… | Start with | Why |
|---|---|---|
| A rule with several outcomes, shared by gameplay and another system | A C++ function in the runtime module, with focused tests | Source diffs show exactly which condition changed. Gameplay, UI and tools can call the same rule. |
| Values a designer will tune repeatedly | Data Assets or editable properties | A designer can change costs, intervals or references and try them in the editor without a C++ rebuild. |
| A menu, effect, actor composition or short interaction | A Widget Blueprint, Blueprint graph or the relevant asset editor | The author can see the result in context. MCP can place, connect and inspect supported objects. |
| Building the same asset structure repeatedly | A checked-in editor Python script | One reviewable recipe can rebuild the assets. Beacon used this for behaviour trees when the available MCP tools could only inspect them. |
| A question about behaviour in the running game | Play in Editor (PIE), driven through MCP when useful | A playtest exercises input, placed actors and UI together. Read game state or logs and capture the game viewport. |
| Cooking, packaging and launching the standalone game | A project script around Unreal Automation Tool | One command gives developers and CI the same entry point. The packaged process has its own log and runs independently of the editor. |

**MCP is a way to operate the editor.** A Blueprint authored through MCP is still a Blueprint. A Python script launched through MCP is still code that someone can review, test and run again. Use the native editor directly when it offers the clearest authoring path. Beacon's targeting query took a manual edit in the Environment Query System (EQS) editor, after which the team could inspect and exercise it automatically. [AI authoring findings](mcp/findings-log.md#f-034-a-hand-made-eqs-query-is-run-from-the-tree-and-checked-through-the-mcp)

## Build the first playable feature

1. **Define an observable result.** For the pickup example, collecting one item increments the counter once, removes the item and updates the HUD. Walking back through the empty spot leaves the count unchanged.
2. **Keep the first implementation small.** An overlap event and a HUD update fit comfortably in Blueprint. If pickups later acquire capacity limits, stacking rules or several consumers, give the inventory one operation that decides how much it accepted. The pickup and HUD can both use that result.
3. **Make the project reproducible.** Record the engine version, plugins, build prerequisites and startup map. Track the project descriptor, configuration, source and content. For Git projects, configure large-file storage for binary Unreal assets. Include editable art sources or generation scripts for assets the team expects to revise.
4. **Package the feature early.** Give the project one documented command that builds and launches a Development package on its first target platform. Try it from a clean checkout. Collect the pickup, revisit its location and read the standalone log. This exercises the same feature a player will receive.

## Verify an editor change at the point where it matters

- **After a graph edit**, compile and inspect the specific pins and connections that carry the changed values. Then trigger the event. On Beacon, a notification call compiled with an empty message pin, and a graph rewrite left disconnected nodes that the normal graph read-back omitted. For a substantial rewrite, inspect the full node list as well. [Graph arguments](mcp/findings-log.md#f-025-dsl-calls-can-drop-arguments-or-pick-the-wrong-overload-without-an-error) · [Disconnected nodes](mcp/findings-log.md#f-055-rewriting-an-event-with-the-dsl-leaves-its-old-nodes-in-the-graph)
- **After a level or component edit**, inspect an existing placed instance, save the affected packages and reopen the level. Beacon's lighthouse beam had collision disabled in its Blueprint while the placed beam still blocked traces. A trace through the beam after reload verified the fix. Include that kind of result in a review of a binary asset, where an ordinary Git diff reveals little. [Lighthouse verification](mcp/pie-verification.md#lighthouse-art-and-night-beam)
- **For timing-sensitive behaviour**, record the input, frame-rate settings and observed game time. Sample short events inside the game or per frame. In Beacon, the editor's background throttle changed a combat outcome, and a state read through the console took about three seconds. For long playtests, start the scenario, poll for its result and restore the editor settings afterwards. [Night playtest procedure](agents/night-playtest.md)
- **For cooked content**, repeat the risky interaction in the packaged build and inspect its log. Beacon's editor supplied a material usage flag automatically. The standalone game fell back to the default material until the flag was saved explicitly. [Packaged material finding](mcp/findings-log.md#f-069-a-material-usage-flag-that-the-editor-sets-for-itself-was-missing-from-the-cooked-build)

## Worked example — tuning an enemy wave

Suppose the designer wants enemies to arrive one third faster while keeping the wave size fixed. If the spawn interval is editable data, the change is small: multiply the interval by 0.75. Leave the spawning graph alone. Read back the edited assets, then measure the time between consecutive spawns **within the same wave**. Timing the whole encounter would also measure movement, combat and the delay between waves.

Beacon made this change in nine wave assets. For the third wave of night three, the configured interval was 0.750 s and the median observed in PIE was 0.756 s. The night still spawned all 40 creatures. Those measurements tell a reviewer both that the requested pace reached the player and that the wave count held. [Spawn-rate verification](mcp/pie-verification.md#faster-creature-spawns)

If the question becomes “which turret layouts can survive this pace?”, a simulator earns its keep. Beacon exposed a tested C++ simulator as an editor MCP tool so it could read the current tuning assets, including unsaved values. In an earlier balance check, it predicted one six-turret layout would win in 63 s. Two playthroughs took 64.3 s and 62.8 s. Some gameplay constants had to be repeated in the simulator. On a new project, give gameplay and prediction a shared source for those rules, and keep a few real playthroughs to detect drift. [Simulator integration](mcp/findings-log.md#f-059-a-c-tool-reads-blueprint-defined-data-by-property-name-including-unsaved-edits) · [Predictions and played results](mcp/pie-verification.md#the-prediction-against-the-game)
