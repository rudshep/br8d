# How to fix "EasyEDA Pro extension is not connected" / "make sure the server is running"

Use this when an `easyeda-pro` MCP tool fails with `bridge_unavailable`, or EasyEDA shows
a message asking you to make sure the MCP server is running.

## How the pieces connect

- The AI client (VS Code) starts the MCP server `easyeda-pro` (`npx -y @vlabsoftware/easyeda-pro-mcp`)
  over stdio. You do not start it from EasyEDA.
- That server opens a WebSocket at `ws://127.0.0.1:8765`.
- The EasyEDA MCP Bridge extension connects to that WebSocket.

If the server is not running, EasyEDA cannot connect. If the server is running but EasyEDA
connected before it started, EasyEDA stays disconnected until you reconnect it.

## Fix

1. In VS Code, open the Command Palette and run **MCP: List Servers**.
2. Select **easyeda-pro**. If it shows an error state, start it. Wait until it shows **Running**.
3. In EasyEDA Pro, click **MCP Bridge > Reconnect** in the top toolbar.
4. Check the connection. Ask the assistant to run `easyeda_live_status`, which should report
   `connected: true`. Then run `easyeda_list_documents`.

Start the server before you reconnect EasyEDA. Reconnecting while the server is down does not
help.

## Quick checks

- `easyeda_doctor` reports the server version, the endpoint, and whether the extension is connected.
- If `easyeda_list_documents` reports `EADDRINUSE` on 127.0.0.1:8765, another process holds the
  port. Find the owner with `netstat -ano | findstr :8765`. Only stop a process you have confirmed
  is a stale `easyeda-pro-mcp` instance, and check first that it is not the one EasyEDA is using.
- Once connected, the Start Page may be the only open tab. Open the project in EasyEDA before
  reading project boards.

## What went wrong earlier

The server was running and EasyEDA was connected to it. A check found a stray process holding
port 8765, and that process was stopped. That was the wrong step: it was the live bridge. The
server then failed to start on the port, and EasyEDA lost its connection. The fix is to start the
server from the MCP list (not by hand) and then reconnect EasyEDA. Do not stop a `node` process on
port 8765 unless it is clearly stale.
