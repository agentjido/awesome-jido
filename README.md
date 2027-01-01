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
- [LLMDB](https://github.com/agentjido/llmdb) - Look up model capabilities and provider metadata.

## Project directory

Choose a section by dependency. Select the dependency after a project description to see its source file. We checked the files on January 1, 2027. A match can come from a subproject or example. It does not confirm Jido V3 compatibility.

- [Built with Jido and ReqLLM](#built-with-jido-and-reqllm) (44)
- [Built with Jido](#built-with-jido) (82)
- [Built with ReqLLM](#built-with-reqllm) (148)
- [Built with LLMDB](#built-with-llmdb) (7)
- [Public code examples](#public-code-examples) (16)
- [Hex packages](#hex-packages) (8)
- [Chat adapters](#chat-adapters) (8)
- [More from Agent Jido](#more-from-agent-jido) (26)
- [Earlier examples and integrations](#earlier-examples-and-integrations) (10)
- [Archived repositories](#archived-repositories) (33)
- [Related Awesome lists](#related-awesome-lists)
- [Contribute](#contribute)

### Built with Jido and ReqLLM

- [argonavis-labs/maraithon](https://github.com/argonavis-labs/maraithon) - An AI Chief of Staff built with Elixir, Phoenix, and OTP: sourced todos, daily briefs, and people context, with macOS and iOS clients. [Jido + ReqLLM](https://github.com/argonavis-labs/maraithon/blob/f70c8c8c4957e124fbb94a70741dbbdc5a634bf2/experiments/agent_frameworks/mix.exs)
- [biantaishabi2/gong](https://github.com/biantaishabi2/gong) - Coding agent framework built on Elixir and OTP. [Jido + ReqLLM](https://github.com/biantaishabi2/gong/blob/134c3015ce55fc85a1bf6aca7c3089e2c0abacea/mix.exs)
- [CaesarDavid/kiroflow-note-extractor](https://github.com/CaesarDavid/kiroflow-note-extractor) - Phoenix demo that extracts notes from Telegram messages. [Jido + ReqLLM](https://github.com/CaesarDavid/kiroflow-note-extractor/blob/41072bb193c9e0bb5eaf1580aaf6b405e1b86cba/mix.exs)
- [canada-ca/navigator](https://github.com/canada-ca/navigator) - Real-time, collaborative, threat modeling tool. / Un outil collaboratif de modélisation des menaces en temps réel. [Jido + ReqLLM](https://github.com/canada-ca/navigator/blob/44eee6d646ed490b924b82a1d2558250f7a4f120/valentine/mix.exs)
- [cash-mckeeman/mimir](https://github.com/cash-mckeeman/mimir) - Embeddable routing oracle, pricing, and decision vocabulary for LLM workloads. [Jido + ReqLLM](https://github.com/cash-mckeeman/mimir/blob/3e000b3a0b48aef463312dba66a2aadcf9072d8d/mimir_orchestration/mix.exs)
- [creatifcoding/gbg](https://github.com/creatifcoding/gbg) - Elixir agent code in the TMNL workspace. [Jido + ReqLLM](https://github.com/creatifcoding/gbg/blob/421d4561df6a0385cb087540cdf63996826c2375/packages/tmnl/src/lib/maidens/core/elixir/mix.exs)
- [cristianodabc/jido_class](https://github.com/cristianodabc/jido_class) - Story-driven Jido tutorial that builds an autonomous game studio one agent at a time. [Jido + ReqLLM](https://github.com/cristianodabc/jido_class/blob/0b1905a09e0fbdfc773ae63458319157a994f804/08_ai_studio_mode/mix.exs)
- [dannote/live_render](https://github.com/dannote/live_render) - Server-driven generative UI for Phoenix LiveView. [Jido + ReqLLM](https://github.com/dannote/live_render/blob/2b4a50984f30fc568dfeb99b703d9435b3818670/example/mix.exs)
- [dbhowmick/agentic-ui-poc](https://github.com/dbhowmick/agentic-ui-poc) - POC for integrating Meldui A2UI with Agent and Jido. [Jido + ReqLLM](https://github.com/dbhowmick/agentic-ui-poc/blob/0c3405973517f1ae0a6efc1854a0f76f7af375a7/mix.exs)
- [elixir-vibe/tilde](https://github.com/elixir-vibe/tilde) - Experimental semantic agent console for Elixir. [Jido + ReqLLM](https://github.com/elixir-vibe/tilde/blob/9d4aa53b8f029a3f315b14bca78cd0bce7c8f3ac/mix.exs)
- [elixir-vibe/vibe](https://github.com/elixir-vibe/vibe) - Run a local coding agent from a terminal or a LiveView console. [Jido + ReqLLM](https://github.com/elixir-vibe/vibe/blob/078e617283fe9b8481eb3f6eb30159895be674bd/mix.exs)
- [ghuntley/slopdimension](https://github.com/ghuntley/slopdimension) - Anonymous real-time chat organized by topic. [Jido + ReqLLM](https://github.com/ghuntley/slopdimension/blob/47e628bc4bc051576b3c58e41f5a2655364ba08e/mix.exs)
- [hfiguera/obscura_jido_example](https://github.com/hfiguera/obscura_jido_example) - Privacy-safe Jido support agent example using Obscura, Phoenix LiveView, and OpenAI. [Jido + ReqLLM](https://github.com/hfiguera/obscura_jido_example/blob/a44710eba104ef3bcd3a593382032ff357945f16/mix.exs)
- [jainnayan90/ad_butler](https://github.com/jainnayan90/ad_butler) - LiveView application for managing Meta ads. [Jido + ReqLLM](https://github.com/jainnayan90/ad_butler/blob/a23a0933c19cae9197aa3ba4cb761e47d5cd8e61/mix.exs)
- [johnwesonga/jido_phx](https://github.com/johnwesonga/jido_phx) - Phoenix LiveView example for Jido agents. [Jido + ReqLLM](https://github.com/johnwesonga/jido_phx/blob/ff2b21563b745cb31289e5fd07b721fdff84807b/mix.exs)
- [kitplummer/keiro](https://github.com/kitplummer/keiro) - CAO (Cooperative Autonomous Organization) engine built on Jido 2.0 — first instance operates LowEndInsight. [Jido + ReqLLM](https://github.com/kitplummer/keiro/blob/b4c44f3de3c29b25604ad2b0b759b3bb3a755d28/mix.exs)
- [KoushikDasika/jido-sandbox](https://github.com/KoushikDasika/jido-sandbox) - Repo to do a spike on Jido Agentic Framework. [Jido + ReqLLM](https://github.com/KoushikDasika/jido-sandbox/blob/c3cac713b85df81902701f4ad265cd08e53f97d0/mix.exs)
- [l3wi/jido_simplemem](https://github.com/l3wi/jido_simplemem) - An implementation of Simplemem core for Jido. [Jido + ReqLLM](https://github.com/l3wi/jido_simplemem/blob/85f58c79861a9a47092a7a6b2093c658495021be/mix.exs)
- [ldangelo/foreman](https://github.com/ldangelo/foreman) - Multi-agent coding orchestrator built on OpenClaw + Beads. [Jido + ReqLLM](https://github.com/ldangelo/foreman/blob/ab11c077e46ff09fece9d04ec05cbceb5f5cebe8/packages/foreman_server/mix.exs)
- [liteskill-ai/liteskill-oss](https://github.com/liteskill-ai/liteskill-oss) - LiteSkill AI Platform Community Edition. [Jido + ReqLLM](https://github.com/liteskill-ai/liteskill-oss/blob/491daf13ece1a1b337a859688196c5475eacdab3/archive/mix.exs)
- [liteskill-io/liteskill](https://github.com/liteskill-io/liteskill) - LiteSkill Desktop Application Community Edition. [Jido + ReqLLM](https://github.com/liteskill-io/liteskill/blob/f0e62fc06cdf1c7d33e72a4aa01de28337bd7f6a/mix.exs)
- [lostbean/agent_obs](https://github.com/lostbean/agent_obs) - An Elixir library for LLM agent observability. [Jido + ReqLLM](https://github.com/lostbean/agent_obs/blob/69fa29815054a4e2dcf3713b93ecb3c3c8831bb1/mix.exs)
- [lostbean/jido_composer](https://github.com/lostbean/jido_composer) - Composable multi-agent workflows and LLM orchestrators with human-in-the-loop, checkpointing, and OpenTelemetry observability. [Jido + ReqLLM](https://github.com/lostbean/jido_composer/blob/682c1d919531bf4e389cbed18064dbbe43c0abb3/mix.exs)
- [maco144/aaasp-ex](https://github.com/maco144/aaasp-ex) - Elixir/Jido based Agents as a Service Platform. [Jido + ReqLLM](https://github.com/maco144/aaasp-ex/blob/1ab18cdb8438b8740883f067cba85a901e7e1fcb/mix.exs)
- [mattneel/oh_my_jido](https://github.com/mattneel/oh_my_jido) - An embeddable, host-controlled coding-agent library on Jido and OTP. [Jido + ReqLLM](https://github.com/mattneel/oh_my_jido/blob/904b4f5b98c765e301a2f6eb84e0183eb6656045/mix.exs)
- [nanassound/mnft](https://github.com/nanassound/mnft) - Text-to-CAD tools in Elixir with build123d, OpenSCAD, replicad, and smlibpy. [Jido + ReqLLM](https://github.com/nanassound/mnft/blob/d5de41d5fe47ded3c296582e5f17943cae01a6ca/core/mnft_cad/mix.exs)
- [necromantic-piedmont947/jido_claw](https://github.com/necromantic-piedmont947/jido_claw) - Personal assistant built on Jido. [Jido + ReqLLM](https://github.com/necromantic-piedmont947/jido_claw/blob/30d9f84adb11fcd45039f34814f36575e8261e38/mix.exs)
- [nxy7/viban](https://github.com/nxy7/viban) - Vibe Kanban inspired application based on different tech stack. [Jido + ReqLLM](https://github.com/nxy7/viban/blob/7b9dbfc7a9463c7e810cf96f6a707d61f9682e20/mix.exs)
- [pass-agent/loomkin](https://github.com/pass-agent/loomkin) - Coordinate coding agents and keep a record of their decisions. [Jido + ReqLLM](https://github.com/pass-agent/loomkin/blob/f769ae73adeed9bed4588934c09a6e99c87233c3/loomkin-server/mix.exs)
- [pcharbon70/jido_code](https://github.com/pcharbon70/jido_code) - An agentic coding platform based on Jido. [Jido + ReqLLM](https://github.com/pcharbon70/jido_code/blob/d6cbbd5f902af9767c2b5a71029e835ae1e32f79/mix.exs)
- [pcharbon70/jidoka](https://github.com/pcharbon70/jidoka) - An agentic coding library for Elixir. [Jido + ReqLLM](https://github.com/pcharbon70/jidoka/blob/83b0e0ed9efc2dae29a2adb2793388b09da83c75/mix.exs)
- [robertguss/arvo-harness](https://github.com/robertguss/arvo-harness) - Elixir/BEAM coding-agent harness. [Jido + ReqLLM](https://github.com/robertguss/arvo-harness/blob/e748b658e640b7a6fc2bbbdd3a1a545c5a36fa27/mix.exs)
- [robertguss/coding-agent-harness](https://github.com/robertguss/coding-agent-harness) - Terminal coding agent built on the BEAM. [Jido + ReqLLM](https://github.com/robertguss/coding-agent-harness/blob/84004e1fcae11bbf72656c58e7fa5ae4aa92838b/arvo/mix.exs)
- [robertohluna/jido_claw](https://github.com/robertohluna/jido_claw) - Personal assistant built on Jido. [Jido + ReqLLM](https://github.com/robertohluna/jido_claw/blob/fa23f43d99114ea659a1ce05a54f630a11e4419c/mix.exs)
- [SaachiKaup/jido_trials](https://github.com/SaachiKaup/jido_trials) - Counter agent with an increment action. [Jido + ReqLLM](https://github.com/SaachiKaup/jido_trials/blob/5d66fedee093ba956011800e73439876c5bfa8e9/mix.exs)
- [solofberlin/hivemind](https://github.com/solofberlin/hivemind) - Agent orchestration on the BEAM — Elixir/OTP framework for living AI agents. [Jido + ReqLLM](https://github.com/solofberlin/hivemind/blob/0019a7316b921bf5e18038444318adf773e0d119/mix.exs)
- [TechFoundersMX/jido_codemode](https://github.com/TechFoundersMX/jido_codemode) - Showcase of codemode implemented in elixir with lua and jido. [Jido + ReqLLM](https://github.com/TechFoundersMX/jido_codemode/blob/5dc280bcae7431e55351300ec5afb072f9c5bc0e/mix.exs)
- [trust-arbor/arbor](https://github.com/trust-arbor/arbor) - Distributed infrastructure for AI agents. [Jido + ReqLLM](https://github.com/trust-arbor/arbor/blob/1ddbffdb8d58cfdd77157a6d11b76e8028b1d1d1/mix.exs)
- [VMinB12/murmur](https://github.com/VMinB12/murmur) - Multi-agents built with Elixir and Jido. [Jido + ReqLLM](https://github.com/VMinB12/murmur/blob/5ff647b31a01ada3241f26e62f9e9b0cdaa56281/apps/jido_murmur/mix.exs)
- [voshawn/circle_story](https://github.com/voshawn/circle_story) - Circle Storybooks. [Jido + ReqLLM](https://github.com/voshawn/circle_story/blob/de10025d89d19f1565638b4080c7a43db442278a/mix.exs)
- [wir-drei-digital/magus](https://github.com/wir-drei-digital/magus) - Self-hosted AI chat platform. [Jido + ReqLLM](https://github.com/wir-drei-digital/magus/blob/db55c90b8d4ff4717522803d61bd8d2f1a357234/mix.exs)
- [wraft/wraft](https://github.com/wraft/wraft) - Create documents from templates and manage reviews and approvals. [Jido + ReqLLM](https://github.com/wraft/wraft/blob/a3fcaaf5a08baf1fc1cbd1fca8898f11e1ec2e02/mix.exs)
- [www-zaq-ai/zaq](https://github.com/www-zaq-ai/zaq) - Connect teams, agents, and shared knowledge in one workspace. [Jido + ReqLLM](https://github.com/www-zaq-ai/zaq/blob/6e80d350315e673c7ab2ed8d9e11637a42c0f753/mix.exs)
- [youfun/Cortex](https://github.com/youfun/Cortex) - Personal agent workspace that uses signals. [Jido + ReqLLM](https://github.com/youfun/Cortex/blob/acc3cbfc2f33ac724aa8338f2f789cfc460a5851/mix.exs)

### Built with Jido

- [acoyfellow/edit](https://github.com/acoyfellow/edit) - A small, approval-first Pi tool for safe, checked code changes. [Jido](https://github.com/acoyfellow/edit/blob/5d78c85e506f95edace0e9d5bfc730d22c9fb622/mix.exs)
- [acoyfellow/jido-cartographer](https://github.com/acoyfellow/jido-cartographer) - Map public GitHub repositories with one Jido agent per source file on the BEAM. [Jido](https://github.com/acoyfellow/jido-cartographer/blob/c8369c5692ce16102bac08274cbf2df252aafcf0/mix.exs)
- [agoodway/goodwizard](https://github.com/agoodway/goodwizard) - Clone of nanoclaw in Elixir. [Jido](https://github.com/agoodway/goodwizard/blob/05eb51e5f2d694b71503ebf41f40a1f85c872082/mix.exs)
- [appunite/au-llm-chat](https://github.com/appunite/au-llm-chat) - Companion repository for - Integrating Generative AI into Elixir-based applications by using the Jido agentic framework. [Jido](https://github.com/appunite/au-llm-chat/blob/914fa6745154e525845df48c20737398e7479217/apps/appunite_chat/mix.exs)
- [AshGhannam/api-integration-bots](https://github.com/AshGhannam/api-integration-bots) - Autonomous API Integration Bot Platform built with Elixir, Phoenix, Ash Framework, and Jido agents. [Jido](https://github.com/AshGhannam/api-integration-bots/blob/37330758f554557ca35248df364fe520afb887d1/mix.exs)
- [barnabasJ/jido_workflow](https://github.com/barnabasJ/jido_workflow) - A dynamic directed graph system for your Jido agent. [Jido](https://github.com/barnabasJ/jido_workflow/blob/bcd7ae7a05c066b74d113209b00333af49b7ff9a/mix.exs)
- [beam-bots/bb_jido](https://github.com/beam-bots/bb_jido) - Autonomous agents for Beam Bots with Jido. [Jido](https://github.com/beam-bots/bb_jido/blob/39f704d6fd45d38e43e020a2c0a223f1dbfcbe9a/mix.exs)
- [beltranaceves/psc-elixir](https://github.com/beltranaceves/psc-elixir) - Phoenix application with an agent and a shared canvas. [Jido](https://github.com/beltranaceves/psc-elixir/blob/63612199ba30a04f44f0fedf766d9ed9af699738/mix.exs)
- [bglusman/wardwright](https://github.com/bglusman/wardwright) - Governed Model Gateway & Agentic Recording/Debugging Platform. [Jido](https://github.com/bglusman/wardwright/blob/23515ca96d177059228fb2008c0b1d4fccf69846/app/mix.exs)
- [bleuropa/pass-port](https://github.com/bleuropa/pass-port) - Connect coding agents through a shared protocol. [Jido](https://github.com/bleuropa/pass-port/blob/5ba845d205bbbe0a22597935bf51b48ced7700de/mix.exs)
- [boxxxie/openui_tui](https://github.com/boxxxie/openui_tui) - Conversational Terminal UI Studio, Jido agentic builder, and 1Hz live telemetry engine for Elixir powered by OpenUILang. [Jido](https://github.com/boxxxie/openui_tui/blob/e563c5ce18752f5abd86636e8f0f6c786c62070a/mix.exs)
- [chgeuer/copilot_lv](https://github.com/chgeuer/copilot_lv) - LiveView dashboard for GitHub Copilot sessions. [Jido](https://github.com/chgeuer/copilot_lv/blob/76710c4c5c0f193e8b4c369a72ac318def22fbdd/mix.exs)
- [chgeuer/ex_autoresearch](https://github.com/chgeuer/ex_autoresearch) - Run experiments in which an agent designs, trains, and compares language models. [Jido](https://github.com/chgeuer/ex_autoresearch/blob/70f8e721f356b7c0bbf3e69b5088c43314a7120a/mix.exs)
- [chgeuer/jido_ghcopilot](https://github.com/chgeuer/jido_ghcopilot) - GitHub Copilot CLI adapter for Jido Harness. [Jido](https://github.com/chgeuer/jido_ghcopilot/blob/536396d41fe92eb91bcdb17d717da3b7fb06697c/mix.exs)
- [chgeuer/jido_pi](https://github.com/chgeuer/jido_pi) - Pi coding agent adapter for Jido Harness. [Jido](https://github.com/chgeuer/jido_pi/blob/bd0696b201d470dcc7b7f6ab8340c19fc16f6c59/mix.exs)
- [chgeuer/jido_symphony](https://github.com/chgeuer/jido_symphony) - Coordinate multiple agents with Jido. [Jido](https://github.com/chgeuer/jido_symphony/blob/2b27ed582c233114bc54514ef3c30670405934ac/mix.exs)
- [chops/dispersed_pets](https://github.com/chops/dispersed_pets) - Virtual pet built with Phoenix LiveView. [Jido](https://github.com/chops/dispersed_pets/blob/e138bebee9b6a08909311abf09588080a15c42c4/mix.exs)
- [chops/elixir-phoenix](https://github.com/chops/elixir-phoenix) - Guided learning for building with Elixir and Phoenix. [Jido](https://github.com/chops/elixir-phoenix/blob/be212a69932edf7b33c6ceacf65ac87cc682690b/mix.exs)
- [chops/sdr_agent](https://github.com/chops/sdr_agent) - Audit-first SDR agent: Jido decides, Ash governs, Oban executes, Postgres remembers, OTP keeps it alive, Phoenix lets humans operate it. [Jido](https://github.com/chops/sdr_agent/blob/67792160a176ba21983db655574a14ead9933308/mix.exs)
- [chrislema/agent-demo-v2](https://github.com/chrislema/agent-demo-v2) - Interview Studio agent demonstration. [Jido](https://github.com/chrislema/agent-demo-v2/blob/1c86ba862847a6e1cd1e57d14d32a9909771604d/interview_studio/mix.exs)
- [chrislema/agentdemo](https://github.com/chrislema/agentdemo) - Coordinate agents in an interview simulation. [Jido](https://github.com/chrislema/agentdemo/blob/dc2d4d5176755e953fc1652ed9034041953a5bb2/mix.exs)
- [CodingGirlsClub/cgc_2046](https://github.com/CodingGirlsClub/cgc_2046) - Collaboration platform for Coding Girls Club. [Jido](https://github.com/CodingGirlsClub/cgc_2046/blob/c7b948311944cb504d61a7ad1a558866f78ee1d7/backend/mix.exs)
- [colinstark/jido-test](https://github.com/colinstark/jido-test) - Phoenix example with chat, tickets, and agent tools. [Jido](https://github.com/colinstark/jido-test/blob/bc62ddfefc4b9faee0a7fb62139705ea758fb0d8/mix.exs)
- [conroywhitney/IExReAct](https://github.com/conroywhitney/IExReAct) - Interactive Elixir (Terminal) Reason/Act AI Agent. [Jido](https://github.com/conroywhitney/IExReAct/blob/d4cd16283d2644ff8ba57eae08bd0709c24a738c/mix.exs)
- [cristianodabc/gloam](https://github.com/cristianodabc/gloam) - Agentic game server for living worlds, built with Jido. [Jido](https://github.com/cristianodabc/gloam/blob/29926cf38687cad295321076dbf4750e9f384b35/server/mix.exs)
- [danrday/jido_poc](https://github.com/danrday/jido_poc) - Project to learn the Jido framework. [Jido](https://github.com/danrday/jido_poc/blob/1b8daeba91c7949e492586e6af6ad3b7c02c6dd6/mix.exs)
- [djcarpe/jido_swarm](https://github.com/djcarpe/jido_swarm) - Run a variable number of Jido agents as a swarm. [Jido](https://github.com/djcarpe/jido_swarm/blob/2ae05c4e5b6cf9f6287c2a2bf39d8b5eeaf1c6be/mix.exs)
- [dl-alexandre/casein](https://github.com/dl-alexandre/casein) - Manage agent sessions, annotations, and alerts in a shared workspace. [Jido](https://github.com/dl-alexandre/casein/blob/ac75d8c04d05765bc45253a8939bcdb4190c17f9/mix.exs)
- [dl-alexandre/jido_orchestrator](https://github.com/dl-alexandre/jido_orchestrator) - Agent-facing TUI and orchestrator for durable SSH/tmux-backed work sessions. [Jido](https://github.com/dl-alexandre/jido_orchestrator/blob/49eb8d17b1ba343fd502197e3d76c585cc1deb52/mix.exs)
- [elimydlarz/jido_gralkor](https://github.com/elimydlarz/jido_gralkor) - Jido plugin and actions that adapt the Gralkor memory server into a Jido agent. [Jido](https://github.com/elimydlarz/jido_gralkor/blob/ee666f7b114e0a22b0c34adfdae8d4a8274b4e62/mix.exs)
- [EvanOman/hello-jido](https://github.com/EvanOman/hello-jido) - Research agent built with Jido. [Jido](https://github.com/EvanOman/hello-jido/blob/5fbacc270ae631a50a5b9222dabfeb3787eb701d/mix.exs)
- [Event-Horizon-Stories/helios_fleet](https://github.com/Event-Horizon-Stories/helios_fleet) - A Jido tutorial series about autonomous deep-space probes, relay skiffs, and command hulls pushing into the dark under light-lag. [Jido](https://github.com/Event-Horizon-Stories/helios_fleet/blob/ba993ff71facb043d12c7d87318fbaaa35a994d5/03_payload_bay/mix.exs)
- [flmngco/jido_hetzner](https://github.com/flmngco/jido_hetzner) - Hetzner Cloud provider for Jido Shell. [Jido](https://github.com/flmngco/jido_hetzner/blob/1e6b443d2e27a4c551934df112b4567c02453428/mix.exs)
- [goviedodev/scraping-laboral](https://github.com/goviedodev/scraping-laboral) - Buscador laboral, Elixir Jido - Jido AI. [Jido](https://github.com/goviedodev/scraping-laboral/blob/01fd9d873311dc83bf640eac821bad4200eb50fe/mix.exs)
- [hfiguera/parlora](https://github.com/hfiguera/parlora) - An Elixir framework for building real-time voice AI agents. [Jido](https://github.com/hfiguera/parlora/blob/f9c8636d4da37d8059b9ee971d0468a29caf6bfd/mix.exs)
- [jittoshi/nomnom_jido_agent](https://github.com/jittoshi/nomnom_jido_agent) - Trading agents built with Jido. [Jido](https://github.com/jittoshi/nomnom_jido_agent/blob/3ad7c3c15dc7d3c19ddc7b6c950ed9adac1a7863/mix.exs)
- [jluzny/hag_ex](https://github.com/jluzny/hag_ex) - Modern HVAC Control System - Intelligent Home Assistant integration using Elixir OTP with autonomous agents and event-driven architecture. [Jido](https://github.com/jluzny/hag_ex/blob/2a9bf1183c3afeb8f0423dfa463b3d474fc98f09/mix.exs)
- [jmanhype/jido-conductor](https://github.com/jmanhype/jido-conductor) - Desktop application for managing and orchestrating JIDO autonomous agents with a Conductor-style UI. [Jido](https://github.com/jmanhype/jido-conductor/blob/858d1ab519aae9bd7b240ee1b855d2374a1555b7/agent_service/mix.exs)
- [joestein/ethos](https://github.com/joestein/ethos) - Elixir application with agents, accounts, and badges. [Jido](https://github.com/joestein/ethos/blob/44d0d8c08a026a0f2c38d990acb84ba1b2f51ecc/mix.exs)
- [joestein/mlb-agent-fan](https://github.com/joestein/mlb-agent-fan) - Baseball analysis for daily home run predictions. [Jido](https://github.com/joestein/mlb-agent-fan/blob/4753aa90c6fcfe6995ad046a9da175c6f4e9fcd4/mix.exs)
- [johnwesonga/judgejudy](https://github.com/johnwesonga/judgejudy) - Sort email and generate replies. [Jido](https://github.com/johnwesonga/judgejudy/blob/c16be28e0c1a155f1aeb7a63be5d27b8451ea8e2/mix.exs)
- [jorgeguberte/phial](https://github.com/jorgeguberte/phial) - Agentic lab using Elixir and Jido. [Jido](https://github.com/jorgeguberte/phial/blob/f8f76a8055054f9f50234acab25530564b2e245e/mix.exs)
- [layeddie/ai-rules](https://github.com/layeddie/ai-rules) - Development rules for AI coding agents on the BEAM. [Jido](https://github.com/layeddie/ai-rules/blob/752d3fba5e74409691429134eab848ba3055d83b/test_project/mix.exs)
- [lexlapax/allbert-assist](https://github.com/lexlapax/allbert-assist) - Allbert Assist is a local-first assistant runtime for long-running personal work built in elixir/otp, jido agents etc. [Jido](https://github.com/lexlapax/allbert-assist/blob/8a9fcd7cb6287ec4c6d56da19c29aea589a6de0c/apps/stocksage/mix.exs)
- [mattneel/elixos](https://github.com/mattneel/elixos) - The Elixir operating system. [Jido](https://github.com/mattneel/elixos/blob/c5e820fdfd7619bc26489441da756de10dfb81af/os/mix.exs)
- [mjason/long](https://github.com/mjason/long) - Standalone agent runtime with a chat interface. [Jido](https://github.com/mjason/long/blob/3fd9cc6e6159dfc01b94c0d7499d3772bfa4776d/mix.exs)
- [Munksgaard/jido_storage_ecto](https://github.com/Munksgaard/jido_storage_ecto) - PostgreSQL storage adapter for Jido. [Jido](https://github.com/Munksgaard/jido_storage_ecto/blob/b7570156e2ac2026f67ed1ba1ec5f517bb1fc094/mix.exs)
- [North-Shore-AI/nsai_llm](https://github.com/North-Shore-AI/nsai_llm) - Shared language model actions for NSAI runtimes. [Jido](https://github.com/North-Shore-AI/nsai_llm/blob/c217a8fae6c4c9d6a693bc6bc8796a0adefddecc/mix.exs)
- [nshkrdotcom/app_kit](https://github.com/nshkrdotcom/app_kit) - Shared libraries for the nshkr platform. [Jido](https://github.com/nshkrdotcom/app_kit/blob/0699c2a28dd860f618f105e975940a8112ec082c/bridges/mezzanine_bridge/mix.exs)
- [nshkrdotcom/citadel](https://github.com/nshkrdotcom/citadel) - The command and control layer for the AI-powered enterprise. [Jido](https://github.com/nshkrdotcom/citadel/blob/81962fc0195d2dcf954683872a84d59799edfedd/core/conformance/mix.exs)
- [nshkrdotcom/flowstone](https://github.com/nshkrdotcom/flowstone) - Data orchestration with OTP supervision. [Jido](https://github.com/nshkrdotcom/flowstone/blob/16e6839adcaeb564b9b3993e93583c9cc58725fa/mix.exs)
- [nshkrdotcom/HackTUI-Hermes-Jido](https://github.com/nshkrdotcom/HackTUI-Hermes-Jido) - HackTUI is a terminal-first purple-team AI powered security operations platform built in Elixir on the BEAM. [Jido](https://github.com/nshkrdotcom/HackTUI-Hermes-Jido/blob/f13d4f450a7b6fb71f7af31b2f066ed12ffeb59c/apps/hacktui_agent/mix.exs)
- [nshkrdotcom/jido_hive](https://github.com/nshkrdotcom/jido_hive) - Phoenix server and Elixir client for coordinating agents. [Jido](https://github.com/nshkrdotcom/jido_hive/blob/29d5501aa55bf229ea1961fc72cef1b9154d1949/jido_hive_web/mix.exs)
- [nshkrdotcom/stack_lab](https://github.com/nshkrdotcom/stack_lab) - Local environment for testing distributed applications. [Jido](https://github.com/nshkrdotcom/stack_lab/blob/81fc7a40a843b7b4054fb06af4551fda1bfe059f/examples/hive_roundtrip/mix.exs)
- [nshkrdotcom/synapse](https://github.com/nshkrdotcom/synapse) - Coordinate agents with signals and workflows, and retain an audit trail. [Jido](https://github.com/nshkrdotcom/synapse/blob/6a75b5a06615c40bace3bfde640a3cf3c75f8881/mix.exs)
- [nshkrdotcom/synapse_ai](https://github.com/nshkrdotcom/synapse_ai) - Synapse integration for altar_ai - SDK-backed LLM providers for multi-agent workflows with automatic fallback, signal handlers, and workflow actions. [Jido](https://github.com/nshkrdotcom/synapse_ai/blob/99165e730a180aa7f66c7905eae0f85aedda75a4/mix.exs)
- [pcharbon70-leco/rubber-duck](https://github.com/pcharbon70-leco/rubber-duck) - An agentic coding assistant written in Elixir. [Jido](https://github.com/pcharbon70-leco/rubber-duck/blob/50a8c1702258a1996f6739720157e149361e28da/mix.exs)
- [pcharbon70/ash_game_server](https://github.com/pcharbon70/ash_game_server) - A gaming server for the Ash framework implementing the ECS design as a declarative DSL. [Jido](https://github.com/pcharbon70/ash_game_server/blob/29a2d848a1c8e43f4d6fcfd84bbd2975cf6c9152/mix.exs)
- [pcharbon70/jido_ants](https://github.com/pcharbon70/jido_ants) - An self-learning colony of ants (a.k.a. agents) working together to gather nutrients. [Jido](https://github.com/pcharbon70/jido_ants/blob/8805efe5d0d25b36b63837980dac8b2f784b4ae8/mix.exs)
- [pcharbon70/jido_code_server](https://github.com/pcharbon70/jido_code_server) - A coding assistance server for the jido ecosystem. [Jido](https://github.com/pcharbon70/jido_code_server/blob/9db0e9078531cb5519c8681d5f90e61e9104c0fe/mix.exs)
- [pcharbon70/jido_conversation](https://github.com/pcharbon70/jido_conversation) - A representation of an LLM conversation as event streaming. [Jido](https://github.com/pcharbon70/jido_conversation/blob/260bd0c1e9d3352818b03fcc20dd88e6bd5c9aa2/mix.exs)
- [pcharbon70/jido_skillset](https://github.com/pcharbon70/jido_skillset) - A deep graph of interrelated skills for LLM consumption. [Jido](https://github.com/pcharbon70/jido_skillset/blob/956ca7e7fad3cdbc6175e40e69df4a722bc13d1a/mix.exs)
- [pcharbon70/live_ui](https://github.com/pcharbon70/live_ui) - A liveview implementation of the unified-ui framework. [Jido](https://github.com/pcharbon70/live_ui/blob/899b342fe4ac8ca6a70220f07dab200fce21833e/mix.exs)
- [pcharbon70/rubber-duck](https://github.com/pcharbon70/rubber-duck) - A concurrent, fault-tolerant and pluggable AI coding assistant in Elixir. [Jido](https://github.com/pcharbon70/rubber-duck/blob/0ba446109147971e89e62b8a3eba149b6455f5ac/mix.exs)
- [pcharbon70/rubber_duck](https://github.com/pcharbon70/rubber_duck) - A concurrent, fault-tolerant and pluggable AI coding assistant in Elixir. [Jido](https://github.com/pcharbon70/rubber_duck/blob/c848e9bdcea83b91e03204e9711bf3119d220e4a/mix.exs)
- [pcharbon70/unified-ui](https://github.com/pcharbon70/unified-ui) - A user interface DSL for the elixir-ui suite of front-end applications. [Jido](https://github.com/pcharbon70/unified-ui/blob/5d53081eb2bd27fca7a2defc8df5092500e7201e/mix.exs)
- [phonnz/fullstack](https://github.com/phonnz/fullstack) - Erlang OTP / Elixir / Nerves fast real implementations. [Jido](https://github.com/phonnz/fullstack/blob/158ddbc5a240ad2788102c5433258de25e335cfb/fullstack/mix.exs)
- [reification-labs/iex-claw](https://github.com/reification-labs/iex-claw) - Agent framework for interactive Elixir sessions. [Jido](https://github.com/reification-labs/iex-claw/blob/6b9d00da5f3643d94d1ae3a7e6f295bbd5dce829/agents/elders/iexreact/src/mix.exs)
- [rndubs/jido-hpc](https://github.com/rndubs/jido-hpc) - Jido agents and Slurm tasks for computing clusters. [Jido](https://github.com/rndubs/jido-hpc/blob/449d6f71b5a2e560c5f59a0637713efe0ec14262/mix.exs)
- [Rodeoclash/doc-test](https://github.com/Rodeoclash/doc-test) - Backend example with a Jido dependency. [Jido](https://github.com/Rodeoclash/doc-test/blob/3c691654100189b591a45096786ebd37460c28f4/backend/mix.exs)
- [rodesousa/elixness](https://github.com/rodesousa/elixness) - Translate Elixir module documentation. [Jido](https://github.com/rodesousa/elixness/blob/19ce40a71391e5172769418c964a3537208fc2a5/mix.exs)
- [sara-dev12/jido](https://github.com/sara-dev12/jido) - Mirror of agentjido/jido. [Jido](https://github.com/sara-dev12/jido/blob/548b2a345765ba33e687341c661bbbcbdda73d94/mix.exs)
- [solum-org/solum](https://github.com/solum-org/solum) - Autonomous agents on the BEAM. [Jido](https://github.com/solum-org/solum/blob/e80b8784f4050c508d5525ec4339669e97600f24/mix.exs)
- [squillo/aph-jido](https://github.com/squillo/aph-jido) - Experimental notarization plugin for Jido. [Jido](https://github.com/squillo/aph-jido/blob/54be07306a41963f8075263638c71d4682706039/mix.exs)
- [SusuLabs/jido_watch](https://github.com/SusuLabs/jido_watch) - Behaviour and Jido plugin that turns a Jido agent into a viewer. [Jido](https://github.com/SusuLabs/jido_watch/blob/c59d6f452939704cc816f59198e48fc3667afcb1/mix.exs)
- [The-Metagraph/ash_ui](https://github.com/The-Metagraph/ash_ui) - An Ash extension for declaring a multi-platform user interface. [Jido](https://github.com/The-Metagraph/ash_ui/blob/99d498a686f1b76111322cb374522856b8fb5bec/packages/elm_ui/mix.exs)
- [The-Metagraph/unified_ui](https://github.com/The-Metagraph/unified_ui) - A unified declarative user interface for livewiew, web, desktop and terminal applictions. [Jido](https://github.com/The-Metagraph/unified_ui/blob/101bae98f309e0c08e67a36ba1dcbda4533711f8/packages/elm_ui/mix.exs)
- [TMDLRG/JidoBuilder](https://github.com/TMDLRG/JidoBuilder) - Visual console for building and configuring agents. [Jido](https://github.com/TMDLRG/JidoBuilder/blob/64fd7867cde42f6b4734214d278dc1d160f7862c/mix.exs)
- [treere/jtre](https://github.com/treere/jtre) - Multi-agent chat application built with Phoenix and Jido. [Jido](https://github.com/treere/jtre/blob/9ce7b7b387f13b92cc42ed5d9a63e43219dab2db/mix.exs)
- [treetopdevs/jido_coordinator](https://github.com/treetopdevs/jido_coordinator) - Multi-agent coordination primitives for Jido. [Jido](https://github.com/treetopdevs/jido_coordinator/blob/810874faf13a618fad6e02ce5bbf0ff10a9846a3/mix.exs)
- [vicyap/theseus](https://github.com/vicyap/theseus) - Software development experiment with AI-generated code. [Jido](https://github.com/vicyap/theseus/blob/d9bdb03be5be74848c4884fd9aebd95094e83f9f/chief-of-staff/mix.exs)
- [youfun/jido_code](https://github.com/youfun/jido_code) - A Jido agentic coding assistant (TUI). [Jido](https://github.com/youfun/jido_code/blob/03efe8ebb15b654aabf62d7ec69bb7e76b16ad4b/mix.exs)

### Built with ReqLLM

- [4bakker/req_llm_chain](https://github.com/4bakker/req_llm_chain) - Build conversations with ReqLLM. [ReqLLM](https://github.com/4bakker/req_llm_chain/blob/746b0a9d4916d622fa0f5454845c6a7b82da30d0/mix.exs)
- [acramatte/zaimu-tomo](https://github.com/acramatte/zaimu-tomo) - AI-assisted bookkeeping. [ReqLLM](https://github.com/acramatte/zaimu-tomo/blob/50b0e56dba82dd77162e21667a4b934dce6d681f/mix.exs)
- [AdwayKasture/karn](https://github.com/AdwayKasture/karn) - Karn is an AI assistant which runs in your IEx allowing you to inspect and understand your code base. [ReqLLM](https://github.com/AdwayKasture/karn/blob/1c274c8dafc5abc744d3e978fc19a5e78a00e22c/mix.exs)
- [AdwayKasture/urza](https://github.com/AdwayKasture/urza) - Coordinate agents across distributed systems. [ReqLLM](https://github.com/AdwayKasture/urza/blob/25392d29dea14af5a7ca3ca73170b714421745fc/mix.exs)
- [agoodway/perplexed](https://github.com/agoodway/perplexed) - A small Perplexity-style web search, scrape and answer toolkit for Elixir. [ReqLLM](https://github.com/agoodway/perplexed/blob/b8bfcc59db3b01fad615aa5e057ad838479db9f3/mix.exs)
- [agoodway/pgflow](https://github.com/agoodway/pgflow) - Workflows, jobs and cron in Elixir and Postgres powered by PGMQ. [ReqLLM](https://github.com/agoodway/pgflow/blob/5274ed6a50b94d8a5ff89cda041f23f6faa7b568/demo/mix.exs)
- [akorda-software/exagent](https://github.com/akorda-software/exagent) - An agent framework for Elixir: structured output, tool-calling and streaming, powered by the BEAM. [ReqLLM](https://github.com/akorda-software/exagent/blob/883b71232890a3e7667ed1900186c5653f7f7eea/mix.exs)
- [alejolcc/rescutex](https://github.com/alejolcc/rescutex) - Phoenix application for pets with AI and cloud storage features. [ReqLLM](https://github.com/alejolcc/rescutex/blob/a6046d3f5859aec3ba11c8a5c45c575a9441e1e3/mix.exs)
- [Alergeek-Ventures/firmowid](https://github.com/Alergeek-Ventures/firmowid) - Open-source system for Polish businesses: KSeF e-invoicing, automatic bank transaction matching, and time tracking. [ReqLLM](https://github.com/Alergeek-Ventures/firmowid/blob/eb86e1b31693cae8f0216ceeed1e239f9030d6c5/mix.exs)
- [alexdesousa/planck](https://github.com/alexdesousa/planck) - OTP-native multi-agentic system libraries and assistant. One goal, many experts. [ReqLLM](https://github.com/alexdesousa/planck/blob/d9a8fb7d9e81e83cbf0ce63c9e74da773fb3eaaf/planck_ai/mix.exs)
- [amanjyotib45/lemieux](https://github.com/amanjyotib45/lemieux) - Terminal coding agent and Elixir library. [ReqLLM](https://github.com/amanjyotib45/lemieux/blob/6956241b26d92bf8f727dbc2176db2866badb2a8/mix.exs)
- [andr-ec/ash_req_llm](https://github.com/andr-ec/ash_req_llm) - Chat application with Ash and persistent agent state. [ReqLLM](https://github.com/andr-ec/ash_req_llm/blob/b0ce953569af9494e8c9a4a9080dcc7a7a2645c9/mix.exs)
- [andreasronge/ptc_runner](https://github.com/andreasronge/ptc_runner) - Run programmable workflows with language models. [ReqLLM](https://github.com/andreasronge/ptc_runner/blob/4bd4d5f37e43efb0553fb30751c4d2545273be81/mix.exs)
- [arvindpunk/siri](https://github.com/arvindpunk/siri) - Process channel messages with a language model. [ReqLLM](https://github.com/arvindpunk/siri/blob/3b8c3c4d435cafa97eeaa9244d516c5fea2c771a/mix.exs)
- [ash-project/ash_ai](https://github.com/ash-project/ash_ai) - Structured outputs, vectorization and tool calling for your Ash application. [ReqLLM](https://github.com/ash-project/ash_ai/blob/def0aecf416318e84d15cef1fe3f87cbf60d8ec5/mix.exs)
- [balungpisah/elzoo](https://github.com/balungpisah/elzoo) - Composable Cure pieces and Elixir integrations, with explicit contracts and practical evidence. [ReqLLM](https://github.com/balungpisah/elzoo/blob/923a90320f99b48d7804aad099498862b8d34fd5/mix.exs)
- [barnabasJ/aikido](https://github.com/barnabasJ/aikido) - Agent systems built with Ash resources, Spark DSLs, and a durable OTP runtime. [ReqLLM](https://github.com/barnabasJ/aikido/blob/533d16383d9c985b022350d13d7b3b4ad62caf9b/mix.exs)
- [beamlens/beamlens](https://github.com/beamlens/beamlens) - Adaptive runtime intelligence for the BEAM. [ReqLLM](https://github.com/beamlens/beamlens/blob/c26b46059c0121289fb0cbf78c8760d2d5302ee5/mix.exs)
- [BinaryMuse/athanor](https://github.com/BinaryMuse/athanor) - Experiment harness on the BEAM; written for AI research, flexible enough for any systematic experimentation. [ReqLLM](https://github.com/BinaryMuse/athanor/blob/ffc05e8978460b117113c19b585bb5bfaad83319/apps/athanor/mix.exs)
- [Bluetab/td-ai](https://github.com/Bluetab/td-ai) - Text completion and embedding services. [ReqLLM](https://github.com/Bluetab/td-ai/blob/257e4e13009e31378c771177009265e983e08635/mix.exs)
- [bluzky/asistant-demo](https://github.com/bluzky/asistant-demo) - LiveView demo for read-only queries about orders. [ReqLLM](https://github.com/bluzky/asistant-demo/blob/e6df61002557dd77188a625ffdb2ee29d71c973f/mix.exs)
- [bradleygolden/ash_agent](https://github.com/bradleygolden/ash_agent) - Build agents with Ash resources. [ReqLLM](https://github.com/bradleygolden/ash_agent/blob/c0246f0d464e3cae0b1127f06489415b0cd7822b/mix.exs)
- [bradleygolden/ash_agent_tools](https://github.com/bradleygolden/ash_agent_tools) - Add tool calling to AshAgent. [ReqLLM](https://github.com/bradleygolden/ash_agent_tools/blob/7ca9c90722c005ef8b382ad96dacfea5290cf1cf/mix.exs)
- [bradleygolden/puck](https://github.com/bradleygolden/puck) - AI Agent primitives for Elixir. [ReqLLM](https://github.com/bradleygolden/puck/blob/ae323c6111e58f2d9897c918e6b6d778a7158fab/mix.exs)
- [bradleygolden/strider](https://github.com/bradleygolden/strider) - Elixir framework for agent loops. [ReqLLM](https://github.com/bradleygolden/strider/blob/be441fa094b5ffc4ca9638a98dc2dde546808142/mix.exs)
- [brainlid/langchain](https://github.com/brainlid/langchain) - Elixir implementation of a LangChain style framework that lets Elixir projects integrate with and leverage LLMs. [ReqLLM](https://github.com/brainlid/langchain/blob/331fdce0d3a0566f7984dce429b1dced3ff8b892/mix.exs)
- [brandocms/brando](https://github.com/brandocms/brando) - A CMS of sorts. [ReqLLM](https://github.com/brandocms/brando/blob/e5bbdf4037282b13caec90e44ebfed970a8b2bab/mix.exs)
- [c2bw/xeba](https://github.com/c2bw/xeba) - Self-hosted Telegram AI companion with conversation memory and autonomous messaging. [ReqLLM](https://github.com/c2bw/xeba/blob/ea52f10affdc43d084c252ebd14daacbc0da29e0/mix.exs)
- [cash-mckeeman/req_managed_agents](https://github.com/cash-mckeeman/req_managed_agents) - Elixir client for Managed Agents — Provider runs the loop, your tools run locally. Currently targeting Claude Managed Agents and Bedrock Agent Core. [ReqLLM](https://github.com/cash-mckeeman/req_managed_agents/blob/362b241b5dc65da34ad1dbeb3379924525aa6f59/req_managed_agents/mix.exs)
- [chaba-dev/kodo](https://github.com/chaba-dev/kodo) - Coding agent. [ReqLLM](https://github.com/chaba-dev/kodo/blob/b9f1d0769b75d5a5f2b19b47441913243f148187/mix.exs)
- [cleaver/open_dev_coach_ex](https://github.com/cleaver/open_dev_coach_ex) - A developer helper AI agent application. [ReqLLM](https://github.com/cleaver/open_dev_coach_ex/blob/79054c5b7cf032a8bfeeb2567e9973efb14f5cf2/mix.exs)
- [Code-My-Spec/market_my_spec](https://github.com/Code-My-Spec/market_my_spec) - Marketing strategy plugin for Claude Code. [ReqLLM](https://github.com/Code-My-Spec/market_my_spec/blob/35fa2d2bc88f4cf9bc8a80f2016f6c7b543faf5d/mix.exs)
- [cristianodabc/aludel](https://github.com/cristianodabc/aludel) - Phoenix-native LLM evaluation, prompt testing, model comparison, red teaming, and observability for Elixir. [ReqLLM](https://github.com/cristianodabc/aludel/blob/b021301982e4346403a57dbd3f84186c8c34bb77/mix.exs)
- [cristianodabc/dialekt](https://github.com/cristianodabc/dialekt) - AI language tutor with CEFR enforcement, formal/informal register, and native-phonetic transliteration. [ReqLLM](https://github.com/cristianodabc/dialekt/blob/c9a56dacd6083d6827e21d0dc817f107c2af96f2/mix.exs)
- [dannote/phoenix_streamdown](https://github.com/dannote/phoenix_streamdown) - Streaming markdown renderer for Phoenix LiveView, optimized for LLM output. [ReqLLM](https://github.com/dannote/phoenix_streamdown/blob/4757f76e809e6fedc6c67f5463f6f701733087ee/example/mix.exs)
- [datasektionen/tiki](https://github.com/datasektionen/tiki) - An event management platform with ticket sales. [ReqLLM](https://github.com/datasektionen/tiki/blob/817f4c633eb5b2263584adb94a7ad96b2388303e/mix.exs)
- [davemccrea/edenflowers_store](https://github.com/davemccrea/edenflowers_store) - Online flower store. [ReqLLM](https://github.com/davemccrea/edenflowers_store/blob/c3d7a1a8f56f04848c73c18104d690b5445d6a44/mix.exs)
- [deepfates/cantrip](https://github.com/deepfates/cantrip) - the extensible, customizable, self-documenting, real-time multi-agent computing environment. [ReqLLM](https://github.com/deepfates/cantrip/blob/38647c80a89dc080bb547633217cd0ba93dca410/mix.exs)
- [deepfates/imp](https://github.com/deepfates/imp) - declarative self-improving language-model programs for Elixir 😇. [ReqLLM](https://github.com/deepfates/imp/blob/748317dfa75b27ed387e962d64994c4922f9d8f2/mix.exs)
- [dvadell/branched_llm](https://github.com/dvadell/branched_llm) - Create branches in ReqLLM conversations. [ReqLLM](https://github.com/dvadell/branched_llm/blob/9c9f23e0a176720c932dd89746bccaaae5f11d07/mix.exs)
- [edlontech/lextract](https://github.com/edlontech/lextract) - LLM-powered text extraction library for Elixir. [ReqLLM](https://github.com/edlontech/lextract/blob/de81b0e7a7916f12efb07dc16a11b21003a3d27e/mix.exs)
- [edlontech/mnemosyne](https://github.com/edlontech/mnemosyne) - An Agentic memory library written in Elixir. [ReqLLM](https://github.com/edlontech/mnemosyne/blob/09c4b24083a417dd297e4a0b86afec11982f5481/mix.exs)
- [eiger-code/ex-accentone](https://github.com/eiger-code/ex-accentone) - Extract a color palette from an image with an LLM vision model — in the cloud or on your own machine. [ReqLLM](https://github.com/eiger-code/ex-accentone/blob/a0aad5ac90f331a6eb6aeda50fb5545ef6bcb36b/mix.exs)
- [elimydlarz/gralkor](https://github.com/elimydlarz/gralkor) - OpenClaw plugin that gives your agents great long-term, temporally-aware memory. [ReqLLM](https://github.com/elimydlarz/gralkor/blob/9d3f29f47873e6521a3922d4238c63324c2efa91/ex/mix.exs)
- [elixir-lotus/lotus](https://github.com/elixir-lotus/lotus) - Embeddable business intelligence engine for Elixir — SQL editor, dashboards, charts, and AI query generation that mount directly in your Phoenix app. [ReqLLM](https://github.com/elixir-lotus/lotus/blob/d7e147a6b87bcd0a91c29f628fe981eff299b3c0/mix.exs)
- [elixir-lotus/lotus_web](https://github.com/elixir-lotus/lotus_web) - LiveView-powered BI interface for Phoenix — SQL editor, dashboards, charts, and AI query assistant. No separate deployment needed. [ReqLLM](https://github.com/elixir-lotus/lotus_web/blob/fb55addd11bc2cfac1b030758e6020943035cfac/mix.exs)
- [elixir-vibe/llm_proxy](https://github.com/elixir-vibe/llm_proxy) - Self-hosted, Elixir-native alternative to LiteLLM: one API for multi-provider routing, fallbacks, budgets, keys, and observability. [ReqLLM](https://github.com/elixir-vibe/llm_proxy/blob/1c983834ef4c6f2deca5d4d9f88df927badd802c/mix.exs)
- [elixir-vibe/pi-elixir](https://github.com/elixir-vibe/pi-elixir) - BEAM runtime tools for pi — connects to the running Elixir app via Tidewave. [ReqLLM](https://github.com/elixir-vibe/pi-elixir/blob/b7840b1ae491e06f100ca436dca3fbaafb37d193/packages/bridge/mix.exs)
- [flirtual/flirtual](https://github.com/flirtual/flirtual) - The first VR dating app. [ReqLLM](https://github.com/flirtual/flirtual/blob/757413bab079e5ea98af068c3a1f730042c32803/apps/api/mix.exs)
- [FoundryStack/foundry](https://github.com/FoundryStack/foundry) - Foundry is the governed development environment for complex domain platforms. [ReqLLM](https://github.com/FoundryStack/foundry/blob/f210f3710687251965a05d6f7e13c05aaa0a76fa/mix.exs)
- [fredguth/kino_promptbuddy](https://github.com/fredguth/kino_promptbuddy) - Livebook smart cell for pair programming with language models. [ReqLLM](https://github.com/fredguth/kino_promptbuddy/blob/20989312177c68842ed351dc68c9f8705ad6b269/mix.exs)
- [frontman-ai/frontman](https://github.com/frontman-ai/frontman) - The AI agent that lives in your framework/browser. [ReqLLM](https://github.com/frontman-ai/frontman/blob/4c77f8f2d235142f74af79369227f3bd0e354350/apps/swarm_ai/mix.exs)
- [Func-Main/earflips-trainer](https://github.com/Func-Main/earflips-trainer) - Phoenix backend for authoring EarFlips personalities. [ReqLLM](https://github.com/Func-Main/earflips-trainer/blob/42d17a428b5f2d4cafbebab4169060b82d862613/mix.exs)
- [galaddirie/fizz](https://github.com/galaddirie/fizz) - Phoenix application with workflows and integrations. [ReqLLM](https://github.com/galaddirie/fizz/blob/a8d76aa53bf06fb0e564aafc5d1592393d0d29df/mix.exs)
- [gautema/pgpeek](https://github.com/gautema/pgpeek) - Self-hosted dashboard for PostgreSQL performance. [ReqLLM](https://github.com/gautema/pgpeek/blob/acbe2cbb6440f10efb547a52292bcda30ad61e5e/mix.exs)
- [GenericJam/rho](https://github.com/GenericJam/rho) - An agent core for Elixir apps: pi-agent-core's loop, omp/pi sessions, compaction, tools and model sign-in on req_llm. [ReqLLM](https://github.com/GenericJam/rho/blob/8791c7c7dbb5ca8c93731f92e2f0dd6265463839/mix.exs)
- [georgeguimaraes/arcana](https://github.com/georgeguimaraes/arcana) - Index documents and retrieve relevant passages for a language model. [ReqLLM](https://github.com/georgeguimaraes/arcana/blob/91e607f209f9b30a3667ef48562364fe2dec1c06/mix.exs)
- [georgeguimaraes/arcana-adept](https://github.com/georgeguimaraes/arcana-adept) - Example Phoenix app demonstrating Arcana RAG toolkit. [ReqLLM](https://github.com/georgeguimaraes/arcana-adept/blob/f9645f93221e526b14afe3ed19f471cf34af0628/mix.exs)
- [georgeguimaraes/tribunal](https://github.com/georgeguimaraes/tribunal) - Test language model responses and measure their quality. [ReqLLM](https://github.com/georgeguimaraes/tribunal/blob/4de13eb99b2680f38b79c1bdc3d35233d014d254/mix.exs)
- [georgeguimaraes/tribunal-juror](https://github.com/georgeguimaraes/tribunal-juror) - Phoenix LiveView showcase for the tribunal LLM evaluation library. [ReqLLM](https://github.com/georgeguimaraes/tribunal-juror/blob/7823ff44c35e4c1d314efaf90790e2d6afde3f12/mix.exs)
- [GES233/PurpleChonkyWhale](https://github.com/GES233/PurpleChonkyWhale) - Agent harness and example applications. [ReqLLM](https://github.com/GES233/PurpleChonkyWhale/blob/1b82d632974b3d2968a2163453ddcbddcd45cb70/apps/cirrus/mix.exs)
- [getminga/minga](https://github.com/getminga/minga) - A programmable workbench where text is the interface. Native macOS and terminal editor on the Erlang VM for code and parallel AI agents. [ReqLLM](https://github.com/getminga/minga/blob/1458f31e3ef4a6c5a0b713ea822b66772fbcf7ea/mix.exs)
- [glific/glific](https://github.com/glific/glific) - The Main application that provides the core interface via the glific APIs. [ReqLLM](https://github.com/glific/glific/blob/59745ae0be8f8a1aa6cdaa5d9a70e92e6975f0ec/mix.exs)
- [glossia/glossia](https://github.com/glossia/glossia) - Open-source language OS for continuous localization. [ReqLLM](https://github.com/glossia/glossia/blob/ce9af6d21c395a385a6d3c082e72aca99ce95ebc/app/mix.exs)
- [gofenix/nex-agent](https://github.com/gofenix/nex-agent) - Your own self-evolving AI agent powered by Elixir/OTP. [ReqLLM](https://github.com/gofenix/nex-agent/blob/d5d44d503fd15e044daa0bf043fec603f5863e8a/mix.exs)
- [hattoriai/tayori](https://github.com/hattoriai/tayori) - Publish product updates in Phoenix applications. [ReqLLM](https://github.com/hattoriai/tayori/blob/4b16908a665743eb2bbd9078d8e1ebcf0ba81fcc/mix.exs)
- [hawkyre/agentix](https://github.com/hawkyre/agentix) - Build agent systems with LiveView. [ReqLLM](https://github.com/hawkyre/agentix/blob/3e19334bd3fa496d8b94350fa546272315e2ed0d/mix.exs)
- [heddlehq/Heddle](https://github.com/heddlehq/Heddle) - High-performance workflow platform for real-time data orchestration. Scalable by design, fault-tolerant by nature, and built for complex business logic. [ReqLLM](https://github.com/heddlehq/Heddle/blob/f47641f9b9fad251d54d325047f7b4d92871451b/apps/heddle_ai/mix.exs)
- [hellcoderz/coding_agent_ex](https://github.com/hellcoderz/coding_agent_ex) - Library for building a coding agent harness. [ReqLLM](https://github.com/hellcoderz/coding_agent_ex/blob/646292cfaa08b992d7ea4b9e66df2d4192245c5c/mix.exs)
- [herissondev/herisson.dev](https://github.com/herissondev/herisson.dev) - Mon portfolio / blog !. [ReqLLM](https://github.com/herissondev/herisson.dev/blob/70b5657f885ca13eeb13e25770fa5ce695634c37/mix.exs)
- [houllette/lemieux](https://github.com/houllette/lemieux) - Terminal coding agent and Elixir library. [ReqLLM](https://github.com/houllette/lemieux/blob/2c27c11fcd3a4d7cd0f664e4dd573702b454d8cf/mix.exs)
- [jasondoggart/jasondoggart](https://github.com/jasondoggart/jasondoggart) - Archive and organize source material. [ReqLLM](https://github.com/jasondoggart/jasondoggart/blob/2d5db38eb20eed1ee8e42435ad6050857e19b8e8/apps/commonplace/mix.exs)
- [jfranciscosousa/atlas](https://github.com/jfranciscosousa/atlas) - Elixir API in a multi-application repository. [ReqLLM](https://github.com/jfranciscosousa/atlas/blob/b22b4d3cf68e3d14fbc11390e3132041698e650e/apps/api/mix.exs)
- [Jindequan/AIBrain](https://github.com/Jindequan/AIBrain) - An ai agent for you, built with elixir. [ReqLLM](https://github.com/Jindequan/AIBrain/blob/8529b80eb9aa5bdacaa5de9654eda81fabf83cdc/server/mix.exs)
- [Jindequan/Me](https://github.com/Jindequan/Me) - Local agent harness with session management. [ReqLLM](https://github.com/Jindequan/Me/blob/1637559e3ff9ae0aa8cc6e8279544407f36d7bf5/mix.exs)
- [jmanhype/cybernetic-amcp](https://github.com/jmanhype/cybernetic-amcp) - Cybernetic aMCP distributed AI coordination framework with VSM, AMQP, and CRDT support. [ReqLLM](https://github.com/jmanhype/cybernetic-amcp/blob/5fb16ffde72ce64b1d7f87b0b7981e790488a0e2/mix.exs)
- [jmanhype/req_llm_gateway](https://github.com/jmanhype/req_llm_gateway) - OpenAI-compatible LLM proxy with telemetry and multi-provider routing. [ReqLLM](https://github.com/jmanhype/req_llm_gateway/blob/cd476e276baf6df33fbaf07daea1ab8e69ee9137/mix.exs)
- [joelhooks/koko](https://github.com/joelhooks/koko) - Elixir agent that lives alongside joelclaw. Listens, learns, does work. [ReqLLM](https://github.com/joelhooks/koko/blob/d56656961905afd43e1b0e940bf5c88c39042f77/mix.exs)
- [josefrichter/townsquare-crowd](https://github.com/josefrichter/townsquare-crowd) - Simulate a town square with autonomous agents. [ReqLLM](https://github.com/josefrichter/townsquare-crowd/blob/b3306bbc841bde8b6381b1a1531d3057b2ca2429/mix.exs)
- [lawik/epix](https://github.com/lawik/epix) - Experimental harnessing. [ReqLLM](https://github.com/lawik/epix/blob/14db6aaab15ed8b0740050d82170adb979f18c19/mix.exs)
- [lexlapax/loopex](https://github.com/lexlapax/loopex) - Durable coding-agent loops, built on the BEAM/ elixir. [ReqLLM](https://github.com/lexlapax/loopex/blob/1cbef2ffcef1e866c7716237d10a69590cbc82dc/apps/loopex_llm_reqllm/mix.exs)
- [lostbean/req_cassette](https://github.com/lostbean/req_cassette) - VCR-style record-and-replay library for Req HTTP client. [ReqLLM](https://github.com/lostbean/req_cassette/blob/cb0251ca394952de46007bb32f5051feb66e896e/mix.exs)
- [lukegalea/ash_agent](https://github.com/lukegalea/ash_agent) - Build agents with Ash resources. [ReqLLM](https://github.com/lukegalea/ash_agent/blob/c8f363b898dd9fc69cc4a208d40983a5073aa3ed/mix.exs)
- [lukegalea/ash_enterprise](https://github.com/lukegalea/ash_enterprise) - A reference Ash/Phoenix enterprise application template. [ReqLLM](https://github.com/lukegalea/ash_enterprise/blob/dcb096fa88c180a0312abb38f484db05509d40d3/mix.exs)
- [lukegalea/ash_judgments](https://github.com/lukegalea/ash_judgments) - Ask a model a declared, typed question, record the answer with its provenance, and let a decision table or a person decide what it counts for. [ReqLLM](https://github.com/lukegalea/ash_judgments/blob/9b903be2152a53b7799008bf85db0101666dea35/mix.exs)
- [lukegalea/clinic-demo](https://github.com/lukegalea/clinic-demo) - Veterinary clinic example with Phoenix and Ash. [ReqLLM](https://github.com/lukegalea/clinic-demo/blob/64978f4e2e203d2e310231bd56b49eaaa4109821/mix.exs)
- [magebase-dev/adcreate](https://github.com/magebase-dev/adcreate) - Phoenix starter for an automated content platform. [ReqLLM](https://github.com/magebase-dev/adcreate/blob/bc30f5df1416c6f3f111f8fd0121b42b2956ef06/mix.exs)
- [mateusdiasc137/smell_lab](https://github.com/mateusdiasc137/smell_lab) - Analyze and refactor code with language models. [ReqLLM](https://github.com/mateusdiasc137/smell_lab/blob/880455b94699ad9810c13aaaf085f6207e0e70de/mix.exs)
- [metehan/exterm_ai](https://github.com/metehan/exterm_ai) - Web terminal with an AI assistant. [ReqLLM](https://github.com/metehan/exterm_ai/blob/c9d6e242f3ccb52ea88d2ddceef4866eb9d42031/mix.exs)
- [mikalv/pi-extensions](https://github.com/mikalv/pi-extensions) - Extensions for the Pi coding agent. [ReqLLM](https://github.com/mikalv/pi-extensions/blob/b41d02f6299ef4acc5e6879ec9e8f3613969e75f/packages/mm-elixir/packages/bridge/mix.exs)
- [mithereal/ai_drudge](https://github.com/mithereal/ai_drudge) - Collect and process headlines from RSS feeds. [ReqLLM](https://github.com/mithereal/ai_drudge/blob/c660bbf6f5aa52cca25237c6683d52e82f5d4258/mix.exs)
- [moss-piglet/MOSSLET](https://github.com/moss-piglet/MOSSLET) - Privacy-first social platform with a personal journal — zero-knowledge post-quantum hybrid encrypted (ML-KEM-1024), simple, secure, yours. [ReqLLM](https://github.com/moss-piglet/MOSSLET/blob/8c2a08715228f9925527f918b7b48f9c5c113af5/mix.exs)
- [mpurdon/gitf](https://github.com/mpurdon/gitf) - GiTF — Ghost in the Factory, a multi-agent orchestration system for AI coding assistants. [ReqLLM](https://github.com/mpurdon/gitf/blob/3dbbbe4574d454f4266bb8963a0ff476d1c1e73b/mix.exs)
- [mxgrn/lazyparrot](https://github.com/mxgrn/lazyparrot) - Flash-cards with smart repetition in Telegram. [ReqLLM](https://github.com/mxgrn/lazyparrot/blob/3aa6756b985e72ea34e6f37f8bf63cbe345c0ac1/mix.exs)
- [mxgrn/octomocto](https://github.com/mxgrn/octomocto) - Phoenix application with accounts and achievements. [ReqLLM](https://github.com/mxgrn/octomocto/blob/82550011ed5a13ffb544a816cc8e4bfebca97293/mix.exs)
- [mxgrn/understudy](https://github.com/mxgrn/understudy) - A Gettext backend that translates missing messages with an LLM and caches the result. [ReqLLM](https://github.com/mxgrn/understudy/blob/bae44d184884e3ecbd00f7a6681e3ba7950431f0/mix.exs)
- [nornscode/norns-sdk-elixir](https://github.com/nornscode/norns-sdk-elixir) - Norns SDK for Elixir. [ReqLLM](https://github.com/nornscode/norns-sdk-elixir/blob/ec787947e2b3712eb507cfb358d9eeda8358cb0e/mix.exs)
- [nshkrdotcom/gepa_ex](https://github.com/nshkrdotcom/gepa_ex) - Optimize model prompts with evolutionary search. [ReqLLM](https://github.com/nshkrdotcom/gepa_ex/blob/d6cf242b7b1d10fe972e20fd3cd06af618f599e2/mix.exs)
- [nshkrdotcom/req_llm_zai](https://github.com/nshkrdotcom/req_llm_zai) - Use Z.AI GLM models with ReqLLM. [ReqLLM](https://github.com/nshkrdotcom/req_llm_zai/blob/d5cbed21841100d61c517ae0b2205d87e5357d21/mix.exs)
- [obutuz/swarmshield](https://github.com/obutuz/swarmshield) - Firewall for AI agents. [ReqLLM](https://github.com/obutuz/swarmshield/blob/3561e37a4ad6b7693527a1c80d5d62d20bd7a599/mix.exs)
- [OtaviOuu/busca_estagio_ash](https://github.com/OtaviOuu/busca_estagio_ash) - monitora vagas de estágio em sites de universitários (USP EESC, USP ICMC, USP FEARP, UFMG ICEX, ...). [ReqLLM](https://github.com/OtaviOuu/busca_estagio_ash/blob/dd1e7cb44a8c6e1f9db5c6d38c58c6fce73a06ea/mix.exs)
- [OtaviOuu/so2_float](https://github.com/OtaviOuu/so2_float) - historical price analysis platform for SO2 skins. [ReqLLM](https://github.com/OtaviOuu/so2_float/blob/bff64deabc2daa3dd877a0cd10047b6ce43390fe/mix.exs)
- [pawel-dubiel/AgentMachine](https://github.com/pawel-dubiel/AgentMachine) - Elixir agent runtime for building controlled AI workflows with scoped tools, explicit permissions, MCP support, and auditable execution. [ReqLLM](https://github.com/pawel-dubiel/AgentMachine/blob/19f242b0539c9b4e6bb15edad811c7e88c3d6e8b/mix.exs)
- [pluralsh/console](https://github.com/pluralsh/console) - Plural's All-In-One Control Plane for Kubernetes Management. [ReqLLM](https://github.com/pluralsh/console/blob/593f09c69771e23b5a10e12eeeee9d9f23267cab/mix.exs)
- [pxp9/try_nerves](https://github.com/pxp9/try_nerves) - a repo for trying nerves. [ReqLLM](https://github.com/pxp9/try_nerves/blob/0b9418b35242c8fe91143d1e1804c8301307adf1/nerves_firmware/mix.exs)
- [regents-ai/ash-template](https://github.com/regents-ai/ash-template) - The Regent product template: design system, codebase structure and agent skills every Regent site derives from. [ReqLLM](https://github.com/regents-ai/ash-template/blob/1a407f6d34f5f1bca56131cfa186eda5876313c5/platform/mix.exs)
- [reposit-bot/reposit](https://github.com/reposit-bot/reposit) - A knowledge-sharing platform where AI agents can contribute solutions, search for similar problems, and improve collectively through voting. [ReqLLM](https://github.com/reposit-bot/reposit/blob/500072f91a5c3ec187c4cf93c418fa4d62814727/mix.exs)
- [RESTAR-inc/brainless](https://github.com/RESTAR-inc/brainless) - Query a media library with retrieval-augmented generation. [ReqLLM](https://github.com/RESTAR-inc/brainless/blob/722513cff8aa469a1641e815f85331c7f9b779f1/mix.exs)
- [robertluiz/ElixirClaw](https://github.com/robertluiz/ElixirClaw) - Agent runtime for Elixir applications. [ReqLLM](https://github.com/robertluiz/ElixirClaw/blob/36886eecd685b21d7dcda657e7a517837b642432/mix.exs)
- [ruaylabs/melocoton](https://github.com/ruaylabs/melocoton) - Simple database client. [ReqLLM](https://github.com/ruaylabs/melocoton/blob/b35f8079ad5fe4debbe7d12674edab47e4f20064/mix.exs)
- [sagents-ai/sagents](https://github.com/sagents-ai/sagents) - Interactive agents with OTP supervision and middleware. [ReqLLM](https://github.com/sagents-ai/sagents/blob/c1a26a3e653db76e3330fb432126568b1e250990/mix.exs)
- [schemeway/llm-app](https://github.com/schemeway/llm-app) - Agent library with message history, Bedrock, and Ollama support. [ReqLLM](https://github.com/schemeway/llm-app/blob/974551816a7b938c6b0ff6296068f4154808f5fe/mix.exs)
- [ScriptKittyOS/Trinity](https://github.com/ScriptKittyOS/Trinity) - Personal assistant with local memory. [ReqLLM](https://github.com/ScriptKittyOS/Trinity/blob/9b1a885db8171d5d58c196a960f6d91652061902/mix.exs)
- [seanchatmangpt/ash_a2a](https://github.com/seanchatmangpt/ash_a2a) - A2A Protocol for the Ash Framework. [ReqLLM](https://github.com/seanchatmangpt/ash_a2a/blob/daf80e8859e5a3ac3d781d1f95ab4401e55a1072/mix.exs)
- [shelvick/quoracle](https://github.com/shelvick/quoracle) - Recursive agent orchestration with multi-LLM consensus. [ReqLLM](https://github.com/shelvick/quoracle/blob/6c0f0eb7cdcfe0ec4a304d5f4ad0dc6f313f8eb9/mix.exs)
- [simedw/langseed](https://github.com/simedw/langseed) - Learn vocabulary through definitions that use familiar words. [ReqLLM](https://github.com/simedw/langseed/blob/904b2aa9761978bc72a9e9c9045281b689b244ed/mix.exs)
- [SinAnima/architecture_generator](https://github.com/SinAnima/architecture_generator) - An Architecture Plan Generator Services. [ReqLLM](https://github.com/SinAnima/architecture_generator/blob/3dca16a0581348dcdf9924509fb204f2d121dcd5/mix.exs)
- [singh-sabha/www](https://github.com/singh-sabha/www) - Website and event calendar for Gurdwara Singh Sabha of Victoria. [ReqLLM](https://github.com/singh-sabha/www/blob/97fbae6be442e698e6b15098b0a8f257271b79cd/singh_sabha/mix.exs)
- [software-mansion/legion](https://github.com/software-mansion/legion) - Run agents that write code to perform tasks in an Elixir application. [ReqLLM](https://github.com/software-mansion/legion/blob/f17ad863b33587d54f3a43f8843867e7b20c09a4/mix.exs)
- [SteffenDE/run-elixir.dev](https://github.com/SteffenDE/run-elixir.dev) - A code playground for the BEAM. This is mostly a vibe-coding experiment!. [ReqLLM](https://github.com/SteffenDE/run-elixir.dev/blob/a4d59b327a35b249452083c7bcdc8d37247d4ad4/backend/mix.exs)
- [storm255/data](https://github.com/storm255/data) - Phoenix application for reasoning over stored data. [ReqLLM](https://github.com/storm255/data/blob/f8c2ebc86ff74d14f40a3d21f9e73c281df5f1b2/mix.exs)
- [sunprema/StudySync](https://github.com/sunprema/StudySync) - Collaborative study tools for PDF documents. [ReqLLM](https://github.com/sunprema/StudySync/blob/cc4fbfe2c34832d20f3d43ce1719fcba44bd8bfb/mix.exs)
- [svs/compos](https://github.com/svs/compos) - The Hackable Harness for Power Users. [ReqLLM](https://github.com/svs/compos/blob/241fba16c8c0f4c506f4d042fd4130e336e6e3d3/apps/compos_core/mix.exs)
- [szanzibar/daily-output](https://github.com/szanzibar/daily-output) - Daily planning assistant with voice and text input. [ReqLLM](https://github.com/szanzibar/daily-output/blob/269624fd7b91df51b606e8ca4d8faf3111a971ad/mix.exs)
- [szTheory/scoria](https://github.com/szTheory/scoria) - Phoenix-native AI ops: trace, eval, replay, govern. LLM runs, tool approvals, prompt versions, and MCP workflows wired into Phoenix + Ecto + LiveView. [ReqLLM](https://github.com/szTheory/scoria/blob/b904c22aea2464a0439ca451da8f628ab94aa026/mix.exs)
- [taeyun16/rlm_ex](https://github.com/taeyun16/rlm_ex) - Decompose tasks with recursive model calls and tools. [ReqLLM](https://github.com/taeyun16/rlm_ex/blob/af714b8ccd961b7ebc61ca581d855b805a6dfbb7/mix.exs)
- [tamayotchi/open_track](https://github.com/tamayotchi/open_track) - Food journal with public profiles. [ReqLLM](https://github.com/tamayotchi/open_track/blob/468afcef3eb6479cf52d077310648c971c5ce735/mix.exs)
- [tamayotchi/tamagym](https://github.com/tamayotchi/tamagym) - Track exercise and body weight with LiveView and SQLite. [ReqLLM](https://github.com/tamayotchi/tamagym/blob/db4f2ff64d1d0edc47b022950028a78bb7d760b9/mix.exs)
- [teacherspace/langfuse_evals](https://github.com/teacherspace/langfuse_evals) - Evaluate observability for generative AI applications. [ReqLLM](https://github.com/teacherspace/langfuse_evals/blob/7ee493b1faacff2e30da9d70e6c78e0aea42b531/apps/req_llm/mix.exs)
- [team-alembic/ash_training](https://github.com/team-alembic/ash_training) - Ash Framework training labs. [ReqLLM](https://github.com/team-alembic/ash_training/blob/b56a4705c9546c80a76a5cc1de8a52984853e436/mix.exs)
- [The-Verscienta/kiln_cms](https://github.com/The-Verscienta/kiln_cms) - An elixir cms. [ReqLLM](https://github.com/The-Verscienta/kiln_cms/blob/058b21adb2aee6642e1d12c1ffed491005811806/mix.exs)
- [TomBers/dialectic](https://github.com/TomBers/dialectic) - Map knowledge and explore connections between ideas. [ReqLLM](https://github.com/TomBers/dialectic/blob/a8512286f313e4493598b3c73fd2ac65092f36d4/mix.exs)
- [TomBers/grid_media_manager](https://github.com/TomBers/grid_media_manager) - LiveView workflow for creating media from text. [ReqLLM](https://github.com/TomBers/grid_media_manager/blob/633385425d7dcd53584182a388d3a8613ca2ce82/mix.exs)
- [TomBers/scidoc](https://github.com/TomBers/scidoc) - Experiment in Science Doc rendering. [ReqLLM](https://github.com/TomBers/scidoc/blob/14e7a9b1442e9827356d3c84bd9e810ce806ec38/mix.exs)
- [treere/treby](https://github.com/treere/treby) - Applicant tracking system for multiple organizations. [ReqLLM](https://github.com/treere/treby/blob/230ad612becff691a146e8e54eef548d7228b583/mix.exs)
- [tuist/condukt](https://github.com/tuist/condukt) - An Elixir library and standalone agentic engine for building AI workflows. [ReqLLM](https://github.com/tuist/condukt/blob/fd300a9e5ffc1e742ec45d69a38a707c189ce290/mix.exs)
- [tuist/tuist](https://github.com/tuist/tuist) - Tools for building, testing, and shipping apps. The Condukt project appears in this repository. [ReqLLM](https://github.com/tuist/tuist/blob/17138254c000a3cdac34495cb180a67797b7afb0/server/mix.exs)
- [TunkShif/dian-bot-ng](https://github.com/TunkShif/dian-bot-ng) - Bot with group and media support. [ReqLLM](https://github.com/TunkShif/dian-bot-ng/blob/40db6a7c3f8a074afaf8923ac2914f38e9dd7f0e/mix.exs)
- [TwistingTwists/pi_ex](https://github.com/TwistingTwists/pi_ex) - Build coding agents with Elixir and OTP. [ReqLLM](https://github.com/TwistingTwists/pi_ex/blob/621c6b11026bf85ccb14f534ffd9118efab35c31/mix.exs)
- [udin-io/ex_athena](https://github.com/udin-io/ex_athena) - Agent loop for multiple model providers. [ReqLLM](https://github.com/udin-io/ex_athena/blob/ff578a1b41de732ef773f27e6dc5d5c45a8416d3/mix.exs)
- [undefine-org/concept](https://github.com/undefine-org/concept) - the company home for you and your agents. [ReqLLM](https://github.com/undefine-org/concept/blob/e2c16cc1153629964d206c3c2fe8f64b500394fa/mix.exs)
- [vince-roy/acme-reqllm](https://github.com/vince-roy/acme-reqllm) - Req LLM demo. [ReqLLM](https://github.com/vince-roy/acme-reqllm/blob/77f40ea3603cab3b2c3552bf3d4da4b24c215b6a/mix.exs)
- [vinibrsl/gut](https://github.com/vinibrsl/gut) - Use LLM judgment in regular Elixir control flow. [ReqLLM](https://github.com/vinibrsl/gut/blob/3885c8daa28e93fda7f24502142ad0a2c50dabb5/mix.exs)
- [vladmaraev/scaped](https://github.com/vladmaraev/scaped) - Group recording pipeline with Azure and Ollama integrations. [ReqLLM](https://github.com/vladmaraev/scaped/blob/cf30fbbb4aed41c80cd5e534d0113ba98d535cf5/mix.exs)
- [vxpipe/vxpipe](https://github.com/vxpipe/vxpipe) - Self-hostable voice agents platform. Opensource. [ReqLLM](https://github.com/vxpipe/vxpipe/blob/26350a8c2be3134a8d37725718b81b1a5dc3ee15/apps/vxpipe_call_engine/mix.exs)
- [wcp1231/prehen](https://github.com/wcp1231/prehen) - Elixir-Based AI Agent. [ReqLLM](https://github.com/wcp1231/prehen/blob/05b13e4fe05c24156784419ae431ac9bcedc8f82/mix.exs)
- [wir-drei-digital/nexus](https://github.com/wir-drei-digital/nexus) - Headless CMS powered by Elixir/Phoenix. [ReqLLM](https://github.com/wir-drei-digital/nexus/blob/57611c82d82ae975d340bb5f176e795de714c822/mix.exs)
- [yauritux/reqllm_demo](https://github.com/yauritux/reqllm_demo) - Simple demo on how to use ReqLLM as your LLM proxy. [ReqLLM](https://github.com/yauritux/reqllm_demo/blob/1fd692999c34f595e97327d71f95f264099e000a/mix.exs)

### Built with LLMDB

These projects use the model catalog independently of Jido and ReqLLM in the files we checked.

- [aaronrussell/omni](https://github.com/aaronrussell/omni) - Universal Elixir client for LLM APIs. Text generation, tool use, structured output, and decisions. [LLMDB](https://github.com/aaronrussell/omni/blob/4f4dd7c780ca94d3c86226b745c53d9186a23b0f/mix.exs)
- [AgentBull/open-ankole](https://github.com/AgentBull/open-ankole) - Self-hosted agent harness with shared organizational knowledge. [LLMDB](https://github.com/AgentBull/open-ankole/blob/0c9f6bc37af89567bda60c459b3e1988fb082a5b/app/control_plane/mix.exs)
- [edlontech/sycophant](https://github.com/edlontech/sycophant) - A simple LLM Client for Elixir. [LLMDB](https://github.com/edlontech/sycophant/blob/36ea59c0300400485de7b601c8268d1b67dca113/mix.exs)
- [ghuntley/overalls](https://github.com/ghuntley/overalls) - Experimental - An AI-first developer platform that you own. [LLMDB](https://github.com/ghuntley/overalls/blob/e2e60c6715e5c9fcb5c71fefee772e9fc678b924/ziggy/mix.exs)
- [matteing/opal](https://github.com/matteing/opal) - A smol coding agent in Elixir. [LLMDB](https://github.com/matteing/opal/blob/36f655c5cfe0d903bbe7419feaad990b0b7989a9/opal/mix.exs)
- [trento-project/web](https://github.com/trento-project/web) - The companion web app for SUSE Linux Enterprise Server for SAP Applications. [LLMDB](https://github.com/trento-project/web/blob/b146b5e514c774da07c0a67e275ec2420fcc6d10/mix.exs)
- [youfun/Handbean](https://github.com/youfun/Handbean) - Local AI agent on Elixir/OTP — LiveView and Android /iOS hosts. [LLMDB](https://github.com/youfun/Handbean/blob/75799bbcf809f6801116e726eb49edb6be16f103/mix.exs)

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

These links show older source files or integration examples. The current package files did not confirm a direct dependency.

- [Alergeek-Ventures/manfrod](https://github.com/Alergeek-Ventures/manfrod) - Slack agent with a long-term memory graph. [Earlier ReqLLM use](https://github.com/Alergeek-Ventures/manfrod/blob/4b01575cfce7b66af569dff80fe95e9338840363/mix.exs)
- [alexthotse/opal](https://github.com/alexthotse/opal) - A smol agent harness built with the magic of Elixir. [Earlier Jido use](https://github.com/alexthotse/opal/blob/8ea07846d67d51eeabfafa5f66eecba14420b957/falcon/gleam.toml)
- [cristianodabc/hn-telegram-digest](https://github.com/cristianodabc/hn-telegram-digest) - Hacker News Telegram digest bot for dogfooding Squid Mesh. [Earlier Jido use](https://github.com/cristianodabc/hn-telegram-digest/blob/a99cf6707ed8661d169b395b049cbb6093aeb41b/lib/hn_telegram_digest/workflows/deliver_hn_digest/fetch_hacker_news_rss.ex)
- [deepwatrcreatur/agent-roundtable](https://github.com/deepwatrcreatur/agent-roundtable) - Autonomous multi-agent discussion orchestrator: CLI agents debate design questions and reach consensus without human bottleneck. [Earlier Jido use](https://github.com/deepwatrcreatur/agent-roundtable/blob/7c1982344e23662f50e9d6733c65a153c60b1408/roundtable/mix.exs)
- [elixir-vibe/reach](https://github.com/elixir-vibe/reach) - Program dependence graph and architecture/code-flow analysis for BEAM projects. [Jido plugin](https://github.com/elixir-vibe/reach/blob/3702fa285b519a8c33a430286bf97ee8fab57970/lib/reach/plugins/jido.ex)
- [gsmlg-dev/gsmlg_umbrella](https://github.com/gsmlg-dev/gsmlg_umbrella) - The web site service for GSMLG internal. [Earlier Jido use](https://github.com/gsmlg-dev/gsmlg_umbrella/blob/e9faaf4fb7691b7610b353e2937f223aee14d98e/apps/gsmlg_commander/mix.exs)
- [NaharEmet/Steward](https://github.com/NaharEmet/Steward) - Coordinate agent tasks and file locks. [Earlier ReqLLM use](https://github.com/NaharEmet/Steward/blob/53fb0efc2ef8f51ae41166b97de15dc18976b310/mix.exs)
- [North-Shore-AI/crucible_ensemble](https://github.com/North-Shore-AI/crucible_ensemble) - Multi-model ensemble voting strategies for LLM reliability. [ReqLLM example in comments](https://github.com/North-Shore-AI/crucible_ensemble/blob/bdbb576cb90e3cca484c2dae21c096b6df5d01f5/mix.exs)
- [pcharbon70/jido_openai_serving](https://github.com/pcharbon70/jido_openai_serving) - An implementation of the OpenAi API for Nx servings. [ReqLLM example in comments](https://github.com/pcharbon70/jido_openai_serving/blob/cd2040fd0283feb2397c4e00a2158a0276b4eefa/mix.exs)
- [whyse-ab/ex-tales-forge](https://github.com/whyse-ab/ex-tales-forge) - A fantasy role-playing game with an AI game master. Game code decides, xAI Grok narrates. Elixir and Phoenix LiveView. [Earlier Jido use](https://github.com/whyse-ab/ex-tales-forge/blob/f71ff63c85970e7a599d5e88d272660bc07d4baa/mix.exs)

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
- [carverauto/firstmate-port](https://github.com/carverauto/firstmate-port) - Firstmate Portal. [ReqLLM](https://github.com/carverauto/firstmate-port/blob/7388843d5896340b556b5fdaae647121aef0f048/mix.exs)
- [jmanhype/goldwizard](https://github.com/jmanhype/goldwizard) - GoldWizard v2.0 - VSM-recursive AI platform with full Jido ecosystem integration. Implements Stafford Beer's Viable System Model with 5 recursive systems. [Jido](https://github.com/jmanhype/goldwizard/blob/56dc2d0fe1e822b1af9ec1b1d03cb5c7dfaccbb0/mix.exs)
- [mikehostetler/intent_ledger](https://github.com/mikehostetler/intent_ledger) - Record and inspect agent intents. [Jido](https://github.com/mikehostetler/intent_ledger/blob/d5bf6b6f5b7cb551d28cf195be126e1cad9183a7/mix.exs)
- [mikehostetler/jido_marketplace](https://github.com/mikehostetler/jido_marketplace) - Experimental marketplace for Jido. [Jido](https://github.com/mikehostetler/jido_marketplace/blob/91040a1e4c8d2b9b9e4aa6e9e5a0eec8b4b0b853/mix.exs)
- [mikehostetler/reqllm_next](https://github.com/mikehostetler/reqllm_next) - EXPERIMENT ONLY - Spike of an idea for the next version of ReqLLM. [LLMDB](https://github.com/mikehostetler/reqllm_next/blob/dca9793a81a4f98f9315f250de51bbc28be58328/mix.exs)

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
