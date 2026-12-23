[English](READ_ME.md) • **Deutsch** • [日本語](READ_ME.ja.md)

## Inhalt

- [Einen KI-Client mit Vectorworks verbinden](#einen-ki-client-mit-vectorworks-verbinden)
  - [MCP-Server in Vectorworks starten](#mcp-server-in-vectorworks-starten)
  - [GitHub Copilot Desktop](#github-copilot-desktop)
  - [GitHub Copilot in VS Code](#github-copilot-in-vs-code)
  - [Claude Desktop](#claude-desktop)
  - [Claude Code](#claude-code)
  - [Gemini oder Antigravity von Google](#gemini-oder-antigravity-von-google)
    - [Schritt 1: Den Vectorworks MCP-Server starten](#schritt-1-den-vectorworks-mcp-server-starten)
    - [Schritt 2: Auf dem Mac Antigravity öffnen oder in Gemini zu Antigravity wechseln](#schritt-2-auf-dem-mac-antigravity-öffnen-oder-in-gemini-zu-antigravity-wechseln)
    - [Schritt 3: MCP-Unterstützung unter „Customisations“ prüfen](#schritt-3-mcp-unterstützung-unter-customisations-prüfen)
    - [Schritt 4: Vectorworks hinzufügen und Gemini neu starten](#schritt-4-vectorworks-hinzufügen-und-gemini-neu-starten)

# Einen KI-Client mit Vectorworks verbinden

## MCP-Server in Vectorworks starten

1. Öffnen Sie in Vectorworks eine Zeichnung auf dem Computer, auf dem auch Ihr KI-Client läuft.
2. Wählen Sie **Tools > MCP Server > Start MCP Server...** und anschließend **Start Server**.
3. Klicken Sie auf **Copy URL**. Verwenden Sie die HTTP-URL aus dem Dialog: Ist der gewünschte Port belegt, kann Vectorworks einen anderen wählen. Lassen Sie den Server laufen, solange Sie den Client verwenden.

## GitHub Copilot Desktop

GitHub Copilot Desktop verbindet sich direkt mit der HTTP-URL. Dafür benötigen Sie weder ein Plugin noch ein Bundle.

1. Öffnen Sie in GitHub Copilot Desktop den Bereich **Customize**.
2. Klicken Sie auf **+ Add** und wählen Sie anschließend **Add MCP Server**.
3. Fügen Sie die aus Vectorworks kopierte URL ein, geben Sie dem Server den Namen `vectorworks` und speichern Sie. Wählen Sie **HTTP**, falls nach dem Servertyp gefragt wird.
4. Bitten Sie Copilot in einem neuen Chat, die Ebenen der aktiven Zeichnung aufzulisten, um die Verbindung zu prüfen.

## GitHub Copilot in VS Code

Auch Copilot in VS Code verbindet sich direkt mit der HTTP-URL. Dafür benötigen Sie weder ein Plugin noch ein Bundle.

1. Führen Sie in der Befehlspalette von VS Code **MCP: Add Server** aus und wählen Sie **HTTP**.
2. Fügen Sie die aus Vectorworks kopierte URL ein, geben Sie dem Server den Namen `vectorworks` und wählen Sie den Speicherort für die Konfiguration.
3. Führen Sie **MCP: List Servers** aus, wählen Sie `vectorworks` und starten Sie den Eintrag bei Bedarf. Bitten Sie Copilot Chat, die Ebenen der aktiven Zeichnung aufzulisten, um die Verbindung zu prüfen.

## Claude Desktop

1. Laden Sie die Vectorworks-Erweiterung für Ihren Computer herunter: [Bundle für macOS](files/mac/vworks_mcp_server.mcpb) oder [Bundle für Windows](files/win/vworks_mcp_server.mcpb).
2. Öffnen Sie in Claude Desktop **Settings > Desktop App > Extensions > Advanced settings > Install Extension...**, wählen Sie die heruntergeladene `.mcpb`-Datei und bestätigen Sie die Installation.
3. Fügen Sie in den Erweiterungseinstellungen die kopierte URL unter **Vectorworks MCP server address** ein und speichern Sie die Einstellung. Bitten Sie Claude in einem neuen Chat, die Ebenen der aktiven Zeichnung aufzulisten.

## Claude Code

Claude Code verwendet dasselbe Bundle in einem lokalen Plugin. Claude Desktop muss dafür nicht installiert sein.

1. Führen Sie im Terminal `claude plugin init vectorworks` aus. Der Befehl gibt den Pfad zu Ihrem persönlichen Plugin-Ordner `vectorworks` aus.
2. Kopieren Sie das [Bundle für macOS](files/mac/vworks_mcp_server.mcpb) oder das [Bundle für Windows](files/win/vworks_mcp_server.mcpb) in diesen Ordner, **neben** `.claude-plugin`, nicht in diesen Unterordner. Entpacken Sie das Bundle nicht und behalten Sie den Dateinamen bei.
3. Verwenden Sie im Plugin-Ordner für `.claude-plugin/plugin.json` folgenden Inhalt:

   ```json
   {
     "name": "vectorworks",
     "mcpServers": "./vworks_mcp_server.mcpb"
   }
   ```

4. Starten Sie eine neue Claude-Code-Sitzung. Führen Sie `/plugin` aus, wählen Sie **Installed > vectorworks > Configure** und fügen Sie die kopierte URL unter **Vectorworks MCP server address** ein. Prüfen Sie mit `/mcp`, ob der Vectorworks-Server verbunden ist.

## Gemini oder Antigravity von Google

Antigravity in der Gemini-Desktop-App verbindet sich direkt mit der HTTP-URL, die Sie in eine Konfigurationsdatei eintragen. Dafür benötigen Sie weder ein Plugin noch ein Bundle. Die Schritte gelten für macOS; unter Windows gehen Sie ähnlich vor.

### Schritt 1: Den Vectorworks MCP-Server starten

1. Öffnen Sie auf Ihrem Mac eine Datei in Vectorworks.

2. Wählen Sie **Tools > MCP Server > Start MCP Server...** und klicken Sie auf **Start Server**.

3. Klicken Sie auf **Copy URL**. In diesem Beispiel lautet die URL `http://localhost:8765`. Ist Port **8765** belegt, kann Vectorworks einen anderen Port zuweisen. Lassen Sie den Server laufen, solange Sie Antigravity verwenden.

### Schritt 2: Auf dem Mac Antigravity öffnen oder in Gemini zu Antigravity wechseln

1. Öffnen Sie auf Ihrem Mac die Desktop-App von Gemini oder Antigravity.

2. Wenn Sie Gemini verwenden, klicken Sie oben im Fenster auf **Antigravity**. Mit `Cmd + Shift + A` können Sie jederzeit zum normalen Gemini-Chat zurückkehren.

### Schritt 3: MCP-Unterstützung unter „Customisations“ prüfen

1. Stellen Sie unter **Settings > General** sicher, dass für die Benutzeroberfläche das Layout **Software Engineering** ausgewählt ist. Andernfalls wird der MCP-Server unter **Plugins** nicht angezeigt.

2. Öffnen Sie in der Seitenleiste **Plugins** und wählen Sie die Registerkarte **Installed**.

3. Scrollen Sie nach unten und prüfen Sie, ob am Ende der Seite der Abschnitt **MCP Servers** angezeigt wird.

4. Klicken Sie auf **Copy Config File Path** und prüfen Sie, ob der kopierte Pfad `~/.gemini/config/mcp_config.json` lautet.

### Schritt 4: Vectorworks hinzufügen und Gemini neu starten

1. Öffnen Sie `~/.gemini/config/mcp_config.json` in einem Editor für reinen Text. Deaktivieren Sie intelligente Anführungszeichen und behalten Sie den Dateinamen `mcp_config.json` bei. Zum Öffnen der Datei können Sie den Pfad unter **Finder > Gehe zu > Gehe zum Ordner** einfügen.

2. Fügen Sie die folgende Konfiguration in die Datei ein. Sind bereits andere Server konfiguriert, ergänzen Sie nur den Eintrag `vectorworks` innerhalb von `mcpServers`. Falls die in Schritt 1 kopierte URL von `http://localhost:8765` abweicht, ersetzen Sie die Beispiel-URL durch die kopierte URL:

   ```json
   {
     "mcpServers": {
       "vectorworks": {
         "serverUrl": "http://localhost:8765"
       }
     }
   }
   ```

3. Speichern Sie die Datei und starten Sie die Gemini-App neu. Alternativ klicken Sie unter **MCP Servers** neben `vectorworks` auf **More actions (⋮) > Restart**.

4. Prüfen Sie, ob `vectorworks` unter **MCP Servers** als aktiv oder verbunden angezeigt wird.
