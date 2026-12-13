# AG-UI protocol with Microsoft Agent Framework

> Part of my [Microsoft Agent Framework content](https://github.com/carlosmachel/maf-azurebrasil-hub) for AzureBrasil.Cloud (videos in PT-BR, code in C# / .NET 10).

An agent served over the **AG-UI protocol** with `Microsoft.Agents.AI.Hosting.AGUI.AspNetCore`, plus two clients that talk to it: a console app and a single-page web chat.

## Projects

| Project | What it does |
|---|---|
| [`src/Api.Server.Basic`](src/Api.Server.Basic) | ASP.NET Core app that wraps an Azure OpenAI chat client as an `AIAgent` and exposes it with `app.MapAGUI("/", agent)`. |
| [`src/Api.Server.Basic/client/index.html`](src/Api.Server.Basic/client/index.html) | Web client (Vue, no build step) that streams the AG-UI events (run lifecycle and the assistant text as it arrives). |
| [`src/Console.Client.Basic`](src/Console.Client.Basic) | Console chat that connects with `AGUIChatClient` and uses the remote agent like a local `AIAgent`. |

## Run

Requirements: .NET 10 SDK, an Azure OpenAI deployment and `az login` (`DefaultAzureCredential`).

1. Set `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_DEPLOYMENT_NAME` in `src/Api.Server.Basic/appsettings.Development.json` (or as environment variables).
2. Start the server (listens on `http://localhost:5006`):
   ```bash
   dotnet run --project src/Api.Server.Basic
   ```
3. Open `src/Api.Server.Basic/client/index.html` in the browser, or run the console client:
   ```bash
   dotnet run --project src/Console.Client.Basic   # AGUI_SERVER_URL overrides the default URL
   ```
