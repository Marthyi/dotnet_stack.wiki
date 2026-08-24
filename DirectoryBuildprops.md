```xml
<Project>
  <PropertyGroup>
    <AccelerateBuildsInVisualStudio>true</AccelerateBuildsInVisualStudio>
    <AnalysisLevel>latest</AnalysisLevel>
     <AnalysisMode>All</AnalysisMode>
    <CompressionEnabled>true</CompressionEnabled>
    <EnableNETAnalyzers>true</EnableNETAnalyzers>
    <Deterministic>true</Deterministic>
    <ImplicitUsings>enable</ImplicitUsings>
    <InvariantGlobalization>true</InvariantGlobalization>
    <LangVersion>latest</LangVersion>
    <PredefinedCulturesOnly>true</PredefinedCulturesOnly>
    <Nullable>enable</Nullable>
    <TargetFramework>net10.0</TargetFramework>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="StyleCop.Analyzers" PrivateAssets="all" />
    <PackageReference Include="SonarAnalyzer.CSharp" PrivateAssets="all" />
  </ItemGroup>
</Project>

```

### AccelerateBuildsInVisualStudio
https://devblogs.microsoft.com/visualstudio/vs-toolbox-accelerate-your-builds-of-sdk-style-net-projects/

AccelerateBuildsInVisualStudio permet à Visual Studio d’éviter certains builds de projets SDK-style jugés inutiles, en déterminant plus rapidement si un projet est déjà à jour. Cela accélère surtout les builds de solutions avec de nombreux projets, sans modifier le comportement de dotnet build ou de MSBuild lancé en dehors de Visual Studio.

### AnalysisLevel
https://learn.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#analysismode