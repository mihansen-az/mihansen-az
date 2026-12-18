## Hi, I'm Michael

I'm a hands-on software architect and senior software engineer with 20+ years of designing, building, modernizing, deploying and supporting enterprise software. I've worked across healthcare, government and financial services. Most recently I spent six years in a regulated healthcare environment, building backend services, cloud-native microservices and data integrations with **C#/.NET, SQL Server, Azure and Kubernetes**.

### What I work on

- **Architecture and modernization:** REST APIs and microservices on .NET 6–10, and moving legacy .NET Framework and SOAP services to modern .NET with CoreWCF.
- **Healthcare data integration:** X12 EDI APIs (270/271 eligibility, 276/277 claim status, 837 claims) and partner data ingestion with Azure Data Factory, Azure Functions and SFTP.
- **Cloud and delivery:** Azure Kubernetes Service, plus reusable Terraform and Helm templates and CI/CD pipelines that standardize how services are deployed.
- **Reliability and performance:** production troubleshooting with OpenTelemetry, Application Insights and Grafana, plus application health checks. Benchmarking and load testing with BenchmarkDotNet and k6. Tuning Kubernetes resource requests, limits and autoscaling to reduce unnecessary resource consumption and cloud costs.
- **Security:** shared OAuth 2.0 libraries, structured logging that redacts PHI and PII, Terraform-managed RBAC, and Azure Key Vault secrets populated during deployment.
- **Quality:** automated API contract testing, and BDD/TDD with xUnit, AutoFixture and SpecFlow, with 100% line and branch coverage on selected critical services.
- **Leadership:** leading small teams, technical design, code reviews, engineering standards and mentoring.
- **AI-assisted engineering:** Claude Code and ChatGPT for codebase analysis, modernization, code review and troubleshooting.

### Technologies

| Category | Technologies |
|---|---|
| **Languages and frameworks** | C# · .NET 6–10 · ASP.NET Core · CoreWCF · T-SQL · PowerShell |
| **Cloud and infrastructure** | Azure · AKS · Kubernetes · Azure Functions · Azure Data Factory · Terraform · Helm · Jenkins |
| **Data and integration** | SQL Server · Cosmos DB · Dapper · EdiFabric · X12 EDI · REST · SOAP |
| **Testing and observability** | xUnit · SpecFlow · AutoFixture · BenchmarkDotNet · k6 · OpenTelemetry · Application Insights · Grafana |
| **AI-assisted development** | Claude Code · ChatGPT |

**Professional development:** Microsoft Azure AI-103 learning path, completed in November 2026.

### About these repositories

Most of my professional work lives in private enterprise repositories. The projects here are ones I built independently, on my own time, as examples of how I approach software architecture, reusable components, code generation and systems automation. They span several generations of technology, and each README says when the code was originally written and what has changed since.

## Featured projects

### .NET

- **[dotnet-test-data-factory](https://github.com/mihansen-az/dotnet-test-data-factory)**: a Bogus-based test-data factory for .NET 10, an alternative to AutoFixture with xUnit attributes. It fills records, classes, collections and interfaces, honors DataAnnotations, and seeds every value so failing tests can be replayed. 100% line and branch coverage. *(2026)*
- **[dotnet-structured-logging](https://github.com/mihansen-az/dotnet-structured-logging)**: structured logging for .NET 10 that redacts PHI, PII and secrets. Members marked `[Phi]`, `[Pii]` or `[Secret]` are masked, partly shown or hashed before any logging provider sees them, in message values and scopes alike. Includes a color-coded console formatter. 100% line and branch coverage. *(2026)*
- **[dotnet-assertions](https://github.com/mihansen-az/dotnet-assertions)**: FluentAssertions-style `Should()` assertions for xUnit, built on xUnit's own `Assert`. I wrote it when FluentAssertions 8 went to a paid commercial license, so existing tests keep compiling with no license cost. 100% line and branch coverage. *(2026)*
- **[dotnet-solution-template-2018](https://github.com/mihansen-az/dotnet-solution-template-2018)**: a Visual Studio extension whose custom wizards generate a complete, layered .NET Core solution, with data, business, Web API, web app and database projects. It uses T4 code generation. *(2018)*
- **[dotnet-utility-library-2018](https://github.com/mihansen-az/dotnet-utility-library-2018)**: the companion libraries, covering HMAC request signing for Web APIs, Dapper and RestSharp helpers, AutoMapper conventions, and RSS/Atom feed parsing. *(2018)*

### PowerShell

- **[windows-provisioning-scripts](https://github.com/mihansen-az/windows-provisioning-scripts)**: PowerShell 7 scripts that set up and maintain my Windows machines. They cover WinGet installs, a data-driven Start Menu organizer, system repair, and backups for machines that boot natively from VHDX files. The repo also includes my earlier Chocolatey-based framework. *(2021–present)*

### SQL Server

- **[sql-audit-trigger-generator-2018](https://github.com/mihansen-az/sql-audit-trigger-generator-2018)**: metadata-driven T-SQL code generation for field-level auditing. One script reads the schema and generates audit triggers for every table, and an end-to-end test validates the result. *(2018, tested and fixed in 2026)*
