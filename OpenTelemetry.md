Ajouter les packages nugets
```batch
Install-Package OpenTelemetry.Extensions.Hosting
Install-Package OpenTelemetry.Exporter.OpenTelemetryProtocol

Install-Package OpenTelemetry.Instrumentation.AspNetCore
Install-Package OpenTelemetry.Instrumentation.Http
```



Ajouter Open Telemetry dans Program.cs
```csharp
// Add  Open Telemetry services
builder.Services
    .AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService("TodoApp.Web"))
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation();

        tracing.AddOtlpExporter();
    });
// Add  OpenTelemetry to Logging sinks
builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeScopes = true;
    logging.IncludeFormattedMessage = true;
    logging.AddOtlpExporter();
});
```

Ajouter l'endpoint OpenTelemetry vers lequel exporter les données 
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
      "Default": "Information"
    }
  }
  },
  "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317"
}

```

