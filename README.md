
A skill is a set of instructions that Claude reads before it works. This one teaches Claude
how to plan, build, check and record a cinematic VFX scene in Roblox Studio.
What you need
A Windows PC or Mac with Roblox Studio
The Claude desktop app and a Claude account. Claude is not included. Building a
scene uses a lot of messages, so a paid Claude plan is recommended.
A test place or a backup copy. Do not start in your main game.
1. Add the skill to Claude
1. In Claude, open Settings, then Capabilities, and turn on code execution and file
creation.
2. Click Plugins in the sidebar, then Add, then Upload plugin. If your sidebar says
Customize instead, open Customize, then Skills, click +, then Create skill, then
Upload a skill.
3. Choose roblox-cinematic-vfx.zip. Do not unzip it.
2. Connect Claude to Roblox Studio
1. In Studio, open Assistant, click the … menu, then Manage MCP Servers.
2. Turn on Enable Studio as MCP server.
3. Open the Quick connect list there and turn on Claude Desktop. If it is missing,
install the Claude desktop app and restart Studio.
4. Restart Claude. A green light in Manage MCP Servers means it is connected.
Roblox's own guide: create.roblox.com/docs/studio/mcp
3. Allow self-made meshes
In Studio, open File, then Experience Settings, then Security. Turn on the option that
allows Mesh / Image APIs, then save. Without it, scenes can show a black screen.
5. Make your first scene
Open your test place in Studio, then send Claude this:
Use the roblox-cinematic-vfx skill. Build a 10 second cutscene on a plain baseplate:
a gray rig charges a punch, everything goes still, then one huge hit launches a
dummy. No sound yet.
When Claude is done, press Play, press F2 and pick your scene. Press Ctrl+S to save,
because Claude usually cannot save the place for you.
6. Get a better result
Do not expect a finished scene from one message. Plan on several rounds of
feedback.
Give feedback with times: "at 6 seconds the hit feels weak, hold still longer before
it".
Start with 10 seconds, then go longer.
Ask for sound last, once the timing is right.
If something goes wrong
Claude says it cannot find Studio: open Studio first, check the green light, then
restart Claude.
Black screen: do step 3 again and save the place.
Nothing on F2: press Play first, then ask Claude to check the output for errors.
Runs slowly: ask Claude to use fewer copies of each effect
