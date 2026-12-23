**English** • [Deutsch](READ_ME.de.md) • [日本語](READ_ME.ja.md)

## Contents

- [Connect an AI client to Vectorworks](#connect-an-ai-client-to-vectorworks)
  - [Start the MCP server in Vectorworks](#start-the-mcp-server-in-vectorworks)
  - [GitHub Copilot Desktop](#github-copilot-desktop)
  - [GitHub Copilot in VS Code](#github-copilot-in-vs-code)
  - [Claude Desktop](#claude-desktop)
  - [Claude Code](#claude-code)
  - [Gemini or Antigravity by Google](#gemini-or-antigravity-by-google)
    - [Step 1: Start the Vectorworks MCP Server](#step-1-start-the-vectorworks-mcp-server)
    - [Step 2: Switch to Antigravity or Antigravity in Gemini for Mac](#step-2-switch-to-antigravity-or-antigravity-in-gemini-for-mac)
    - [Step 3: Verify MCP Support in Customisations](#step-3-verify-mcp-support-in-customisations)
    - [Step 4: Add Vectorworks and Restart](#step-4-add-vectorworks-and-restart)

# Connect an AI client to Vectorworks

## Start the MCP server in Vectorworks

1. Open a drawing in Vectorworks on the same computer as your AI client.
2. Choose **Tools > MCP Server > Start MCP Server...**, then **Start Server**.
3. Click **Copy URL**. Use the HTTP URL shown in the dialog: Vectorworks may choose a different port if the requested one is busy. Keep the server running while you use the client.

## GitHub Copilot Desktop

GitHub Copilot Desktop connects directly to the HTTP URL. No plugin or bundle is needed.

1. In GitHub Copilot Desktop, open the **Customize** pane.
2. Click **+ Add**, then select **Add MCP Server**.
3. Paste the URL copied from Vectorworks, name the server `vectorworks`, and save. If you are asked for the server type, choose **HTTP**.
4. In a new chat, ask Copilot to list the layers in the active drawing to check the connection.

## GitHub Copilot in VS Code

Copilot in VS Code also connects directly to the HTTP URL. No plugin or bundle is needed.

1. In the VS Code Command Palette, run **MCP: Add Server** and select **HTTP**.
2. Paste the URL copied from Vectorworks, name the server `vectorworks`, and choose where to save the configuration.
3. Run **MCP: List Servers**, select `vectorworks`, and start it if needed. In Copilot Chat, ask it to list the layers in the active drawing to check the connection.

## Claude Desktop

1. Download the Vectorworks extension for your computer: [macOS bundle](files/mac/vworks_mcp_server.mcpb) or [Windows bundle](files/win/vworks_mcp_server.mcpb).
2. In Claude Desktop, open **Settings > Desktop App > Extensions > Advanced settings > Install Extension...**, select the downloaded `.mcpb` file, and confirm the installation.
3. In the extension settings, paste the copied URL into **Vectorworks MCP server address** and save. In a new chat, ask Claude to list the layers in the active drawing.

## Claude Code

Claude Code uses the same bundle inside a local plugin. You do not need to install Claude Desktop.

1. In a terminal, run `claude plugin init vectorworks`. It prints the path to your personal `vectorworks` plugin folder.
2. Copy the [macOS bundle](files/mac/vworks_mcp_server.mcpb) or [Windows bundle](files/win/vworks_mcp_server.mcpb) into that folder, **next to** `.claude-plugin`, not inside it. Leave the bundle zipped and keep its filename.
3. In the plugin folder, set `.claude-plugin/plugin.json` to:

   ```json
   {
     "name": "vectorworks",
     "mcpServers": "./vworks_mcp_server.mcpb"
   }
   ```

4. Start a new Claude Code session. Run `/plugin`, select **Installed > vectorworks > Configure**, and paste the copied URL into **Vectorworks MCP server address**. Run `/mcp` to confirm that the Vectorworks server is connected.

## Gemini or Antigravity by Google

Antigravity desktop app (or Antigravity in the Gemini desktop app) connects directly to the HTTP URL, which you add to a configuration file. No plugin file or bundle is needed. These steps are for macOS; Windows is similar.

### Step 1: Start the Vectorworks MCP Server

1. Open a file in Vectorworks on your Mac.

2. Go to **Tools > MCP Server > Start MCP Server...** and click Start Server.

3. Click Copy URL—for me it was `http://localhost:8765` — (Vectorworks may assign a different port if **8765** is busy). Keep the server running while using Antigravity.

### Step 2: Switch to Antigravity

1. Open the Gemini or Antigravity desktop app on your Mac.

2. If you're in Gemini click on Antigravity at the top of the window (you can toggle back to standard Gemini chat anytime with `Cmd + Shift + A`).

### Step 3: Verify MCP Support in Plugins

1. Under **Settings > General**, make sure you're using _Software Engineering_ interface layout, otherwise you won't see the MCP Server under _Plugins_.

2. Open *Plugins* in the sidebar and select the **Installed** tab.

3. Scroll down to check for an **MCP Servers** section at the bottom.

4. Click Copy Config File Path to confirm it points to `~/.gemini/config/mcp_config.json`.

### Step 4: Add Vectorworks and Restart

1. Open `~/.gemini/config/mcp_config.json` in a plain-text editor (ensure smart quotes are disabled and keep the exact filename `mcp_config.json`). On macOS you can paste the above file path into **Finder > Go > Go to Folder** to open it.

2. Paste the following configuration into the file (if you already have other servers configured, merge the "vectorworks" entry inside "mcpServers") and make sure to replace `http://localhost:8765` with the URL you copied in step one if it's different:

   ```json
   {
     "mcpServers": {
       "vectorworks": {
         "serverUrl": "http://localhost:8765"
       }
     }
   }
   ```

3. Save the file, then restart the Gemini app (or click More actions (⋮) > Restart next to vectorworks in MCP Servers).

4. Verification: `vectorworks` appears as active/connected under **MCP Servers**.
