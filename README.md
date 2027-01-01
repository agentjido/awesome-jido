# Awesome Jido [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A guide to **Jido V3** and **ReqLLM** for Elixir developers. [Browse the project directory](#project-directory) or [explore code examples](#public-code-examples).

## Official Jido V3 SDK

Jido V3 includes actions, signals, and AI reasoning in the core package. Each project has its own version number. Check its dependencies before you select a release.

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

## Jidoka

[Jidoka](https://github.com/agentjido/jidoka) is the main agent runtime and integration library for Jido. Use it to define agents and connect them to your application’s tools. Jidoka runs model and tool calls, checks tool arguments, and can pause for approval before a tool runs.

## ReqLLM and LLMDB

- [ReqLLM](https://github.com/agentjido/req_llm) - Call language models, stream responses, and use tools with or without Jido.
- [LLMDB](https://github.com/agentjido/llmdb) - Look up model capabilities and provider metadata. Compare models in [LLMCatalog](https://llmcatalog.dev).

## Project directory

Browse projects by dependency. See the [source files](SOURCES.md) for details. Some projects use earlier versions of Jido.

- [Built with Jido and ReqLLM](#built-with-jido-and-reqllm) (45)
- [Built with Jido](#built-with-jido) (91)
- [Built with ReqLLM](#built-with-reqllm) (176)
- [Built with LLMDB](#built-with-llmdb) (7)
- [Integrations and examples](#integrations-and-examples) (12)
- [Public code examples](#public-code-examples) (16)
- [Hex packages](#hex-packages) (8)
- [Chat adapters](#chat-adapters) (8)
- [More from Agent Jido](#more-from-agent-jido) (26)
- [Earlier examples and integrations](#earlier-examples-and-integrations) (10)
- [Archived repositories](#archived-repositories) (33)
- [Related Awesome lists](#related-awesome-lists)
- [Contribute](#contribute)

### Built with Jido and ReqLLM

- [argonavis-labs/maraithon](https://github.com/argonavis-labs/maraithon) - An AI Chief of Staff built with Elixir, Phoenix, and OTP: sourced todos, daily briefs, and people context, with macOS and iOS clients.
- [biantaishabi2/gong](https://github.com/biantaishabi2/gong) - Coding agent framework built on Elixir and OTP.
- [CaesarDavid/kiroflow-note-extractor](https://github.com/CaesarDavid/kiroflow-note-extractor) - Phoenix demo that extracts notes from Telegram messages.
- [canada-ca/navigator](https://github.com/canada-ca/navigator) - Real-time, collaborative, threat modeling tool. / Un outil collaboratif de modélisation des menaces en temps réel.
- [cash-mckeeman/mimir](https://github.com/cash-mckeeman/mimir) - Embeddable routing oracle, pricing, and decision vocabulary for LLM workloads.
- [creatifcoding/gbg](https://github.com/creatifcoding/gbg) - Elixir agent code in the TMNL workspace.
- [cristianodabc/jido_class](https://github.com/cristianodabc/jido_class) - Story-driven Jido tutorial that builds an autonomous game studio one agent at a time.
- [dannote/live_render](https://github.com/dannote/live_render) - Server-driven generative UI for Phoenix LiveView.
- [dbhowmick/agentic-ui-poc](https://github.com/dbhowmick/agentic-ui-poc) - POC for integrating Meldui A2UI with Agent and Jido.
- [elixir-vibe/tilde](https://github.com/elixir-vibe/tilde) - Experimental semantic agent console for Elixir.
- [elixir-vibe/vibe](https://github.com/elixir-vibe/vibe) - Run a local coding agent from a terminal or a LiveView console.
- [ghuntley/slopdimension](https://github.com/ghuntley/slopdimension) - Anonymous real-time chat organized by topic.
- [heddlehq/integrations](https://github.com/heddlehq/integrations) - Connect Jido agents to Heddle workflows. The integration pins Jido 3.0.0-beta.3 and uses ReqLLM.
- [hfiguera/obscura_jido_example](https://github.com/hfiguera/obscura_jido_example) - Privacy-safe Jido support agent example using Obscura, Phoenix LiveView, and OpenAI.
- [jainnayan90/ad_butler](https://github.com/jainnayan90/ad_butler) - LiveView application for managing Meta ads.
- [johnwesonga/jido_phx](https://github.com/johnwesonga/jido_phx) - Phoenix LiveView example for Jido agents.
- [kitplummer/keiro](https://github.com/kitplummer/keiro) - CAO (Cooperative Autonomous Organization) engine built on Jido 2.0 — first instance operates LowEndInsight.
- [KoushikDasika/jido-sandbox](https://github.com/KoushikDasika/jido-sandbox) - Repo to do a spike on Jido Agentic Framework.
- [l3wi/jido_simplemem](https://github.com/l3wi/jido_simplemem) - An implementation of Simplemem core for Jido.
- [ldangelo/foreman](https://github.com/ldangelo/foreman) - Multi-agent coding orchestrator built on OpenClaw + Beads.
- [liteskill-ai/liteskill-oss](https://github.com/liteskill-ai/liteskill-oss) - LiteSkill AI Platform Community Edition.
- [liteskill-io/liteskill](https://github.com/liteskill-io/liteskill) - LiteSkill Desktop Application Community Edition.
- [lostbean/agent_obs](https://github.com/lostbean/agent_obs) - An Elixir library for LLM agent observability.
- [lostbean/jido_composer](https://github.com/lostbean/jido_composer) - Composable multi-agent workflows and LLM orchestrators with human-in-the-loop, checkpointing, and OpenTelemetry observability.
- [maco144/aaasp-ex](https://github.com/maco144/aaasp-ex) - Elixir/Jido based Agents as a Service Platform.
- [mattneel/oh_my_jido](https://github.com/mattneel/oh_my_jido) - An embeddable, host-controlled coding-agent library on Jido and OTP.
- [nanassound/mnft](https://github.com/nanassound/mnft) - Text-to-CAD tools in Elixir with build123d, OpenSCAD, replicad, and smlibpy.
- [necromantic-piedmont947/jido_claw](https://github.com/necromantic-piedmont947/jido_claw) - Personal assistant built on Jido.
- [nxy7/viban](https://github.com/nxy7/viban) - Vibe Kanban inspired application based on different tech stack.
- [pass-agent/loomkin](https://github.com/pass-agent/loomkin) - Coordinate coding agents and keep a record of their decisions.
- [pcharbon70/jido_code](https://github.com/pcharbon70/jido_code) - An agentic coding platform based on Jido.
- [pcharbon70/jidoka](https://github.com/pcharbon70/jidoka) - An agentic coding library for Elixir.
- [robertguss/arvo-harness](https://github.com/robertguss/arvo-harness) - Elixir/BEAM coding-agent harness.
- [robertguss/coding-agent-harness](https://github.com/robertguss/coding-agent-harness) - Terminal coding agent built on the BEAM.
- [robertohluna/jido_claw](https://github.com/robertohluna/jido_claw) - Personal assistant built on Jido.
- [SaachiKaup/jido_trials](https://github.com/SaachiKaup/jido_trials) - Counter agent with an increment action.
- [solofberlin/hivemind](https://github.com/solofberlin/hivemind) - Agent orchestration on the BEAM — Elixir/OTP framework for living AI agents.
- [TechFoundersMX/jido_codemode](https://github.com/TechFoundersMX/jido_codemode) - Showcase of codemode implemented in elixir with lua and jido.
- [trust-arbor/arbor](https://github.com/trust-arbor/arbor) - Distributed infrastructure for AI agents.
- [VMinB12/murmur](https://github.com/VMinB12/murmur) - Multi-agents built with Elixir and Jido.
- [voshawn/circle_story](https://github.com/voshawn/circle_story) - Circle Storybooks.
- [wir-drei-digital/magus](https://github.com/wir-drei-digital/magus) - Self-hosted AI chat platform.
- [wraft/wraft](https://github.com/wraft/wraft) - Create documents from templates and manage reviews and approvals.
- [www-zaq-ai/zaq](https://github.com/www-zaq-ai/zaq) - Connect teams, agents, and shared knowledge in one workspace.
- [youfun/Cortex](https://github.com/youfun/Cortex) - Personal agent workspace that uses signals.

### Built with Jido

- [acoyfellow/edit](https://github.com/acoyfellow/edit) - A small, approval-first Pi tool for safe, checked code changes.
- [acoyfellow/jido-cartographer](https://github.com/acoyfellow/jido-cartographer) - Map public GitHub repositories with one Jido agent per source file on the BEAM.
- [agentjido/skills](https://github.com/agentjido/skills) - Evaluate coding agent skills with Jido Harness in the Dojo and evaluation tools.
- [agoodway/goodbase](https://github.com/agoodway/goodbase) - Start a Phoenix application with team accounts and background jobs. Uses Jido Signal and tests with Jido Action.
- [agoodway/goodwizard](https://github.com/agoodway/goodwizard) - Clone of nanoclaw in Elixir.
- [appunite/au-llm-chat](https://github.com/appunite/au-llm-chat) - Companion repository for - Integrating Generative AI into Elixir-based applications by using the Jido agentic framework.
- [AshGhannam/api-integration-bots](https://github.com/AshGhannam/api-integration-bots) - Autonomous API Integration Bot Platform built with Elixir, Phoenix, Ash Framework, and Jido agents.
- [barnabasJ/jido_workflow](https://github.com/barnabasJ/jido_workflow) - A dynamic directed graph system for your Jido agent.
- [beam-bots/bb_jido](https://github.com/beam-bots/bb_jido) - Autonomous agents for Beam Bots with Jido.
- [beltranaceves/psc-elixir](https://github.com/beltranaceves/psc-elixir) - Phoenix application with an agent and a shared canvas.
- [bglusman/wardwright](https://github.com/bglusman/wardwright) - Governed Model Gateway & Agentic Recording/Debugging Platform.
- [bleuropa/pass-port](https://github.com/bleuropa/pass-port) - Connect coding agents through a shared protocol.
- [boxxxie/openui_tui](https://github.com/boxxxie/openui_tui) - Conversational Terminal UI Studio, Jido agentic builder, and 1Hz live telemetry engine for Elixir powered by OpenUILang.
- [chgeuer/copilot_lv](https://github.com/chgeuer/copilot_lv) - LiveView dashboard for GitHub Copilot sessions.
- [chgeuer/ex_autoresearch](https://github.com/chgeuer/ex_autoresearch) - Run experiments in which an agent designs, trains, and compares language models.
- [chgeuer/jido_ghcopilot](https://github.com/chgeuer/jido_ghcopilot) - GitHub Copilot CLI adapter for Jido Harness.
- [chgeuer/jido_pi](https://github.com/chgeuer/jido_pi) - Pi coding agent adapter for Jido Harness.
- [chgeuer/jido_symphony](https://github.com/chgeuer/jido_symphony) - Coordinate multiple agents with Jido.
- [chops/dispersed_pets](https://github.com/chops/dispersed_pets) - Virtual pet built with Phoenix LiveView.
- [chops/elixir-phoenix](https://github.com/chops/elixir-phoenix) - Guided learning for building with Elixir and Phoenix.
- [chops/sdr_agent](https://github.com/chops/sdr_agent) - Audit-first SDR agent: Jido decides, Ash governs, Oban executes, Postgres remembers, OTP keeps it alive, Phoenix lets humans operate it.
- [chrislema/agent-demo-v2](https://github.com/chrislema/agent-demo-v2) - Interview Studio agent demonstration.
- [chrislema/agentdemo](https://github.com/chrislema/agentdemo) - Coordinate agents in an interview simulation.
- [CodingGirlsClub/cgc_2046](https://github.com/CodingGirlsClub/cgc_2046) - Collaboration platform for Coding Girls Club.
- [colinstark/jido-test](https://github.com/colinstark/jido-test) - Phoenix example with chat, tickets, and agent tools.
- [conroywhitney/IExReAct](https://github.com/conroywhitney/IExReAct) - Interactive Elixir (Terminal) Reason/Act AI Agent.
- [cristianodabc/gloam](https://github.com/cristianodabc/gloam) - Agentic game server for living worlds, built with Jido.
- [danrday/jido_poc](https://github.com/danrday/jido_poc) - Project to learn the Jido framework.
- [djcarpe/jido_swarm](https://github.com/djcarpe/jido_swarm) - Run a variable number of Jido agents as a swarm.
- [dl-alexandre/casein](https://github.com/dl-alexandre/casein) - Manage agent sessions, annotations, and alerts in a shared workspace.
- [dl-alexandre/jido_orchestrator](https://github.com/dl-alexandre/jido_orchestrator) - Agent-facing TUI and orchestrator for durable SSH/tmux-backed work sessions.
- [eduardperreca/undoc](https://github.com/eduardperreca/undoc) - Convert PDFs, office files, and HTML to Markdown with optional Jido actions.
- [elimydlarz/jido_gralkor](https://github.com/elimydlarz/jido_gralkor) - Jido plugin and actions that adapt the Gralkor memory server into a Jido agent.
- [EvanOman/hello-jido](https://github.com/EvanOman/hello-jido) - Research agent built with Jido.
- [Event-Horizon-Stories/helios_fleet](https://github.com/Event-Horizon-Stories/helios_fleet) - A Jido tutorial series about autonomous deep-space probes, relay skiffs, and command hulls pushing into the dark under light-lag.
- [flmngco/jido_hetzner](https://github.com/flmngco/jido_hetzner) - Hetzner Cloud provider for Jido Shell.
- [goviedodev/scraping-laboral](https://github.com/goviedodev/scraping-laboral) - Buscador laboral, Elixir Jido - Jido AI.
- [hfiguera/parlora](https://github.com/hfiguera/parlora) - An Elixir framework for building real-time voice AI agents.
- [jittoshi/nomnom_jido_agent](https://github.com/jittoshi/nomnom_jido_agent) - Trading agents built with Jido.
- [jluzny/hag_ex](https://github.com/jluzny/hag_ex) - Modern HVAC Control System - Intelligent Home Assistant integration using Elixir OTP with autonomous agents and event-driven architecture.
- [jmanhype/jido-conductor](https://github.com/jmanhype/jido-conductor) - Desktop application for managing and orchestrating JIDO autonomous agents with a Conductor-style UI.
- [joestein/ethos](https://github.com/joestein/ethos) - Elixir application with agents, accounts, and badges.
- [joestein/mlb-agent-fan](https://github.com/joestein/mlb-agent-fan) - Baseball analysis for daily home run predictions.
- [johnwesonga/judgejudy](https://github.com/johnwesonga/judgejudy) - Sort email and generate replies.
- [jorgeguberte/phial](https://github.com/jorgeguberte/phial) - Agentic lab using Elixir and Jido.
- [layeddie/ai-rules](https://github.com/layeddie/ai-rules) - Development rules for AI coding agents on the BEAM.
- [lexlapax/allbert-assist](https://github.com/lexlapax/allbert-assist) - Allbert Assist is a local-first assistant runtime for long-running personal work built in elixir/otp, jido agents etc.
- [mattneel/elixos](https://github.com/mattneel/elixos) - The Elixir operating system.
- [mjason/long](https://github.com/mjason/long) - Standalone agent runtime with a chat interface.
- [Munksgaard/jido_storage_ecto](https://github.com/Munksgaard/jido_storage_ecto) - PostgreSQL storage adapter for Jido.
- [NakamaDevs/koba-legacy](https://github.com/NakamaDevs/koba-legacy) - Track software delivery tickets and supporting evidence with Jido 3.0.0-beta.3 and Jido Studio.
- [North-Shore-AI/nsai_llm](https://github.com/North-Shore-AI/nsai_llm) - Shared language model actions for NSAI runtimes.
- [nshkrdotcom/app_kit](https://github.com/nshkrdotcom/app_kit) - Shared libraries for the nshkr platform.
- [nshkrdotcom/citadel](https://github.com/nshkrdotcom/citadel) - The command and control layer for the AI-powered enterprise.
- [nshkrdotcom/flowstone](https://github.com/nshkrdotcom/flowstone) - Data orchestration with OTP supervision.
- [nshkrdotcom/HackTUI-Hermes-Jido](https://github.com/nshkrdotcom/HackTUI-Hermes-Jido) - HackTUI is a terminal-first purple-team AI powered security operations platform built in Elixir on the BEAM.
- [nshkrdotcom/jido_hive](https://github.com/nshkrdotcom/jido_hive) - Phoenix server and Elixir client for coordinating agents.
- [nshkrdotcom/stack_lab](https://github.com/nshkrdotcom/stack_lab) - Local environment for testing distributed applications.
- [nshkrdotcom/synapse](https://github.com/nshkrdotcom/synapse) - Coordinate agents with signals and workflows, and retain an audit trail.
- [nshkrdotcom/synapse_ai](https://github.com/nshkrdotcom/synapse_ai) - Synapse integration for altar_ai - SDK-backed LLM providers for multi-agent workflows with automatic fallback, signal handlers, and workflow actions.
- [osintowl/sprouts_data](https://github.com/osintowl/sprouts_data) - Access the SproutsData API from agents through optional Jido actions.
- [pcharbon70-leco/rubber-duck](https://github.com/pcharbon70-leco/rubber-duck) - An agentic coding assistant written in Elixir.
- [pcharbon70/ash_game_server](https://github.com/pcharbon70/ash_game_server) - A gaming server for the Ash framework implementing the ECS design as a declarative DSL.
- [pcharbon70/jido_ants](https://github.com/pcharbon70/jido_ants) - An self-learning colony of ants (a.k.a. agents) working together to gather nutrients.
- [pcharbon70/jido_code_server](https://github.com/pcharbon70/jido_code_server) - A coding assistance server for the jido ecosystem.
- [pcharbon70/jido_conversation](https://github.com/pcharbon70/jido_conversation) - A representation of an LLM conversation as event streaming.
- [pcharbon70/jido_skillset](https://github.com/pcharbon70/jido_skillset) - A deep graph of interrelated skills for LLM consumption.
- [pcharbon70/live_ui](https://github.com/pcharbon70/live_ui) - A liveview implementation of the unified-ui framework.
- [pcharbon70/rubber-duck](https://github.com/pcharbon70/rubber-duck) - A concurrent, fault-tolerant and pluggable AI coding assistant in Elixir.
- [pcharbon70/rubber_duck](https://github.com/pcharbon70/rubber_duck) - A concurrent, fault-tolerant and pluggable AI coding assistant in Elixir.
- [pcharbon70/unified-ui](https://github.com/pcharbon70/unified-ui) - A user interface DSL for the elixir-ui suite of front-end applications.
- [phonnz/fullstack](https://github.com/phonnz/fullstack) - Erlang OTP / Elixir / Nerves fast real implementations.
- [reification-labs/iex-claw](https://github.com/reification-labs/iex-claw) - Agent framework for interactive Elixir sessions.
- [rndubs/jido-hpc](https://github.com/rndubs/jido-hpc) - Jido agents and Slurm tasks for computing clusters.
- [Rodeoclash/doc-test](https://github.com/Rodeoclash/doc-test) - Backend example with a Jido dependency.
- [rodesousa/elixness](https://github.com/rodesousa/elixness) - Translate Elixir module documentation.
- [rzcastilho/autonomous](https://github.com/rzcastilho/autonomous) - Run a development workflow from written specifications through implementation with Jido Harness.
- [sara-dev12/jido](https://github.com/sara-dev12/jido) - Mirror of agentjido/jido.
- [solum-org/solum](https://github.com/solum-org/solum) - Autonomous agents on the BEAM.
- [squillo/aph-jido](https://github.com/squillo/aph-jido) - Experimental notarization plugin for Jido.
- [SusuLabs/jido_watch](https://github.com/SusuLabs/jido_watch) - Behaviour and Jido plugin that turns a Jido agent into a viewer.
- [The-Metagraph/ash_ui](https://github.com/The-Metagraph/ash_ui) - An Ash extension for declaring a multi-platform user interface.
- [The-Metagraph/unified_ui](https://github.com/The-Metagraph/unified_ui) - A unified declarative user interface for livewiew, web, desktop and terminal applictions.
- [TMDLRG/JidoBuilder](https://github.com/TMDLRG/JidoBuilder) - Visual console for building and configuring agents.
- [treere/jtre](https://github.com/treere/jtre) - Multi-agent chat application built with Phoenix and Jido.
- [treetopdevs/jido_coordinator](https://github.com/treetopdevs/jido_coordinator) - Multi-agent coordination primitives for Jido.
- [vicyap/theseus](https://github.com/vicyap/theseus) - Software development experiment with AI-generated code.
- [WeiYiAcc/jido-service](https://github.com/WeiYiAcc/jido-service) - Serve conversations over HTTP and MCP with Jido 3.0.0-beta.3, Jido Memory, Ash Jido, and Jido Harness.
- [www-zaq-ai/jido_chat_mattermost](https://github.com/www-zaq-ai/jido_chat_mattermost) - Connect Jido Chat agents to Mattermost bots.
- [youfun/jido_code](https://github.com/youfun/jido_code) - A Jido agentic coding assistant (TUI).
- [youfun/jido_droid](https://github.com/youfun/jido_droid) - Run the Factory Droid CLI through a Jido Harness adapter.

### Built with ReqLLM

- [4bakker/req_llm_chain](https://github.com/4bakker/req_llm_chain) - Build conversations with ReqLLM.
- [acramatte/zaimu-tomo](https://github.com/acramatte/zaimu-tomo) - AI-assisted bookkeeping.
- [AdwayKasture/karn](https://github.com/AdwayKasture/karn) - Karn is an AI assistant which runs in your IEx allowing you to inspect and understand your code base.
- [AdwayKasture/urza](https://github.com/AdwayKasture/urza) - Coordinate agents across distributed systems.
- [agoodway/perplexed](https://github.com/agoodway/perplexed) - A small Perplexity-style web search, scrape and answer toolkit for Elixir.
- [agoodway/pgflow](https://github.com/agoodway/pgflow) - Workflows, jobs and cron in Elixir and Postgres powered by PGMQ.
- [akorda-software/exagent](https://github.com/akorda-software/exagent) - An agent framework for Elixir: structured output, tool-calling and streaming, powered by the BEAM.
- [alejolcc/rescutex](https://github.com/alejolcc/rescutex) - Phoenix application for pets with AI and cloud storage features.
- [Alergeek-Ventures/firmowid](https://github.com/Alergeek-Ventures/firmowid) - Open-source system for Polish businesses: KSeF e-invoicing, automatic bank transaction matching, and time tracking.
- [alexdesousa/planck](https://github.com/alexdesousa/planck) - OTP-native multi-agentic system libraries and assistant. One goal, many experts.
- [alvarogirona/lidl-chef](https://github.com/alvarogirona/lidl-chef) - Search a recipe collection with embeddings and local language models.
- [amanjyotib45/lemieux](https://github.com/amanjyotib45/lemieux) - Terminal coding agent and Elixir library.
- [andr-ec/ash_req_llm](https://github.com/andr-ec/ash_req_llm) - Chat application with Ash and persistent agent state.
- [andreasronge/ptc_runner](https://github.com/andreasronge/ptc_runner) - Run programmable workflows with language models.
- [arvindpunk/siri](https://github.com/arvindpunk/siri) - Process channel messages with a language model.
- [ash-project/ash_ai](https://github.com/ash-project/ash_ai) - Structured outputs, vectorization and tool calling for your Ash application.
- [balungpisah/elzoo](https://github.com/balungpisah/elzoo) - Composable Cure pieces and Elixir integrations, with explicit contracts and practical evidence.
- [barnabasJ/aikido](https://github.com/barnabasJ/aikido) - Agent systems built with Ash resources, Spark DSLs, and a durable OTP runtime.
- [beamlens/beamlens](https://github.com/beamlens/beamlens) - Adaptive runtime intelligence for the BEAM.
- [BinaryMuse/athanor](https://github.com/BinaryMuse/athanor) - Experiment harness on the BEAM; written for AI research, flexible enough for any systematic experimentation.
- [Bluetab/td-ai](https://github.com/Bluetab/td-ai) - Text completion and embedding services.
- [bluzky/asistant-demo](https://github.com/bluzky/asistant-demo) - LiveView demo for read-only queries about orders.
- [boxxxie/jev_dsl](https://github.com/boxxxie/jev_dsl) - Define evaluation contracts and cache results from ReqLLM evaluations.
- [bradleygolden/ash_agent](https://github.com/bradleygolden/ash_agent) - Build agents with Ash resources.
- [bradleygolden/ash_agent_tools](https://github.com/bradleygolden/ash_agent_tools) - Add tool calling to AshAgent.
- [bradleygolden/puck](https://github.com/bradleygolden/puck) - AI Agent primitives for Elixir.
- [bradleygolden/strider](https://github.com/bradleygolden/strider) - Elixir framework for agent loops.
- [brainlid/langchain](https://github.com/brainlid/langchain) - Elixir implementation of a LangChain style framework that lets Elixir projects integrate with and leverage LLMs.
- [brandocms/brando](https://github.com/brandocms/brando) - A CMS of sorts.
- [c2bw/xeba](https://github.com/c2bw/xeba) - Self-hosted Telegram AI companion with conversation memory and autonomous messaging.
- [cash-mckeeman/req_managed_agents](https://github.com/cash-mckeeman/req_managed_agents) - Elixir client for Managed Agents — Provider runs the loop, your tools run locally. Currently targeting Claude Managed Agents and Bedrock Agent Core.
- [chaba-dev/kodo](https://github.com/chaba-dev/kodo) - Coding agent.
- [chanphiromsok/ex](https://github.com/chanphiromsok/ex) - Phoenix application with an Ash JSON API and a ReqLLM dependency.
- [cleaver/open_dev_coach_ex](https://github.com/cleaver/open_dev_coach_ex) - A developer helper AI agent application.
- [cocoa-xu/phx.page](https://github.com/cocoa-xu/phx.page) - Run Elixir and Phoenix LiveView in a browser with an integrated development environment.
- [Code-My-Spec/market_my_spec](https://github.com/Code-My-Spec/market_my_spec) - Marketing strategy plugin for Claude Code.
- [codyjroberts/legion](https://github.com/codyjroberts/legion) - Experimental agent that generates and runs Elixir code without a sandbox.
- [cristianodabc/aludel](https://github.com/cristianodabc/aludel) - Phoenix-native LLM evaluation, prompt testing, model comparison, red teaming, and observability for Elixir.
- [cristianodabc/dialekt](https://github.com/cristianodabc/dialekt) - AI language tutor with CEFR enforcement, formal/informal register, and native-phonetic transliteration.
- [dannote/phoenix_streamdown](https://github.com/dannote/phoenix_streamdown) - Streaming markdown renderer for Phoenix LiveView, optimized for LLM output.
- [datasektionen/tiki](https://github.com/datasektionen/tiki) - An event management platform with ticket sales.
- [davemccrea/edenflowers_store](https://github.com/davemccrea/edenflowers_store) - Online flower store.
- [deepfates/cantrip](https://github.com/deepfates/cantrip) - the extensible, customizable, self-documenting, real-time multi-agent computing environment.
- [deepfates/imp](https://github.com/deepfates/imp) - declarative self-improving language-model programs for Elixir 😇.
- [dvadell/branched_llm](https://github.com/dvadell/branched_llm) - Create branches in ReqLLM conversations.
- [edlontech/dsxir](https://github.com/edlontech/dsxir) - Build and optimize language model programs in Elixir with an optional ReqLLM adapter.
- [edlontech/lextract](https://github.com/edlontech/lextract) - LLM-powered text extraction library for Elixir.
- [edlontech/mnemosyne](https://github.com/edlontech/mnemosyne) - An Agentic memory library written in Elixir.
- [eiger-code/ex-accentone](https://github.com/eiger-code/ex-accentone) - Extract a color palette from an image with an LLM vision model — in the cloud or on your own machine.
- [elimydlarz/gralkor](https://github.com/elimydlarz/gralkor) - OpenClaw plugin that gives your agents great long-term, temporally-aware memory.
- [elixir-lotus/lotus](https://github.com/elixir-lotus/lotus) - Embeddable business intelligence engine for Elixir — SQL editor, dashboards, charts, and AI query generation that mount directly in your Phoenix app.
- [elixir-lotus/lotus_web](https://github.com/elixir-lotus/lotus_web) - LiveView-powered BI interface for Phoenix — SQL editor, dashboards, charts, and AI query assistant. No separate deployment needed.
- [elixir-vibe/llm_proxy](https://github.com/elixir-vibe/llm_proxy) - Self-hosted, Elixir-native alternative to LiteLLM: one API for multi-provider routing, fallbacks, budgets, keys, and observability.
- [elixir-vibe/pi-elixir](https://github.com/elixir-vibe/pi-elixir) - BEAM runtime tools for pi — connects to the running Elixir app via Tidewave.
- [emanoelims/acervo](https://github.com/emanoelims/acervo) - Organize, search, and analyze library collections in Phoenix.
- [flirtual/flirtual](https://github.com/flirtual/flirtual) - The first VR dating app.
- [FoundryStack/foundry](https://github.com/FoundryStack/foundry) - Foundry is the governed development environment for complex domain platforms.
- [fredguth/kino_promptbuddy](https://github.com/fredguth/kino_promptbuddy) - Livebook smart cell for pair programming with language models.
- [frontman-ai/frontman](https://github.com/frontman-ai/frontman) - The AI agent that lives in your framework/browser.
- [Func-Main/earflips-trainer](https://github.com/Func-Main/earflips-trainer) - Phoenix backend for authoring EarFlips personalities.
- [galaddirie/fizz](https://github.com/galaddirie/fizz) - Phoenix application with workflows and integrations.
- [gautema/pgpeek](https://github.com/gautema/pgpeek) - Self-hosted dashboard for PostgreSQL performance.
- [GenericJam/rho](https://github.com/GenericJam/rho) - An agent core for Elixir apps: pi-agent-core's loop, omp/pi sessions, compaction, tools and model sign-in on req_llm.
- [georgeguimaraes/arcana](https://github.com/georgeguimaraes/arcana) - Index documents and retrieve relevant passages for a language model.
- [georgeguimaraes/arcana-adept](https://github.com/georgeguimaraes/arcana-adept) - Example Phoenix app demonstrating Arcana RAG toolkit.
- [georgeguimaraes/tribunal](https://github.com/georgeguimaraes/tribunal) - Test language model responses and measure their quality.
- [georgeguimaraes/tribunal-juror](https://github.com/georgeguimaraes/tribunal-juror) - Phoenix LiveView showcase for the tribunal LLM evaluation library.
- [GES233/PurpleChonkyWhale](https://github.com/GES233/PurpleChonkyWhale) - Agent harness and example applications.
- [getminga/minga](https://github.com/getminga/minga) - A programmable workbench where text is the interface. Native macOS and terminal editor on the Erlang VM for code and parallel AI agents.
- [gilbertwong96/tool_call](https://github.com/gilbertwong96/tool_call) - Generate tool schemas from Elixir specifications and documentation. The benchmark uses ReqLLM.
- [glific/glific](https://github.com/glific/glific) - The Main application that provides the core interface via the glific APIs.
- [glossia/glossia](https://github.com/glossia/glossia) - Open-source language OS for continuous localization.
- [gofenix/nex-agent](https://github.com/gofenix/nex-agent) - Your own self-evolving AI agent powered by Elixir/OTP.
- [guttenbergovitz/ravner](https://github.com/guttenbergovitz/ravner) - Monitor domains, applications, and repositories for operational and security issues.
- [hattoriai/tayori](https://github.com/hattoriai/tayori) - Publish product updates in Phoenix applications.
- [hawkyre/agentix](https://github.com/hawkyre/agentix) - Build agent systems with LiveView.
- [heddlehq/Heddle](https://github.com/heddlehq/Heddle) - High-performance workflow platform for real-time data orchestration. Scalable by design, fault-tolerant by nature, and built for complex business logic.
- [hellcoderz/coding_agent_ex](https://github.com/hellcoderz/coding_agent_ex) - Library for building a coding agent harness.
- [herissondev/herisson.dev](https://github.com/herissondev/herisson.dev) - Mon portfolio / blog !.
- [houllette/lemieux](https://github.com/houllette/lemieux) - Terminal coding agent and Elixir library.
- [houllette/lemieux_systemone_compaction](https://github.com/houllette/lemieux_systemone_compaction) - Reduce the cost of model context for the Lemieux coding agent.
- [Ixway-Labs/ixway](https://github.com/Ixway-Labs/ixway) - Track model requests, costs, and policies through a shared AI gateway.
- [jasondoggart/jasondoggart](https://github.com/jasondoggart/jasondoggart) - Archive and organize source material.
- [jfranciscosousa/atlas](https://github.com/jfranciscosousa/atlas) - Elixir API in a multi-application repository.
- [Jindequan/AIBrain](https://github.com/Jindequan/AIBrain) - An ai agent for you, built with elixir.
- [Jindequan/Me](https://github.com/Jindequan/Me) - Local agent harness with session management.
- [jmanhype/cybernetic-amcp](https://github.com/jmanhype/cybernetic-amcp) - Cybernetic aMCP distributed AI coordination framework with VSM, AMQP, and CRDT support.
- [jmanhype/req_llm_gateway](https://github.com/jmanhype/req_llm_gateway) - OpenAI-compatible LLM proxy with telemetry and multi-provider routing.
- [joelhooks/koko](https://github.com/joelhooks/koko) - Elixir agent that lives alongside joelclaw. Listens, learns, does work.
- [josefrichter/townsquare-crowd](https://github.com/josefrichter/townsquare-crowd) - Simulate a town square with autonomous agents.
- [kuwa72/smap](https://github.com/kuwa72/smap) - Experiment with agents that modify their own code on the BEAM.
- [lawik/epix](https://github.com/lawik/epix) - Experimental harnessing.
- [lexlapax/loopex](https://github.com/lexlapax/loopex) - Durable coding-agent loops, built on the BEAM/ elixir.
- [lostbean/req_cassette](https://github.com/lostbean/req_cassette) - VCR-style record-and-replay library for Req HTTP client.
- [lukegalea/ash-coding-harness](https://github.com/lukegalea/ash-coding-harness) - Run a coding agent with a budget and human approval for each task.
- [lukegalea/ash_agent](https://github.com/lukegalea/ash_agent) - Build agents with Ash resources.
- [lukegalea/ash_enterprise](https://github.com/lukegalea/ash_enterprise) - A reference Ash/Phoenix enterprise application template.
- [lukegalea/ash_judgments](https://github.com/lukegalea/ash_judgments) - Ask a model a declared, typed question, record the answer with its provenance, and let a decision table or a person decide what it counts for.
- [lukegalea/clinic-demo](https://github.com/lukegalea/clinic-demo) - Veterinary clinic example with Phoenix and Ash.
- [magebase-dev/adcreate](https://github.com/magebase-dev/adcreate) - Phoenix starter for an automated content platform.
- [mateusdiasc137/smell_lab](https://github.com/mateusdiasc137/smell_lab) - Analyze and refactor code with language models.
- [metehan/exterm_ai](https://github.com/metehan/exterm_ai) - Web terminal with an AI assistant.
- [mikalv/pi-extensions](https://github.com/mikalv/pi-extensions) - Extensions for the Pi coding agent.
- [mithereal/ai_drudge](https://github.com/mithereal/ai_drudge) - Collect and process headlines from RSS feeds.
- [moss-piglet/MOSSLET](https://github.com/moss-piglet/MOSSLET) - Privacy-first social platform with a personal journal — zero-knowledge post-quantum hybrid encrypted (ML-KEM-1024), simple, secure, yours.
- [mpurdon/gitf](https://github.com/mpurdon/gitf) - GiTF — Ghost in the Factory, a multi-agent orchestration system for AI coding assistants.
- [mxgrn/lazyparrot](https://github.com/mxgrn/lazyparrot) - Flash-cards with smart repetition in Telegram.
- [mxgrn/octomocto](https://github.com/mxgrn/octomocto) - Phoenix application with accounts and achievements.
- [mxgrn/understudy](https://github.com/mxgrn/understudy) - A Gettext backend that translates missing messages with an LLM and caches the result.
- [nessamurmur/grow_assist](https://github.com/nessamurmur/grow_assist) - Experiment with LangChain and ReqLLM in an Elixir prototype.
- [nornscode/norns-sdk-elixir](https://github.com/nornscode/norns-sdk-elixir) - Norns SDK for Elixir.
- [nshkrdotcom/gepa_ex](https://github.com/nshkrdotcom/gepa_ex) - Optimize model prompts with evolutionary search.
- [nshkrdotcom/req_llm_zai](https://github.com/nshkrdotcom/req_llm_zai) - Use Z.AI GLM models with ReqLLM.
- [nyo16/caliper](https://github.com/nyo16/caliper) - Collect BEAM metrics with optional support for ReqLLM telemetry.
- [obutuz/swarmshield](https://github.com/obutuz/swarmshield) - Firewall for AI agents.
- [OtaviOuu/busca_estagio_ash](https://github.com/OtaviOuu/busca_estagio_ash) - monitora vagas de estágio em sites de universitários (USP EESC, USP ICMC, USP FEARP, UFMG ICEX, ...).
- [OtaviOuu/so2_float](https://github.com/OtaviOuu/so2_float) - historical price analysis platform for SO2 skins.
- [parlant/harness](https://github.com/parlant/harness) - Run a local coding agent from a terminal or browser with an Elixir daemon.
- [pawel-dubiel/AgentMachine](https://github.com/pawel-dubiel/AgentMachine) - Elixir agent runtime for building controlled AI workflows with scoped tools, explicit permissions, MCP support, and auditable execution.
- [pluralsh/console](https://github.com/pluralsh/console) - Plural's All-In-One Control Plane for Kubernetes Management.
- [pluralsh/plural](https://github.com/pluralsh/plural) - Manage Kubernetes deployments. The project pins a fork of ReqLLM.
- [pxp9/try_nerves](https://github.com/pxp9/try_nerves) - a repo for trying nerves.
- [ragentic-io/manifests](https://github.com/ragentic-io/manifests) - Browse a Git catalog of developer platforms, model providers, agents, and teams.
- [regents-ai/ash-template](https://github.com/regents-ai/ash-template) - The Regent product template: design system, codebase structure and agent skills every Regent site derives from.
- [rellen/rescord](https://github.com/rellen/rescord) - Keep records of animals, care, and staff activity at a rescue or shelter.
- [reposit-bot/reposit](https://github.com/reposit-bot/reposit) - A knowledge-sharing platform where AI agents can contribute solutions, search for similar problems, and improve collectively through voting.
- [RESTAR-inc/brainless](https://github.com/RESTAR-inc/brainless) - Query a media library with retrieval-augmented generation.
- [robertluiz/ElixirClaw](https://github.com/robertluiz/ElixirClaw) - Agent runtime for Elixir applications.
- [rodesousa/roda](https://github.com/rodesousa/roda) - Manage conversations, audio processing, and prompts in an Elixir application.
- [rodesousa/scrollcards](https://github.com/rodesousa/scrollcards) - Build a personal scrolling feed from selected articles, links, and RSS feeds.
- [RoyalMist/mam-code](https://github.com/RoyalMist/mam-code) - Phoenix coding application with Ash authentication and ReqLLM.
- [ruaylabs/melocoton](https://github.com/ruaylabs/melocoton) - Simple database client.
- [sagents-ai/sagents](https://github.com/sagents-ai/sagents) - Interactive agents with OTP supervision and middleware.
- [samrat/octoroom](https://github.com/samrat/octoroom) - Add voice and video to Phoenix apps. The agents package uses ReqLLM.
- [schemeway/llm-app](https://github.com/schemeway/llm-app) - Agent library with message history, Bedrock, and Ollama support.
- [ScriptKittyOS/Trinity](https://github.com/ScriptKittyOS/Trinity) - Personal assistant with local memory.
- [seanchatmangpt/ash_a2a](https://github.com/seanchatmangpt/ash_a2a) - A2A Protocol for the Ash Framework.
- [shelvick/quoracle](https://github.com/shelvick/quoracle) - Recursive agent orchestration with multi-LLM consensus.
- [simedw/langseed](https://github.com/simedw/langseed) - Learn vocabulary through definitions that use familiar words.
- [SinAnima/architecture_generator](https://github.com/SinAnima/architecture_generator) - An Architecture Plan Generator Services.
- [singh-sabha/www](https://github.com/singh-sabha/www) - Website and event calendar for Gurdwara Singh Sabha of Victoria.
- [software-mansion/legion](https://github.com/software-mansion/legion) - Run agents that write code to perform tasks in an Elixir application.
- [SteffenDE/run-elixir.dev](https://github.com/SteffenDE/run-elixir.dev) - A code playground for the BEAM. This is mostly a vibe-coding experiment!.
- [storm255/data](https://github.com/storm255/data) - Phoenix application for reasoning over stored data.
- [sunprema/StudySync](https://github.com/sunprema/StudySync) - Collaborative study tools for PDF documents.
- [svs/compos](https://github.com/svs/compos) - The Hackable Harness for Power Users.
- [szanzibar/daily-output](https://github.com/szanzibar/daily-output) - Daily planning assistant with voice and text input.
- [szTheory/scoria](https://github.com/szTheory/scoria) - Phoenix-native AI ops: trace, eval, replay, govern. LLM runs, tool approvals, prompt versions, and MCP workflows wired into Phoenix + Ecto + LiveView.
- [taeyun16/rlm_ex](https://github.com/taeyun16/rlm_ex) - Decompose tasks with recursive model calls and tools.
- [tamayotchi/open_track](https://github.com/tamayotchi/open_track) - Food journal with public profiles.
- [tamayotchi/tamagym](https://github.com/tamayotchi/tamagym) - Track exercise and body weight with LiveView and SQLite.
- [teacherspace/langfuse_evals](https://github.com/teacherspace/langfuse_evals) - Evaluate observability for generative AI applications.
- [team-alembic/ash_training](https://github.com/team-alembic/ash_training) - Ash Framework training labs.
- [The-Verscienta/kiln_cms](https://github.com/The-Verscienta/kiln_cms) - An elixir cms.
- [ThePJMP/reportes-cm](https://github.com/ThePJMP/reportes-cm) - Analyze church attendance, generate weekly summaries, and ask questions about Church Metrics data.
- [TomBers/dialectic](https://github.com/TomBers/dialectic) - Map knowledge and explore connections between ideas.
- [TomBers/grid_media_manager](https://github.com/TomBers/grid_media_manager) - LiveView workflow for creating media from text.
- [TomBers/scidoc](https://github.com/TomBers/scidoc) - Experiment in Science Doc rendering.
- [treere/treby](https://github.com/treere/treby) - Applicant tracking system for multiple organizations.
- [tuist/condukt](https://github.com/tuist/condukt) - An Elixir library and standalone agentic engine for building AI workflows.
- [tuist/tuist](https://github.com/tuist/tuist) - Tools for building, testing, and shipping apps. The Condukt project appears in this repository.
- [TunkShif/dian-bot-ng](https://github.com/TunkShif/dian-bot-ng) - Bot with group and media support.
- [TwistingTwists/pi_ex](https://github.com/TwistingTwists/pi_ex) - Build coding agents with Elixir and OTP.
- [udin-io/ex_athena](https://github.com/udin-io/ex_athena) - Agent loop for multiple model providers.
- [undefine-org/concept](https://github.com/undefine-org/concept) - the company home for you and your agents.
- [vince-roy/acme-reqllm](https://github.com/vince-roy/acme-reqllm) - Req LLM demo.
- [vinibrsl/gut](https://github.com/vinibrsl/gut) - Use LLM judgment in regular Elixir control flow.
- [vladmaraev/scaped](https://github.com/vladmaraev/scaped) - Group recording pipeline with Azure and Ollama integrations.
- [vxpipe/vxpipe](https://github.com/vxpipe/vxpipe) - Self-hostable voice agents platform. Opensource.
- [wardrik-dev/wardrik](https://github.com/wardrik-dev/wardrik) - Run agents on a shared server with rate limits and model failover.
- [waynehamadi/req-llm-datacircle](https://github.com/waynehamadi/req-llm-datacircle) - Give agents four tools to search and compare data providers through the Datacircle API.
- [wcp1231/prehen](https://github.com/wcp1231/prehen) - Elixir-Based AI Agent.
- [wir-drei-digital/nexus](https://github.com/wir-drei-digital/nexus) - Headless CMS powered by Elixir/Phoenix.
- [yauritux/reqllm_demo](https://github.com/yauritux/reqllm_demo) - Simple demo on how to use ReqLLM as your LLM proxy.
- [Young-Scandinavians-Club/ysc.org](https://github.com/Young-Scandinavians-Club/ysc.org) - Manage club memberships and events. The query console uses ReqLLM for AI queries.
- [zblanco/runic_ai](https://github.com/zblanco/runic_ai) - Experiment with language model calls in Runic workflows.

### Built with LLMDB

These projects use the model catalog independently of Jido and ReqLLM in the files we checked.

- [aaronrussell/omni](https://github.com/aaronrussell/omni) - Universal Elixir client for LLM APIs. Text generation, tool use, structured output, and decisions.
- [AgentBull/open-ankole](https://github.com/AgentBull/open-ankole) - Self-hosted agent harness with shared organizational knowledge.
- [edlontech/sycophant](https://github.com/edlontech/sycophant) - A simple LLM Client for Elixir.
- [ghuntley/overalls](https://github.com/ghuntley/overalls) - Experimental - An AI-first developer platform that you own.
- [matteing/opal](https://github.com/matteing/opal) - A smol coding agent in Elixir.
- [trento-project/web](https://github.com/trento-project/web) - The companion web app for SUSE Linux Enterprise Server for SAP Applications.
- [youfun/Handbean](https://github.com/youfun/Handbean) - Local AI agent on Elixir/OTP — LiveView and Android /iOS hosts.

### Integrations and examples

These projects provide adapters, guides, or examples. Some use Jido or ReqLLM through another library.

- [alvera-ai/atomic-fi](https://github.com/alvera-ai/atomic-fi) - Extract structured data from payment documents with ReqLLM and a local Ollama model.
- [barnabasJ/jido_document](https://github.com/barnabasJ/jido_document) - Edit Markdown documents with history and recovery. Includes examples for Jido skills and commands.
- [bradleygolden/ash_agent_mcp](https://github.com/bradleygolden/ash_agent_mcp) - Test how an Ash agent calls MCP tools through the ReqLLM backend.
- [chgeuer/jido_sessions](https://github.com/chgeuer/jido_sessions) - Import and compare coding agent sessions in a common format used by Copilot LiveView.
- [chgeuer/jido_tool_renderers](https://github.com/chgeuer/jido_tool_renderers) - Render coding agent tool calls and session events in Phoenix LiveView.
- [dl-alexandre/apple_intents_jido](https://github.com/dl-alexandre/apple_intents_jido) - Connect Apple App Intents to Jido actions with previews and approvals.
- [elixir-composer/composer_jido](https://github.com/elixir-composer/composer_jido) - Generate Elixir projects from the examples on jido.run with Composer recipes.
- [ideia4it/openui](https://github.com/ideia4it/openui) - Build a LiveView chat interface with Jido AI actions and ReqLLM tools.
- [lawik/try_hailo](https://github.com/lawik/try_hailo) - Use ReqLLM conversations and tools with a Hailo accelerator on a Raspberry Pi 5.
- [nshkrdotcom/inference](https://github.com/nshkrdotcom/inference) - Connect inference clients to ReqLLM through an adapter and a runnable example.
- [nshkrdotcom/switchyard](https://github.com/nshkrdotcom/switchyard) - Inspect Jido runs, sessions, and access grants in a terminal dashboard.
- [refpath/sigil_guard](https://github.com/refpath/sigil_guard) - Check tool inputs and results in Jido actions and ReqLLM callbacks.

### Public code examples

These public Gists include experiments and earlier APIs. Check the versions in each example before you use it.

- [Runic and Jido V3](https://gist.github.com/mikehostetler/f91249b404cdb4c2e9fa6ab7db4e180e) - Benchmark ordered preparation with bounded concurrency.
- [Jido Chat](https://gist.github.com/mikehostetler/aa4f32b28f8dd6da9cdd74c3ea2c8cf0) - Build a Telegram agent.
- [Telegram polling](https://gist.github.com/mikehostetler/8a93767412e6b5651c8c33b3164467bb) - Connect incoming messages to an agent loop.
- [Calculator agent](https://gist.github.com/mikehostetler/ec30046da20eec655836210aa2079203) - Define arithmetic tools and run a demo.
- [Parallel actions](https://gist.github.com/mikehostetler/786adb815ffbe857f6e7bc03106cabd2) - Run Jido actions concurrently.
- [Jido LiveView](https://gist.github.com/mikehostetler/467114c298346cb9ea3fb748964757f3) - Explore an agent and its LiveView interface.
- [Jev model router](https://gist.github.com/mikehostetler/8723d614df80318299e95e60da7137a1) - Route requests with ReqLLM in Livebook.
- [Jev issue evaluation](https://gist.github.com/mikehostetler/2a3c779a83168ec4f2ddf02a2deace09) - Combine ReqLLM with a GenServer in Livebook.
- [ReqLLM streaming](https://gist.github.com/mikehostetler/02a951aa669aad47ed0369e02d1b66bb) - Stream a model response from an Elixir script.
- [Jido PrBot](https://gist.github.com/mikehostetler/bfe5cda035d4061ad943404bbc8bffc5) - Explore the Sprite smoke test suite.
- [PrBot with OpenCode](https://gist.github.com/mikehostetler/75ec868c5eba78a214fe31fcec42981c) - Test the provider on a Sprite.
- [PrBot with Gemini](https://gist.github.com/mikehostetler/f22b34c9307a1e983849fff3ece1db6a) - Test the provider on a Sprite.
- [PrBot with Codex](https://gist.github.com/mikehostetler/14777f2419ca13f68743a237c36b85be) - Test the provider on a Sprite.
- [PrBot with Claude](https://gist.github.com/mikehostetler/c779b38ca87424339c1cd0bb0cb0ad49) - Test the provider on a Sprite.
- [PrBot with Amp](https://gist.github.com/mikehostetler/e0654c8dd2c761046b6cb15fe12d0333) - Test the provider on a Sprite.
- [PrBot configuration](https://gist.github.com/mikehostetler/170cb13a449a53d901a3ca4cefcd3ffa) - Review the environment variables for the smoke tests.

### Hex packages

These links point to published releases with verified dependencies on Hex.

- [cmdc](https://hex.pm/packages/cmdc/0.6.1) - Agent runtime based on OTP state machines. `req_llm`
- [eue](https://hex.pm/packages/eue/2026.3.2) - Agent for command-line and Telegram conversations. `req_llm`, `llm_db`
- [gamelan](https://hex.pm/packages/gamelan/0.0.1) - Composable runtime for agent systems. `req_llm`
- [opal](https://hex.pm/packages/opal/0.1.21) - Build and observe coding agents on OTP. `llm_db`
- [req_llm_zai](https://hex.pm/packages/req_llm_zai/0.1.0) - Use Z.AI GLM models with ReqLLM. `req_llm`
- [simplify_baml](https://hex.pm/packages/simplify_baml/0.1.0) - Generate structured output with BAML. `req_llm`
- [wardrik_core](https://hex.pm/packages/wardrik_core/0.1.21) - Agent processes with crash recovery and support for human input. `req_llm`
- [wardrik_gateway](https://hex.pm/packages/wardrik_gateway/0.1.6) - Rate limits, circuit breakers, and model failover for Wardrik. `req_llm`

### Chat adapters

- [agentjido/jido_chat_discord](https://github.com/agentjido/jido_chat_discord) - Discord adapter package for Jido.Chat.
- [agentjido/jido_chat_github](https://github.com/agentjido/jido_chat_github) - GitHub Issues adapter package for Jido.Chat.
- [agentjido/jido_chat_signal](https://github.com/agentjido/jido_chat_signal) - Signal adapter package for Jido.Chat using signal-cli.
- [agentjido/jido_chat_slack](https://github.com/agentjido/jido_chat_slack) - Slack adapter package for Jido.Chat.
- [agentjido/jido_chat_teams](https://github.com/agentjido/jido_chat_teams) - Microsoft Teams adapter package for Jido.Chat.
- [agentjido/jido_chat_telegram](https://github.com/agentjido/jido_chat_telegram) - Telegram adapter package for Jido.Chat.
- [agentjido/jido_chat_whatsapp](https://github.com/agentjido/jido_chat_whatsapp) - WhatsApp linked-device adapter package for Jido.Chat.
- [agentjido/jido_chat_x](https://github.com/agentjido/jido_chat_x) - X/Twitter Direct Messages adapter package for Jido.Chat.

### More from Agent Jido

This section includes developer tools, experiments, and packages for earlier releases. Check each repository for version requirements.

- [agentjido/github-actions](https://github.com/agentjido/github-actions) - Reusable GitHub Actions workflows for Elixir CI/CD across Jido repositories.
- [agentjido/jido_action](https://github.com/agentjido/jido_action) - Standalone actions for earlier Jido versions. Jido V3 includes this functionality.
- [agentjido/jido_ai](https://github.com/agentjido/jido_ai) - Standalone AI integration for earlier Jido versions. Jido V3 includes this functionality.
- [agentjido/jido_bedrock](https://github.com/agentjido/jido_bedrock) - Bedrock-backed persistence adapters for Jido runtimes.
- [agentjido/jido_behaviortree](https://github.com/agentjido/jido_behaviortree) - Behavior tree engine for Jido agent decision-making.
- [agentjido/jido_browser](https://github.com/agentjido/jido_browser) - Browser automation actions for Jido AI agents.
- [agentjido/jido_character](https://github.com/agentjido/jido_character) - Extensible character definition and context rendering for AI agents in the Jido ecosystem.
- [agentjido/jido_cluster](https://github.com/agentjido/jido_cluster) - Clustered keyed singleton runtime and storage adapters for Jido agents.
- [agentjido/jido_ecto](https://github.com/agentjido/jido_ecto) - Ecto-backed storage and persistence adapters for Jido.
- [agentjido/jido_eval](https://github.com/agentjido/jido_eval) - Evaluation framework for LLM and Jido agent quality measurement.
- [agentjido/jido_evolve](https://github.com/agentjido/jido_evolve) - Evolutionary optimization toolkit for Elixir with pluggable fitness pipelines.
- [agentjido/jido_kiln](https://github.com/agentjido/jido_kiln) - Jido Kiln runs GitHub Actions on demand on Fly Sprites. It tests its own code first.
- [agentjido/jido_lab](https://github.com/agentjido/jido_lab) - Internal Phoenix LiveView lab for Jido integration scenarios.
- [agentjido/jido_live_dashboard](https://github.com/agentjido/jido_live_dashboard) - Real-time observability and debugging for Jido agents in Phoenix LiveDashboard.
- [agentjido/jido_mcp](https://github.com/agentjido/jido_mcp) - MCP server integration package with pooled clients and Jido action surfaces.
- [agentjido/jido_otel](https://github.com/agentjido/jido_otel) - OpenTelemetry tracer bridge for Jido.Observe.
- [agentjido/jido_run](https://github.com/agentjido/jido_run) - Website, documentation, and examples for the Jido ecosystem.
- [agentjido/jido_runic](https://github.com/agentjido/jido_runic) - Runic workflow integration layer for Jido signal-driven agents.
- [agentjido/jido_shell](https://github.com/agentjido/jido_shell) - Earlier shell library. Development continues in Jido Realm.
- [agentjido/jido_showcase](https://github.com/agentjido/jido_showcase) - Standalone showcase projects built with Jido and Elixir.
- [agentjido/jido_signal](https://github.com/agentjido/jido_signal) - Standalone signals for earlier Jido versions. Jido V3 includes this functionality.
- [agentjido/jido_vfs](https://github.com/agentjido/jido_vfs) - Earlier file system library. Development continues in Jido Realm.
- [agentjido/jizoku](https://github.com/agentjido/jizoku) - Durable workflow runtime for Elixir and Jido.
- [agentjido/kansoku](https://github.com/agentjido/kansoku) - Operational dashboard for Jizoku durable workflows.
- [agentjido/llmcatalog](https://github.com/agentjido/llmcatalog) - Website for browsing and comparing LLM model metadata.
- [agentjido/tune](https://github.com/agentjido/tune) - Typed and optimizable language-model programs for Elixir, built on ReqLLM.

### Earlier examples and integrations

These projects illustrate earlier integrations. Their current package files do not confirm a direct dependency.

- [Alergeek-Ventures/manfrod](https://github.com/Alergeek-Ventures/manfrod) - Slack agent with a long-term memory graph.
- [alexthotse/opal](https://github.com/alexthotse/opal) - A smol agent harness built with the magic of Elixir.
- [cristianodabc/hn-telegram-digest](https://github.com/cristianodabc/hn-telegram-digest) - Hacker News Telegram digest bot for dogfooding Squid Mesh.
- [deepwatrcreatur/agent-roundtable](https://github.com/deepwatrcreatur/agent-roundtable) - Autonomous multi-agent discussion orchestrator: CLI agents debate design questions and reach consensus without human bottleneck.
- [elixir-vibe/reach](https://github.com/elixir-vibe/reach) - Program dependence graph and architecture/code-flow analysis for BEAM projects.
- [gsmlg-dev/gsmlg_umbrella](https://github.com/gsmlg-dev/gsmlg_umbrella) - The web site service for GSMLG internal.
- [NaharEmet/Steward](https://github.com/NaharEmet/Steward) - Coordinate agent tasks and file locks.
- [North-Shore-AI/crucible_ensemble](https://github.com/North-Shore-AI/crucible_ensemble) - Multi-model ensemble voting strategies for LLM reliability.
- [pcharbon70/jido_openai_serving](https://github.com/pcharbon70/jido_openai_serving) - An implementation of the OpenAi API for Nx servings.
- [whyse-ab/ex-tales-forge](https://github.com/whyse-ab/ex-tales-forge) - A fantasy role-playing game with an AI game master. Game code decides, xAI Grok narrates. Elixir and Phoenix LiveView.

### Archived repositories

GitHub marks these repositories as archived. Use them for reference.

- [agentjido/hancho](https://github.com/agentjido/hancho) - Phoenix prototype for software and research workflows.
- [agentjido/jido-skills](https://github.com/agentjido/jido-skills) - Agent Skills documentation and examples for the Jido ecosystem.
- [agentjido/jido_agent_os](https://github.com/agentjido/jido_agent_os) - OTP-native kernel for running durable Jido pods inside host applications.
- [agentjido/jido_amp](https://github.com/agentjido/jido_amp) - Amp CLI adapter for Jido.Harness with normalized events and runtime checks.
- [agentjido/jido_chat_deprecated](https://github.com/agentjido/jido_chat_deprecated) - Former chat implementation.
- [agentjido/jido_chat_ui](https://github.com/agentjido/jido_chat_ui) - Experimental chat interface for Jido.
- [agentjido/jido_claude](https://github.com/agentjido/jido_claude) - Claude Code adapter for Jido.Harness and Jido agent workflows.
- [agentjido/jido_code_v1](https://github.com/agentjido/jido_code_v1) - Historical and unsupported Jido.Code V1 source. No successor or live deployment.
- [agentjido/jido_codex](https://github.com/agentjido/jido_codex) - OpenAI Codex CLI adapter for Jido.Harness.
- [agentjido/jido_command](https://github.com/agentjido/jido_command) - Earlier command runtime for Jido.
- [agentjido/jido_delvetown](https://github.com/agentjido/jido_delvetown) - AgentJido participation agent for DelveTown.
- [agentjido/jido_gemini](https://github.com/agentjido/jido_gemini) - Google Gemini CLI adapter for Jido.Harness.
- [agentjido/jido_integration](https://github.com/agentjido/jido_integration) - Integration platform for connector capabilities, auth lifecycle, invocation, and durable execution review.
- [agentjido/jido_keys](https://github.com/agentjido/jido_keys) - Deprecated - Archived package – use standard config and dotenvy instead.
- [agentjido/jido_lib](https://github.com/agentjido/jido_lib) - GitHub workflow experiments for Jido.
- [agentjido/jido_managed_agents](https://github.com/agentjido/jido_managed_agents) - Retired historical prototype of Jido Managed Agents. Unsupported and preserved for reference.
- [agentjido/jido_memory_mempalace](https://github.com/agentjido/jido_memory_mempalace) - MemPalace integration for Jido Memory.
- [agentjido/jido_memory_os](https://github.com/agentjido/jido_memory_os) - Earlier memory integration for Jido.
- [agentjido/jido_messaging](https://github.com/agentjido/jido_messaging) - Retired: runtime moved to agentjido/jido_chat release/v3.
- [agentjido/jido_opencode](https://github.com/agentjido/jido_opencode) - OpenCode CLI adapter for Jido.Harness.
- [agentjido/jido_phx_starter](https://github.com/agentjido/jido_phx_starter) - Phoenix starter app showcasing Jido and Jido AI demos.
- [agentjido/jido_presentations](https://github.com/agentjido/jido_presentations) - Sli.dev powered presentations on Agent Jido.
- [agentjido/jido_skill](https://github.com/agentjido/jido_skill) - An implementation of the standard skill markdown system for your jido agents.
- [agentjido/jido_statechart](https://github.com/agentjido/jido_statechart) - Bounded, deterministic statecharts for Jido V3 Agents.
- [agentjido/jido_subtree_workspace](https://github.com/agentjido/jido_subtree_workspace) - EXAMPLE - Public version of my workspace setup to manage the Jido ecosystem.
- [agentjido/jido_tools](https://github.com/agentjido/jido_tools) - Earlier collection of Jido tools.
- [agentjido/jido_ui](https://github.com/agentjido/jido_ui) - Experimental dynamic interface for Jido.
- [agentjido/jidoka-legacy](https://github.com/agentjido/jidoka-legacy) - Developer-friendly LLM agent harness built on Jido and Jido AI.
- [carverauto/firstmate-port](https://github.com/carverauto/firstmate-port) - Firstmate Portal.
- [jmanhype/goldwizard](https://github.com/jmanhype/goldwizard) - GoldWizard v2.0 - VSM-recursive AI platform with full Jido ecosystem integration. Implements Stafford Beer's Viable System Model with 5 recursive systems.
- [mikehostetler/intent_ledger](https://github.com/mikehostetler/intent_ledger) - Record and inspect agent intents.
- [mikehostetler/jido_marketplace](https://github.com/mikehostetler/jido_marketplace) - Experimental marketplace for Jido.
- [mikehostetler/reqllm_next](https://github.com/mikehostetler/reqllm_next) - EXPERIMENT ONLY - Spike of an idea for the next version of ReqLLM.

## Related Awesome lists

- [Awesome Elixir AI](https://github.com/agentjido/awesome-elixir-ai) - Explore the wider Elixir AI ecosystem.
- [Awesome Self-Hosted Elixir](https://github.com/agentjido/awesome-selfhosted-elixir) - Find Elixir applications you can host yourself.

## Contribute

Know a project that belongs here? [Suggest a project](https://github.com/agentjido/awesome-jido/issues/new) or open a pull request.
Include a link to the source that shows how the project uses Jido or ReqLLM.
See the [contribution guide](CONTRIBUTING.md) for examples.

## License

[MIT](LICENSE) covers this list. Each linked project has its own license.
