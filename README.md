# Awesome Jido [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated guide to **Jido V3** and **ReqLLM** for Elixir developers.

Use [Jidoka](#jidoka) to integrate agents into your Elixir application. [Jido V3](#official-jido-v3-sdk) provides the core framework for agents, actions, signals, and AI reasoning.
Use [ReqLLM](https://github.com/agentjido/req_llm) with Jido or on its own to call language models, stream responses, and use tools.

## Contents

- [Jidoka](#jidoka) - Agent runtime and integration
- [Official Jido V3 SDK](#official-jido-v3-sdk)
- [Community projects](#community-projects)
  - [Built with Jido and ReqLLM](#built-with-jido-and-reqllm)
  - [Built with Jido](#built-with-jido)
  - [Built with ReqLLM](#built-with-reqllm)
- [Related Awesome lists](#related-awesome-lists)
- [Contribute](#contribute)

## Jidoka

[Jidoka](https://github.com/agentjido/jidoka) is the main agent runtime and integration library for Jido. Use it to define agents and connect them to your application’s tools. Jidoka runs model and tool calls, checks tool arguments, and can pause for approval before a tool runs.

## Official Jido V3 SDK

These libraries support Jido V3 development. Each project has its own version number. Check its dependencies before you select a release.

| Project | Use it to |
| --- | --- |
| [Jido](https://github.com/agentjido/jido) | Build stateful agents and run workflows under OTP supervision. |
| [Jido Memory](https://github.com/agentjido/jido_memory) | Store and retrieve agent memories through a configurable provider. |
| [Ash Jido](https://github.com/agentjido/ash_jido) | Generate Jido actions from Ash resources at compile time. |
| [Jido Connect](https://github.com/agentjido/jido_connect) | Add connectors for external services to an application. |
| [Jido Harness](https://github.com/agentjido/jido_harness) | Run command-line coding agents through a common Elixir interface. |
| [Jido Realm](https://github.com/agentjido/jido_realm) | Give agents access to working files, execution environments, and previews. |
| [Jido Chat](https://github.com/agentjido/jido_chat) | Share message formats and content across chat platforms. |
| [Jido Studio](https://github.com/agentjido/jido_studio) | Inspect and debug agents in a Phoenix LiveView dashboard. |

## Community projects

These groups show which packages each project uses directly. Some projects use earlier versions of Jido. Check the project's dependencies for V3 compatibility.

### Built with Jido and ReqLLM

- [Loomkin](https://github.com/pass-agent/loomkin) - Coordinate teams of coding agents and keep a record of their decisions.
- [Vibe](https://github.com/elixir-vibe/vibe) - Run a local coding agent from a terminal or a LiveView console.
- [Wraft](https://github.com/wraft/wraft) - Create documents from templates and manage their review and approval.
- [ZAQ](https://github.com/www-zaq-ai/zaq) - Connect teams, agents, and shared knowledge in one workspace.

### Built with Jido

- [ExAutoresearch](https://github.com/chgeuer/ex_autoresearch) - Run experiments in which an agent designs, trains, and compares language models.
- [Synapse](https://github.com/nshkrdotcom/synapse) - Coordinate agents with signals and workflows, and retain an audit trail.

### Built with ReqLLM

- [Arcana](https://github.com/georgeguimaraes/arcana) - Index documents and retrieve relevant passages for a language model.
- [Legion](https://github.com/software-mansion/legion) - Run agents that write code to perform tasks inside an Elixir application.
- [Tribunal](https://github.com/georgeguimaraes/tribunal) - Test language model responses and measure their quality.

## Related Awesome lists

- [Awesome Elixir AI](https://github.com/agentjido/awesome-elixir-ai) - Explore the wider Elixir AI ecosystem.
- [Awesome Self-Hosted Elixir](https://github.com/agentjido/awesome-selfhosted-elixir) - Find Elixir applications you can host yourself.
- [Awesome Buildkite](https://github.com/mikehostetler/awesome-buildkite) - Find pipeline examples, plugins, and scripts for Buildkite.

## Contribute

Know a project that belongs here? [Suggest a project](https://github.com/agentjido/awesome-jido/issues/new) or open a pull request.
Include a link to the source that shows how the project uses Jido or ReqLLM.
See the [contribution guide](CONTRIBUTING.md) for examples.

## License

[MIT](LICENSE) covers this list. Each linked project has its own license.
