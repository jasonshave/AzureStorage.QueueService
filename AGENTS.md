# AzureStorage.QueueService development guide

- This branch maintains the .NET 10+ queue client; the `2.x` branch is the .NET 8 maintenance line. Keep documentation and compatibility claims aligned with the branch being edited.
- [README.md](README.md) is the public API guide: named queue clients, typed sending and receiving, processors, dead-lettering, wire format and version upgrades. Blob-backed large messages and ASP.NET Core health checks are separate optional packages.
- Check [the .NET workflow](.github/workflows/dotnet.yml) for the integration-test contract. Use the .NET 10 SDK and local Azurite, with `--skipApiVersionCheck` and blob/queue ports mapped. CI restores, builds without restoring, then runs `dotnet test --no-build --verbosity normal -p:ParallelizeTestCollections=false` against `Storage__ConnectionString=UseDevelopmentStorage=true` and `Storage__QueueName=integration-test-queue`.
- Use in-memory queues or fake typed queue interfaces when testing behavior that does not need Azure Storage; use the emulator for storage integration. Do not require live cloud credentials for local tests.
