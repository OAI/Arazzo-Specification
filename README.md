# The Arazzo Specification

![alt Arazzo logo](./images/Arazzo-logo.png)

The Arazzo Specification is a community-driven open specification within the [OpenAPI Initiative](https://www.openapis.org/), a Linux Foundation Collaborative Project.

The Arazzo Specification defines a standard, programming language-agnostic mechanism to express sequences of calls and articulate the dependencies between them to achieve a particular outcome, or set of outcomes, when dealing with API descriptions (such as OpenAPI and AsyncAPI descriptions).

The Arazzo Specification can articulate these workflows in a deterministic human-readable and machine-readable manner, thus improving provider and consumer experiences when working with APIs. Similar to what OpenAPI has done for describing HTTP interfaces, the Arazzo Specification enables the ability to articulate the functional use cases offered by an API (or group of APIs) thus removing the guesswork for both human and machine consumers.

Use cases for machine-readable API workflow definition documents include, but are not limited to:

- interactive _living_ workflow documentation
- automated documentation generation (e.g. Developer Portal documentation)
- code and SDK generation driven by functional use cases
- automation of test cases
- automated regulatory compliance checks
- deterministic API invocation by AI-based LLMs

The Arazzo Specification does not mandate a specific development process such as _design-first_ or _code-first_. It does facilitate either technique by establishing clear workflow interactions with HTTP APIs described using the OpenAPI Specification.

This GitHub project is the starting point for Arazzo. Here you will find the information you need about the Arazzo Specification, simple examples of what it looks like, and some general information regarding the project.

## Current Version - 1.1.0

The latest version of the Arazzo Specification can be viewed at [Arazzo Specification - latest](https://spec.openapis.org/arazzo/latest.html).

![alt The Arazzo Specification Structure](./images/Arazzo-Specification-Structure.png)

## Tooling

The Arazzo ecosystem is growing with various tools to help you work with Arazzo descriptions:

### Editors, Design Tools, and Renderers

- **[Arazzo Editor (from Jentic)](https://jentic.com/arazzo-editor)** - Build and edit Arazzo workflows with form-based editing and real-time diagrammatic representation.
- **[Arazzo Editor (from Symplr)](https://arazzo-editor.symplr.io/)** - A tool that lets you visualize, execute & publish Arazzo workflows
- **[Arazzo UI](https://arazzo-ui.jentic.com/)** - Visualize Arazzo workflows as interactive documentation with diagram and documentation views.
- **[API Flows Studio](https://github.com/API-Flows/api-flows-studio)** - A web application that loads and displays an Arazzo Workflow Document.
- **[ApiTapVia](https://github.com/lornajane/apitapviz)** - Simple visualisation of OpenAPI Arazzo files as Markdown or mermaidjs.
- **[Bielu.AspNetCore.Arazzo.Scalar](https://apidescriptions.bielu.pl/articles/arazzo/scalar.html)** - Renders Arazzo 1.0 and 1.1 workflows in the Scalar API Reference (ASP.NET Core package or the `@bielu/scalar-arazzo` npm plugin), resolving each step against the OpenAPI and AsyncAPI documents loaded next to it.
- **[arazzo-maestro](https://arazzo-maestro.dev/)** - Single Go binary that renders each Arazzo workflow as a standalone HTML page, a Mermaid flowchart or agent-facing Markdown.

### Generators

- **[Arazzo Generator (by @jentic)](https://github.com/jentic/arazzo-engine/tree/main/generator)** - A tool for analyzing OpenAPI specifications and generating meaningful Arazzo workflows by identifying logical API sequences and patterns.
- **[Arazzo Generator (by @JaredCE)](https://github.com/JaredCE/Arazzo-Generator)** - Generate Arazzo Workflows from your OpenAPI Documents.
- **[Bielu.AspNetCore.Arazzo](https://apidescriptions.bielu.pl/articles/arazzo/overview.html)** - Author Arazzo workflows in C# with a fluent builder and serve them from ASP.NET Core, with source descriptions wired to the app's own OpenAPI and AsyncAPI documents and step references validated at startup and build time.
- **[Specmatic](https://specmatic.io/)** - Simplified Authoring, Generation, Mocking, and Testing of Arazzo Workflows.

### Validation and Linting

- **[Arazzo Validator](https://github.com/jentic/jentic-arazzo-tools/tree/main/packages/jentic-arazzo-validator)** - A validator and linter for Arazzo Specification documents. It performs JSON Schema validation, semantic validation, and semantic linting.
- **[Redocly CLI](https://github.com/Redocly/redocly-cli)** - An all-in-one API documentation utility for working with OpenAPI, AsyncAPI, and Arazzo.
- **[Spectral](https://stoplight.io/spectral)** - Flexible OpenAPI/AsyncAPI/Arazzo linter for API governance and style guides.
- **[Speakeasy OpenAPI](https://github.com/speakeasy-api/openapi)** - OSS Go packages and CLI for validating, linting, upgrading, and graphing Arazzo 1.0 and 1.1 documents, including checking steps against their OpenAPI and AsyncAPI sources, and bootstrapping workflows from OpenAPI.
- **[@usearazzo/validator](https://usearazzo.com/docs/validator/)** - TypeScript/JavaScript validator and linter for Arazzo 1.0.0, 1.0.1, and 1.1.0 documents. Semantic validation, semantic linting, and opt-in JSON Schema validation, reported as LSP diagnostics.
- **[@usearazzo/cli](https://usearazzo.com/docs/cli/)** - Command-line interface to `@usearazzo/validator`: `validate` checks Arazzo documents from the terminal or CI, with JSON output and exit codes.
- **[dotnet-arazzo](https://apidescriptions.bielu.pl/articles/arazzo/cli.html)** - .NET CLI tool for validating, linting, and diffing Arazzo 1.0 and 1.1 documents.
- **[arazzo-maestro](https://arazzo-maestro.dev/)** - Lints Arazzo 1.0 and 1.1 documents: official JSON Schema, semantic rules, and cross-file checks against the referenced OpenAPI documents and local AsyncAPI 3.x documents.

### Parsers and Resolvers

- **[Arazzo Parser](https://github.com/jentic/jentic-arazzo-tools/tree/main/packages/jentic-arazzo-parser)** - TypeScript/JavaScript parser for Arazzo 1.0.0 and 1.0.1 documents.
- **[Arazzo Resolver](https://github.com/jentic/jentic-arazzo-tools/tree/main/packages/jentic-arazzo-resolver)** - TypeScript/JavaScript resolver and dereferencer for Arazzo and OpenAPI documents.
- **[Arazzo Runtime Expression](https://github.com/swaggerexpert/arazzo-runtime-expression)** - Arazzo Runtime Expressions parser, validator and extractor.
- **[Itarazzo](https://github.com/leidenheit/itarazzo-library)** - Library to parse, validate and execute an Arazzo specification.
- **[@usearazzo/parser](https://usearazzo.com/docs/parser/)** - TypeScript/JavaScript parser for Arazzo 1.0.0, 1.0.1, and 1.1.0 documents, runtime expressions, and criterion conditions, with source maps and a tolerant mode.
- **[Bielu.Arazzo.NET](https://apidescriptions.bielu.pl/articles/arazzo/overview.html)** - .NET object model, JSON/YAML reader and writer, and validator for Arazzo 1.0 and 1.1 documents.
- **[@usearazzo/resolver](https://usearazzo.com/docs/resolver/)** - TypeScript/JavaScript resolver for Arazzo and OpenAPI documents: bundle, dereference, or list every document the references reach.

### Workflow Execution and Testing

- **[arazzo-cli](https://strefethen.github.io/arazzo-cli/)** - Standalone Arazzo 1.0 workflow executor with runtime engine, debugger, and MCP server for AI agent integration.
- **[Arazzo Runner](https://github.com/jentic/arazzo-engine/tree/main/runner)** - A workflow execution engine that processes and executes API workflows defined in the Arazzo format and individual API calls defined in OpenAPI specifications.
- **[Respect CLI](https://redocly.com/respect-cli)** - A tool to run OpenAPI Arazzo workflows, identify gaps in schemas, status codes, and content types, and evaluate success criteria—all in one simple command
- **[Specmatic](https://specmatic.io/)** - Simplified Authoring, Generation, Mocking, and Testing of Arazzo Workflows.
- **[ezu](https://github.com/mpenet/ezu)** - A command line for any HTTP API that publishes an OpenAPI 3 description. Ezu also can also be used to validate and run workflows defined with Arazzo.
- **[@usearazzo/runner](https://usearazzo.com/docs/runner/)** - TypeScript/JavaScript runner for Arazzo 1.0.0, 1.0.1, and 1.1.0 workflows against OpenAPI 2.0, 3.0, and 3.1 APIs, with authentication per API and a typed event stream for tracing.
- **[@usearazzo/cli](https://usearazzo.com/docs/cli/)** - Command-line interface to `@usearazzo/runner`: `run-workflow` runs a workflow from the terminal or CI, with inputs as JSON, a server override per API, and JSON output and exit codes.
- **[arazzo-maestro](https://arazzo-maestro.dev/)** - Generates Hurl end-to-end tests and k6 load tests from Arazzo workflows, resolving each step against its OpenAPI source; runs the Hurl tests with an HTML report.

### Converters

- **[arazzo2openapi](https://frankkilcommins.github.io/arazzo2openapi)** - Convert Arazzo workflow documents into OpenAPI documents with intelligent type inference.
- **[pyarazzo](https://github.com/b-lab-io/pyarazzo)** - A CLI to transform Arazzo specification into some other formats (e.g., Markdown, PlantUML).

### Mocking

- **[Specmatic](https://specmatic.io/)** - Simplified Authoring, Generation, Mocking, and Testing of Arazzo Workflows.

For another comprehensive and up-to-date listing of Arazzo tooling, visit [openapi.tools](https://openapi.tools/?arazzo=true) and filter by Arazzo support.

Visit the [UseArazzo Ecosystem](https://usearazzo.com/ecosystem/) for Arazzo resources from across the community, in one place: the specification, tools, articles, videos, and examples in the wild.

## Learn more about Arazzo

Check out [The Arazzo Specification Explained](https://learn.openapis.org/arazzo/) section on [https://learn.openapis.org](https://learn.openapis.org/) - the official OpenAPI Initiative's learning website.

## See Arazzo in Action

If you just want to see it work, check out the [list of current examples](./examples/1.0.0/).

![alt Pet Adoption Workflow](./images/Arazzo-PetAdoption-Workflow.gif)

![alt Access Scope for an Arazzo Workflow](./images/Workflows-Access-Scope-for-Inputs-and-Outputs.png)

## Getting Involved

The OpenAPI Initiative encourages participation from individuals and companies alike. If you want to participate in the evolution of the Arazzo Specification, check out the channels below.

- [Bi-weekly Call](https://github.com/OAI/Arazzo-Specification/discussions/5) - Wednesdays at 09:00 AM PDT
- [Discussions](https://github.com/OAI/Arazzo-Specification/discussions) - Use the GitHub discussions to ask questions, provide opinions and engage with the group
- [Issues](https://github.com/OAI/Arazzo-Specification/issues) - Feel free to submit a Github issue with any question or comment about the working group
- Slack - if you have access to the OpenAPI slack workspace, then join the `arazzo` channel. If you do not have access, [you're welcome to join](https://communityinviter.com/apps/open-api/openapi)

## Licensing

See: License [Apache-2.0](https://github.com/OAI/Arazzo-Specification/blob/main/LICENSE)
