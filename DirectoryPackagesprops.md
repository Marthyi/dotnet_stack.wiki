```xml
<Project>
    <PropertyGroup>
        <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
        <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
    </PropertyGroup>
    <PropertyGroup>
        <MicrosoftAspNetCoreComponents>10.0.11</MicrosoftAspNetCoreComponents>
        <OpenTelemetry>1.17.0</OpenTelemetry>
    </PropertyGroup>
    <ItemGroup>
        <PackageVersion Include="Microsoft.AspNetCore.Components.WebAssembly" Version="$(MicrosoftAspNetCoreComponents)" />
        <PackageVersion Include="Microsoft.AspNetCore.Components.WebAssembly.Server" Version="$(MicrosoftAspNetCoreComponents)" />
        <PackageVersion Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="$(OpenTelemetry)" />
        <PackageVersion Include="OpenTelemetry.Extensions.Hosting" Version="$(OpenTelemetry)" />
        <PackageVersion Include="OpenTelemetry.Instrumentation.AspNetCore" Version="$(OpenTelemetry)" />
        <PackageVersion Include="OpenTelemetry.Instrumentation.Http" Version="$(OpenTelemetry)" />
        <PackageVersion Include="StyleCop.Analyzers" Version="1.0.2" />
        <PackageVersion Include="SonarAnalyzer.CSharp" Version="10.32.0.713" />
    </ItemGroup>
</Project>
```

---
# References
- https://learn.microsoft.com/fr-fr/nuget/consume-packages/central-package-management

