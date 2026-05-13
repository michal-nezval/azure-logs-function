# azure-logs-function

An Azure Function that reads [Azure VNet Flow Log](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview)
blobs and exports network flow metrics to **SolarWinds Observability** via OpenTelemetry Protocol (OTLP/gRPC).

## Deploy to Azure

An ARM template (`azuredeploy.json`) is provided for a one-command deployment to a Consumption (serverless) Function App.

> **Note:** The function package is not yet publicly available.
> Full deployment instructions will be provided with the first release.

## License

Apache License 2.0 — see [LICENSE](LICENSE).  
Copyright 2025 SolarWinds Worldwide, LLC.
