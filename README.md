# JDMallen.Toolbox

A family of small .NET libraries, published to NuGet, that I reuse across my own projects: URL-friendly GUIDs and LINQ helpers, background service base classes, EF Core and ASP.NET Core conventions, and minimal LLM chat clients.

Each package is independent and documented in its own README. Install only the ones you need.

## Packages

| Package | What it does | Targets |
|---|---|---|
| [JDMallen.Toolbox](src/JDMallen.Toolbox/README.md) | `MiniGuid` (22-character URL-safe GUIDs), LINQ helpers for any `IQueryable<T>` (search, sort by property name, date filters), null-aware string extensions, `EntityModel` base classes. | `netstandard2.0`, `net10.0` |
| [JDMallen.Toolbox.Data.Abstractions](src/JDMallen.Toolbox.Data.Abstractions/README.md) | Dependency-free contracts: `IEntityModel`, `IEntityModel<TId>`, `IAggregateRoot`, `IContext`. | `netstandard2.0`, `net10.0` |
| [JDMallen.Toolbox.Hosting](src/JDMallen.Toolbox.Hosting/README.md) | `ScopedBackgroundService` (fixed interval) and `ScheduledBackgroundService` (cron), each run in its own DI scope, with overlap control and an injectable `TimeProvider`. | `netstandard2.0`, `net10.0` |
| [JDMallen.Toolbox.EFCore](src/JDMallen.Toolbox.EFCore/README.md) | `EFContextBase`: configuration discovery, audit timestamps, and soft-delete query filters. Provider-agnostic. | `net10.0` |
| [JDMallen.Toolbox.EFCore.SqlServer](src/JDMallen.Toolbox.EFCore.SqlServer/README.md) | Brings in the SQL Server provider for `JDMallen.Toolbox.EFCore`, nothing more. | `net10.0` |
| [JDMallen.Toolbox.AspNetCore](src/JDMallen.Toolbox.AspNetCore/README.md) | Minimal API endpoint classes, request validation, `ProblemDetails` results, pagination, JWT auth and token issuing, OAuth providers, an entropy-based password validator. | `net10.0` |
| [JDMallen.Toolbox.EFCore.Identity](src/JDMallen.Toolbox.EFCore.Identity/README.md) | One-call ASP.NET Core Identity registration on EF Core, wired to the password validator above. | `net10.0` |
| [JDMallen.Toolbox.AI](src/JDMallen.Toolbox.AI/README.md) | Chat completion clients for Anthropic, Azure OpenAI, and any OpenAI-compatible server (including self-hosted). Raw `HttpClient`, no vendor SDKs, trim- and AOT-safe. | `net10.0` |
| [JDMallen.Toolbox.AI.Azure](src/JDMallen.Toolbox.AI.Azure/README.md) | Microsoft Entra ID sign-in for the Azure OpenAI client through Azure.Identity, with a persistent token cache for one-shot CLIs. | `net10.0` |

Pure libraries multi-target `netstandard2.0` and `net10.0`, so they work on .NET Framework 4.6.1+, .NET Core 2.0+, and every modern .NET. Libraries that depend on EF Core 10 or the ASP.NET Core 10 shared framework target `net10.0` only, because their dependencies do.

### How they fit together

```text
JDMallen.Toolbox.Data.Abstractions
└── JDMallen.Toolbox
    ├── JDMallen.Toolbox.EFCore
    │   ├── JDMallen.Toolbox.EFCore.SqlServer
    │   └── JDMallen.Toolbox.EFCore.Identity  (also needs AspNetCore)
    └── JDMallen.Toolbox.AspNetCore

JDMallen.Toolbox.Hosting                      (standalone)

JDMallen.Toolbox.AI                           (standalone, no dependencies)
└── JDMallen.Toolbox.AI.Azure
```

## Installation

```bash
dotnet add package JDMallen.Toolbox
dotnet add package JDMallen.Toolbox.Hosting
dotnet add package JDMallen.Toolbox.AI
# ...and so on, by package ID from the table above
```

All packages share one version number, bumped together. Symbols are embedded in the assemblies and Source Link is enabled, so you can step into the source from a debugger without a symbol server.

## A taste

URL-friendly IDs, from `JDMallen.Toolbox`:

```csharp
MiniGuid id = MiniGuid.NewGuid();
string shortForm = id.Value;   // e.g. "x4m2Gx9oGkuKC3i2ZJ8Q7w"
```

A cron-scheduled background job with its own DI scope, from `JDMallen.Toolbox.Hosting`:

```csharp
public class DailyCleanupService(
	ILogger<DailyCleanupService> logger,
	IServiceScopeFactory scopeFactory)
	: ScheduledBackgroundService<DailyCleanupService>(
		logger,
		scopeFactory,
		"0 2 * * *")
{
	protected override TimeSpan LoopDelay => TimeSpan.FromMinutes(1);

	protected override async Task ExecuteInScopeAsync(
		IServiceScope scope,
		CancellationToken stoppingToken)
	{
		var cleanup = scope.ServiceProvider.GetRequiredService<ICleanupService>();
		await cleanup.PerformDailyCleanupAsync(stoppingToken);
	}
}
```

A provider-swappable chat completion, from `JDMallen.Toolbox.AI`:

```csharp
IChatCompletionClient client = new AnthropicChatClient(
	httpClient,
	new AnthropicClientOptions(apiKey, "claude-haiku-4-5-20251001"));

CompletionResult result = await client.GetCompletionAsync(
	new CompletionRequest(
		SystemPrompt: "You are a terse assistant.",
		UserPrompt: "Name three primary colors.",
		MaxTokens: 200),
	cancellationToken);
```

See each package's README for the full API.

## Building from source

Requires the .NET 10 SDK (pinned in `global.json`, rolling forward to the latest minor).

```bash
dotnet build JDMallen.Toolbox.sln
dotnet test JDMallen.Toolbox.sln
```

The `netstandard2.0` builds are tested separately, for example:

```bash
dotnet test test/JDMallen.Toolbox.Hosting.Tests -p:ToolboxTargetFramework=netstandard2.0
```

Tests use xUnit.

## Releasing

1. Bump the single `<Version>` in `Directory.Build.props` and add a matching section to `CHANGELOG.md`.
2. Merge to `main`. `.github/workflows/release.yml` packs and pushes every package to nuget.org (via trusted publishing, no stored secret), then tags the commit and creates a GitHub release with the changelog section as notes.

A merge that doesn't change the version is a no-op. To pack locally without pushing, run `./scripts/publish-nuget.sh --no-push`; packages land in `nupkgs/`.

`scripts/publish-dotnet.sh` is a separate, shared engine for publishing self-contained or Native AOT app binaries. My app repos vendor a copy of it; this is the canonical one.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## LLM Usage Disclaimer

`JDMallen.Toolbox.AI` and `JDMallen.Toolbox.AI.Azure` send whatever prompts and images your code passes them to the LLM provider you configure (Anthropic, Azure OpenAI, or an OpenAI-compatible endpoint, which may be local). Be mindful of what you send: secrets, personal data, or proprietary code in a prompt will be transmitted to that provider's API. Review your organization's data-handling policies before use. The other packages make no network calls of their own.

Generative LLM tools were used to help develop this project; mostly Claude Opus 5.5. That said, every line of code, commit message, and documentation was reviewed and edited by a human (yours truly) before being committed to the repository.

## License

MIT. See [LICENSE](LICENSE).
