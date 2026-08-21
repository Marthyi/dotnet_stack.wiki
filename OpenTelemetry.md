# Ajout de OpenTelemetry

Ajouter les packages nugets
```batch
Install-Package OpenTelemetry.Extensions.Hosting
Install-Package OpenTelemetry.Exporter.OpenTelemetryProtocol

Install-Package OpenTelemetry.Instrumentation.AspNetCore
Install-Package OpenTelemetry.Instrumentation.Http
```



Ajouter Open Telemetry dans Program.cs
```csharp
// Add  Open Telemetry services to the container.
builder.Services
    .AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService("TodoApp.Web"))
    .WithTracing(tracing =>
    {
        // instrumentation for ASP.NET Core and HttpClient logs
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation();
    })
    .WithMetrics(metrics =>
    {
        // instrumentation for ASP.NET Core and HttpClient metrics
        metrics
        .AddHttpClientInstrumentation()
        .AddAspNetCoreInstrumentation();
    });

builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeScopes = true;
    logging.IncludeFormattedMessage = true;
});

builder.Services.AddOpenTelemetry().UseOtlpExporter();
```

Ajouter l'endpoint OpenTelemetry vers lequel exporter les données 
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317"
}
```

Minimal docker-compose
```yml
name: aspire
services:
  aspire:
    image: mcr.microsoft.com/dotnet/aspire-dashboard:latest
    ports:
      - 18888:18888
      - 4317:18889 
      - 4318:18890
```
Depuis les logs du container, récupérer l'url de connexion
```
info: Aspire.Dashboard.DashboardWebApplication[0]
      Aspire Dashboard
            - Dashboard:  http://localhost:18888
            - Login URL:  http://localhost:18888/login?t=9fee4188b07xxxxxxxxxxxxxxx
            - OTLP/gRPC:  http://localhost:18889
            - OTLP/HTTP:  http://localhost:18890     
info: Aspire.Dashboard.DashboardWebApplication[0]
```

Se rendre sur le dashboard http://localhost:18888/login?t=9fee4188b07xxxxxxxxxxxxxxx

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/9a29dc1b-95b7-4d31-b1a6-be1fc18a1a88" />


# Logging
- Avec OpenTelemetry, on peut se demander si il est encore nécessaire d'autre chose comme Serilog.

Pour des logs haute performances depuis .NET 6, il est possible de déclarer des **Messages** via attributs
```csharp
internal static partial class Log
{
    [LoggerMessage(
        EventId = 0,
        Level = LogLevel.Information,
        Message = "Hello from middleware")]
    public static partial void Hello(this ILogger logger);

    [LoggerMessage(
        EventId = 0,
        Level = LogLevel.Information,
        Message = "il est {hours} heures et {minutes} minutes")]
    public static partial void Hello(this ILogger logger, int hours, int minutes);
}
```
Appel du logger
```csharp
 logger.Hello();
 logger.Hello(DateTime.Now.Hour, DateTime.Now.Minute);
```








---
# Références:
- https://milanjovanovic.tech/blog/monitoring-dotnet-applications-with-opentelemetry-and-grafana
- https://milanjovanovic.tech/blog/standalone-aspire-dashboard-setup-for-distributed-dotnet-applications
- https://learn.microsoft.com/fr-fr/dotnet/core/extensions/logging/source-generation
