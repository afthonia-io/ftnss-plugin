# Afthonia

Connects an Afthonia account to ChatGPT, Codex, Claude and Claude Code through Afthonia's MCP
server, `https://mcp.afthonia.io/mcp`.

## Connect

1. In ChatGPT or Claude, add Afthonia from the directory, or as a custom connector with the server
   URL above. For Codex or Claude Code, run one of these.

   ```sh
   codex mcp add afthonia --url https://mcp.afthonia.io/mcp
   ```

   ```sh
   claude mcp add --transport http --scope user afthonia https://mcp.afthonia.io/mcp && claude mcp login afthonia
   ```

2. The client opens Afthonia's sign-in page. In the Afthonia app, open Settings › Connections › AI Connect,
   choose the assistant and whether it can make changes, and get a code. Type the code on the
   sign-in page. The code works once, for five minutes.

3. The app shows the assistant as connected once the client has finished signing in.

Never paste the code into a chat or share it. It goes only on Afthonia's sign-in page.

## What it can see and do

It reads workouts, heart rate, routes, readiness, Health readings, injuries, food and plans, and,
if the connection can make changes, changes the Library, workouts, plans, goals, settings and gear.
A download is a zip of CSV tables: workouts, sets, intervals, days,
the Library, gear, courses, goals and plan sessions. It holds no food. The full account backup
is only in the app, under Download My Data.

## Remove

In the Afthonia app, open Settings › Connections › AI Connect, choose the assistant, and turn it off or remove it.
