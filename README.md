<div align="center">

# Awesome Code World Models

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Stars](https://img.shields.io/github/stars/yifliu3/awesome-code-world-models?style=social)](https://github.com/yifliu3/awesome-code-world-models/stargazers)
[![License: CC0](https://img.shields.io/badge/License-CC0%201.0-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**A curated collection of code world models: executable dynamics, programmatic simulation, and coding agents that build and reason about worlds.**

代码世界模型论文与资源精选：可执行动力学、程序化仿真，以及通过编程构建和理解世界的智能体。

</div>

**762 papers** and **24 project releases**.

**Last literature search: December 31, 2026.** This is a curated snapshot, not an exhaustive survey or an automatically maintained feed.

## Contents

- [Scope and taxonomy](#scope-and-taxonomy)
- [Start here](#start-here)
- [Project releases and rendering infrastructure](#project-releases-and-rendering-infrastructure)
- [Code-driven world evolution and physical reasoning](#code-driven-world-evolution-and-physical-reasoning)
- [Learning executable dynamics and planning](#learning-executable-dynamics-and-planning)
- [GUI world models](#gui-world-models)
- [Executable scene and 4D world construction](#executable-scene-and-4d-world-construction)
- [Related symbolic and neurosymbolic planning](#related-symbolic-and-neurosymbolic-planning)
- [Benchmarks and evaluation](#benchmarks-and-evaluation)
- [Adjacent renderers, perspectives, and data engines](#adjacent-renderers-perspectives-and-data-engines)
- [Research questions](#research-questions)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Scope and taxonomy

Here, a **code world model** uses an executable program to represent environment state, transition rules, physical mechanisms, or action-conditioned observations. A coding agent can synthesize, test, and revise this program; a planner or renderer can then execute it.

This working definition organizes the list; it is not a claim that every included paper or project adopts the same terminology.

| Label | Included work | Important distinction |
| :--- | :--- | :--- |
| **Core** | Synthesized executable dynamics, code-based physical representations, and code-driven world evolution | The program itself represents the world or its evolution. |
| **GUI** | Renderable interface prediction and executable app/computer-environment synthesis | Next-screen rendering, app reconstruction, and environment synthesis have different modeling objectives. |
| **Construction** | Executable 3D scenes and 4D simulation programs | Scene reconstruction alone does not establish learned transition dynamics. |
| **Related** | PDDL, graph, and neurosymbolic models used for simulation or planning | Symbolic models need not be general-purpose code world models. |
| **Benchmark** | Evaluation of executable worlds, generated domains, or state-grounded planning | A benchmark may supply rather than learn a world model. |
| **Perspective** | Generative rendering, engine-verified data generation, and browser-backed coding | Relevant infrastructure or arguments, not equivalent executable-dynamics architectures. |
| **Release** | Official projects and rendering infrastructure explicitly connected to code-defined worlds | A paper is optional; a renderer is not itself an executable dynamics model. |

**Not included by default:** generic coding agents, ordinary code-generation benchmarks, purely pixel/latent world models, and static graphics generation without an explicit executable-world connection. Likewise, models of *program execution* are a separate topic unless they model an external environment.

**Entry conventions**

- Paper dates are the first-submission dates reported on the arXiv abstract pages, not dates inferred from identifiers or later revisions. Paper entries are newest-first within each category.
- Summaries describe the authors' proposed method; inclusion is not an independent validation of results.
- Paper links are primary sources. Repository links are author-linked resources; their presence does **not** guarantee a complete, runnable code release.
- When no official resource was verified, only the paper is linked. Publication venues are omitted unless separately checked; do not infer peer-review status from inclusion.
- Project releases need only a verified name and official release, repository, or project URL; a paper is optional. Their verification dates are not publication dates. Announcements, placeholder repositories, and runnable code releases are distinguished, and projects are counted separately from papers.
- See [SOURCES.md](SOURCES.md) for search coverage, provenance, and limitations.

## Start here

Suggested reading paths, rather than a ranking:

1. **Origins → program synthesis:** WorldCoder → GIF-MCTS / CWMB → TheoryCoder → PoE-World; compare OPINE-World for uncertain abstractions and RoleWorld for transferable role-level rules.
2. **Coding agent → persistent visual world:** Code World Model → Programmable World Model → CoDeR → AgentGarten → Mallea; compare Matrix-Game 4.0, State World Models, and BoxWorld for interaction-rule execution and rendering.
3. **Physical reasoning → executable representation:** Code as Worlds → Code2Worlds; compare their reasoning and generation objectives, then Code2Worlds-2 for simulator-compatible scenes and PhysEvolve for verified counterfactual training.
4. **Online discovery → planning:** PatchWorld → Tycho → Twin → Kepler → Memento 3; compare EMPIRIC's learned residual mechanisms on top of a physics engine.
5. **Evaluation:** Text2World → WorldCoder-Bench → Video2World; compare WorldSolver for generated physical solvers, World Editing for interventions, PROWBench for program-to-render fidelity, and Ego2World for belief-state planning.

Find the papers and official resources in the categories below. For app environments, compare Code2World's next-screen prediction with Trace2World's behavior reconstruction and WildAWM's cross-interface environment synthesis.

## Project releases and rendering infrastructure

Official projects connected to code-defined worlds, including projects without a verified paper. Dates below record resource checks, not necessarily first release; entries are newest-checked first. These resources are counted separately from the paper list.

| Project | Organization | Verified on | Official resources | Release status |
| :--- | :--- | :--- | :--- | :--- |
| **CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback** | HKBU Knowledge Computation Lab | 2026-12-30 | [Repository](https://github.com/HKBU-KnowComp/CodeWM-RL) · [LoRA adapters](https://huggingface.co/HKBU-KnowComp/CodeWM-RL) · [Data and evaluation logs](https://huggingface.co/datasets/HKBU-KnowComp/CodeWM-RL) | Synthesis, replay verification, training, planning, and evaluation source plus adapter/data file listings are available. Requires separate base models and dependencies; closed-model traces and frontier-distilled adapters are omitted. The dataset viewer reports a schema error, although file listings are accessible. The associated paper is now listed under learning executable dynamics; arXiv v1 is December 28, 2026. No end-to-end reproduction verified. |
| **AeroWorld-Agent** | FishBall30 | 2026-12-28 | [Repository](https://github.com/FishBall30/AeroWorld-Agent) · [Rule synthesis](https://github.com/FishBall30/AeroWorld-Agent/blob/main/agents/agent2_synthesizer.py) · [Predictive scheduler](https://github.com/FishBall30/AeroWorld-Agent/blob/main/downstream_mpc/wm_mpc_controller.py) | Synthetic aerial-network simulator, constrained rule synthesis, bounded Z3 checks, rollout planning, tests, and desktop source are available. CPU examples have installation instructions; optional neural training requires separate weights and GPU dependencies. Verification covers declared local abstractions, not complete network behavior or real deployments. No standalone arXiv paper or end-to-end run verified. |
| **World2Code (formerly inverseCWM)** | Westlake AGI Lab and Zhejiang University | 2026-12-26 | [Project](https://kevinwang363.github.io/World2Code/) · [Demo repository](https://github.com/Westlake-AGI-Lab/World2Code) · [Runtime source](https://github.com/Westlake-AGI-Lab/World2Code/tree/main/runtime) | Six browser worlds, live-control runtimes, proxy recordings, and rendering prompts are available. Full agent source is coming soon; rendered comparison films remain prerecorded. The former project page directs here, and the old repository is unavailable. The associated paper has a December 24, 2026 arXiv v1; no reconstruction pipeline or demo was executed. |
| **StreamRender-H3** | NVIDIA | 2026-12-25 | [Project](https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/) · [Runtime source](https://github.com/NVlabs/Sana/tree/sol-engine/models/streamrender_h3) · [Model assets](https://huggingface.co/Efficient-Large-Model/StreamRender-H3) | Engine, streaming runtime, causal decoder, and deployment source plus model-file listings are available. The default deployment uses eight GPUs and requires substantial model assets and compatible CUDA kernels. The associated paper is now listed under adjacent renderers; arXiv v1 is December 23, 2026. No deployment was reproduced. |
| **CWM-MemBench** | langzirui3-sys | 2026-12-23 | [Repository](https://github.com/langzirui3-sys/CWM-MemBench) · [Evaluation source](https://github.com/langzirui3-sys/CWM-MemBench/tree/main/v1) · [Renderer-independent contract](https://github.com/langzirui3-sys/CWM-MemBench/blob/main/v3/DATA_CONTRACT_V3.md) | Scoring code, protocol manifests, scene-construction scripts, adapters, and tests are available. Original videos, depth/mask assets, and model weights are omitted; evaluation requires external assets and scorer dependencies. Diagnostic revisit scores use first-visit references rather than external real-world truth. No standalone paper or end-to-end reproduction verified. |
| **TwinRUA: Test-Time Planning for Robotics with Executable World Models** | Shanghai Artificial Intelligence Laboratory and collaborators | 2026-12-22 | [Project](https://ericsanchezok.github.io/twinrua/) · [Repository](https://github.com/EricSanchezok/twinrua) · [Technical report](https://ericsanchezok.github.io/twinrua/TwinRUA.pdf) · [Deployment guide](https://github.com/EricSanchezok/twinrua/blob/main/docs/robodojo.md) | Scene-modeling, parallel planning, calibration, evaluation, and replay source are available. Live runs require external RoboDojo assets, perception models, an RTX-capable Linux host, Docker, simulator dependencies, and model access. No arXiv first-submission date or end-to-end reproduction was verified; tracked as a project release. |
| **Artifax (artifax-agent)** | sys1own | 2026-12-19 | [Repository](https://github.com/sys1own/artifax-agent) · [Simulator compiler](https://github.com/sys1own/artifax-agent/tree/main/artifax_agent/sim) · [Runtime source](https://github.com/sys1own/artifax-agent/tree/main/crates/artifax_sim_runtime) | System-model composition, deterministic Rust/Python/C++ generation, solver-runtime source, tests, and build guides are available. Requires Python/Rust tooling and model credentials for agent runs. Formal checks are conditional on supplied assumptions; the optional speculative physics pack is not experimentally validated. No standalone paper or end-to-end run verified. |
| **Symbolic World Models (SWM) for Robot Manipulation** | Object Foundation / Evogenesis (eluanshi7) | 2026-12-17 | [Repository](https://github.com/eluanshi7/swm-libero) · [Reproduction guide](https://github.com/eluanshi7/swm-libero/blob/main/docs/reproduce.md) · [Transition rules](https://github.com/eluanshi7/swm-libero/blob/main/swm/rules.py) | Symbolic state, operator rules, evaluation source, tests, and result summaries are available. Several core search/gating/geometry modules are supplied as Linux x86-64 CPython 3.10 binaries. Physical evaluation requires external perception models and LIBERO-Pro data; no deployment or standalone arXiv paper verified. |
| **RendererOS-Cache (formerly CWM-CacheOS)** | RenderOS — Yichen Gong and Ziyang Zhang | 2026-12-15 | [Project and demos](https://renderos.dev/blog.html) · [Announcement repository](https://github.com/renderos-ai/rendereros-cache) · [Citation metadata](https://github.com/renderos-ai/rendereros-cache/blob/main/CITATION.cff) | The previous repository redirects here. Current files contain documentation and demos; the technical paper, runtime package, and adapter weights are marked coming soon. The cache source inspected on December 11 is no longer available at its former path. No standalone arXiv paper or runnable release verified. |
| **LTX-2.5 22B IC-LoRA Layout to Render** | Lightricks | 2026-12-10 | [Model and workflow](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render) · [Inference source](https://github.com/Lightricks/LTX-2/blob/main/packages/ltx-pipelines/src/ltx_pipelines/ic_lora.py) | Public model card, adapter file listing, ComfyUI workflow listing, and inference source are available. Weight access is gated; separate LTX-2.5 base components are required. Renders authored Blender/Unreal layouts; no standalone adapter paper or end-to-end deployment verified. |
| **Navigation Code World Model (NavCWM): Decoupling Semantic Path Planning from Visual Rendering** | Hongjin Chen and collaborators | 2026-12-10 | [Project](https://chenhongjin811.github.io/NavCWM/) · [Partial repository](https://github.com/chenhongjin811/NavCWM-Code) · [Proxies and rollouts](https://huggingface.co/datasets/chenhongjin811/NavCWM) | Proxy-to-RGB adapters and Target-Bench evaluation source are now available, with external renderer weights, benchmark data, and dependencies required. Scene-code synthesis and path planning remain pending. The Construction paper retains its November 30, 2026 v1 date; no full run was reproduced. |
| **EdenLive** | VAST | 2026-12-10 | [Project](https://vast-eden.ai/?p=edenlive) · [Repository](https://github.com/VAST-AI-Research/EdenLive) · [Models](https://huggingface.co/VAST-AI/EdenLive) | Offline and streaming inference source, 5B/14B model files, and game-integration guides are available. Deployment requires external dependencies and compatible GPU resources. The associated paper is now listed under adjacent renderers; arXiv v1 is December 7, 2026. No deployment was reproduced. |
| **SenseNova 6.8 Code2Video** | OpenSenseNova | 2026-12-09 | [Repository](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · [Model and trajectories](https://huggingface.co/sensenova/SenseNova-6.8-Code2Video) · [Simulation guide](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video/blob/main/skills/code-video/crafts/simulations-and-generative.md) | Model shards, production trajectories, rendering/checking tools, and simulation/3D authoring guides are available. Model serving and browser/FFmpeg rendering require external dependencies; no deployment was reproduced. Neural rendering and broader world-model data generation are stated directions, not verified released capabilities. No standalone paper verified. |
| **WorldOS** | mehtama1234 | 2026-12-03 | [Repository](https://github.com/mehtama1234/world-models-os) · [Platform guide](https://github.com/mehtama1234/world-models-os/blob/main/platform/README.md) · [Example models](https://github.com/mehtama1234/world-models-os/blob/main/vision/contracts/api-fixtures.json) | Reference runtime, frontend, transition examples, and tests are available. Executes a restricted Python state language; repairs memorize observed cases. Reference scores and latency values are synthetic or modeled, and physical safety is not established. No standalone paper verified. |
| **Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models** | Jingyu Hu, Haoxuan Cao, Zeyu Zhang, Mingju Gao, and Hao Tang | 2026-12-02 | [Project](https://aigeeksgroup.github.io/Code2RSI/) · [Partial repository](https://github.com/AIGeeksGroup/Code2RSI) · [Isaac Sim guide](https://github.com/AIGeeksGroup/Code2RSI/blob/main/isaac_sim/README.md) | Project demonstrations and Blender-to-USD export, replay, and cloth-simulation source are available. Replay follows baked animation; physics tasks require unbundled task/trajectory inputs and Isaac Sim. The general agent construction loop is not released. The associated paper is now listed under Construction; arXiv v1 is November 30, 2026. |
| **VideoCoS: When Do Executable World States Help Video Reasoning and Generation?** | UNC Chapel Hill | 2026-12-01 | [Project](https://videocos.github.io/) · [Repository](https://github.com/Yui010206/VideoCoS-code) · [Technical report](https://videocos.github.io/assets/paper/VideoCoS.pdf) · [Demo data](https://huggingface.co/datasets/Shoubin/VideoCoS-demo) | Codification, scene-query/edit, and rendering source plus demo data are available. Evaluation scripts are omitted; full reconstruction/rendering requires external models, services, and GPU resources. The associated paper is now listed under benchmarks; arXiv v1 is November 26, 2026. |
| **Mundo: Towards Customizable World Models** | Yihang Luo and collaborators | 2026-12-01 | [Project](https://mundo-world-model.github.io/) · [Author article](https://huggingface.co/blog/Luo-Yihang/mundo-world-model) · [Repository](https://github.com/Luo-Yihang/Mundo) · [Renderer LoRA](https://huggingface.co/Luo-Yihang/Mundo) | Reconstruction/rendering source, interaction examples, and renderer LoRA released November 30. Requires external perception/base models and an authenticated coding agent; renderer deployment defaults to eight GPUs. The associated paper is now listed under Core; no full deployment was reproduced. |
| **Code World Model 2.0 / Invoker-Render** | Inclusion AI, Westlake University, and Zhejiang University | 2026-11-19 | [Project](https://www.inclusion-ai.org/CodeWorldModel/) · [Repository](https://github.com/inclusionAI/CodeWorldModel) · [Deployment guide](https://github.com/inclusionAI/CodeWorldModel/blob/master/docs/INFERENCE.md) · [Models](https://huggingface.co/inclusionAI/invoker-render-1.0) | Streaming inference source, session service, file/browser clients, causal model shards, and bidirectional-teacher LoRA are available. The default deployment uses eight GPUs and requires separate encoder/decoder assets; a complete deployment was not reproduced. The associated paper is now listed under adjacent renderers; training code and data remain pending. |
| **CoCode-World** | IApple233 | 2026-11-14 | [Project](https://iapple233.github.io/CCW/) · [Repository](https://github.com/IApple233/CoCode-World) · [Model](https://huggingface.co/iapple1/CoCode-World-Model) · [Dataset](https://huggingface.co/datasets/iapple1/CoCode-World-Data) | Training/inference source, LoRA weights, a selected paired-video dataset, and proxy-rendering resources are available. Requires external MiniMax-H3 weights; documented generation uses eight GPUs. Recorded world state supports rerendering, not arbitrary new-action simulation; the associated paper is now listed under adjacent renderers. |
| **HolonEngine** | Jonathan Dunlap | 2026-11-12 | [Repository](https://github.com/jadbox/HolonEngine) · [Architecture](https://github.com/jadbox/HolonEngine/blob/main/docs/holon_whitepaper.md) | Experimental pre-alpha Rust compiler and 2D runtime source are available, with build instructions and video examples; requires FFmpeg. The inspected rollout uses built-in dynamics and automatic controls. Interactive control, general game-rule recovery, and the broader 3D roadmap were not verified; no standalone arXiv paper verified. |
| **H3 Streaming VAE Decoder** | SolarX-Team | 2026-11-11 | [Project](https://solarx-team.github.io/H3-Streaming-VAE-Decoder/) · [Repository](https://github.com/SolarX-Team/H3-Streaming-VAE-Decoder) | Streaming decoder source for MiniMax H3 and StreamRender-H3 is available; weights remain external, and optional fused kernels require Blackwell GPUs. Independent decoder extension, not NVIDIA's full renderer; no standalone arXiv paper verified. |
| **Code Video Model** | Microsoft Research | 2026-11-10 | [Project](https://code-video-model.github.io/) · [Repository](https://github.com/code-video-model/CodeVideoModel) · [Technical report](https://code-video-model.github.io/tech_report.pdf) · [Benchmark](https://huggingface.co/datasets/code-video-model/CodeVideoBench) | Scene-generation and rendering source, examples, and benchmark cases are available; requires external model services and MiniMax-H3 weights. No arXiv first-submission date verified; tracked as a project release. |
| **World Model Planning Reliability (WCTR)** | Zhijing Wu | 2026-11-10 | [Repository](https://github.com/ZhijingWu/world-model-planning-reliability) · [Technical note](https://raw.githubusercontent.com/ZhijingWu/world-model-planning-reliability/main/note/Zhijing_Wu_World_Model_Planning_Note_Final.pdf) | Runtime source, an illustrative example, tests, and retained study records are available. Branch isolation covers restricted Python state operations, not arbitrary side effects; no standalone arXiv paper verified. |
| **Streaming Code World Model** | Tingting Liao and Guangyi Liu | 2026-10-28 | [Repository](https://github.com/TingtingLiao/streaming-code-world-model) · [Models](https://huggingface.co/Luffuly/streaming-code-world-model) | Training/evaluation source and streaming LoRA checkpoints are available; requires the upstream CWM runtime and base weights. The documented configuration is not real time. No standalone paper verified. |

**CodeWM-RL** trains small language models to synthesize separate Python state-transition and reward/termination programs from exploration logs. Replay rewards balance action and state-change groups, while a planner executes the combined model; state synthesis uses a reinforcement-trained adapter and outcome synthesis retains a supervised adapter.

**CWM-MemBench** evaluates persistence of rendered code worlds across revisits, object transport, and off-screen state edits. Its diagnostic track checks identity retention and old-location ghosting against locked first-visit references; its separate photoreal track requires external ground-truth RGB. The lightweight release supplies evaluation machinery rather than complete benchmark assets.

**TwinRUA** builds editable physical scene models from robot observations, evaluates candidate motions across varied poses and physical parameters, and updates the model before replanning. The released implementation and technical report are linked by the author project. Its source-provenance documentation distinguishes public code identity from reproduction of historical model-service behavior and reported scores.

**World2Code (formerly inverseCWM)** reconstructs executable object state, interaction rules, and physical mechanisms from video, then conditions video generation on simulated events. Its current release contains six playable proxy worlds and rendering inputs; full agent source is pending, and prerecorded films do not update with live control.

**Artifax** composes proposed physical mechanisms into typed algebraic, implicit, and differential systems, then emits simulator programs using a supplied solver runtime. Its source separates expression checks from numerical execution; formal consistency does not establish that a proposed mechanism matches the physical world.

**Symbolic World Models (SWM) for Robot Manipulation** maintains explicit predicates and STRIPS-style preconditions and effects, using three-valued checks to gate symbolic plans before geometric or learned skills execute them. The repository also describes offline knowledge revision. Supplied transition-rule source establishes an executable symbolic representation; the manuscript remains in preparation and reported benchmark comparisons were not independently reproduced.

**RendererOS-Cache**, previously listed as CWM-CacheOS, proposes reusing diffusion-transformer states across GPU, CPU, and disk tiers using engine-provided camera poses, depth, and dynamic-region masks. The renamed project remains an independent rendering extension; its current announcement and demonstrations do not establish a released runtime or independently verified performance.

**LTX-2.5 22B IC-LoRA Layout to Render** turns an authored 3D viewport animation into an appearance-conditioned video. Blender or Unreal supplies object placement, motion, and camera paths; the adapter renders those controls with reference-frame appearance. Its explicit layout workflow and use in WorldRehearsal connect it to code-defined worlds, without establishing learned dynamics.

**SenseNova 6.8 Code2Video** generates and revises video programs. Its simulation workflow stores rule- or physics-driven states and samples them deterministically for rendering, while its Three.js guide connects explicit scene and camera programs to browser capture. This supports inclusion for executable visual-world authoring; it does not establish learned physical laws or an interactive environment model.

**WorldOS** executes bounded `step(state, action)` programs for environments such as permissions, account transfers, and deployment state, checks invariants, and replays observed counterexamples. Its repair endpoint inserts case-specific transitions; successful replay does not demonstrate a general learned model or validate the broader robotics roadmap.

**Code2RSI** uses execution feedback to revise scene and control programs, while a separate loop updates reusable construction guidance. The public simulator utilities expose only part of this workflow and do not establish a complete recursive-improvement release.

**NavCWM** reconstructs explicit Three.js geometry from partial observations, plans paths against its collision representation, and uses those paths to drive generative or reconstructive rendering. The supplied planning mechanism is distinct from learning unknown dynamics.

**VideoCoS** reconstructs a reusable Blender scene program from video and perception evidence. A separate agent queries its objects and geometry or edits and simulates it for novel views, goal-directed animation, and future prediction; its report distinguishes geometric benefits from limits in history reasoning and physical realism.

**Mundo** reconstructs a proxy scene from context images and refines it with a vision-language agent, representing objects and physical properties in a scene program. A physics engine computes scripted interactions, and a context-conditioned video model renders the simulated trajectories; the released implementation requires separate models, services, and simulation assets.

**Code World Model 2.0 / Invoker-Render** converts engine-generated structural proxies, an appearance reference, and text into streaming video, supporting different proxy detail levels. The upstream engine owns world state and interaction rules; the released renderer maintains bounded visual history rather than discovering executable dynamics.

**CoCode-World** renders synchronized player views from shared geometric proxies, reference appearance, and text. Its released metadata and proxy compiler reconstruct observed game states and camera paths; generating consequences of new actions requires a separate dynamics model or compatible simulator.

**HolonEngine** extracts camera motion, world geometry, actor tracks, and motion parameters from gameplay video into a serialized world. Its supplied runtime advances explicit object and interaction state and renders rollouts; the available source does not establish unrestricted synthesis of unseen game mechanics.

**H3 Streaming VAE Decoder** emits frames as video latents arrive, with cached attention and no future-latent requirement. Its explicit StreamRender-H3 support connects it to code-defined game rendering, while state evolution and video-latent generation remain upstream.

**Code Video Model** generates executable Three.js scene and motion programs, renders proxy videos, and conditions a video model on the proxy during early sampling steps. The report and release concern controlled video generation; they do not establish interactive dynamics discovery.

**World Model Planning Reliability** supplies Witness-Compiled Transactional Rollouts (WCTR), which instruments supported state writes and isolates hypothetical branches of existing Python world models. Agreement is checked against the same program on a full copy, not against ground-truth environment dynamics.

**StreamRender-H3** connects a code game engine that maintains maps, physics, rules, and player feedback to a streaming MiniMax-H3 renderer through semantic frame maps. The published demo is racing-specific; it does not establish learned executable dynamics or generalization to other games.

**EdenLive** renders proxy or reference video streams from coding agents, existing engines, or recorded footage. Its release also includes an EdenGolem skill and frontend for creating coarse playable games; state transitions and interaction rules execute in those upstream programs.

**Streaming Code World Model** extends CWM with causal proxy-conditioned chunk generation and few-step distillation. It is tracked as a separate author-maintained extension, not as the original CWM paper's official repository.

## Code-driven world evolution and physical reasoning

- **[2026-12-29] PixelWorld: Physically Consistent Video Generation with Pixel Programming** — `Core`\
  Writes Python programs that estimate scene structure, advance physical motion, and composite RGB frames, iterating through execution and inspection within an isolated numerical workspace.\
  [Paper](https://arxiv.org/abs/2612.47147) · [Project](https://spherelab.ai/PixelWorld/) · [Example programs](https://github.com/Sphere-AI-Lab/PixelWorld)\
  *Scope and release note: PixelWorld computes dynamics and pixels directly without external physics engines, 3D renderers, or diffusion models. Generated example scripts are available; the full framework and evaluation harness remain forthcoming. Output-format checks do not verify physical correctness.*

- **[2026-12-29] Discovering Efficient Formulas from Code World Models** — `Core`\
  Extracts physical loops from executable web worlds, constructs converged reference solvers, and searches dimensionless symbolic formulas whose numerical accuracy, cost, and denominator behavior are checked before reintegration.\
  [Paper](https://arxiv.org/abs/2612.47064) · [Repository](https://github.com/x66ccff/code-world-formulas)\
  *Scope and release note: Optimizes supplied simulation mechanisms rather than discovering unrestricted environment rules. Formula, benchmark, and verification source are available with numerical, symbolic-regression, and browser dependencies; certification applies within declared domains and assumptions.*

- **[2026-12-28] Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation** — `Core`\
  Builds and extends a shared Blender scene program, advances scripted and simulated events while they are off-screen, and uses a separate critic to revise geometry and motion before rendering synchronized camera views.\
  [Paper](https://arxiv.org/abs/2612.45392) · [Project](https://jzr99.github.io/Evo4D/)\
  *Scope and release note: Combines authored motion with existing physics solvers; it does not infer general transition laws. The project presents demonstrations and GloMo-Bench results, but no implementation or benchmark download was verified.*

- **[2026-12-28] Reelvolve: Recursively Self-Evolving Code-Video Agents** — `Core`\
  Uses controlled experiments and trace replay to revise reusable scene-programming tools and video-conditioning workflows, carrying accepted programs and production lessons across tasks.\
  [Paper](https://arxiv.org/abs/2612.45391) · [Project](https://reelvolve.github.io/) · [Repository](https://github.com/merrick-lei/reelvolve)\
  *Scope and release note: Evolves the construction and rendering workflow for executable 3D scenes. Inference, evaluation, evolution, and replay source are available; CVRSI-Bench remains forthcoming. Full runs require Python 3.12, browser/sandbox dependencies, and external language/video services.*

- **[2026-12-26] Beyond Code or Pixels: Spatiotemporal Orchestration for Controllable Long-Form Video Generation** — `Core`\
  Maintains a scene graph, timeline, and event history across shots, routes editable layers through programmatic rendering or video synthesis, and checks both against shared spatial and temporal constraints.\
  [Paper](https://arxiv.org/abs/2612.42579)\
  *Scope and release note: Polyphony preserves authored scene state and motion across edits and continuations rather than learning physical laws. No official implementation destination was verified.*

- **[2026-12-24] World2Code: Rethinking the Role of Video Diffusion in Code World Models** — `Core`\
  Reconstructs object state, physical properties, interaction programs, and actor policies from video, tests counterfactual rollouts in a shared physics engine, and incorporates newly generated content into the executable world as interaction demands grow.\
  [Paper](https://arxiv.org/abs/2612.41084) · [Project](https://kevinwang363.github.io/World2Code/) · [Demo repository](https://github.com/Westlake-AGI-Lab/World2Code)\
  *Scope and release note: The former inverseCWM project now directs here. Six browser worlds, live-control runtimes, proxies, and rendering prompts are available; full agent source is coming soon. Rendered comparison films remain prerecorded, and no end-to-end reconstruction or rendering run was reproduced.*

- **[2026-12-22] PlayForge: Test-Time Training of Multimodal Agents for End-to-End Game Creation** — `Core`\
  Builds playable games from explicit control and transition specifications, trains a frame selector on playtest traces, and revises a graph of reviewers using replay feedback to repair mechanics while checking retained behavior.\
  [Paper](https://arxiv.org/abs/2612.40781) · [Project](https://3dagentworld.github.io/PlayForge/) · [Repository](https://github.com/3DAgentWorld/PlayForge)\
  *Scope and release note: Synthesizes and repairs executable game behavior within supplied engines, rather than learning general physical laws. Frame-selection and construction/review source are available; local model weights, GPU resources, game benchmarks, engines, and model services remain external dependencies.*

- **[2026-12-16] WorldMax: Agentic Long Video Generation from a Code World** — `Core`\
  Maintains a shared Three.js world, timed object states, and camera paths across film shots; agents derive geometric proxies, appearance references, and prompts, while visible foreground overlap determines which shots can render in parallel.\
  [Paper](https://arxiv.org/abs/2612.25832) · [Repository](https://github.com/jankinf/WorldMax)\
  *Scope and release note: Authored schedules and blocked motion preserve cross-shot state; this does not learn general physical laws. Pipeline and browser-workspace source are available, requiring an authenticated coding agent, image/video services, and rendering dependencies.*

- **[2026-12-16] Vibe-Anime: Making 2D Performances Programmable through a Unified Object Model and Synchronized Spatial Computation** — `Core`\
  Compiles editable 2D characters, actions, and constraints into a program whose evaluated snapshot supplies both rendered frames and queries about pose, support, contact, ownership, and occlusion.\
  [Paper](https://arxiv.org/abs/2612.26712)\
  *Scope and release note: Agent-authored performances use explicit scheduled state and constraints, not learned physical dynamics. No paper-specific implementation destination was verified.*

- **[2026-12-15] Film World Model: Films as Observations of Executable Worlds** — `Core`\
  Compiles a narrative event graph into a shared 3D timeline with persistent entity poses, transfers, and carried-object relationships. Scheduled cameras observe that execution to produce proxies for film generation. Its world evolution is scripted and kinematic; the project’s implementation is pending public release.\
  [Paper](https://arxiv.org/abs/2612.24488) · [Project](https://filmworldmodel.github.io/)

- **[2026-12-14] Just-in-Time Worlds: An Agentic World Model That Grows Where You Go** — `Core`\
  Constructs regions and NPC behavior programs on demand, executes interactions over persistent 3D boxes, and projects their trajectories into controls for a streaming video renderer.\
  [Paper](https://arxiv.org/abs/2612.22951) · [Project](https://volcverse.github.io/JiT-World/) · [Repository](https://github.com/TencentARC/JiT-World) · [Renderer checkpoint](https://huggingface.co/TencentARC/JiT-World)\
  *Scope and release note: The engine supplies supported actions and placement constraints; detailed appearance and motion come from video priors. Construction, replay, and live-interaction source plus a LoRA checkpoint are available; external model services, MiniMax-H3 weights, and GPU resources are required. No deployment was reproduced.*

- **[2026-12-14] HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds** — `Core`\
  Introduces HiDream-A1, whose coding agent builds and edits persistent engine scenes with entity identities, physical parameters, and behavior scripts, then conditions video generation on executed semantic rollouts.\
  [Paper](https://arxiv.org/abs/2612.22396)\
  *Scope and release note: Inclusion concerns HiDream-A1’s programmable world, not the report’s separate HiDream-O1-Video generator. Engine state carries interaction consequences while visual memory carries appearance. No paper-specific implementation destination was verified.*

- **[2026-12-13] EvolveWM: Sustaining Continuous World State Evolution in World Models** — `Core`\
  Synthesizes deterministic state-evolution programs that advance through unseen intervals, converts their states into video conditions, and revises programs and rendering prompts using execution and appearance checks.\
  [Paper](https://arxiv.org/abs/2612.20739) · [Project](https://sanity2023.github.io/EvolveWM_Webpage/)\
  *Scope and release note: State checks test consistency with declared rules rather than measured physical ground truth. Video backbones remain frozen; the project supplies demonstrations without a verified implementation destination.*

- **[2026-12-10] DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation** — `Core`\
  Compiles traffic events and actor missions into executable scenarios, advances explicit vehicle state under responsive controls, and conditions multi-camera video rendering on the resulting trajectories.\
  [Paper](https://arxiv.org/abs/2612.17071) · [Project](https://young-tianyi.github.io/driveverse/) · [Partial repository](https://github.com/young-tianyi/driveverse)\
  *Scope and release note: The motion integrator is supplied rather than learned. Simulation, actor-control, and benchmark source are available; the outer experience-memory refinement loop remains pending and rendering requires external models.*

- **[2026-12-10] PhysHow: Grounding Procedural Knowledge into Physical Experience** — `Core`\
  Turns written procedures into MuJoCo scenes, state-triggered interaction rules, task checks, and expert policies, revising generated programs until idle trials fail and expert rollouts succeed across sampled layouts.\
  [Paper](https://arxiv.org/abs/2612.17324) · [Project](https://physhow.github.io/) · [Repository](https://github.com/PhysHow/PhysHow) · [Released environments](https://huggingface.co/datasets/PhysHow/PhysHow-Studio)\
  *Scope and release note: MuJoCo supplies rigid-body dynamics; generated rules add task-specific effects such as filling, spilling, and breakage. Generation and evaluation source plus 200 environments are available, versus 500 described in the paper. Full use requires external assets, Linux/GPU rendering, and model/container dependencies.*

- **[2026-12-09] WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction** — `Core`\
  Builds and revises versioned scene programs with collision geometry, joints, and reactive rules, executes shared physics for ongoing interaction, and renders each participant’s view from the evolving state.\
  [Paper](https://arxiv.org/abs/2612.15307)\
  *Scope and release note: The scene program and supplied physics govern state transitions while a neural model supplies appearance. No official implementation destination was verified from the paper; reported live editing and rendering performance were not reproduced.*

- **[2026-12-09] AI agents write the fastest GPU molecular dynamics engine** — `Core`\
  Uses coding agents to revise a molecular dynamics engine’s force calculations and integration algorithms, accepting candidate programs through energy, force, temperature, and conservation checks before comparing their runtime.\
  [Paper](https://arxiv.org/abs/2612.15283) · [Repository](https://github.com/acellera/acemd-engine)\
  *Scope and release note: Builds on an existing engine and supplied force fields rather than discovering physical laws. Engine source and verification scripts are available; CUDA, an NVIDIA GPU, and OpenMM are required. The separate ACEMD 5 package is commercial, and no speed or physics result was reproduced.*

- **[2026-12-08] Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation** — `Core`\
  Compiles editable visual programs into timed entity states, camera projections, and proxy-physics trajectories, then rasterizes those controls for a video generator trained on motion graphics.\
  [Paper](https://arxiv.org/abs/2612.13678) · [Project](https://program2video.github.io/)\
  *Scope and release note: The supplied compiler handles bounded physical and kinematic rules; it does not discover dynamics. Shape-dependent interactions can require explicit keyframes. Code and benchmarks are announced, not verified released.*

- **[2026-12-07] Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds** — `Core`\
  Compiles requested traffic events into programs over a shared city simulation, lets surrounding driver agents react to local observations, and renders vehicle views from the resulting state with shared appearance memory.\
  [Paper](https://arxiv.org/abs/2612.11222) · [Project](https://seoul-drive-model.github.io/) · [Announcement repository](https://github.com/naver-ai/seoul-drive-model)\
  *Scope and release note: Driving rules and city data supply the simulation; the method programs scenarios rather than discovering traffic laws. The official repository announces code and models as coming soon.*

- **[2026-12-07] SceneFabric: Compiling Language into Executable Dynamic Scenes** — `Core`\
  Compiles language into scene programs with persistent semantic states, event dependencies, and controllers, then couples their execution to MuJoCo and uses traces to revise rule violations.\
  [Paper](https://arxiv.org/abs/2612.11115)\
  *Scope and release note: The logic layer specifies scene behavior while a supplied physics engine advances rigid bodies; the associated benchmark evaluates executable semantics. No official implementation destination was verified.*

- **[2026-12-07] ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies** — `Core`\
  Builds edit-local Three.js programs for object motion, timing, geometry, and contacts, verifies their rendered event frames, and conditions a video editor on the repaired proxy.\
  [Paper](https://arxiv.org/abs/2612.10888) · [Project](https://yuanhong-zheng.github.io/proxyeditor/) · [Announcement repository](https://github.com/Yuanhong-Zheng/proxyeditor)\
  *Scope and release note: The programs encode planned edits rather than learned physical laws. The repository hosts the project and results; proxy-compiler code, inference code, and renderer weights remain pending.*

- **[2026-12-07] From Editable Task Rules to Robot Videos: A Spatiotemporal Code World Model** — `Core`\
  Uses one bounded temporal task specification to select simulated robot controls, record event clocks, condition visible surface states in video generation, and audit trajectories and rendered outcomes.\
  [Paper](https://arxiv.org/abs/2612.10326) · [Repository](https://github.com/AricLau07/ST-CWM-A-Spatiotemporal-Code-World-Mode)\
  *Scope and release note: ST-CWM uses supplied physics and task operators, not learned dynamics. Control, logic, replay, and audit source are available; the kitchen example searches archived rehearsals, and new photorealistic films require an external renderer.*

- **[2026-12-06] Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing** — `Core`\
  Learns a tool-using intervention policy that edits structured traffic plans, propagates their effects through an explicit trajectory solver, and renders accepted trajectories with scene geometry and instance appearance.\
  [Paper](https://arxiv.org/abs/2612.10094)\
  *Scope and release note: The solver supplies following, crossing, stopping, and pedestrian constraints while preserving unaffected recorded traffic; the policy learns interventions, not new traffic laws. No official implementation destination was verified.*

- **[2026-12-04] CodeV: Taming Video Generation via Agentic Coding** — `Core`\
  Coordinates coding agents to build a shared, time-indexed scene program, checks rendered proxies against motion and state constraints, and conditions a video renderer on the revised execution.\
  [Paper](https://arxiv.org/abs/2612.07890) · [Project](https://codev-project.github.io/) · [Partial repository](https://github.com/robingg1/CodeV)\
  *Scope and release note: Scripted motion and supplied motion assets govern scene evolution; this is not discovery of unknown physical laws. Proxy-harness source and replay examples are available despite the unchecked top-level checklist; CodeV-Render and CodeVid-Bench remain pending.*

- **[2026-12-03] Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming** — `Core`\
  Uses coding agents to create and revise persistent game rules during play, then renders engine-generated RGB proxies with a separate streaming video model.\
  [Paper](https://arxiv.org/abs/2612.05429)\
  *Scope and release note: Inclusion concerns Vidu S3-Game, not the family's avatar or general editing models. By December 8, the paper-linked repository and model page provide Avatar and Editing source and weights; the inspected documentation and model index do not establish a public S3-Game release.*

- **[2026-12-02] CS:WM: A Coactive Code World Model for Multi-Agent Environments** — `Core`\
  Advances joint player actions in a coding-agent-authored Rust game engine and converts its shared persistent state into viewpoint-specific conditions for a neural renderer.\
  [Paper](https://arxiv.org/abs/2612.08155)\
  *Scope and release note: CS:WM implements Counter-Strike-style mechanics; engine fidelity and rendered agreement are separately evaluated. The paper-linked page currently identifies a different dataset paper, so no matching project or implementation release is advertised.*

- **[2026-12-02] Agentic program search for primordial black hole models in single-field inflation** — `Core`\
  Searches executable inflationary-potential functions with persistent coding agents, using numerical background and perturbation solvers to revise candidates against cosmological constraints.\
  [Paper](https://arxiv.org/abs/2612.03968) · [Framework repository](https://github.com/pengzy-cosmo/AgenticEvolve)\
  *Scope and release note: Agents propose the potential and initial conditions while supplied equations and solvers compute their consequences. The linked framework is available, but its inspected examples do not include the paper-specific black-hole search task.*

- **[2026-12-02] Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics** — `Core` · **PhysVideo**\
  Builds declarative rigid-body scenes, compares requested physics with simulated trajectories and measurements of generated video, and uses the discrepancies to repair the program or rerender it.\
  [Paper](https://arxiv.org/abs/2612.03471)\
  *Scope and release note: PyBullet supplies the dynamics; the measurement protocol targets controlled, measurable events rather than arbitrary physical video. No official implementation destination was verified.*

- **[2026-12-01] DominoPlanner: Making Physical Dynamics Programmable in Video Generation** — `Core`\
  Composes solver and scene-program tools into executable physical event plans, verifies their outcomes, and routes the resulting controls to a frozen video generator.\
  [Paper](https://arxiv.org/abs/2612.02403) · [Project](https://infaaa.github.io/DominoPlanner/) · [Benchmark repository](https://github.com/inFaaa/DominoPlanner)\
  *Scope and release note: Supplied tools compute the dynamics; the learned planner chooses their composition. Benchmark tasks and judging code are available, while PhyHarness and planner training code remain pending.*

- **[2026-12-01] FastCWM: Streaming Code World Models That Learn from Their Own Renders** — `Core`\
  Executes compact state-transition patches over persistent 3D proxies in sync with a streaming renderer, using cached states and rendered-feedback checks to train the code policy.\
  [Paper](https://arxiv.org/abs/2612.01144) · [Project](https://alexander-wu.github.io/FastCWM/) · [Announcement repository](https://github.com/Alexander-wu/FastCWM)\
  *Scope and release note: The runtime supplies rigid-body and articulated constraints; retrospective edits can require prefix recomputation. The author-linked project and its repository provide demonstrations and site assets; model weights and implementation remain marked coming soon.*

- **[2026-11-30] StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation** — `Core`\
  Compiles persistent Python object-state updates into entity-specific conditioning and memory operations, then checks generated frames before advancing plans or committing visual memories.\
  [Paper](https://arxiv.org/abs/2611.40451) · [Project](https://colezwhy.github.io/statestream-page/) · [Repository](https://github.com/Colezwhy/StateStream)\
  *Scope and release note: The program records requested changes rather than a continuously corrected physical state estimate; visual consequences remain generated. Inference source requires external LongLive/Wan weights and a separate vision-language model service.*

- **[2026-11-27] Mundo: Towards Customizable World Models** — `Core`\
  Reconstructs an editable object-and-surface scene program from context views, executes agent-specified interactions in MuJoCo, and conditions a video renderer on the resulting proxy trajectories.\
  [Paper](https://arxiv.org/abs/2611.37932) · [Project](https://mundo-world-model.github.io/) · [Repository](https://github.com/Luo-Yihang/Mundo)\
  *Scope and release note: The physics engine supplies transition laws; object geometry and physical parameters are reconstructed or assigned. Inference source and renderer LoRA are available, with external models and agent services required.*

- **[2026-11-25] WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions** — `Core`\
  Estimates object state from generated frames, computes impending collision impulses with an explicit contact controller, and conditions a streaming video model on the resulting velocity changes and persistent object identities.\
  [Paper](https://arxiv.org/abs/2611.34730)\
  *Scope and release note: The controller supplies a frictionless central-collision rule; material behavior, resting contacts, and visual state evolution remain learned. No official implementation destination was verified.*

- **[2026-11-25] Rehearse in 3D, Render in 2D: Physically Consistent and Editable Robot World Models** — `Core` · **RehearsalWorld**\
  Refines neural point-flow predictions with persistent grasp attachments and explicit object constraints, steps an editable particle simulation for material changes, and renders the resulting trajectories from chosen viewpoints.\
  [Paper](https://arxiv.org/abs/2611.34288)\
  *Scope and release note: The base motion prior is learned; supplied constraints and position-based dynamics govern refinement and material edits. This does not synthesize physical laws. No official implementation destination was verified.*

- **[2026-11-25] Toward Social World Models: Emergent Stories and Playable Cinematic Worlds** — `Core` · **Zoooo-WM**\
  Connects social-agent memories and decisions to scene programs that execute character actions, object transfers, and user interventions, then feeds observed outcomes back into the social simulation while rendering cinematic video.\
  [Paper](https://arxiv.org/abs/2611.35062) · [Project](https://research.zoooo.ai/Zoooo-WM)\
  *Scope and release note: Explicit runtime state governs scene execution, while social decisions and visual generation remain learned. The report presents qualitative demonstrations; no method implementation destination was verified.*

- **[2026-11-24] PhysMend: Verification-Guided Program Refinement for Physics-Aware Video Generation** — `Core`\
  Builds typed object and event programs, compiles them into Genesis simulations, and repairs localized physical or visibility failures before passing accepted depth rollouts to a video generator.\
  [Paper](https://arxiv.org/abs/2611.32821)\
  *Scope and release note: Supplied solvers govern the dynamics; verification targets the simulation and conditioning signal, not a guarantee about the final video. No official implementation destination was verified.*

- **[2026-11-24] Simulator-as-Proxy World Model for Robot Manipulation** — `Core` · **SimPWM**\
  Reconstructs robot geometry and object point sets from an initial observation, executes explicit grasp, carry, release, and gravity rules, and compares proxy-conditioned video against the resulting simulator state.\
  [Paper](https://arxiv.org/abs/2611.32786) · [Repository](https://github.com/TingtingLiao/SimPWM)\
  *Scope and release note: Dynamics rules are supplied, and carried objects remain rigid; the video can contradict simulator state. Source and examples are available, but the project page returned HTTP 403 and linked weights HTTP 401 on November 26, 2026.*

- **[2026-11-24] CodeWAM: A Code World Action Model for End-to-End Autonomous Driving** — `Core`\
  Rolls candidate driving plans through a supplied vehicle transition program, measures continuity with prior execution, and combines these consequences with learned scene scores to select the next plan.\
  [Paper](https://arxiv.org/abs/2611.32483) · [Placeholder repository](https://github.com/Zhisheng-researcher/CodeWAM)\
  *Scope and release note: The executable model covers ego motion, while surrounding-scene outcomes remain learned; this does not synthesize driving physics. The author-linked repository contains only a title README.*

- **[2026-11-23] CineAct: Interaction-State Agents for Playable, Branching Film Generation** — `Core`\
  Maintains object ownership, locations, and attributes in a scene graph, checks action preconditions and goal reachability with a symbolic transition engine, and renders accepted changes through verified endpoint images and video generation.\
  [Paper](https://arxiv.org/abs/2611.30613)\
  *Scope and release note: The planned graph advances separately from rendered observations; endpoint verification does not guarantee that intermediate video obeys the transition. No official implementation destination was verified.*

- **[2026-11-23] Constructing physical mechanisms with artificial intelligence** — `Core` · **FieldBridge**\
  Compiles physical equations and their assumptions into structured mechanism records, derives missing terms when proposed transformations fail, and checks constructed models through symbolic identities and numerical dynamics.\
  [Paper](https://arxiv.org/abs/2611.31653) · [Project](https://synthetix-institute.github.io/fieldbridge/) · [Repository](https://github.com/synthetix-institute/fieldbridge)\
  *Scope and release note: FieldBridge source and executable tutorials are available; the corpus-reading and model-compilation pipeline is only partly released. The finite supported transformations do not establish unrestricted autonomous discovery.*

- **[2026-11-20] Zing-1.0: A Playable World System Built on Controllable Rendering** — `Core`\
  Uses coding agents to author TypeScript worlds in WorldKit, executes player actions and interaction rules in the engine, and streams proxy-conditioned video with separate scene and subject appearance references.\
  [Paper](https://arxiv.org/abs/2611.27336)\
  *Scope and release note: In-play appearance prompts do not update engine state. The paper-linked project host failed DNS resolution on November 24, 2026; no implementation or weights destination was verified.*

- **[2026-11-20] SceneRuler: Measuring Physical Quantities in Video via Minimal Sufficient Reconstruction** — `Core`\
  Constructs question-specific scene programs from object tracks and prior facts, selects motion laws from a supplied family, and fits their parameters to measure physical quantities with explicit uncertainty.\
  [Paper](https://arxiv.org/abs/2611.26994)\
  *Scope note: A program read-out can be withheld when the quantity is undetermined, while a separate VLM still returns an answer. No official implementation destination was verified.*

- **[2026-11-18] WorldRuler: Interactive World Modeling under Configurable Rules** — `Core`\
  Executes user-defined triggers, preconditions, and object-state effects in a persistent 3D rule graph, jointly saving rules and state while binding their consequences to regions controlled by a video generator.\
  [Paper](https://arxiv.org/abs/2611.24869) · [Project](https://alaya-lab.github.io/WorldRuler/) · [Announcement repository](https://github.com/AlayaLab/WorldRuler) · [Partial dataset](https://huggingface.co/datasets/AlayaLab/RuleVerse)\
  *Release note: Inference code and weights remain pending; the model destination is a placeholder, and the RuleVerse manifest marks its upload incomplete as of November 20, 2026.*

- **[2026-11-14] GameWM: Toward Next-Generation Video Games with Interaction-Centric World Models** — `Core`\
  Keeps gameplay rules, entity state, and event outcomes in an engine while a proxy-conditioned video model generates interaction detail and appearance from reusable character and skill descriptions.\
  [Paper](https://arxiv.org/abs/2611.19247)\
  *Scope and release note: The reported evaluation uses proxies from held-out recordings, rather than establishing complete interactive-system performance. The paper-linked project and repository returned HTTP 404 on November 18, 2026.*

- **[2026-11-11] Gradient-Aware AI Agents for Autonomous Turbulence Model Discovery via Differentiable CFD** — `Core`\
  Synthesizes analytical, neural, or hybrid turbulence closures inside a supplied differentiable flow solver, using simulated statistics and parameter gradients to revise both model form and fitted parameters.\
  [Paper](https://arxiv.org/abs/2611.16082)

- **[2026-11-06] Video-Coder: Reinforcing Agentic Coding for Video Generation** — `Core`\
  Trains an agent to write and revise executable Blender scene and motion programs, combining execution and video feedback before using rendered drafts to condition a downstream video generator.\
  [Paper](https://arxiv.org/abs/2611.09894) · [Project](https://cywang735.github.io/Video-Coder/) · [Repository](https://github.com/CYWang735/Video-Coder) · [Model](https://huggingface.co/Video-Coder/Video-Coder-9B) · [Training data](https://huggingface.co/datasets/Video-Coder/Train-Data)

- **[2026-11-02] Discovering hierarchical governing equations for community-structured complex network dynamics with LLM agents** — `Core` · **SAGE**\
  Selects and revises candidate function families, fits shared community equations and node-specific residuals, and executes the discovered vector fields for state prediction in networked dynamical systems.\
  [Paper](https://arxiv.org/abs/2611.02816) · [Implementation](https://huggingface.co/tczzx6/LLM-SAGE/tree/main) · [Data](https://huggingface.co/datasets/tczzx6/SAGEdata/tree/main)\
  *Release and scope note: The released workflow covers the synthetic multi-dynamics benchmark and defaults to deterministic agent decisions unless an LLM endpoint is enabled; its state check uses observed neighbors for one-step prediction.*

- **[2026-10-29] Fight World Model: Customizable Combat through Visual Interaction Proxies** — `Core`\
  Executes combat rules in a stateful engine and compiles attempted actions, hit reactions, and health changes into identity-aligned visual proxies, enabling rule edits while reusing the same video renderer.\
  [Paper](https://arxiv.org/abs/2610.40607) · [Project](https://fight-world-model.github.io/) · [Announcement repository](https://github.com/fight-world-model/FWM)\
  *Release note: The official repository provides an overview; inference code and pretrained weights remain on its release roadmap as of November 10, 2026.*

- **[2026-10-29] Wizard: Manipulate Any World in Real Time via Agentic Control** — `Core`\
  Combines generated scene-editing programs with a fixed combat controller that resolves hits, health, and cooldowns, rendering the resulting geometry and character-motion proxies through a video model.\
  [Paper](https://arxiv.org/abs/2610.40339)

- **[2026-10-26] BoxWorld: Let World Engines Control and Video Generators Render** — `Core`  
  Uses a coding agent to implement user-defined interaction rules in a persistent world engine, exposing object boxes, attributes, and status changes to an autoregressive video renderer; introduces PairedStateBench.  
  [Paper](https://arxiv.org/abs/2610.36371) · [Project](https://boxworld-web.github.io/)

- **[2026-10-26] PhysEvolve: Verifier-grounded Self-evolution for Physical Reasoning with Executable Worlds** — `Core`  
  Proposes executable physical scenes and evidence schemas, then uses a fixed physics engine to generate verified factual and object-removal tasks that train the shared proposer–solver policy.  
  [Paper](https://arxiv.org/abs/2610.34921) · [Project](https://yelonhu.github.io/physevolve-page/) · [Repository](https://github.com/yelonhu/PhysEvolve)

- **[2026-10-20] Matrix-Game 4.0: Harnessing Video Models for Real-Time Playable Game Worlds** — `Core`  
  Couples coding-agent game creation with an engine that maintains state and enforces gameplay rules, while a causal video renderer converts low-poly proxies and dynamic captions into interactive observations.  
  [Paper](https://arxiv.org/abs/2610.27999) · [Project](https://matrix-game-v4-0.github.io/page/) · [Repository](https://github.com/SkyworkAI/Matrix-Game/tree/main/Matrix-Game-4) · [Models and game assets](https://huggingface.co/Skywork/Matrix-Game-4.0)

- **[2026-10-20] Agentic discovery of interpretable car-following law from multi-source trajectory data with a knowledge-driven framework** — `Core`\
  Searches and calibrates symbolic car-following acceleration laws, rolls them forward against observed leader trajectories, and uses cross-dataset errors and dynamical checks to refine candidate mechanisms.\
  [Paper](https://arxiv.org/abs/2610.27836)\
  *Scope and release note: This discovers a restricted traffic-dynamics law rather than a general simulator. October 20 is arXiv v1; November 26 is v2. No official implementation destination was verified.*

- **[2026-10-19] State World Models: Execute the Rules, Generate the Pixels** — `Core` · **Stateful Harness**  
  Resolves user actions against explicit semantic and spatial state before rendering with a frozen video model, using editable 3D previews and generated observations across turns; introduces WorldState-Bench.  
  [Paper](https://arxiv.org/abs/2610.26811) · [Project](https://ivg-yanranzhang.github.io/StateWorldModel/) · [Repository](https://github.com/Zhangyr2022/StateWorldModel) · [Dataset](https://huggingface.co/datasets/Louis0411/StateWorldModel)

- **[2026-10-15] Mallea: Building, Steering, and Memorizing Worlds with Coding Agent** — `Core`  
  Coordinates object representations, editable behavior, and object-specific texture memory through a coding agent, with executable rules advancing persistent state and a generative renderer realizing the current world.  
  [Paper](https://arxiv.org/abs/2610.21283) · [Project](https://lxycopper.github.io/Mallea/)  
  *Release note: the author-linked repository currently contains the project website and demonstrations; a runnable modeling pipeline was not verified.*

- **[2026-10-14] Generative World Simulation with DAO and JING** — `Core`\
  Maintains shared entity, interaction, and event state in a rule-driven world engine, checks proposed actions against spatial constraints, and conditions observer-specific audiovisual generation on the resulting state.\
  [Paper](https://arxiv.org/abs/2610.19726) · [JING renderer repository](https://github.com/XGEN-Labs/XGEN-JING) · [JING model](https://huggingface.co/XGENlabs/XGEN-JING)\
  *Scope and release note: DAO executes configured rules rather than discovering dynamics. The verified release provides bidirectional JING inference and examples; its causal model is pending, and a public DAO engine implementation was not established.*

- **[2026-10-08] AgentGarten: Code Worlds for Evolving Agents** — `Core`  
  Couples simulation backends that maintain persistent state and program-defined interaction rules with a shared neural renderer, allowing agents to practice in code-defined worlds and refine reusable playbooks.  
  [Paper](https://arxiv.org/abs/2610.12374) · [Project](https://mirros-lab.github.io/agent-garten/) · [Repository](https://github.com/MirroS-Lab/AgentGarten)  
  *Release note: neural-renderer source and checkpoints are available; the interactive frontend, code worlds, and agent practice loop remain on the roadmap. Resource status checked October 28, 2026.*

- **[2026-10-08] LLM-IDEA: Identifiability-Driven Experimental Agent for Autonomous Discovery of Mechanistic World Models** — `Core`  
  Proposes evaluable symbolic dynamics and uses deterministic identifiability diagnostics to separate inadequate search from insufficient experiments, guiding physical-mechanism discovery rather than constructing a general-purpose simulator.  
  [Paper](https://arxiv.org/abs/2610.11253) · [Repository](https://github.com/Suraskey/llm-idea)

- **[2026-10-01] Oneira: From Open-Ended Generation to Open-World Interaction in Video World Models** — `Core`\
  Maintains an extensible object-state table whose action outcomes execute as deterministic updates, then renders coarse geometric conditions for video generation across persistent interaction histories.\
  [Paper](https://arxiv.org/abs/2610.01614) · [Project](https://madaoer.github.io/projects/oneira/) · [Repository](https://github.com/Madaoer/Oneira)\
  *Scope and release note: The table records interaction outcomes while detailed motion remains video-generated. Training, inference, and condition-building source are available, but the coding-agent harness remains pending; external perception models, base weights, and GPU resources are required.*

- **[2026-09-30] RSIGame: Autonomous Agentic Game Development with Recursive Self-improvement** — `Core`\
  Iteratively plays, diagnoses, edits, and replays generated Godot and Phaser games, maintaining a development checklist and a best checkpoint while optionally training the generator on verified development traces.\
  [Paper](https://arxiv.org/abs/2609.39045) · [Repository](https://github.com/WenyiWU0111/RSIGame) · [Project](https://huggingface.co/spaces/RSIGame/rsigame-page)\
  *Scope and release note: Synthesizes and repairs executable game rules and interaction behavior within supplied engines; it does not infer physical laws. Development-loop source is available, with separate GameCraft-Bench, repair-agent, engine, replay-tool, and model-service dependencies.*

- **[2026-09-22] Code Plans, Diffusion Renders: Open-Ended Generative World Modeling** — `Core` · **CoDeR**  
  Coordinates five roles to turn high-level concepts into executable world rules and dynamics, with video models rendering observations of persistent, autonomously evolving multi-agent worlds.  
  [Paper](https://arxiv.org/abs/2609.26458) · [Project](https://becauseimbatman0.github.io/CoDeR)

- **[2026-09-22] GameDirector: Decoupling Gameplay Logic from Rendering for Player-Configurable Game World Models** — `Core`  
  Maintains explicit combat state through predefined deterministic rules driven by detected gameplay events, selects NPC actions, and prompts a video renderer; it does not synthesize unknown game dynamics.  
  [Paper](https://arxiv.org/abs/2609.25652) · [Project](https://jimntu.github.io/gamedirector/)

- **[2026-09-09] Programmable World Model** — `Core`  
  Separates persistent state and executable transition rules from video rendering, using state-augmented 3D bounding boxes as the bridge; introduces CombatStateBench.  
  [Paper](https://arxiv.org/abs/2609.10540) · [Project](https://alaya-lab.github.io/pwm) · [Repository](https://github.com/AlayaLab/pwm)

- **[2026-09-04] FluxDisco: Symbolic Regression for Stoichiometric Dynamical Systems via Monte Carlo Graph Search** — `Core`\
  Searches grammar-defined flux expressions under a known stoichiometric structure, fits their constants, and integrates the resulting ODE systems to compare predicted trajectories with observations.\
  [Paper](https://arxiv.org/abs/2609.05207) · [Repository](https://github.com/CassandraDurr/FluxDisco)\
  *Scope and release note: The stoichiometry is supplied and the flux laws are discovered. Search code, examples, and experiment scripts are available; this is a September backfill.*

- **[2026-08-27] Code as Worlds: Agentic Discovery of Executable World Representations for Physical Reasoning** — `Core`  
  Discovers executable physical representations through a propose–execute–render–verify loop, then uses verified worlds as supervision for quantitative physical reasoning.  
  [Paper](https://arxiv.org/abs/2608.27549) · [Project](https://mirros-lab.github.io/code-as-world/) · [Repository](https://github.com/MirroS-Lab/Code-as-World)

- **[2026-08-26] Code World Model: Coding Agent as World Brain** — `Core`  
  A coding agent maintains persistent world state and rule-based evolution; proxy videos translate executable state into conditioning for a generative video renderer.  
  [Paper](https://arxiv.org/abs/2608.25927) · [Project](https://buaacyw.github.io/cwm/) · [Repository](https://github.com/buaacyw/code-world-model)

- **[2026-08-05] PhysMind: From Video to Executable Worlds for Training-Free Physical Reasoning** — `Core`\
  Reconstructs a reusable world from video-derived geometry and trajectories, fits continuous-time analytic dynamics and physical parameters, and executes continuations or interventions to answer physical questions.\
  [Paper](https://arxiv.org/abs/2608.04575) · [Project](https://physmind.github.io/) · [Repository](https://github.com/ccyydd/PhysMind)

- **[2026-07-29] VideoCoCo: Code-as-CoT for Physically-Consistent Video Generation via an Agentic Dual-Engine System** — `Core`\
  Synthesizes Blender programs that specify a scene and its temporal evolution, executes them as visual drafts, and adapts a video editor to render those drafts with richer appearance.\
  [Paper](https://arxiv.org/abs/2607.27380) · [Repository](https://github.com/micky-li-hd/VideoCoCo)

- **[2026-07-15] Automatic Ordinary Differential Equations Discovery For Biological Systems Using Large Language Model Powered Agentic System** — `Core` · **MEDA**\
  Builds biological mechanism constraints and candidate polynomial ODEs from literature and optional time series, searches their structure and coefficients, and forward-simulates selected systems for trajectory and mechanism checks.\
  [Paper](https://arxiv.org/abs/2607.13608) · [Repository](https://github.com/kronga/MEDA)\
  *Scope and release note: The released search grammar is polynomial; matching trajectories can retain incorrect mechanisms. Search, reporting, and interface source are available and require external agent access.*

- **[2026-07-12] LLM-PDESR: Robust PDE Discovery via Subdomain Weighted Residuals and LLM-Guided Symbolic Hypothesis Generation** — `Core`\
  Proposes PDE right-hand sides as Python syntax trees, fits their coefficients through smoothed subdomain residuals, and feeds accuracy and complexity back into symbolic search.\
  [Paper](https://arxiv.org/abs/2607.10546)\
  *Scope and release note: Evaluation emphasizes equation recovery and residual fit; atmospheric transfer refits coefficients in each regime rather than demonstrating unchanged-parameter rollout. No official implementation destination was verified.*

- **[2026-07-07] World-Time Compute with Verified Code World Models** — `Core`  
  Uses verified executable worlds over symbolic states to generate exactly labeled trajectories for model training and studies the limits of cross-world transfer.  
  [Paper](https://arxiv.org/abs/2609.09163) · [Repository](https://github.com/quome-cloud/openworld)  
  *Date note: arXiv reports July 7, 2026 for v1 despite the `2609` identifier; the date above follows the submission history.*

- **[2026-06-30] A Novel Method for Differential-Algebraic Dynamic Model Discovery in Power Systems: An LLM-Based Multi-Agent Collaborative Framework** — `Core` · **MA-LLM-DMD**\
  Generates executable differential and algebraic equation candidates with multiple agents, fits their parameters, expands missing intermediate variables, and tests recovered power-system models through substituted time-domain simulation.\
  [Paper](https://arxiv.org/abs/2606.31314)\
  *Scope and release note: Evaluation uses simulated generator and inverter data with known differential states; this does not establish recovery from arbitrary field measurements. No official implementation destination was verified.*

- **[2026-06-23] LLM-ACES: Closed-Loop Discovery of Dynamical Systems with LLM-Guided Adaptive Search** — `Core`\
  Uses language-model operator priors to guide symbolic regression of executable ODEs, then selects new initial conditions through disagreement between candidate rollouts and queries a supplied trajectory oracle.\
  [Paper](https://arxiv.org/abs/2606.25039) · [Repository](https://github.com/scientific-discovery/LLM-ACES)

- **[2026-05-10] AutoSINDy: Discovery of Nonlinear Dynamics with Automated Library Construction** — `Core`\
  Mines symbolic expressions to construct a compact candidate library, fits sparse ODEs with weak-form regression, and integrates the recovered equations to evaluate unseen trajectories.\
  [Paper](https://arxiv.org/abs/2605.09696) · [Repository](https://github.com/mabasiri95/AutoSINDy)\
  *Scope and release note: Equation-search and evaluation source are available, with Python and Julia dependencies. October 30, 2026 is a revision; the first submission was May 10.*

- **[2026-05-08] Discovering Ordinary Differential Equations with LLM-Based Qualitative and Quantitative Evaluation** — `Core` · **DoLQ**\
  Generates executable ODE terms, optimizes their coefficients, and combines numerical ablations with language-based physical assessment to retain or revise candidate mechanisms.\
  [Paper](https://arxiv.org/abs/2605.07323) · [Repository](https://github.com/Bon99yun/DoLQ)\
  *Scope and release note: Search, optimization, and benchmark source are available and require external model access. Extended-horizon tests retain observed initial conditions; July 15, 2026 is a revision.*

- **[2026-05-07] AI CFD Scientist: Toward Open-Ended Computational Fluid Dynamics Discovery with Physics-Aware AI Agents** — `Core`\
  Proposes and revises executable fluid-model mechanisms through case-local C++ libraries and runtime equation corrections, then compares solver outputs and flow-field diagnostics against reference behavior.\
  [Paper](https://arxiv.org/abs/2605.06607) · [Repository](https://github.com/csml-rpi/AI-CFD-Scientist)\
  *Scope and release note: The framework also supports ordinary parameter sweeps; inclusion concerns its physical-model code pathway. Model-code source is available, but the documented starter cases and bundled Foam-Agent were not verified in the inspected release; external solver, build, rendering, and model access is required.*

- **[2026-03-21] LLM-ODE: Data-driven Discovery of Dynamical Systems with Large Language Models** — `Core`\
  Uses language-model proposals to evolve symbolic ODE expressions, fits their constants, and combines candidate derivatives into systems ranked by complexity and numerically integrated trajectory error.\
  [Paper](https://arxiv.org/abs/2603.20910) · [Repository](https://github.com/gryaklab/llm-ode)

- **[2026-03-20] Discovering Governing Spatial Interaction Equations in Dynamic Urban Systems** — `Core` · **U-Discovery**\
  Proposes symbolic interaction equations from retrieved scientific priors, estimates their coefficients from observed urban histories, and numerically evaluates candidate dynamics to rank explanations of population changes.\
  [Paper](https://arxiv.org/abs/2603.19537) · [Repository](https://github.com/GeoDI-Lab/U-Discovery)\
  *Scope and release note: The released fitting workflow evaluates one-step predictions from observed history, with potentially time-varying coefficients. GraphRAG outputs are archived, and documented paper–artifact discrepancies limit reproduction claims; free-running forecasting is not established.*

- **[2026-03-10] Epistemic Closure: Autonomous Mechanism Completion for Physically Consistent Simulation** — `Core`\
  Assembles constitutive mechanisms from a skill library, revises their coupling using regime and boundary-condition checks, and compiles the resulting physical model into finite-element simulation code.\
  [Paper](https://arxiv.org/abs/2603.09756) · [Repository](https://github.com/shuWuYue123/Neuro-Symbolic-Auto-Coupling)\
  *Release and scope note: Coupling-agent source and illustrative simulation scripts are available; the inspected example is simplified finite-difference code, not reproduction of the paper’s full FEniCSx experiment.*

- **[2026-03-06] Symmetry-Constrained Language-Guided Program Synthesis for Discovering Governing Equations from Noisy and Partial Observations** — `Core`\
  Synthesizes symbolic dynamical laws within a grammar constrained by units and symmetries, fits their constants, and ranks alternative structures using complexity penalties and bootstrap stability under noisy or partial observations.\
  [Paper](https://arxiv.org/abs/2603.06869)

- **[2026-03-05] RealWonder: Real-Time Physical Action-Conditioned Video Generation** — `Core`\
  Reconstructs a physical scene from one image, executes force and robot commands with material-specific solvers, and streams simulated motion and coarse RGB views to a distilled video renderer.\
  [Paper](https://arxiv.org/abs/2603.05449) · [Project](https://liuwei283.github.io/RealWonder/) · [Repository](https://github.com/liuwei283/RealWonder) · [Model](https://huggingface.co/ziyc/realwonder)\
  *Scope and release note: Simulation and inference source, a demo interface, and checkpoint files are available; external reconstruction models and a CUDA GPU are required. Dynamics come from supplied solvers, and rendered fidelity is not guaranteed by simulation alone.*

- **[2026-02-23] Pixel2Phys: Distilling Governing Laws from Visual Dynamics** — `Core`\
  Alternates visual variable extraction with symbolic equation discovery, numerically integrating candidate laws and using reconstruction, phase portraits, and extrapolation feedback to revise the representation.\
  [Paper](https://arxiv.org/abs/2602.19516)

- **[2026-02-07] In-Context System Identification for Nonlinear Dynamics Using Large Language Models** — `Core`\
  Uses language-model proposals to revise symbolic ODE structures, fits coefficients through sparse regression, and numerically integrates candidates to guide equation search with trajectory error.\
  [Paper](https://arxiv.org/abs/2602.07360)\
  *Scope and release note: Candidate selection repeatedly uses the designated test interval; it is not an untouched final generalization test. No official implementation destination was verified.*

- **[2025-12-29] Web World Models** — `Core`\
  Separates code-defined state transitions and typed web interfaces from language-model-generated content, using browser applications to instantiate persistent games and exploratory worlds.\
  [Paper](https://arxiv.org/abs/2512.23676) · [Project](https://princeton-ai2-lab.github.io/Web-World-Models/) · [Repository](https://github.com/Princeton-AI2-Lab/Web-World-Models)\
  *Scope and release note: The rules are supplied web programs rather than learned physical laws. Example application source is available; AI Spire documents model-service configuration and a built-in fallback. November 9, 2026 is a revision, not the first submission.*

- **[2025-05-17] MLLM-based Discovery of Intrinsic Coordinates and Governing Equations from High-Dimensional Data** — `Core` · **VER**\
  Uses a multimodal model to identify physical coordinates or latent dimension and propose symbolic function libraries, fits sparse dynamical equations, and integrates the discovered laws to extrapolate trajectories.\
  [Paper](https://arxiv.org/abs/2505.11940)

- **[2025-04-03] Grammar-based Ordinary Differential Equation Discovery** — `Core` · **GODE**\
  Searches a learned embedding of grammar-defined equation structures, fits their constants to smoothed observations, and solves the resulting symbolic ODEs to evaluate recovered temporal dynamics.\
  [Paper](https://arxiv.org/abs/2504.02630)\
  *Scope and release note: The grammar and expected equation order constrain discovery; matching a trajectory does not uniquely identify its governing mechanism. No official implementation destination was verified.*

- **[2024-05-13] LLM4ED: Large Language Models for Automatic Equation Discovery** — `Core`\
  Generates symbolic ODE and PDE expressions, fits their constants against observed derivatives, and alternates local revisions with evolutionary search to recover governing laws; the evaluation emphasizes equation recovery rather than interactive planning.\
  [Paper](https://arxiv.org/abs/2405.07761) · [Repository](https://github.com/menggedu/EDL)

## Learning executable dynamics and planning

- **[2026-12-28] SimProgrammer: Simulating Human Behaviors with LLM-generated Programs** — `Core`\
  Generates task environments and behavioral programs from descriptions and participant records, checks the environment by replaying observed actions and feedback, and fits and revises decision rules on separate data splits.\
  [Paper](https://arxiv.org/abs/2612.45002) · [Placeholder repository](https://github.com/ntt-dkiku/sim-programmer)\
  *Scope and release note: Synthesizes executable action/feedback rules and models human decisions within them; behavioral fit does not establish causal validity. The paper-linked repository is empty, so no runnable release was verified.*

- **[2026-12-28] CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback** — `Core`\
  Trains small language models to synthesize state-transition and reward programs from exploration logs, balances replay feedback across rare effects, and selects program pairs for downstream planning.\
  [Paper](https://arxiv.org/abs/2612.44518) · [Repository](https://github.com/HKBU-KnowComp/CodeWM-RL) · [LoRA adapters](https://huggingface.co/HKBU-KnowComp/CodeWM-RL) · [Data and evaluation logs](https://huggingface.co/datasets/HKBU-KnowComp/CodeWM-RL)\
  *Scope and release note: Uses separate training choices for state and outcome code. Source and adapter/data listings are available with external base-model and dependency requirements; closed-model traces and some distilled adapters are omitted. The already tracked project release is not counted again.*

- **[2026-12-28] Harnessing General Foundation Models as World Models** — `Core`\
  Routes physical predictions through reusable local programs, a frozen foundation model, or a blend, and tests proposed program extensions against past interactions before retaining them for later queries.\
  [Paper](https://arxiv.org/abs/2612.44233)\
  *Scope and release note: Models structured physical observations using explicit predictors and fitted parameters. Reported gains from library expansion vary across settings; the evidence does not establish a general advantage from recursive revision. No paper-specific implementation destination was verified.*

- **[2026-12-26] AInur: Planetary-Scale Societal Simulation Without Per-Agent LLMs** — `Core`\
  Calibrates a mechanistic population simulator, uses anonymized residuals to propose symbolic rate updates, and evaluates policy interventions across coupled sectors and stress scenarios.\
  [Paper](https://arxiv.org/abs/2612.42560)\
  *Scope and release note: Combines specified agent-based dynamics with selected mechanism updates rather than synthesizing unrestricted world programs. Population-scale forecasts and policy checks remain conditional on the model; no official implementation destination was verified.*

- **[2026-12-25] 3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics** — `Core`\
  Writes action-conditioned 3D point-dynamics programs together with their fitting routines, tests them on recorded interactions, and uses error analysis and targeted experiments to revise physical rules before freezing the predictor.\
  [Paper](https://arxiv.org/abs/2612.41623) · [Project](https://alibahri94.github.io/3DProgramWorld/) · [Placeholder repository](https://github.com/AliBahri94/3DProgramWorld-code)\
  *Scope and release note: The resulting program predicts point motion from observations and robot actions without calling an LLM or simulator at inference. This is executable dynamics learning, not merely a policy program. The author project provides demonstrations; its code repository says “coming soon” and contains only a README.*

- **[2026-12-24] PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models** — `Core`\
  Updates compliance, mass, stiffness, and disturbance terms in an explicit robot–object contact model from observed residuals, preserving the separation between direct robot actuation and contact-mediated object motion for predictive control.\
  [Paper](https://arxiv.org/abs/2612.41052)\
  *Scope and release note: Identifies parameters within supplied analytic transition equations; it does not synthesize unrestricted dynamics programs. Barrier-filter guarantees are conditional on the modeled constraints and numerics. No official implementation resource was verified.*

- **[2026-12-23] WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model** — `Core`\
  Rehearses robot programs in a persistent geometric world model, checks motion clearance against pose uncertainty, and requests targeted camera observations when a step remains undecided. Contact and perception update the model before execution continues.\
  [Paper](https://arxiv.org/abs/2612.38306) · [Project](https://wuro-ai.github.io/WorldRUA/) · [Repository](https://github.com/WURO-AI/WorldRUA)\
  *Scope and release note: Uses explicit kinematics, geometric entities, and contact-state updates rather than discovering general physical laws. Harness and evaluation source are available with external simulator, asset, CUDA/cuRobo, and model-service requirements. Repository defaults differ from the paper’s uncertainty settings; model-relative checks do not establish physical safety.*

- **[2026-12-23] Litchi: A Multiscale Agentic Simulator for Physical AI** — `Core`\
  Proposes an agent-editable simulator library in which coding agents construct scenes, extend physical mechanisms, fit parameters to measurements, and retain versioned evidence. Human review and selected hardware trials guide nested simulator and policy improvement loops.\
  [Paper](https://arxiv.org/abs/2612.38163) · [Announcement repository](https://github.com/Litchi-AI/LitchiCore)\
  *Scope and release note: A white paper on multiscale simulation, with early task-level evidence rather than general validation of every solver. The paper-linked organization leads to LitchiCore; LitchiSim, LitchiMimic, and LitchiHarness are marked coming soon, so the repository is not a runnable simulator release.*

- **[2026-12-21] From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering** — `Core`\
  Proposes questions about an observed simulation, writes missing predictive tools as programs, and admits them only after coverage and correctness checks. Traces whether those tools actually supply answers, separating executable-rule use from fallback prediction.\
  [Paper](https://arxiv.org/abs/2612.35255) · [Project](https://kauroy1994.github.io/imagine-tools/) · [Recorded-outcome analysis](https://github.com/kauroy1994/imagine-tools)\
  *Scope and release note: The successful examples filter candidate outcomes using inventory changes or persistent relations; they do not establish complete next-state simulation. The public release contains analysis scripts and recorded outcomes, excluding generated programs and fresh-inference machinery.*

- **[2026-12-17] Learning symbolic Koopman representations to discover governing equations from sparse observations** — `Core`\
  Selects symbolic observable functions for sampled trajectories, extracts sparse continuous-time equations from their Koopman generator, and refines the recovered dynamics against increments and integrated rollouts.\
  [Paper](https://arxiv.org/abs/2612.27891) · [Repository](https://github.com/kaixinzeng/SEEK)\
  *Scope and release note: Discovers explicit vector fields within supplied symbolic families rather than arbitrary simulator architectures. Equation-discovery source, demo inputs, experiment configurations, and replay archives are available; full experiment reruns can require additional dependencies.*

- **[2026-12-16] Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression** — `Core`\
  Uses language-model suggestions within genetic programming to search symbolic expressions, including state- and input-dependent equations for disc angular acceleration and fermenter pressure change.\
  [Paper](https://arxiv.org/abs/2612.26359)\
  *Scope and release note: Included for explicit dynamical rate models in the Friction and Pressure tasks; the resistor task is static. Evaluation measures derivative regression and search behavior rather than closed-loop simulation fidelity. No official implementation destination was verified.*

- **[2026-12-11] CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information** — `Core`\
  Jointly trains an agent and a world model that can revise a Python program and persistent JSON belief, execute candidate-action predictions, and use those predictions to keep or revise actions.\
  [Paper](https://arxiv.org/abs/2612.18226) · [Repository](https://github.com/HKUST-KnowComp/CoWISE)\
  *Scope and release note: Paper-linked training and rollout source is available. Code prediction is optional, and the reported reinforcement learning largely shifts predictions toward text; model weights, benchmark assets, and serving dependencies remain external.*

- **[2026-12-11] Discovering Hidden Dynamics and Reconstructing Continuous-time Evolution of Black-box Systems from Endpoint-only Observations** — `Core`\
  Infers sparse differential equations from paired initial and terminal observations, refines their coefficients jointly with unobserved trajectories, and uses the identified equations to constrain a continuous-time prediction surrogate.\
  [Paper](https://arxiv.org/abs/2612.18727)\
  *Scope and release note: Equation discovery assumes a supplied function library and sparsity. The later nonlinear-system demonstrations use known governing equations; they are not additional discoveries. No official implementation destination was verified.*

- **[2026-12-07] Programmatic Discovery of Physical Dynamics** — `Core`\
  Searches over complete simulation programs, revising physical mechanisms, boundary conditions, state representations, and numerical solvers against measured trajectories while retaining the program history.\
  [Paper](https://arxiv.org/abs/2612.11280) · [Repository](https://github.com/SakanaAI/AutoSim)\
  *Scope and release note: AutoSim can use public solver references and scientific libraries; data agreement does not establish independent discovery or physical validity. Evaluator, search, and inspection source are available; new searches require an authenticated coding agent.*

- **[2026-12-04] EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model** — `Core`\
  Executes scenario programs for pedestrians, doors, and robot demonstrations in Isaac Sim, then checks a learned navigation policy's proposed actions with pedestrian forecasts and robot-kinematic rollouts.\
  [Paper](https://arxiv.org/abs/2612.07016) · [Project](https://li-yitong.github.io/EleNav/)\
  *Scope and release note: Scenario rules are supplied, and the deployment verifier extrapolates tracked pedestrian motion rather than learning general interaction dynamics. Project demonstrations are available; no official implementation destination was verified.*

- **[2026-11-27] Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents** — `Core` · **PCW**\
  Writes task-specific state, action-effect, and goal functions for robot programs, rehearses skills against those functions, and permits recovery checks only after testing their verdicts on injected development faults.\
  [Paper](https://arxiv.org/abs/2611.36808)\
  *Scope and release note: The action-effect program is authored for each task, not learned general physical dynamics. Certification concerns observed verdict accuracy under the development protocol; no official implementation destination was verified.*

- **[2026-11-26] From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model** — `Core` · **PlaySmith**\
  Tracks game entities from screenshots, uses action-linked displacements to construct a stateful transition program, and executes lookahead control over its predicted trajectories in browser games.\
  [Paper](https://arxiv.org/abs/2611.35702)\
  *Scope and release note: The observer is learned and the predictor is generated code with fitted constants. Evaluation covers eight 2D games; no official method implementation destination was verified.*

- **[2026-11-21] A Physics-Based World Model for Geotechnical Consolidation** — `Core`\
  Fits a consolidation coefficient from sparse observations, reconstructs a persistent pressure field, and branches the executable solver from shared snapshots to compare drainage interventions and replan after new measurements.\
  [Paper](https://arxiv.org/abs/2612.11782)\
  *Scope and release note: Uses supplied homogeneous consolidation equations and synthetic observations, not synthesized physical laws or field-validated engineering guidance. The explicit v1 is November 21 despite the December identifier; no official implementation destination was verified.*

- **[2026-11-18] ABSClaw: From Invented Worlds to Reality-Grounded Social Simulation** — `Core`\
  Compiles social-simulation requests into bounded Python lifecycle programs over supplied state, relation, event, and resource operations, initializing worlds from observed data and allowing model calls for individual decisions; introduces ABSBench.\
  [Paper](https://arxiv.org/abs/2611.24517)\
  *Scope note: The operation vocabulary and runtime are supplied; generated programs compose the mechanisms, and most benchmark tasks also use live language-model decisions. No official implementation destination was verified.*

- **[2026-11-17] Think Once, Act Fast: Cost-Effective Recursive Self-Improvement for Decision Model Harness** — `Core` · **JevRSI**\
  Develops reusable Python programs that predict candidate actions' one-step effects, rewards, and termination, revising them against recorded transitions and supplying their predictions to a fast decision model.\
  [Paper](https://arxiv.org/abs/2611.22432) · [Repository](https://github.com/usail-hkust/JevRSI)\
  *Scope note: The released checker validates selected observation, inventory, reward-sign, and termination fields; this is bounded action-effect prediction rather than a complete simulator state reconstruction.*

- **[2026-10-29] Algebraic World Model: From Exploration to Proofs** — `Core`\
  Builds and revises executable Python game hypotheses from interaction, organizes them into typed objects and shared rules, and formalizes the resulting model in Lean to prove model-relative reachability or impossibility.\
  [Paper](https://arxiv.org/abs/2610.40503) · [Project](https://ephemeral6.github.io/awm-site/)

- **[2026-10-24] Build, Don't Play: Self-Improving LLM Research Agents Develop a Hearthstone Battlegrounds AI That Rivals Top Players** — `Core` · **AutoTavern**\
  Uses coding agents to construct and repair a seeded game simulator from documented mechanics and live-game discrepancies, then trains policies against its executable recruitment and combat rules.\
  [Paper](https://arxiv.org/abs/2610.33845) · [Repository](https://github.com/MCG-NJU/AutoTavern)\
  *Scope and release note: TavernGym simulator source and TavernBench artifacts are available; policy weights, policy training code, and benchmark generators are omitted. The current engine targets a later game patch than the paper; historical reproduction requires the documented earlier release.*

- **[2026-10-13] Write Once, Plan Many: Building Reusable Visual Planning Systems from One Scene** — `Core` · **RVPA**\
  Authors executable state renderers and transition models from a domain specification and practice scene, using reconstruction and simulated-plan feedback to refine reusable perception and planning programs.\
  [Paper](https://arxiv.org/abs/2610.19234)\
  *Scope and release note: Construction feedback comes from the authored model; final plans are evaluated independently. Implementation release is promised upon acceptance, without a verified destination.*

- **[2026-10-08] Memento 3: Model-Based Recursive Self-Improvement through Reflective Rulebooks** — `Core`  
  Compiles revisable rulebooks into executable transition, observation, and goal models, refining them through prediction errors and replay before using them for planning.  
  [Paper](https://arxiv.org/abs/2610.11794)

- **[2026-09-30] Kepler: Auditable World Models for ARC-AGI-3** — `Core`  
  Builds executable game hypotheses from interaction, checks them against recorded transitions, and uses model-based search with conditional prediction checks during action execution.  
  [Paper](https://arxiv.org/abs/2610.00834) · [Project](https://kepler-harness.vercel.app/) · [Repository](https://github.com/Cveinnt/kepler)

- **[2026-09-30] Schema: Discovering Unknown Environments via Agentic Program Induction** — `Core`\
  Induces reusable environment programs from interaction, checks their predictions against recorded transitions, searches inside them, and interrupts plan execution when observations contradict the model.\
  [Paper](https://arxiv.org/abs/2609.39140) · [Project](https://guanning03.github.io/schema-webpage/) · [Repository](https://github.com/guanning03/Schema)\
  *Scope and release note: Harness source and public ARC-AGI-3 games are available. Coding-model access and some benchmark services or engines remain external; matching observed history does not certify unseen transitions.*

- **[2026-09-28] EMPIRIC: Experiment-Driven Learning of Residual World Models for Robot Planning** — `Core`  
  Extends a physics engine with synthesized Python programs for missing mechanisms, using Bayesian parameter and state inference, informative experiments, and failure-driven revision for robot planning.  
  [Paper](https://arxiv.org/abs/2609.35047) · [Project](https://basisresearch.github.io/empiric) · [Repository](https://github.com/BasisResearch/empiric)

- **[2026-09-01] EvoSCM: Scientific Belief Revision Through Causal Model Evolution and Experimentation** — `Core`\
  Maintains competing causal models, chooses experiments that distinguish their predictions, and revises mechanisms and parameters when observations disagree. In its physics experiments, the selected model becomes an executable Python law evaluated on held-out simulator cases.\
  [Paper](https://arxiv.org/abs/2609.01526) · [Repository](https://github.com/evoscm/EvoSCM)\
  *Scope and release note: Discovery, causal-model revision, evaluation, and transfer source are available for 11 N-body worlds, with Python dependencies and model-service access required. The inspected release does not establish runnable versions of the current paper's chemistry and biology experiments. September 1 is v1; December 7 is v3, not a new paper.*

- **[2026-08-14] Twin: Playing an Unknown Game with a Test-Time Digital Twin** — `Core`  
  Constructs a game simulator at test time and repairs it using counterexamples, requiring replay consistency with observed transitions before acting.  
  [Paper](https://arxiv.org/abs/2608.14490) · [Repository](https://github.com/Alexyskoutnev/TWIN-ARC-AGI-3)

- **[2026-08-14] PRISM-UDE: Physics-Regularized Iterative Symbolic Modeling of 3nm FinFETs via Universal Differential Equation** — `Core`\
  Fits a neural correction to a transistor transport model, distills it into a closed-form symbolic expression, and executes the resulting current law as a SPICE behavioral source for bias sweeps and switching tests.\
  [Paper](https://arxiv.org/abs/2609.13200)\
  *Scope and release note: This recovers a device mechanism, not a complete temporal dynamics model; capacitance and trapping effects are omitted. arXiv reports August 14, 2026 as v1 despite the identifier prefix; no official implementation destination was verified.*

- **[2026-08-10] Model Discovery Agent: LLM-assisted Bayesian experiment design for data-efficient discovery of mechanistic world models** — `Core`\
  Maintains competing executable mechanisms for reaction rates and partially observed ODE/SDE dynamics, fits their parameters and latent states, and selects experiments to distinguish hypotheses before forecasting unseen interventions.\
  [Paper](https://arxiv.org/abs/2608.09696) · [NeuronBench repository](https://github.com/murphyk/neuronbench)\
  *Release and scope note: The linked repository supplies the neuron benchmark and a reference baseline, not a verified complete MDA implementation; its bundled protocol menu differs from the paper’s main experiment.*

- **[2026-07-30] Tycho: Active Abstraction with Programmatic World Models for ARC-AGI-3** — `Core`  
  Builds and tests executable game hypotheses while deciding when model construction, repair, planning, or bypassing the model is worth the interaction cost.  
  [Paper](https://arxiv.org/abs/2607.28287) · [Repository](https://github.com/NIMI-research/Tycho)

- **[2026-07-28] VisualPatchWorld: Code World Models as Latent Structured Representations for Planning** — `Core`\
  Uses active probes to choose a dynamical form from a small domain-specific family, fits its Python template to multi-step transition traces, and plans through the resulting model with optional engine verification.\
  [Paper](https://arxiv.org/abs/2607.25236) · [Repository](https://github.com/HKBU-KnowComp/VisualPatchWorld/)

- **[2026-07-20] Program Synthesis for Simulation-Based Inference: Joint Model Selection and Parameter Estimation** — `Core`\
  Proposes and mutates executable simulator programs, comparing candidate families with neural evidence estimates and inferring their parameters; uncertainty is conditional on the compared pool, and the lensing experiment configures a fixed simulator.\
  [Paper](https://arxiv.org/abs/2607.17540)

- **[2026-07-01] OPINE-World: Programmatic World Modeling with Ontology-error-Prioritized Interactive Exploration for ARC-AGI-3** — `Core`  
  Couples qualitative object hypotheses and Bayesian effect diagnostics with synthesized Python transition and reward models, using targeted exploration and replay-based repair to revise both abstractions and executable mechanics.  
  [Paper](https://arxiv.org/abs/2607.01531)

- **[2026-06-14] Mind-Studio: Executable World Models with Lookahead Evaluation for Partially Observable Games** — `Core`  
  Synthesizes standalone pygame-style world programs from interaction traces and screenshot-derived information, evaluating their multi-step lookahead fidelity.  
  [Paper](https://arxiv.org/abs/2606.16070)

- **[2026-06-05] Learning Explicit Behavioral Models with Adaptive Questions and World-Model Probes** — `Core` · **ESBM**\
  Revises typed predicates, action rules, and executable mechanism hypotheses using adaptive questions and matched environment branches, checking predicted object, reward, and terminal-state changes alongside task performance.\
  [Paper](https://arxiv.org/abs/2606.07127)

- **[2026-05-29] PatchWorld: Gradient-Free Optimization of Executable World Models for Agent Environments** — `Core`  
  Converts offline text-agent trajectories into Python belief-state programs through counterexample-guided repair and separates observation fidelity from planning utility.  
  [Paper](https://arxiv.org/abs/2605.30880) · [Repository](https://github.com/HKBU-KnowComp/PatchWorld)

- **[2026-05-23] Distilling Game Code World Model Generation into Lightweight Large Language Models** — `Core`\
  Post-trains a small language model to implement game rules, legal actions, transitions, observations, and rewards in Python, using structural and rule-based checks as supervision and reinforcement-learning feedback.\
  [Paper](https://arxiv.org/abs/2605.24375)

- **[2026-05-23] Learning Mental Models From Unreliable Evidence** — `Core`\
  Uses Bayesian particle inference to maintain and revise executable key–box rules from noisy, partially observed interactions. A language model synthesizes Python predicates predicting whether a key opens a box, and their predictions guide further evidence gathering.\
  [Paper](https://arxiv.org/abs/2605.24528)\
  *Scope and release note: Models task-specific action outcomes rather than a general physical simulator. The current title replaces v1's “Hypothesis Generation and Inductive Inference in Children and Language Models”; the May 23 first submission is retained. No official implementation destination was verified.*

- **[2026-05-16] Baba in Wonderland: Online Self-Supervised Dynamics Discovery for Executable World Models** — `Core` · **Alice**  
  Learns persistent executable transition rules from interaction in a game with misleading rule labels, using failed code revisions to organize preservation counterexamples and guide further exploration.  
  [Paper](https://arxiv.org/abs/2605.16725) · [Repository](https://github.com/ssw03270/BABAinWonderland_NeurIPS-26)

- **[2026-05-13] Learning POMDP World Models from Observations with Language-Model Priors** — `Core` · **Pinductor**\
  Synthesizes Python initial-state, observation, transition, and reward models from partially observed trajectories, scores candidates with particle-filtered observation likelihoods, and plans over the selected model.\
  [Paper](https://arxiv.org/abs/2605.13740) · [Repository](https://github.com/atomresearch/pinductor)\
  *Scope and release note: A typed interface and selected demonstrations guide induction without hidden-state training labels. Induction, planning, evaluation, and demonstration resources are available; fresh proposals require external model access. November 4 is v2.*

- **[2026-05-10] Workspace Optimization: How to Train Your Agent** — `Core` · **DreamTeam**\
  Maintains executable observation-rendering and game-transition programs, routes prediction failures to the responsible workspace components, and checks revisions against earlier transitions before using the model for planning.\
  [Paper](https://arxiv.org/abs/2605.09650)\
  *Scope and release note: Observation parsing is generated per step, while rendering and transition functions persist as callable code. No official method implementation destination was verified.*

- **[2026-05-06] Executable World Models for ARC-AGI-3 in the Era of Coding Agents** — `Core`\
  Maintains a Python game model through a scripted controller, revises it against recorded observations, prompts simpler abstractions, and executes plans checked through the model.\
  [Paper](https://arxiv.org/abs/2605.05138) · [Repository](https://github.com/astroseger/arc-3-agents-baseline1)

- **[2026-01-31] Learning Abstractions for Hierarchical Planning in Program-Synthesis Agents** — `Core` · **TheoryCoder-2**  
  Learns reusable abstractions from experience and integrates them with hierarchical planning, reducing dependence on manually supplied abstractions.  
  [Paper](https://arxiv.org/abs/2602.00929) · [Author-linked repository](https://github.com/ZerghamAhmed/TheoryCoder)

- **[2026-01-30] Agentic Framework for Epidemiological Modeling** — `Core` · **EpiAgent**\
  Synthesizes compartmental flow graphs from scenario descriptions, compiles verified graphs into differentiable simulator code, and revises structure and parameters through execution checks and trajectory calibration.\
  [Paper](https://arxiv.org/abs/2602.00299)

- **[2026-01-26] CASSANDRA: Programmatic and Probabilistic Learning and Inference for Stochastic World Modeling** — `Core`\
  Learns executable action, precondition, and background-update functions alongside a probabilistic dependency model, refining both from observations for planning in stochastic business simulators.\
  [Paper](https://arxiv.org/abs/2601.18620)\
  *Scope and release note: Code handles deterministic state changes; the graphical model handles stochastic variables. No official implementation destination was verified.*

- **[2025-12-26] Agent2World: Learning to Generate Symbolic World Models via Adaptive Multi-Agent Feedback** — `Core`\
  Generates PDDL domains and executable simulators through specification research, model development, and adaptive execution tests, then uses the repair trajectories to train world-model generators.\
  [Paper](https://arxiv.org/abs/2512.22336) · [Project](https://agent2world.github.io/) · [Repository](https://github.com/DeepExperience/agent2world)

- **[2025-10-14] One Life to Learn: Inferring Symbolic World Models for Stochastic Environments from Unguided Exploration** — `Core` · **OneLife**  
  Learns conditionally activated probabilistic program laws from limited unguided exploration and evaluates state ranking, fidelity, and planning.  
  [Paper](https://arxiv.org/abs/2510.12088) · [Project](https://onelife-worldmodel.github.io/) · [Repository](https://github.com/codezakh/onelife) · [Crafter-OO](https://github.com/codezakh/crafter_oo)

- **[2025-10-06] Code World Models for General Game Playing** — `Core`\
  Translates game rules and trajectories into Python transition, legal-action, and termination functions, combining the resulting simulator with tree search, value heuristics, and hidden-state inference.\
  [Paper](https://arxiv.org/abs/2510.04542)

- **[2025-08-26] Language and Experience: A Computational Model of Social Learning in Complex Tasks** — `Core`\
  Infers a distribution over executable game-rule programs from observed transitions and linguistic advice, then simulates candidate theories to guide exploration, planning, and advice for subsequent players.\
  [Paper](https://arxiv.org/abs/2509.00074) · [Project](https://cedriccolas.com/demos/language_and_experience) · [Repository](https://github.com/ccolas/language_and_experience)\
  *Scope and release note: Uses a supplied VGDL rule vocabulary. Source and game definitions are available; language-based conditions require external model weights. August 26 is the reported v1 date despite the September identifier.*

- **[2025-08-15] Finite Automata Extraction: Low-data World Model Learning as Programs from Gameplay Video** — `Core` · **FAE**  
  Extracts neuro-symbolic world models from gameplay video as programs in the Retro Coder domain-specific language.  
  [Paper](https://arxiv.org/abs/2508.11836)

- **[2025-05-20] Programmatic Video Prediction Using Large Language Models** — `Core` · **ProgGen**\
  Synthesizes programs for visual state estimation, transition dynamics, and rendering, then fits continuous parameters to predict and edit physical video trajectories in constrained environments.\
  [Paper](https://arxiv.org/abs/2505.14948) · [Repository](https://github.com/metro-smiles/ProgGen)

- **[2025-05-16] PoE-World: Compositional World Modeling with Products of Programmatic Experts** — `Core`  
  Represents stochastic dynamics as a product of LLM-synthesized programmatic experts and uses the resulting model for planning in Atari environments.  
  [Paper](https://arxiv.org/abs/2505.10819) · [Project](https://topwasu.github.io/poe-world) · [Repository](https://github.com/topwasu/poe-world)

- **[2025-05-04] LLM-Guided Probabilistic Program Induction for POMDP Model Estimation** — `Core` · **POMDP Coder**\
  Induces short probabilistic programs for initial states, transitions, observations, and rewards from experience, repairing empirical-coverage failures and planning over beliefs with a supplied state representation.\
  [Paper](https://arxiv.org/abs/2505.02216)

- **[2025-03-26] Synthesizing world models for bilevel planning** — `Core` · **TheoryCoder**  
  Grounds high-level abstractions in a Python transition model synthesized from observations, enabling bilevel planning in grid-world games.  
  [Paper](https://arxiv.org/abs/2503.20124)

- **[2024-10-01] Mechanic Maker: Accessible Game Development Via Symbolic Learning Program Synthesis** — `Core`\
  Learns executable game rules from user-edited frames and input examples, searching over conditions and state changes while exposing predicted frames and a play mode for iterative correction.\
  [Paper](https://arxiv.org/abs/2410.01096)

- **[2024-09-26] FactorSim: Generative Simulation via Factorized Representation** — `Core`\
  Generates complete simulation code from language using a factored POMDP representation to select relevant state and functions for each construction step, then trains agents in the generated environments.\
  [Paper](https://arxiv.org/abs/2409.17652) · [Project](https://cs.stanford.edu/~sunfanyun/factorsim/) · [Repository](https://github.com/sunfanyunn/FactorSim)

- **[2024-07-18] Model-based Policy Optimization using Symbolic World Model** — `Core`\
  Infers symbolic next-state expressions from observed transitions, fits their constants, selects candidate models, and executes short rollouts to train a continuous-control policy.\
  [Paper](https://arxiv.org/abs/2407.13518)\
  *Scope and release note: Uses handcrafted state mappings and supplied reward functions; some expression generators are pretrained on the target environment’s dynamics. No official implementation destination was verified.*

- **[2024-05-24] Generating Code World Models with Large Language Models Guided by Monte Carlo Tree Search** — `Core` · **GIF-MCTS / CWMB**  
  Introduces a generate–improve–fix search procedure for Python world models and a benchmark spanning 18 reinforcement-learning environments.  
  [Paper](https://arxiv.org/abs/2405.15383)

- **[2024-02-19] WorldCoder, a Model-Based LLM Agent: Building World Models by Writing Code and Interacting with the Environment** — `Core`  
  Learns a Python world model from interaction, combining consistency with observed transitions and an optimistic planning constraint.  
  [Paper](https://arxiv.org/abs/2402.12275)

- **[2021-07-27] Human-Level Reinforcement Learning through Theory-Based Modeling, Exploration, and Planning** — `Core` · **EMPA**\
  Learns probabilistic game descriptions with object types, interaction rules, and termination conditions, then executes their predicted consequences to guide exploration and planning.\
  [Paper](https://arxiv.org/abs/2107.12544) · [Repository](https://github.com/tsividis/Theory-based-RL)\
  *Scope and release note: The model uses a supplied game-description language and assumes fully observed symbolic state for learning. The current main branch contains agent and game source with Python 2.7 dependencies; its later publication title does not change the arXiv title or July 27, 2021 v1 date.*

## GUI world models

- **[2026-12-30] AoR: Always-on Real-world Environments from Everyday Occupational Workflows** — `GUI`\
  Turns observed workplace operations and handovers into workflow graphs, reconstructs coupled business services over a resettable shared state, and derives reusable state checks and deliverable rubrics for agent tasks.\
  [Paper](https://arxiv.org/abs/2612.47814)\
  *Scope and release note: AoR-Sim models permissions, records, and cross-service transitions rather than predicting screen pixels. The paper describes a hospital deployment, but no official implementation or dataset destination was verified.*

- **[2026-12-15] From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents** — `GUI`\
  Reconstructs enterprise workflows from manuals and screenshots as a functional graph and a database-backed application. Generated API logic realizes state changes, with contract, logic, and data-consistency checks guiding repairs. Agents train through tool calls to the replica; this models application behavior rather than next-screen rendering.\
  [Paper](https://arxiv.org/abs/2612.23819)

- **[2026-12-09] MetaEnv: Scaling World Complexity in Tool Environment Synthesis** — `GUI`\
  Infers persistent service records, their lifecycles, and cross-record operation rules from documentation, then orchestrates builders and execution checks to synthesize stateful tool environments.\
  [Paper](https://arxiv.org/abs/2612.17495)\
  *Scope and release note: These are executable service backends for tool agents, not rendered-screen prediction. No official implementation destination was verified; the paper’s inferred service rules are not independently validated against live services.*

- **[2026-12-05] Vigil: Automating Symbolic Verification for Mobile GUI Agents** — `GUI`\
  Builds an extended finite-state model from app traces, compiles evidence-grounded guards and invariants, and checks proposed actions and observed successors during GUI-agent execution.\
  [Paper](https://arxiv.org/abs/2612.08860)\
  *Scope and release note: Vigil provides an executable symbolic verification model, not a renderable app replica; unresolved evidence gaps can block actions. No official implementation destination was verified.*

- **[2026-12-02] CUAnything: Turning Programmatic Workflows into Computer-Use Environments** — `GUI`\
  Compiles workflow state schemas and operation metadata into reusable graphical workbenches whose actions invoke source backends and whose outcomes are checked by the original task graders.\
  [Paper](https://arxiv.org/abs/2612.02927)\
  *Scope and release note: Backend transitions are supplied rather than learned, and source-task fidelity does not imply a faithful replica of a real application. No official implementation destination was verified.*

- **[2026-11-30] EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training** — `GUI`\
  Synthesizes stateful tool environments and task verifiers from diagnosed agent failures, then uses training and evaluation feedback to revise the environments across rounds.\
  [Paper](https://arxiv.org/abs/2611.41901) · [Project](https://microsoft.github.io/EnvOpt/) · [Repository](https://github.com/microsoft/EnvOpt)\
  *Scope and release note: Environment-generation and training orchestration source is available; model services, Docker, benchmark installations, and distributed-training dependencies are external. Policy checkpoints remain pending.*

- **[2026-11-29] BehaviorPilot: Behavior-Guided Data Synthesis for Tool-Using Agents** — `GUI`\
  Builds database-backed tool environments from business specifications and generates verified tasks that target selected combinations of tool-use behaviors.\
  [Paper](https://arxiv.org/abs/2611.39666)\
  *Scope and release note: The paper announces future data and model availability; no official implementation destination was verified.*

- **[2026-11-17] CrossEnv: Synthesizing Verifiable Cross-Environment Tasks for Long-Horizon Agent Training** — `GUI`\
  Synthesizes executable tools over persistent service databases, aligns shared entities across environments, and checks composed workflows through reference replay, state-based verifiers, and independent agent attempts.\
  [Paper](https://arxiv.org/abs/2611.22777)\
  *Scope note: These are tool-interface service environments, not next-screen GUI predictions; no official implementation destination was verified.*

- **[2026-11-03] ToolSpace: Scaling Tool-Centric Environment Synthesis for Long-Horizon Agents** — `GUI`\
  Builds tool-dependency graphs from real traces, supplies persistent databases for state-changing service environments, and generates cross-environment tasks through rollback-aware execution and assertion-checked replay.\
  [Paper](https://arxiv.org/abs/2611.05036) · [Project](https://toolspace-agent.github.io/) · [Repository](https://github.com/dongguanting/ToolSpace)\
  *Scope and release note: These are tool-interface environments; query and stateless operations reuse recorded evidence. The public pipeline covers an AutomationBench subset, not the entire training environment collection.*

- **[2026-11-02] WebHarbor: Docking Real Websites for Evolving GUI Agent Environments** — `GUI`\
  Reconstructs task-relevant website interfaces, databases, and persistent workflows through coding agents and human audits, producing resettable local environments for GUI-agent evaluation and training.\
  [Paper](https://arxiv.org/abs/2611.03634) · [Project](https://aiming-lab.github.io/WebHarbor/) · [Repository](https://github.com/aiming-lab/WebHarbor) · [Environments and data](https://huggingface.co/datasets/ChilleD/WebHarbor)

- **[2026-10-27] WebAnything: From the Wild Web to Scalable Agent Environments** — `GUI`\
  Reconstructs local website routes and state transitions from browser-observed evidence, using an independent verifier to guide repairs or additional capture and producing resettable environments within a declared interaction scope.\
  [Paper](https://arxiv.org/abs/2610.37786) · [Repository](https://github.com/china-qijizhifeng/Web-Anything)\
  *Release and scope note: The alpha release includes construction source, selected runnable demos, and a 244-site inventory; the full historical website trees are not bundled, and arbitrary-site automation is not established.*

- **[2026-10-27] Scaling Laws for Tool-Use Agents via Controllable Environment Synthesis** — `GUI` · **SynthAPI**\
  Synthesizes Python app schemas and read/write APIs over persistent databases, then generates initial states, oracle programs, and executable task verifiers to study how environment diversity affects tool-agent training.\
  [Paper](https://arxiv.org/abs/2610.37648)\
  *Scope note: These are tool-interface app worlds, not rendered GUI predictions; generated tasks operate within a single app.*

- **[2026-10-22] Trace2World: Reconstructing App Worlds from Real Interaction Traces for Scalable GUI Agent Training** — `GUI`  
  Reconciles recorded workflows into a shared app-state model, compiles its supported behavior into a browser environment, and repairs implementation errors through independent replay while keeping unsupported transitions non-executable.  
  [Paper](https://arxiv.org/abs/2610.30792)

- **[2026-10-19] Agent World Model in the Wild: Computer-Use Agent Environment Synthesis** — `GUI` · **WildAWM**  
  Synthesizes persistent computer environments spanning GUI, MCP, and command-line interfaces, with execution-based checks for task solvability, difficulty, and verifier reliability before agent training.  
  [Paper](https://arxiv.org/abs/2610.26828) · [Project](https://msr-orchard.github.io/WildAWM/) · [Repository](https://github.com/MSR-Orchard/WildAWM)

- **[2026-10-12] Davinci-Tool: Scaling Agentic Tool-Use Supervision with Verifiable Executable Environments** — `GUI`\
  Synthesizes and audits stateful tool domains, composes compatible domains through shared entities and rules, and uses restored states and executable verifiers to collect demonstrations and compare alternative decisions.\
  [Paper](https://arxiv.org/abs/2610.16867) · [Repository](https://github.com/MassLab-SII/Davinci-Tool)\
  *Release note: EGTS and cross-domain composition source are available, but executable worlds and domain catalogs remain pending. The documented public trajectory subset is smaller than the paper’s training corpus; this is tool-environment synthesis, not next-screen prediction.*

- **[2026-10-10] Terrarium: Growing Personal Assistants via Scalable Synthesis of App Worlds** — `GUI`\
  Turns public app descriptions and observed GUI workflows into specifications, synthesizes resettable runtimes with persistent state and executable operations, and repairs worlds and outcome rubrics using agent rollouts.\
  [Paper](https://arxiv.org/abs/2610.14860)\
  *Scope and release note: These are executable tool-interface app environments. Rendered next-screen prediction is not established; no official implementation or dataset destination was verified.*

- **[2026-09-04] EnvCraft: Synthesizing Executable Environments in Agentic RL for Claw-like Agent** — `GUI`\
  Synthesizes sandboxed workspaces with explicit entities, business rules, persistent state, and executable tool transitions, then builds multi-step tasks and state-based verifiers for agent training.\
  [Paper](https://arxiv.org/abs/2609.05576) · [Repository](https://github.com/zeng-yirong/EnvCraft)\
  *Release and scope note: The author-linked repository is branded ClawForge and provides environment implementations, task data, and training integration; its task snapshot is smaller than the paper’s full corpus. This models tool/CLI workspaces, not rendered next screens.*

- **[2026-08-22] Training Needs Trustworthy Worlds: Verified Synthetic Web Environments for Agent Learning** — `GUI`\
  Constructs and repairs website scaffolds linking pages, records, and task constraints, executes ordinary UI transitions deterministically, and admits LLM-proposed backend changes only through validated state-change markers.\
  [Paper](https://arxiv.org/abs/2608.21898)\
  *Release and scope note: The synthetic training environment retains generative backend writes; the claim of no LLM calls at evaluation concerns the trained policy. No official implementation destination was verified.*

- **[2026-08-21] AgentMercury: Your Agent Can Synthesize Verifiable Environments for Business Scenarios at scale** — `GUI`\
  Synthesizes persistent business environments with entities, services, tool interfaces, and cross-service invariants, then instantiates tasks and trajectories for agent training from each executable world.\
  [Paper](https://arxiv.org/abs/2608.20634) · [Project](https://minstar.github.io/AgentMercury/)

- **[2026-08-06] AppDeltaWorld: Transition-Grounded Delta Code World Model for Mobile GUI Agents** — `GUI`  
  Predicts reachable next-screen code updates using transition-constrained retrieval, executable HTML, and generated visual assets.  
  [Paper](https://arxiv.org/abs/2608.05891)

- **[2026-05-24] ScaleWoB: Guiding GUI Agents with Coding Agents via Large-Scale Environmental Synthesis** — `GUI`\
  Builds browser-executable app environments from descriptions and visual references, then adds persistent interaction state, task validators, and reset interfaces through separate generation and repair stages.\
  [Paper](https://arxiv.org/abs/2605.25160) · [Project](https://scalewob.github.io) · [SDK repository](https://github.com/ScaleWoB/ScaleWoB)\
  *Scope and release note: The released SDK accesses hosted environments; a complete synthesis pipeline and downloadable app corpus were not verified. Quantitative evaluation covers mobile tasks; other platforms are demonstrations.*

- **[2026-05-18] EnvFactory: Scaling Tool-Use Agents via Executable Environments Synthesis and Robust RL** — `GUI`\
  Builds persistent database schemas and executable Python tools from source-grounded service descriptions, repairs them through generated tests, and samples tool dependencies to construct agent-training tasks.\
  [Paper](https://arxiv.org/abs/2605.18703) · [Repository](https://github.com/LARK-AI-Lab/EnvFactory)\
  *Scope and release note: Generation, validation, and trajectory source are available; these are tool-interface service environments, not rendered next-screen predictions.*

- **[2026-05-11] How Mobile World Model Guides GUI Agents?** — `GUI`\
  Compares textual, image, and renderable-HTML predictions of post-action mobile screens, studying how prediction format and its use during training or inference affect GUI agents.\
  [Paper](https://arxiv.org/abs/2605.10347) · [Resources](https://huggingface.co/collections/xwk123/mobileworldmodel) · [Dataset](https://huggingface.co/datasets/xwk123/Mobile-GUI-Worldmodel-SFT)\
  *Scope and release note: Predicts next-screen observations rather than reconstructing an app backend. Author-linked model cards and dataset documentation are available; complete deployment was not reproduced.*

- **[2026-05-07] Weblica: Scalable and Reproducible Training Environments for Visual Web Agents** — `GUI`\
  Builds repeatable browser environments through recorded HTTP responses and separately synthesizes self-contained websites whose JavaScript maintains task state, using replay and visual checks to filter training tasks.\
  [Paper](https://arxiv.org/abs/2605.06761)\
  *Scope and release note: Cached sessions and synthesized sites have different fidelity limits; the generated sites use local storage without a backend. No official implementation destination was verified.*

- **[2026-04-20] Agent-World: Scaling Real-World Environment Synthesis for Evolving General Agent Intelligence** — `GUI`\
  Constructs executable tool environments over persistent service databases, verifies task trajectories through state changes, and uses recurring agent failures to guide further environment and task synthesis.\
  [Paper](https://arxiv.org/abs/2604.18292) · [Project](https://agent-tars-world.github.io/-/) · [Repository](https://github.com/RUC-NLPIR/Agent-World)\
  *Scope and release note: The repository provides a selected environment subset and graph-based task synthesis; complete environment-discovery and reinforcement-learning reproduction are not established. These are tool-interface worlds.*

- **[2026-03-11] Safe and Scalable Web Agent Learning via Recreated Websites** — `GUI`\
  VeriEnv reconstructs websites as executable frontends, backends, and databases, then adds a Python SDK, reset controls, and programmatic task judges. Browser interaction guides repairs before agents train against the recreated environments.\
  [Paper](https://arxiv.org/abs/2603.10505) · [Repository](https://github.com/kyle8581/VeriEnv)\
  *Scope and release note: Models application behavior through synthesized software rather than predicting screenshots alone. Generation scripts, browser-agent integrations, and five example websites are available; execution requires browser, Python/Node, and model-service dependencies. Generated checks do not prove complete behavioral equivalence to the original sites.*

- **[2026-03-05] WebFactory: Automated Compression of Foundational Language Intelligence into Grounded Web Agents** — `GUI`\
  Synthesizes offline websites with versioned content and interaction logic, extracts navigation and workflow specifications, and uses state-changing tasks and replay checks to generate agent-training trajectories.\
  [Paper](https://arxiv.org/abs/2603.05044) · [Repository](https://github.com/sicheng-fan/WebFactory)\
  *Scope and release note: The release contains the website suite and browser-agent collection/evaluation source; a complete automated site-synthesis and reinforcement-learning reproduction was not established.*

- **[2026-02-15] AutoWebWorld: Synthesizing Infinite Verifiable Web Environments via Finite State Machines** — `GUI`\
  Synthesizes finite-state specifications with action preconditions and effects, generates corresponding web applications, and replays graph-derived GUI trajectories to filter frontend execution failures.\
  [Paper](https://arxiv.org/abs/2602.14296) · [Project](https://evanwu1125.github.io/AWW_homepage/) · [Repository](https://github.com/Evanwu1125/AutoWebWorld) · [Dataset](https://huggingface.co/datasets/Evanwu50020/travel_media_commerce_communication_productivity)\
  *Scope and release note: Generation, replay, training source, and example apps are available. The project’s Paper button points to an unrelated identifier; the paper link here is verified against arXiv metadata and the repository citation.*

- **[2026-02-15] GUI-GENESIS: Automated Synthesis of Efficient Environments with Verifiable Rewards for GUI Agent Post-Training** — `GUI`\
  Rebuilds task-relevant app behavior from interaction traces as local Flask applications, embedding rewards over backend state and repairing environments through generated browser tests.\
  [Paper](https://arxiv.org/abs/2602.14093)\
  *Scope and release note: Task-conditioned reconstruction does not establish a complete app model; generated tests and rewards are not independent proofs of fidelity. No official implementation destination was verified.*

- **[2026-02-10] Code2World: A GUI World Model via Renderable Code Generation** — `GUI`  
  Predicts action-conditioned interfaces as HTML, using AndroidCode data and render-aware reinforcement learning to align visual and action consistency.  
  [Paper](https://arxiv.org/abs/2602.09856) · [Project](https://amap-ml.github.io/Code2World/) · [Repository](https://github.com/AMAP-ML/Code2World)

- **[2026-02-10] Agent World Model: Infinity Synthetic Environments for Agentic Reinforcement Learning** — `GUI` · **AWM**\
  Synthesizes SQLite state schemas, Python tool interfaces that execute persistent state changes, and task-specific verifiers to build resettable environments for agent training.\
  [Paper](https://arxiv.org/abs/2602.10090) · [Repository](https://github.com/Snowflake-Labs/agent-world-model)\
  *Scope and release note: These are tool-interface environments, not rendered next-screen predictions. Generation and evaluation source plus generated artifacts are available; fresh synthesis needs external model services.*

- **[2026-02-06] ScaleEnv: Scaling Environment Synthesis from Scratch for Generalist Interactive Tool-Use Agent Training** — `GUI`\
  Synthesizes database-backed tool environments, repairs their code with matched state-transition tests, and expands dependency-graph paths into tasks with execution-checked reference outcomes.\
  [Paper](https://arxiv.org/abs/2602.06820)\
  *Scope and release note: These are stateful tool environments with a separate simulated user, not visual GUI predictions; generated tests do not prove unrestricted correctness. No official implementation destination was verified.*

- **[2026-02-02] Generative Visual Code Mobile World Models** — `GUI` · **gWorld**\
  Predicts an action-conditioned mobile screen as renderable web code, training on screenshot-to-code targets and lookahead reasoning traces derived from offline trajectories; introduces MWMBench, while persistent app-state reconstruction remains outside the single-screen formulation.\
  [Paper](https://arxiv.org/abs/2602.01576) · [Project](https://trillionlabs-gworld.github.io/) · [Repository](https://github.com/trillion-labs/gWorld) · [8B model](https://huggingface.co/trillionlabs/gWorld-8B) · [32B model](https://huggingface.co/trillionlabs/gWorld-32B) · [Benchmark](https://huggingface.co/datasets/trillionlabs/MWMBench)

- **[2026-01-09] EnvScaler: Scaling Tool-Interactive Environments for LLM Agent via Programmatic Synthesis** — `GUI`\
  Synthesizes Python classes whose attributes hold service state and whose methods implement tool operations, checks their behavior with testing and checking agents, and generates initial states and final-state verifiers.\
  [Paper](https://arxiv.org/abs/2601.05808) · [Repository](https://github.com/RUC-NLPIR/EnvScaler)\
  *Scope and release note: Environment, scenario, interaction, and training source are available; these are executable tool-service models, not rendered GUI predictions. April 17, 2026 is a revision.*

- **[2026-01-07] InfiniteWeb: Scalable Web Environment Synthesis for GUI Agent Training** — `GUI`\
  Derives shared data models and APIs from website tasks, generates business logic and coordinated pages, repairs task-relevant behavior through execution tests, and constructs state-based reward evaluators.\
  [Paper](https://arxiv.org/abs/2601.04126) · [Repository](https://github.com/microsoft/FIVE-UI-Evol/tree/main/InfiniteWeb)\
  *Scope and release note: Generation and evaluation source are available and require external model services. Task-focused tests do not establish correctness of the whole website; the June 30 revision is not a new paper.*

- **[2025-12-28] AutoForge: Automated Environment Synthesis for Agentic Reinforcement Learning** — `GUI`\
  Generates database schemas and executable Python service operations from tool documentation, builds dependent tool sequences, and instantiates difficult tasks with verifiable outcomes for agent training.\
  [Paper](https://arxiv.org/abs/2512.22857)\
  *Scope and release note: These are tool-interface service environments with a separately simulated user, not next-screen GUI predictions. No official implementation destination was verified.*

## Executable scene and 4D world construction

These papers construct executable environments; their goals differ from identifying unknown transition dynamics through interaction.

- **[2026-12-30] CodeDrive: An Agentic Code World Model for Autonomous Driving** — `Construction`\
  Reconstructs driving scenes as editable object and motion code, uses multi-view projection errors to request further observations and revise layouts, and renders counterfactual trajectories and viewpoints through a conditioned video model.\
  [Paper](https://arxiv.org/abs/2612.48247) · [Placeholder project](https://wzm206.github.io/CodeDrive/)\
  *Scope and release note: CodeDrive constructs intervention-ready scene programs rather than learning unrestricted traffic dynamics. The linked project contains only a title and readme marker; code, weights, and data are promised in the paper but no runnable release was verified.*

- **[2026-12-30] AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI** — `Construction`\
  Compiles requirements into a Functional Scene Program, constructs rooms and articulated assets through staged tool calls, and revises scene variants using geometric, visual, and task-execution evidence.\
  [Paper](https://arxiv.org/abs/2612.48312)\
  *Scope and release note: AVeG builds OmniGibson-compatible environments with supplied physics and human-reviewed reusable scene skills. Geometric feasibility and robot success are measured separately; no official implementation destination was verified.*

- **[2026-12-30] RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks** — `Construction`\
  Converts scanned spaces into articulated simulation twins with collision and material parameters, generates task variants, and filters them for navigation and manipulation feasibility before training reusable robot skills.\
  [Paper](https://arxiv.org/abs/2612.47917)\
  *Scope and release note: RoGeTA includes explicit environment reconstruction alongside its hierarchical controller. Existing simulators supply dynamics; no official implementation destination was verified.*

- **[2026-12-30] HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting** — `Construction`\
  Binds reconstructed Gaussian appearance to material particles, advances state-dependent viscous dynamics with a reference-space implicit solver, and updates rendering primitives under tool actions and deformation.\
  [Paper](https://arxiv.org/abs/2612.47900) · [Project](https://highvisc-gs.github.io/)\
  *Scope and release note: HighVisc-GS supplies an executable material simulation rather than synthesizing world code or predicting only pixels. The project provides demonstrations and still labels paper/code links as forthcoming; the arXiv paper itself is verified.*

- **[2026-12-30] MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting** — `Construction`\
  Fits initial geometry, velocity, and appearance from monocular video using differentiable material-point simulation, transporting visual Gaussians with deformation while deriving internal stress from the constitutive model.\
  [Paper](https://arxiv.org/abs/2612.47768)\
  *Scope and release note: MoSt-GS reconstructs physical objects that can be reused for new Isaac Sim interactions. Dynamics come from supplied physical laws; no official implementation destination was verified.*

- **[2026-12-29] VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds** — `Construction`\
  Coordinates planning, modular Blender asset programs, and independent review of viewpoints and motion to build editable dynamic worlds, allocating detail according to what can be seen during exploration.\
  [Paper](https://arxiv.org/abs/2612.46643) · [Project](https://zylinh.github.io/VividWorld/)\
  *Scope and release note: Constructs geometry, rigs, and keyframed motion rather than inferring general transition laws. The project offers demonstrations and interactive previews; no agent implementation release was verified.*

- **[2026-12-29] Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement** — `Construction`\
  Alternates residual-policy training with fitting a physics simulator to recorded robot trajectories, carrying successful real behavior forward as the reference for subsequent training and calibration.\
  [Paper](https://arxiv.org/abs/2612.46234) · [Organization announcement](https://persimlabs.ai/blog/announcement/)\
  *Scope and release note: RS2R uses coding agents to operate and revise an existing simulator’s contact, geometry, and actuator parameters; it does not synthesize unrestricted dynamics. The organization page presents demonstrations without a verified paper-specific implementation release.*

- **[2026-12-28] ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation** — `Construction`\
  Constructs editable object components and articulated scene packages with physical properties, then uses validated task programs and teleoperation to generate manipulation demonstrations across varied configurations.\
  [Paper](https://arxiv.org/abs/2612.45318) · [Official asset portal](https://abot-world.amap.com/simulation-assets)\
  *Scope and release note: ABot-Sim 0 connects Blender/USD construction to existing simulation engines. The official portal is accessible, but the advertised asset collection and paper-specific construction pipeline were not independently downloaded or run.*

- **[2026-12-28] SimFoundry: Closed-Loop Simulation Generation with Embodied Program Validation** — `Construction`\
  Reconstructs manipulation-ready assets and contact semantics from images, then iterates between program generation, static review, and physical rollout diagnosis to produce cross-embodiment simulation trajectories.\
  [Paper](https://arxiv.org/abs/2612.44077)\
  *Scope and release note: Constructs assets and executable task simulations using supplied physics engines; it does not learn general dynamics. No official implementation destination was verified.*

- **[2026-12-28] CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects** — `Construction`\
  Represents visual effects as persistent Three.js programs with editable timing, placement, and appearance, and uses their proxy videos to condition a renderer while preserving accepted requirements across revisions.\
  [Paper](https://arxiv.org/abs/2612.44984)\
  *Scope and release note: Programs specify scene evolution and effect choreography rather than discovering physical laws. The paper describes paired training data and renderer adaptation, but no paper-specific implementation or dataset destination was verified.*

- **[2026-12-27] WorldClaw 2.0: Agentic Generation of Interactive 3D Worlds** — `Construction`\
  Builds terrain, assets, articulated objects, and characters from a shared world script, then revises them using rendered inspections and MuJoCo interaction tests for offline verification and live exploration.\
  [Paper](https://arxiv.org/abs/2612.43629) · [Project](https://tencent-hunyuan.github.io/Hunyuan3D-WorldClaw/) · [Announcement repository](https://github.com/Tencent-Hunyuan/Hunyuan3D-WorldClaw)\
  *Scope and release note: The paper has its own arXiv identifier, distinct from WorldClaw 1.0. The project provides demonstrations; its repository announces the Hy3D MCP Creative Workshop as coming soon, without a verified runnable 2.0 construction release.*

- **[2026-12-26] RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves** — `Construction`\
  Builds a task-focused MuJoCo scene from initial camera observations, rehearses in perturbed copies, and converts execution failures into reusable steps, checks, and repairs for a separate live robot agent.\
  [Paper](https://arxiv.org/abs/2612.43061) · [Project](https://RUA-RSI.github.io/) · [Repository](https://github.com/RUA-RSI/RUA-RSI)\
  *Scope and release note: RUA-RSI constructs executable rehearsal worlds with supplied robot physics. World-building, harness, evaluation, and robot-interface source are available; runs require simulator/benchmark dependencies, sandbox tooling, and model access. Project metadata still marks arXiv as forthcoming despite the verified December 26 paper.*

- **[2026-12-25] Code2World2Action: Code-Guided World Action Models** — `Construction`\
  Builds a physics twin from an RGB-D observation, revises a task program through simulated execution and checks, and renders a successful rollout as guidance for a world-action model using live robot observations.\
  [Paper](https://arxiv.org/abs/2612.42338)\
  *Scope and release note: Coding-WAM constructs and verifies an executable scene and plan; the downstream learned video/action model remains a separate component. Existing physics supplies transitions. No official implementation destination was verified.*

- **[2026-12-24] The Laboratory as a World Model: An Agentic Physical AI Platform for Science** — `Construction`\
  Combines procedural laboratory object models, instrument-state records, and protocol evidence with articulated simulation; robot practice and hardware feedback refine skills and calibrate modeled contact forces.\
  [Paper](https://arxiv.org/abs/2612.43759)\
  *Scope and release note: LabWM uses executable scene functions and supplied physical mechanisms, alongside perception and instrument-use agents. The arXiv v1 date is December 24, 2026. No official implementation destination was verified.*

- **[2026-12-23] Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs** — `Construction`\
  Reconstructs a video as a reusable 3D scene program, edits geometry, cameras, animation, and physical interactions through code, and separates fast structural previews from slower video-rendering feedback. The scene can be reused for successive editing instructions.\
  [Paper](https://arxiv.org/abs/2612.39604) · [Project](https://nagara214.github.io/video-editing-as-coding/) · [Repository](https://github.com/nagara214/video-editing-as-coding)\
  *Scope and release note: Executable scene editing and supplied physics support the world connection; this does not learn general transition laws. Editing, preview, and renderer-integration source are available, requiring Blender, FFmpeg, a coding agent, and external models or services for the complete pipeline.*

- **[2026-12-23] RISE: Reconstructing Interactive 3D Scene from a Single Image** — `Construction`\
  Reconstructs scene geometry and articulated parts from one image, estimates joints from generated part states, and exports interactive assets for robot simulation. Door and drawer experiments use URDFs with collision proxies in ManiSkill/SAPIEN.\
  [Paper](https://arxiv.org/abs/2612.38588) · [Project](https://katted8.github.io/RISE/)\
  *Scope and release note: Included for articulated simulation assets and downstream interaction, not static appearance reconstruction alone. Existing physics engines supply dynamics. The author project offers demonstrations and marks code coming soon; no runnable reconstruction release was verified.*

- **[2026-12-22] World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis** — `Construction`\
  Constructs a typed scene program for geometry, materials, actuators, and simulation settings, compiles it to physics backends, and revises it using rollout checks. Accepted trajectories supply aligned depth, contour, and material controls for video synthesis.\
  [Paper](https://arxiv.org/abs/2612.37228) · [Project](https://generative-physics.github.io/world-before-pixels/)\
  *Scope and release note: Existing solvers supply dynamics; the agent constructs and repairs their executable world specification. The project provides demonstrations and evaluation records, but no implementation destination was verified.*

- **[2026-12-22] Simulate, Critique, Refine: VLM-Guided Physical Property Estimation for 3D Assets** — `Construction`\
  Initializes physical parameters from asset images, runs selected probes in Genesis, and revises parameter slots from multiview simulation feedback. Probe-specific restrictions control which material values can change between rollouts.\
  [Paper](https://arxiv.org/abs/2612.36639)\
  *Scope and release note: Calibrates a supplied simulator with fixed geometry rather than synthesizing physical laws. The reported SOPHY evaluation holds contact friction fixed; no paper-specific implementation destination was verified.*

- **[2026-12-22] Multi-Domain Scenario Specification and Simulation** — `Construction`\
  Defines CommanDSL scenarios with typed agents, spatial relations, and composed actions. Command binds them to simulator assets, executes coordinated motion, and checks resulting traces with Boolean and quantitative monitors.\
  [Paper](https://arxiv.org/abs/2612.36544)\
  *Scope and release note: Builds and validates scenarios over existing simulators and planners; it does not identify unknown transition laws. No author-linked implementation destination was verified.*

- **[2026-12-22] Code as Memory: Succinct World Modeling for Long-Horizon Video Generation** — `Construction`\
  Maintains scene structure in an executable Blender Python script, renders camera-conditioned proxies, and writes newly generated content back into the script. A separate stage holds the completed scene fixed for repeated video rendering.\
  [Paper](https://arxiv.org/abs/2612.36366)\
  *Scope and release note: The evaluation concerns static-scene memory and revisits, with an explicit world-program/rendering loop rather than learned physical dynamics. Online construction means incremental updates, not real-time execution; no official implementation destination was verified.*

- **[2026-12-21] CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation** — `Construction`\
  Writes scene-building code from robot observations, calibrates physical parameters against recorded interactions when available, and renders new simulator rollouts as multiview video. A fixed robot policy carries its simulation trial record into real execution.\
  [Paper](https://arxiv.org/abs/2612.34071) · [Project](https://cyw-3d.github.io/projects/CoSiT/) · [Demonstrations and results](https://github.com/cyw-3d/CoSiT)\
  *Scope and release note: Existing physics engines execute interactions. The linked repository supplies demonstration manifests, result tables, and evaluation settings; a scene-construction, simulator, or renderer implementation release was not verified.*

- **[2026-12-21] Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation** — `Construction`\
  Combines generated views and Gaussian scene reconstruction with a coding-agent composer that builds geometric proxies, places editable mesh assets, and checks support and collision constraints. Scripted blockouts and game integration connect the reconstructed scene to interactive applications.\
  [Paper](https://arxiv.org/abs/2612.34622) · [Project](https://3d-models.hunyuan.tencent.com/world/)\
  *Scope and release note: Included for the executable composer and game-development integration in Sections 2.3 and 4.5, not Gaussian rendering alone. Game-development code is announced for future release. December 23 is a revision; the verified first submission is December 21.*

- **[2026-12-20] ScenePress: Fast, Low-Cost, Simulation-Ready Indoor Worlds from Lightweight LLMs** — `Construction`\
  Compiles language-authored object relations into indoor layouts and returns source-localized placement repairs. Parameterized PartKit programs jointly construct geometry, collision surfaces, joints, and supports for interactive robot simulation.\
  [Paper](https://arxiv.org/abs/2612.33100)\
  *Scope and release note: Constructs engine-ready scenes and articulated assets rather than learning transition laws. The paper-linked repository returned HTTP 404 during verification, so only the paper is linked.*

- **[2026-12-20] Demo2Eval: From a Single Demonstration to Faithful Real-World Robot Policy Evaluation** — `Construction`\
  Reconstructs calibrated layouts, interactive assets, and backgrounds from a robot demonstration, refines them through motion replay and contact diagnostics, and evaluates policies while physics continues during sensing and inference.\
  [Paper](https://arxiv.org/abs/2612.33436) · [Project](https://sii-liulab.github.io/Demo2Eval/) · [Repository](https://github.com/SII-LiuLab/Demo2Eval) · [Demonstrations and scenes](https://huggingface.co/datasets/YiyangJin/Demo2Eval)\
  *Scope and release note: Existing engines supply physics. Reconstruction, replay, refinement, and evaluation source are available; native runs require Isaac Sim/RoboDojo, robot assets, model services, and compatible GPUs. The released Method Engineer reuses registered tools rather than automatically generating and deploying tool code; full post-training demonstrations remain pending.*

- **[2026-12-19] VibeArena: Self-Evolving Executable Worlds for Embodied Agents** — `Construction`\
  Builds a shared world program connecting scene layout, articulated objects, physical properties, operations, and task checks. Genesis execution identifies construction failures; accepted repairs and builds become reusable rules, templates, and inspection policies.\
  [Paper](https://arxiv.org/abs/2612.32424)\
  *Scope and release note: The engine supplies physical dynamics while agents revise its world specification. No paper-specific project or implementation destination was verified.*

- **[2026-12-18] ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback** — `Construction`\
  Constructs simulation assets, robot configurations, and manipulation policies from videos, then uses visual measurements, physical checks, and task-specific probes to locate modeling errors and revise the executable world.\
  [Paper](https://arxiv.org/abs/2612.31059) · [Project](https://execworld.github.io/) · [Placeholder repository](https://github.com/ExecWorld/execworld)\
  *Scope and release note: Blender and Isaac Sim supply construction and simulation; the method revises assets and policies rather than learning new physical laws. The repository contains presentation assets and marks implementation release pending.*

- **[2026-12-18] Co-Authoring Interactive 3D Scenes with LLM Agents: Editable Layout Plans and Behavior Nodes in a Running Scene** — `Construction`\
  Generates Unity scene layouts and C# interaction behaviors, exposes their object references and parameters as editable nodes, and compiles changes into the running scene with rollback for immediate failures.\
  [Paper](https://arxiv.org/abs/2612.30598) · [Project](https://setpiece-project.github.io/)\
  *Scope and release note: SetPiece studies interactive authoring, not dynamics identification. The reported user study is on desktop; headset studies are planned. The project-linked repository returned HTTP 404, so no accessible implementation is linked.*

- **[2026-12-18] Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis** — `Construction`\
  Synthesizes reset programs that construct load-bearing robot–object configurations together with actuator targets and controller history. Simulation checks validate the resets, and coverage feedback directs revisions toward undersampled task regions.\
  [Paper](https://arxiv.org/abs/2612.31359)\
  *Scope and release note: ResetBot builds executable initial states for a supplied simulator rather than learning transition laws or generating motion demonstrations. A frozen controller supports subsequent policy exploration; no paper-specific implementation destination was verified.*

- **[2026-12-17] Act, Observe, Evolve: Dynamics-Grounded Real2Sim2Real for Adaptive Deformable Manipulation** — `Construction`\
  Constructs deformable simulation assets from recorded interactions, fits shared material and contact parameters, and uses replay plus branched rehearsals to refine both the assets and executable manipulation skills.\
  [Paper](https://arxiv.org/abs/2612.28265) · [Project](https://tsingqingyun.github.io/AOE-Act-Observe-Evolve/)\
  *Scope and release note: Newton supplies the solvers; the method identifies object mechanics and parameters rather than synthesizing new physical laws. The author project provides demonstrations and marks code coming soon.*

- **[2026-12-17] Bridging Scene Generation and Reconstruction through Anchor-Guided Correspondences** — `Construction`\
  Aligns image features and generated scene geometry through spatial anchors, then separates objects and assigns vision-language-estimated physical parameters so a physical agent can simulate the reconstructed scene.\
  [Paper](https://arxiv.org/abs/2612.28724)\
  *Scope and release note: PAGE is included for its explicit object-level simulation application beyond static reconstruction. The paper does not establish learned transition laws, and no official implementation destination was verified.*

- **[2026-12-17] Developing a CO$_2$ Storage Study with a Simulation Agent: A Worked Investigation Based on SPE11** — `Construction`\
  Uses a simulator-connected agent to construct and revise reservoir models, run alternative injection scenarios, and compare monitoring choices against forecast uncertainty in a synthetic storage study.\
  [Paper](https://arxiv.org/abs/2612.28434) · [Framework repository](https://github.com/SINTEF-agentlab/makker)\
  *Scope and release note: JutulDarcy supplies the flow equations; a researcher guides the study while the agent writes model and analysis scripts. The paper-linked Makker framework and release are available, but this check did not reproduce the study or verify its complete archived session.*

- **[2026-12-17] Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra** — `Construction`\
  Recovers object-centered goals and contact constraints from human video, builds local MuJoCo interactions for active bodies, and composes verified robot replays with a registered photographic background.\
  [Paper](https://arxiv.org/abs/2612.28251) · [Project](https://spencerjlsun.github.io/ego2robot-sim/) · [Repository](https://github.com/spencerjlsun/ego2robot-sim)\
  *Scope and release note: Models selected interactions rather than reconstructing a complete physical scene. Conversion, replay, verification, and recorded study resources are available; MuJoCo, source assets, model access, and rendering dependencies are required.*

- **[2026-12-16] LidarCity: LiDAR Simulation in a Procedurally Generated World** — `Construction`\
  Uses coding agents to reconstruct driving scenes, collect regional assets, and tune a procedural city generator; animated objects and sensor raycasting turn generated scenes into 4D LiDAR simulations.\
  [Paper](https://arxiv.org/abs/2612.27206)\
  *Scope and release note: Agents construct and tune a supplied procedural simulation pipeline rather than discover traffic laws. The paper-linked project returned HTTP 404; no accessible official implementation was verified.*

- **[2026-12-16] PhenoGen: Per-Genotype 4D Plant Generation from Reconstructed Plants** — `Construction`\
  Reconstructs plants as procedural descriptors, tracks individual leaves, and fits genotype-specific L-system growth and posture parameters to generate new plants or regrow an observed seedling over time.\
  [Paper](https://arxiv.org/abs/2612.25749) · [Repository](https://github.com/JorgeAskur/PhenoGen)\
  *Scope and release note: Fits a supplied developmental grammar rather than synthesizing new biological laws. Reconstruction and growth source are available with external PhenoFrame/L-system dependencies; the linked 4DMaize dataset returned HTTP 401 and was not verified as downloadable.*

- **[2026-12-15] PokeBot: Physics-Ready Digital Twins from a Phone and a Poke** — `Construction`\
  Combines phone-based scene reconstruction with measured human pushes to fit mass, friction, and joint parameters. A vision-language agent assembles the identified assets into articulated Blender scenes for interaction prediction and robot transfer; physical laws come from supplied simulators rather than synthesized dynamics.\
  [Paper](https://arxiv.org/abs/2612.25144) · [Project](https://poke-it-bot.github.io/) · [Repository](https://github.com/curryabalone/PokeBot-Code)

- **[2026-12-15] RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation** — `Construction`\
  Uses a coding agent to reconstruct task-relevant MuJoCo sandboxes, then rehearses robot programs in isolated copies against explicit task predicates. Observation updates correct poses and refit physical parameters as execution proceeds. This constructs and calibrates an existing-engine model; the reported evaluation uses simulated robot tasks.\
  [Paper](https://arxiv.org/abs/2612.24939)

- **[2026-12-15] Design2Real: Programmable Indoor Walkthrough Video Generation from Floor Plans** — `Construction`\
  Converts floor plans into verified box-scene programs and camera paths whose depth, surface labels, and orientations guide video rendering. Object-specific reference conditioning and revisit memory preserve appearance through edits and camera motion. The executable representation controls layout and observation, without learning object dynamics; construction and inference source are available.\
  [Paper](https://arxiv.org/abs/2612.24569) · [Project](https://chenxi-song.github.io/design2real/) · [Repository](https://github.com/Westlake-AGI-Lab/Design2Real) · [Model](https://huggingface.co/Chenxis27/Design2Real)

- **[2026-12-15] FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM** — `Construction`\
  Builds and revises OpenFOAM simulation cases using reusable domain guidance and tools refined from execution feedback. Evaluates generated configurations against runtime checks and reference physical fields. The agent configures meshes, boundaries, and existing solvers rather than discovering new fluid laws; source and setup instructions are available.\
  [Paper](https://arxiv.org/abs/2612.23954) · [Repository](https://github.com/XLearning-SCU/FoamRSI)

- **[2026-12-15] GAMES: Hierarchical Graph-Guided Agentic Modeling for Editable Scenes from Multi-View RGB Images** — `Construction`\
  Builds a support-and-attachment graph from multiple views, then refines procedural Blender assets and generated meshes in dependency order. Part edits retain joint axes and motion ranges, supporting demonstrated drawer and grasp interactions in simulation. This constructs articulated scenes rather than learning transition laws; code is marked coming soon.\
  [Paper](https://arxiv.org/abs/2612.23639) · [Project](https://cnitech-cv-lab.github.io/GAMES/)

- **[2026-12-15] Agentic Programming of Articulated Motion for Video Authoring and Editing** — `Construction`\
  Builds a persistent Blender program for scene geometry and articulated motion, adapting retrieved motion examples and checking execution; later instructions edit the same program before its renders guide video synthesis.\
  [Paper](https://arxiv.org/abs/2612.25288) · [Project](https://maxwelljon.es/agentic-motion/)\
  *Scope and release note: Programmed kinematics and contact timing control the animation; they do not establish learned dynamics. The author project provides demonstrations, with its code button marked coming soon.*

- **[2026-12-14] MARCS: Multi-Agent Reasoning for CARLA Simulations of Autonomous Driving from the Waymo Open Motion Dataset** — `Construction`\
  Translates annotated driving situations into structured scene specifications and Scenic programs, composing verified behavior primitives into CARLA traffic scenarios with explicit vehicle interactions.\
  [Paper](https://arxiv.org/abs/2612.22690)\
  *Scope and release note: Scenario logic is synthesized over supplied driving behaviors and simulator physics. No official implementation destination was verified; successful examples do not establish general recovery of traffic dynamics.*

- **[2026-12-14] InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation** — `Construction`\
  Builds calibrated workcell twins and photo-derived object assets, checks collisions, settling, and grasp behavior, and separates physical rollouts from rendering for robot-policy data collection.\
  [Paper](https://arxiv.org/abs/2612.21930) · [Project](https://r2s2r.inspatio.com) · [Repository](https://github.com/inspatio/InSpatio-R2S2R)\
  *Scope and release note: Source includes a coding-agent asset workflow and simulation examples, with external simulator and asset dependencies. The Topos library-generation engine is proprietary; InSpatio-World rendering and the broader real-failure repair loop are not part of this release.*

- **[2026-12-13] CoReGen: Coupled Planning and Hierarchical Revision for Physically Interactive Building-Scale Scene Generation** — `Construction`\
  Coordinates building geometry, room layouts, and articulated furnishings through a shared spatial graph, using motion-clearance and physics checks to revise the architectural decisions responsible for failed interactions.\
  [Paper](https://arxiv.org/abs/2612.21056)\
  *Scope and release note: Constructs executable buildings with supplied simulator dynamics; it does not learn physical laws. No paper-specific project, implementation, or CoReWorld dataset destination was verified.*

- **[2026-12-13] ArtiLogic: Manual-Grounded Generation of 3D Appliances with Physically Executable Logic** — `Construction`\
  Generates appliance geometry, assemblies, and state-machine programs from manuals and images, binds program sensing and actuation to simulated parts, and checks device functions throughout operation sequences.\
  [Paper](https://arxiv.org/abs/2612.20635) · [Project](https://jz-wu.github.io/artilogic/)\
  *Scope and release note: BDL encodes device logic while Isaac Sim computes physical motion. The project demonstrates generated assets and TINKER tasks but marks code, data, and the interactive viewer coming soon.*

- **[2026-12-11] EmbodiChain: Generative Simulation and Model Learning for Physical AI** — `Construction`\
  Combines reconstruction and generative asset, scene, and task preparation with multiphysics simulation, using declarative task programs to compose skills and check their effects across world variants.\
  [Paper](https://arxiv.org/abs/2612.18550) · [Repository](https://github.com/DexForce/EmbodiChain)\
  *Scope and release note: The executable scenes and task layer support inclusion; the separately trained neural dynamics are not synthesized transition code. Framework and example source is available, with DexSim SDK, assets, and optional model dependencies required.*

- **[2026-12-11] RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures** — `Construction`\
  Turns captured Gaussian scenes into object-separated simulation worlds by assigning physical roles, reconstructing rigid and articulated parts, resolving support contacts, and exporting collision geometry and joints to MJCF and USD.\
  [Paper](https://arxiv.org/abs/2612.18343)\
  *Scope and release note: Gravity, joint-sweep, and manipulation experiments establish an interactive-world connection beyond static reconstruction. Dynamics are supplied by simulators; no official implementation destination was verified.*

- **[2026-12-11] EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation** — `Construction`\
  Reconstructs captured hand–object interactions or builds them from prompts, then refines scenes, contact-driven motions, and shared simulation tools using fixed physical and visual checks before rendering force-labelled data.\
  [Paper](https://arxiv.org/abs/2612.18100)\
  *Scope and release note: The framework configures and revises simulation tools under supplied contact laws; it does not discover those laws. No official implementation destination was verified.*

- **[2026-12-10] PhysCoder: Monocular Video-to-Simulation via Agentic Algorithm Discovery** — `Construction`\
  Lets a coding agent rewrite and compose numerical reconstruction methods that fit geometry, cameras, and physical parameters from video features, using simulated renders and per-step diagnostics to guide algorithm revision.\
  [Paper](https://arxiv.org/abs/2612.16566) · [Project](https://davidfox-66.github.io/PhysCoder/) · [Repository](https://github.com/davidfox-66/PhysCoder)\
  *Scope and release note: The published evaluation uses synthetic rigid-body clips and a fixed simulator. Reconstruction, evaluation, and agent-driver source plus three example videos are available; full benchmark data, model serving, and compatible GPU resources remain separate requirements.*

- **[2026-12-10] AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning** — `Construction`\
  Composes parametric mechanisms and interactive scenes with explicit load paths, materials, and contact models, then selects physical experiments using learner feedback and predicted information needs.\
  [Paper](https://arxiv.org/abs/2612.16464)\
  *Scope and release note: Construction uses supplied physics and configurable mechanical libraries; its privileged neural predictor is a separate component. No official implementation destination was verified.*

- **[2026-12-10] Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning** — `Construction`\
  Reconstructs edited film shots as a shared scene program with persistent object identities, keyframed people and objects, and a common story timeline, refining geometry and cameras against cross-shot evidence.\
  [Paper](https://arxiv.org/abs/2612.16144)\
  *Scope and release note: The executable temporal representation replays interpolated motion; it does not infer action-conditioned dynamics. Scope was checked in the PDF because arXiv HTML was unavailable; no official implementation destination was verified.*

- **[2026-12-09] SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation** — `Construction`\
  Combines an engine-independent CUDA renderer with procedurally assembled interactive city interiors, simulator adapters, and runtime scene interventions for embodied learning.\
  [Paper](https://arxiv.org/abs/2612.14607) · [Repository](https://github.com/xkqin/SpatialRT) · [Scene and intervention guide](https://github.com/xkqin/SpatialRT/blob/main/docs/spatialworld_bench.md)\
  *Scope and release note: Included for SpatialWorld construction and programmatic interventions, with supplied renderer and physics. CUDA kernels, adapters, scene-baking utilities, and mutation source are available; complete city assets and benchmark episodes were not verified.*

- **[2026-12-09] Evolving Gaussian Subspace: Physics-Based Deformation Reconstruction with Adaptive Skinning Weights** — `Construction`\
  Fits spatial material fields from observed deformation and reaction forces using adaptive Gaussian deformation subspaces, then reuses the fields for new physical interactions and FEM simulation.\
  [Paper](https://arxiv.org/abs/2612.14247) · [Project](https://yoharol.github.io/EvolvingGaussianSubspace/) · [Reference implementation](https://github.com/yoharol/EvolvingGaussianSubspace)\
  *Scope and release note: Uses supplied constitutive and contact models. Core solver source and a fitting/prediction example are available, requiring CUDA, PyTorch, NVIDIA Warp, and external data; capture and contact assumptions limit material identification.*

- **[2026-12-08] SimNet++: From Real Captures to Physically Interactive Worlds** — `Construction`\
  Reconstructs captured rooms as reusable Blender object programs with joints and physical attributes, refining their alignment and interactions through visual, geometric, and simulation checks before compiling MuJoCo scenes.\
  [Paper](https://arxiv.org/abs/2612.13621) · [Project](https://kaldir.vc.cit.tum.de/simnetpp) · [Announcement repository](https://github.com/quan-meng/simnetpp)\
  *Scope and release note: Physical properties and hidden structure are inferred rather than measured ground truth. The repository contains documentation and visual assets; code and the scene dataset are marked coming soon.*

- **[2026-12-07] AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation** — `Construction`\
  Generates part geometry, joints, and localized contact affordances from an image and part masks, then uses the articulated assets for robot trajectory collection and simulation-to-real replay.\
  [Paper](https://arxiv.org/abs/2612.10836) · [Project](https://affordart.github.io/)\
  *Scope and release note: Isaac Sim supplies dynamics; the method recovers asset structure and affordances. The project offers demonstrations, without a verified implementation destination.*

- **[2026-12-07] RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation** — `Construction`\
  Writes Blender geometry and URDF articulation as asset programs, revises them using quantitative MuJoCo checks, and uses their joints and task regions to train manipulation policies.\
  [Paper](https://arxiv.org/abs/2612.10470) · [Project](https://adonis-galaxy.github.io/RoboCodeVerse/) · [Repository](https://github.com/Adonis-galaxy/RoboCodeVerse) · [Assets](https://huggingface.co/datasets/RoboCodeVerse/RoboCodeVerse-assets)\
  *Scope and release note: Generation/evaluation source, asset records, and policy resources are available. Execution needs external assets, simulators, and model services; passing the supplied tests is not a general behavior guarantee.*

- **[2026-12-07] PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation** — `Construction`\
  Compiles task and difficulty constraints into simulator scenes, diagnoses navigation rollouts against oracle-assisted runs, and applies validated local scene edits before the next policy-training round.\
  [Paper](https://arxiv.org/abs/2612.10313) · [Project](https://doublebeta25.github.io/PAGen/)\
  *Scope and release note: PAGen constructs and adapts navigation environments under supplied simulator behavior; it does not learn transition laws. The project’s implementation link remains coming soon.*

- **[2026-12-05] HeteroPhys: Heterogeneous Physical Property Identification from Videos** — `Construction`\
  Infers spatially varying material fields from video, refines them through differentiable MPM rollouts, and reuses the fixed fields to simulate reconstructed objects under unseen interactions.\
  [Paper](https://arxiv.org/abs/2612.09069)\
  *Scope and release note: The constitutive law and simulator are supplied; inference recovers material parameters rather than a new dynamics program. No official implementation destination was verified.*

- **[2026-12-05] RoboEden: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice** — `Construction`\
  Reconstructs an interactive scene from observation video, edits object models and articulation programmatically, and uses the resulting simulator to practice and organize reusable robot skills.\
  [Paper](https://arxiv.org/abs/2612.08837)\
  *Scope and release note: The executable-world contribution is scene digitization and fitted articulation; downstream skill code controls the robot. No official implementation destination was verified.*

- **[2026-12-05] Rigging Verified Rigid Units via Latent Motion-Grounded Kinematics for Single-Image Articulated Object Generation** — `Construction`\
  Selects coherent rigid parts from image-conditioned shape proposals, estimates their joint structure and motion ranges, and exports articulated assets for robot manipulation in simulation.\
  [Paper](https://arxiv.org/abs/2612.08693) · [Project](https://adios42.github.io/Rivet_Project_Page/)\
  *Scope and release note: Rivet recovers kinematics, with fixed simulator physics and shared asset preparation in the downstream test. The project marks code as coming soon.*

- **[2026-12-05] Harness4D: Closed-Loop 4D Perception, Physical Verification, and Interaction-Specific Refinement for Agentic Monocular Real2Sim** — `Construction`\
  Builds editable Blender interaction programs from monocular video, checks collision and containment across the timeline, and uses contact-specific geometric repairs with rollback.\
  [Paper](https://arxiv.org/abs/2612.08678)\
  *Scope and release note: The demonstrated refinements chiefly enforce geometry and replayed motion; force-driven validation and unified integration of some kernels remain future work. No official implementation destination was verified.*

- **[2026-12-05] ChemFlowAgent: Expert-Audited, Skill-Grounded Multi-Agent Generation of Executable IDAES Chemical Process Simulations** — `Construction`\
  Translates process requests into explicit unit-and-stream specifications, generates Python/IDAES flowsheets from simulator examples, and routes execution failures back to planning, specification, or code repair.\
  [Paper](https://arxiv.org/abs/2612.08634)\
  *Scope and release note: This constructs physical process models using supplied unit equations and solver libraries rather than discovering unknown dynamics. No official implementation or benchmark destination was verified.*

- **[2026-12-04] StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference** — `Construction`\
  Recovers part geometry and explicit revolute or prismatic joints from two-state RGB-D observations, converts them to articulated URDF assets, and demonstrates force-driven simulation in Isaac Sim.\
  [Paper](https://arxiv.org/abs/2612.06891)\
  *Scope and release note: Recovered geometry and joint constraints define the asset; supplied physics governs its response. No official implementation destination was verified on the inspected paper pages.*

- **[2026-12-03] PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation** — `Construction`\
  Infers part layouts, joints, and physical attributes from an image, then decodes geometry and assembles articulated assets for execution in URDF- and MJCF-compatible simulators.\
  [Paper](https://arxiv.org/abs/2612.06124)\
  *Scope and release note: Generates simulator inputs under supplied kinematics and physics; it does not discover new transition laws. No official implementation destination was verified.*

- **[2026-12-03] EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining** — `Construction`\
  Maintains replayable terrain edits over a seeded diffusion world and translates the resulting height and biome fields into Minecraft chunks, preserving player-built blocks during local updates.\
  [Paper](https://arxiv.org/abs/2612.05581)\
  *Scope and release note: Included for the explicit game-engine integration and embodied-agent experiments. Minecraft supplies interaction rules; the method edits terrain rather than learning dynamics. No official implementation destination was verified.*

- **[2026-12-03] SimWorld as Policy: Reconstructed Worlds for Execution-Time Action Evaluation** — `Construction`\
  Reconstructs collision geometry from RGB-D observations, tests nearby policy actions in parallel physical rollouts, and refreshes the scene after executing a short action prefix.\
  [Paper](https://arxiv.org/abs/2612.04911)\
  *Scope and release note: Uses fixed mass and friction priors with supplied contact physics. Geometric selectors match physical selectors in one controlled stacking study. No official implementation destination was verified.*

- **[2026-12-03] Building New York City with Agents** — `Construction`\
  Grounds map and image evidence into building specifications, then synthesizes Python programs that compile to articulated URDF assets with named parts, operable doors and windows, and reusable architectural functions.\
  [Paper](https://arxiv.org/abs/2612.07444) · [Project](https://kyleleey.github.io/city_agent_web/)\
  *Scope and release note: Jointed building programs establish the simulation connection beyond static city meshes. The author project provides browser-viewable assets and demonstrations, but no construction-pipeline repository was verified.*

- **[2026-12-02] EnterCity: Observation-Grounded Generation of Enterable Cities with Shared BIM Interfaces** — `Construction`\
  Generates building-shell programs from aerial observations, aligns multi-floor interiors through shared geometric interfaces, and exports connected indoor-outdoor districts for navigation and physical simulation.\
  [Paper](https://arxiv.org/abs/2612.02984)\
  *Scope and release note: Simulator adapters supply collision and sensing semantics; hidden interiors are constrained completions rather than recovered ground truth. Code and assets are announced, without a verified release destination.*

- **[2026-12-02] Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement** — `Construction` · **ARISE-GS**\
  Assigns static Gaussian primitives to parts and joint-driven motions, revises the articulation through structural execution feedback, and learns which reusable repair skills to apply.\
  [Paper](https://arxiv.org/abs/2612.03233) · [Project](https://engineeringai-lab.github.io/arise-gs/) · [Repository](https://github.com/EngineeringAI-LAB/arise-gs)\
  *Scope and release note: The representation executes rigid-part kinematics rather than contact dynamics. Inference source, a fixed skill library, and example objects are available; the full skill-evolution training pipeline was not established.*

- **[2026-12-02] USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation** — `Construction`\
  Writes object programs with rigid, rod, shell, and volume parts, compiles their couplings and solver settings, and uses simulated action failures to improve shared construction rules and checks.\
  [Paper](https://arxiv.org/abs/2612.03411) · [Project](https://nvlabs.github.io/USDCraft/v2/) · [Repository](https://github.com/NVlabs/USDCraft)\
  *Scope and release note: Construction, validation, and action-test source are available; autonomous self-improvement remains on the repository roadmap. This is a separate paper from the October USDCraft entry, not its arXiv revision.*

- **[2026-12-02] EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments** — `Construction`\
  Turns reconstructed Gaussian terrain into an elastoplastic simulator whose evolving primitives share contact and rendering geometry, with local refinement and a moving simulation window around the robot.\
  [Paper](https://arxiv.org/abs/2612.03496)\
  *Scope and release note: A supplied constitutive law and solver advance the reconstructed world; this is not agent-synthesized dynamics. No official implementation destination was verified.*

- **[2026-12-02] Inverse VFX: Recovering Executable Effect Trees from Text and Video** — `Construction`\
  Infers typed effect trees containing spawn rules, motion, timing, and appearance, then compiles them into editable native effects through deterministic game-engine executors.\
  [Paper](https://arxiv.org/abs/2612.03822) · [Framework repository](https://github.com/OpenDCAI/GameFactory-3A)\
  *Scope and release note: Included for executable temporal effects, not learned physical laws. The linked framework exposes VFX adapters; the paper-specific tree-training pipeline and VFX-Bench release were not established.*

- **[2026-12-02] PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos** — `Construction`\
  Reconstructs dynamic Gaussian geometry and material maps from monocular video, maps them onto particles for deformable simulation, and also uses the maps to condition future video generation.\
  [Paper](https://arxiv.org/abs/2612.04049)\
  *Scope and release note: MPM supplies the physical evolution; material supervision uses category-level reference properties. The paper-linked anonymous demo returned HTTP 403, so only the paper is linked.*

- **[2026-12-02] SimSure: Towards Behavior Guarantees for Interactive 3D Assets** — `Construction`\
  Tests rigid and articulated assets against behavioral specifications, repairs colliders, joints, poses, and physical parameters, and records interaction profiles for simulation and task generation.\
  [Paper](https://arxiv.org/abs/2612.04156) · [Project](https://sjauhri.github.io/simsure/) · [Repository](https://github.com/sjauhri/simsure)\
  *Scope and release note: Verification and refinement source are available. Grasp-test reproduction, robot task generation, and image-to-3D code are not included; passing bounded simulator tests is not a general behavior guarantee.*

- **[2026-12-02] Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation** — `Construction` · **StageCraft**\
  Reconstructs an articulated scene from robot observations, rehearses candidate motions in a resettable sandbox, and revises the scene or action using rehearsal and subsequent execution feedback.\
  [Paper](https://arxiv.org/abs/2612.04330) · [Project](https://colalab.net/projects/stagecraft/) · [Repository](https://github.com/yy-yi/StageCraft)\
  *Scope and release note: Source and task configurations are available; full episodes require external RoboDojo, Isaac, perception, and model-service dependencies. The reported evaluation uses simulated source robots, not a physical-safety certification.*

- **[2026-12-01] Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation** — `Construction`\
  Retrieves and revises Scenic scenario programs from text or visual requests, executes them in CARLA, and uses rendered views and actor trajectories to guide targeted repairs.\
  [Paper](https://arxiv.org/abs/2612.02878) · [Project](https://tum-avs.github.io/Loop2Scenic/)\
  *Scope and release note: CARLA supplies physical dynamics while generated programs configure actors and behavior. The project provides demonstrations and marks code coming soon; arXiv v1 is December 1.*

- **[2026-12-01] ARGO: Agentic Reconstruction of Physics-Grounded Growing Orchards from Videos** — `Construction`\
  Reconstructs orchard trees as procedural organ hierarchies, compiles them into articulated physics assets, and evolves the same structure with explicit seasonal growth rules.\
  [Paper](https://arxiv.org/abs/2612.01946) · [Project](https://perrydoremi.github.io/ARGO/)\
  *Scope and release note: Beam mechanics and growth rules are supplied; reconstruction fits the observed trees. The project provides demonstrations and marks code coming soon.*

- **[2026-12-01] Fire-Bust3r: Learning to Reconstruct and Resimulate Fire from a Single Video** — `Construction`\
  Recovers fire fields, hidden source regions, and solver parameters from video, producing an editable state that a production fire solver can resimulate under changed conditions.\
  [Paper](https://arxiv.org/abs/2612.01843) · [Project](https://cgtuebingen.github.io/Fire-Bust3r/) · [Announcement repository](https://github.com/cgtuebingen/Fire-Bust3r)\
  *Scope and release note: The learned reconstruction initializes an existing Houdini Pyro solver rather than discovering combustion laws. The official repository marks code coming soon.*

- **[2026-12-01] PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes** — `Construction`\
  Builds an object-level Gaussian map with estimated material parameters, updates those estimates from selected interactions, and transfers the mapped geometry and properties into rigid or deformable simulations.\
  [Paper](https://arxiv.org/abs/2612.01495) · [Placeholder repository](https://github.com/Lab-of-AI-and-Robotics/PhysMap)\
  *Scope and release note: Supplied physics governs the selected simulated objects; the rest of the scene can remain visual. The paper-linked repository contains only a README.*

- **[2026-12-01] WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image** — `Construction`\
  Uses a visible robot to calibrate an image, reconstructs task-relevant objects for physical simulation, and renders their interactions through geometry anchors and persistent appearance memory.\
  [Paper](https://arxiv.org/abs/2612.00969)\
  *Scope and release note: An existing simulator supplies physical transitions; the agent constructs the scene and the video model depicts its rollouts. No official implementation destination was verified.*

- **[2026-11-30] RoMA: VLM as Universal Robot Policy via Environment Scaling** — `Construction`\
  Synthesizes SAPIEN scene programs with goal states, success checks, and near-miss counterexamples, then uses the verified environments to filter demonstrations and train robot policies.\
  [Paper](https://arxiv.org/abs/2611.41797) · [Project](https://vlm-as-policy.github.io/RoMA/) · [Repository](https://github.com/vlm-as-policy/RoMA)\
  *Scope and release note: Existing physics governs each generated environment. Training, serving, evaluation source, and a reference simulator are available; the complete 5,000-environment generation pool was not verified in the inspected release.*

- **[2026-11-30] Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering** — `Construction` · **NavCWM**\
  Reconstructs editable Three.js scene and collision geometry from egocentric observations, plans semantic navigation paths in that geometry, and renders the paths with a video model or Gaussian splatting.\
  [Paper](https://arxiv.org/abs/2611.41729) · [Project](https://chenhongjin811.github.io/NavCWM/) · [Partial repository](https://github.com/chenhongjin811/NavCWM-Code)\
  *Scope and release note: Path planning uses supplied geometric algorithms rather than learned transition laws. Proxy-rendering and evaluation source are available, with external models and benchmark dependencies required; scene-code synthesis and path planning remain pending.*

- **[2026-11-30] SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning** — `Construction`\
  Synthesizes category-level procedural asset generators from image evidence, checks their geometry, and adapts a demonstrated manipulation trajectory across generated assets with simulation feedback.\
  [Paper](https://arxiv.org/abs/2611.41502) · [Project](https://simscale-agentic.github.io/)\
  *Scope and release note: The project provides demonstrations and asset previews; no official implementation destination was verified. Existing physics engines supply the simulated dynamics.*

- **[2026-11-30] TwinScaler: Scaling Up Real-world Robot Demonstrations via Automated Digital Twin Reconstruction, Identification, and Simulation** — `Construction`\
  Reconstructs simulator scenes from robot demonstrations, calibrates geometry and physical parameters by replaying recorded interactions, and generates new trajectories under controlled scene variation.\
  [Paper](https://arxiv.org/abs/2611.41005) · [Project](https://dexhand.github.io/TwinScaler_Official/)\
  *Scope and release note: Reconstruction and parameter identification operate within existing simulators; the project marks code and dataset releases as coming soon.*

- **[2026-11-30] Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models** — `Construction`\
  Repairs executable scene and control programs using task-specific execution feedback, then revises reusable construction guidance and harness routines for later attempts.\
  [Paper](https://arxiv.org/abs/2611.40749) · [Project](https://aigeeksgroup.github.io/Code2RSI/) · [Partial repository](https://github.com/AIGeeksGroup/Code2RSI)\
  *Scope and release note: The public release contains simulator export, replay, and cloth utilities; the general construction and self-improvement loop is not released. Baked-animation replay is distinct from physical simulation.*

- **[2026-11-30] Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene** — `Construction`\
  Fits task-relevant proxy geometry from one RGB-D image, repairs it through simulated manipulation trials, and combines reusable simulated skills with proxy-conditioned video to generate policy demonstrations.\
  [Paper](https://arxiv.org/abs/2612.00289)\
  *Scope and release note: Existing physics and motion planning supply the dynamics; the reconstructed proxy need not reproduce full scene appearance. No official implementation destination was verified.*

- **[2026-11-28] BioAgent-World: Interactive Digital Twins for Scalable Robot Skill Learning** — `Construction`\
  Constructs interactive laboratory twins with explicit geometric, mechanical, and functional properties, verifies them through measurements and interaction tests, and reuses their persistent states to generate robot demonstrations.\
  [Paper](https://arxiv.org/abs/2611.38930) · [Project](https://suiuko.github.io/BioAgent_worldweb/)\
  *Scope and release note: Simulation and real-world discrepancies guide scene refinement; this does not establish discovery of general physical laws. The project’s linked repository was unavailable during verification.*

- **[2026-11-28] WorldSmith: Unified Agentic 3D and 4D Content Creation** — `Construction`\
  Authors and revises Blender programs for editable assets, native-rig animation, and composed 4D scenes using rendered feedback and task-specific checks.\
  [Paper](https://arxiv.org/abs/2611.38609) · [Project](https://gkgo14.github.io/worldsmith/) · [Preview repository](https://github.com/gkgo14/worldsmith)\
  *Scope and release note: The animation and 4D tasks supply the executable-world connection. The preview includes algorithmic components and pipeline outlines, without model backends, benchmark loaders, or end-to-end evaluation.*

- **[2026-11-27] RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation** — `Construction`\
  Generates furnished homes subject to robot reachability and articulation constraints, then uses task programs, simulator rollback, and replay to construct long-horizon manipulation trajectories.\
  [Paper](https://arxiv.org/abs/2611.37700) · [Repository](https://github.com/Roboparty/RoboHome)\
  *Scope and release note: The public release provides scene construction and audits with external runtime and furniture dependencies. It does not execute the paper’s robot-task generation pipeline.*

- **[2026-11-27] PlantWeaver: Growing Simulation-Ready Plant Populations with Botanically Grounded Agents** — `Construction`\
  Authors reusable botanical growth descriptions, executes them to generate organ-connected plant populations, and compiles the results into articulated assets with compliant stems and detachable fruit.\
  [Paper](https://arxiv.org/abs/2611.36896) · [Project](https://plantweaver.github.io)\
  *Scope and release note: Growth rules and supplied mechanics construct physical assets; MuJoCo and Isaac Sim demonstrations establish a simulation connection. The project marks implementation code coming soon.*

- **[2026-11-27] SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence** — `Construction`\
  Builds laboratory instruments with guarded mechanical and electronic state updates, live displays, and shared sample processes, then evaluates agents on reading, operating, and manipulating those executable instruments.\
  [Paper](https://arxiv.org/abs/2611.36784) · [Project](https://rui-li023.github.io/scigenesis-site)\
  *Scope and release note: Mechanisms are assembled from manuals and supplied components. Despite the abstract’s availability wording, the checked project has disabled code/assets links; no downloadable implementation destination was verified.*

- **[2026-11-27] WorldEdge: Persistent Task-Driven World Expansion** — `Construction`\
  Expands connected simulator rooms around successive tasks while preserving object identities, articulation, and prior interaction outcomes, with symbolic feasibility checks and execution feedback.\
  [Paper](https://arxiv.org/abs/2611.38361)\
  *Scope and release note: The system constructs and preserves worlds under supplied action and physics models; it does not learn unknown transition laws. Code and data are announced as forthcoming.*

- **[2026-11-26] MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds** — `Construction`\
  Generates inspectable low-polygon meshes, records reusable assets, and composes them into executable scene programs with rigs, motion, cameras, and event timing.\
  [Paper](https://arxiv.org/abs/2611.36484) · [Project](https://alaya-lab.github.io/MeshAxiom/) · [Repository](https://github.com/AlayaLab/MeshAxiom)\
  *Scope and release note: Included for Section 3.3’s explicit animated scene programs, not mesh generation alone. Base inference and assets are available; the broader workflow remains pending, and no learned transition dynamics are established.*

- **[2026-11-26] PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics** — `Construction`\
  Iteratively revises playable Godot games using fixed requirements, evolving visual criteria, and replayed input traces, retaining changes that pass gameplay-based review.\
  [Paper](https://arxiv.org/abs/2611.36378) · [Project](https://fuxiangzhai.github.io/PlayCompass/) · [Repository](https://github.com/fuxiangzhai/PlayCompass)\
  *Scope and release note: This constructs and repairs game programs under a supplied engine; it does not infer physical laws. Source requires external agent services, sandbox tooling, and benchmark assets.*

- **[2026-11-26] EnRealWorld: 4D World Creation as Agentic Engineering** — `Construction`\
  Coordinates specification, construction, and independent investigation agents to build scene programs, expose failures through physical interventions, and retain reusable tools and diagnostic experience.\
  [Paper](https://arxiv.org/abs/2611.36327) · [Project](https://zihanguo1024.github.io/EnRealWorld/) · [Repository](https://github.com/ZihanGuo1024/EnRealWorld)\
  *Scope and release note: Standard engines supply the solvers. Runner source and intervention examples are available, but full construction requires a configured coding agent and separately installed simulators.*

- **[2026-11-26] RoboField: Unstructured Scene Generation and Task-Adaptive Simulation** — `Construction`\
  Generates unstructured scenes with persistent entity records, assigns task-relevant physical representations, and runs supplied solvers with selective activation and archived states for moving simulation windows.\
  [Paper](https://arxiv.org/abs/2611.36161) · [Project](http://www.liukepku.com/robofield/index.html)\
  *Scope and release note: The configurator selects supplied material models and discretizations; archived regions remain frozen until reactivation. The project provides demonstrations without a verified code release.*

- **[2026-11-25] Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol** — `Construction`\
  Connects coding agents to live discrete-element engines so they can write specimen and loading scripts, inspect evolving state, repair simulation failures, and calibrate contact parameters against laboratory measurements.\
  [Paper](https://arxiv.org/abs/2611.33926) · [ITASCA repository](https://github.com/yusong652/itasca-mcp) · [YADE repository](https://github.com/yusong652/yade-mcp)\
  *Scope and release note: Engine solvers and contact-law families are supplied. Server and bridge source are available, but require a separately installed simulation engine; this does not discover new dynamics laws.*

- **[2026-11-25] Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos** — `Construction`\
  Extracts equipment requirements from operation videos, constructs editable Blender assets, and repairs their simulation instances with physical properties, coupled joints, and executable laboratory mechanisms.\
  [Paper](https://arxiv.org/abs/2611.33705)\
  *Scope and release note: SAPIEN and RoboTwin supply the physics; the generated assets support mechanisms such as screw closures and valve-controlled drainage. No official implementation destination was verified.*

- **[2026-11-24] RFW-W: Scaling Physical Asset Universes for Generative Embodied Simulation** — `Construction`\
  Constructs rigid assets with collision geometry, composed physical properties, and grasp annotations, then combines them with articulated and deformable collections for task-conditioned scene assembly and simulator checks.\
  [Paper](https://arxiv.org/abs/2611.33013) · [Project](https://roboflywheel-com.github.io/RoboFlywheel-World/) · [Repository](https://github.com/RoboFlywheel-com/RoboFlywheel-World)\
  *Scope and release note: Rigid-asset and scene-generation source are available; external assets, model services, and simulators are required. RFW-A and RFW-S are separately listed companion papers; this repository does not establish complete release of all three collections.*

- **[2026-11-24] EmbodiedStudio: A Task-Driven Simulation Generation Platform for Embodied Learning and Evaluation** — `Construction`\
  Jointly authors scene, task, behavior, and stateful scoring programs, revises them through simulation and independent review, and freezes environment versions for replay, policy training, and evaluation.\
  [Paper](https://arxiv.org/abs/2611.32534) · [Project](https://embodiedstudio.github.io/?view=paper) · [Repository](https://github.com/Runder-sun/EmbodiedStudio) · [Source preview](https://github.com/Runder-sun/EmbodiedStudio/releases/tag/v0.1.0-rc1)\
  *Release note: The public prerelease contains the workbench and runtime. Scene generation requires Codex CLI access, an Isaac Sim host with an RTX GPU, and separately supplied assets; opening the interface alone does not reproduce the experiments.*

- **[2026-11-24] CodeHOI: Code with Agents for Physically Plausible 4D Hand-Object Interaction** — `Construction`\
  Uses separate agents to program material-aware objects and hand contacts, execute appropriate physical solvers, and revise interactions from measured violations and rendered feedback; CodeHOI-Bench tests reconstruction and generation.\
  [Paper](https://arxiv.org/abs/2611.31976) · [Project](https://shpark97.github.io/CodeHOI/)\
  *Scope and release note: Physical laws and solver families are supplied. The project provides demonstrations and program excerpts; its implementation is marked coming soon.*

- **[2026-11-24] Decompose, Verify, Evolve: Physically Grounded Shape Decomposition** — `Construction` · **PhysDec**\
  Reconstructs objects as material-bearing geometric primitives, repairs connectivity and support failures using simulator feedback, and reuses verified corrections to build physical assets and manipulation scenes.\
  [Paper](https://arxiv.org/abs/2611.31924) · [Project](https://wenchao-m.github.io/PhysDec/)\
  *Scope and release note: Inclusion rests on MuJoCo stability and manipulation rollouts, beyond static shape fitting. Objects comprise rigid parts; articulated motion and deformation are outside scope. No official implementation destination was verified.*

- **[2026-11-24] RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments** — `Construction`\
  Rebuilds a contact-based simulation world and fixed success criterion from one robot demonstration, checks replay and visual agreement, and uses the shared world for skill-code improvement across embodiments.\
  [Paper](https://arxiv.org/abs/2611.31894) · [Project](https://zainzh.github.io/RESET/) · [Repository](https://github.com/ZainZh/RESET)\
  *Scope and release note: Rebuilt worlds, frozen programs, scorers, and test layouts are available; the construction and self-improvement pipeline, raw demonstrations, and real-robot stack are omitted. Replay checks do not identify all physical parameters.*

- **[2026-11-24] Playfulness as Feedback for Agentic Game Development** — `Construction` · **Play2Evolve**\
  Builds playable game programs, runs agent-authored playtests, and revises gameplay and generated visual assets through repeated diagnosis and evaluation while code retains input, collision, progression, and outcome state.\
  [Paper](https://arxiv.org/abs/2611.33457) · [Project](https://showlab.github.io/Play2Evolve/) · [Source preparation snapshot](https://github.com/showlab/Play2Evolve)\
  *Scope and release note: Godot and browser pipeline source is public, but the repository retains unfinished release checks and reports no live end-to-end validation of the extracted package. External benchmarks, model access, and a compatible H3 service are required.*

- **[2026-11-24] Support2Sim: Visually Faithful Real2Sim with Stable Object Supports** — `Construction`\
  Reconstructs collision-bearing scenes from a single image, infers object-support relationships, and refines poses through physics rollouts to produce stable environments for simulated robot interaction.\
  [Paper](https://arxiv.org/abs/2611.32727) · [Project](https://support2sim.github.io/)\
  *Scope and release note: This configures scenes under supplied contact dynamics rather than synthesizing transition laws. Robot-policy experiments further adjust scene placement and physical parameters; implementation code is marked coming soon.*

- **[2026-11-23] RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments** — `Construction`\
  Converts manipulation videos into Isaac Sim scene programs, reference controllers, and state verifiers, then uses independent fidelity, replay, and failure-case audits to repair and package resettable robot environments.\
  [Paper](https://arxiv.org/abs/2611.31002) · [Project](https://lab.einsia.ai/robo-universe/) · [Repository](https://github.com/Einsia/RoboUniverse-10K) · [Environment packages](https://huggingface.co/datasets/Einsia/RoboUniverse-10K)\
  *Scope and release note: Evaluation source and task packages are available; execution requires Isaac Sim, an RTX-capable GPU, containers, and external assets. The physics engine is supplied, and the released evaluator does not establish release of the complete construction pipeline.*

- **[2026-11-23] 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets** — `Construction`\
  Generates articulated skeleton configurations and timed motion programs, then executes skinning, kinematic constraints, and geometric corrections to animate varied asset morphologies; DivDynBench evaluates rigs and instructed motion.\
  [Paper](https://arxiv.org/abs/2611.30013) · [Repository](https://github.com/OpenDCAI/GameFactory-3A) · [Method guide](https://github.com/OpenDCAI/GameFactory-3A/blob/main/docs/GameFactory3A-Motion/README.md) · [Benchmark assets](https://huggingface.co/datasets/zbhpku/DivDynBench)\
  *Scope and release note: Executor source, example configurations, meshes, rigs, and task specifications are available. This constructs articulated motion rather than learning physical laws; the dataset does not bundle the complete judging and aggregation protocol.*

- **[2026-11-23] Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation** — `Construction`\
  Builds editable objects and scenes from visual observations, varies them into task-compatible digital cousins, and checks their interactions before coordinating simulated policy development. Blender programs define geometry and articulation; physical parameters are refined using rollout evidence.\
  [Paper](https://arxiv.org/abs/2611.31098) · [Project](https://real2worlds2real.github.io/) · [Repository](https://github.com/real2worlds2real/real2worlds2real)\
  *Scope and release note: PhysX and Newton supply the solvers. Reconstruction, policy, and integration source is available, but task-specific backends and real-robot workers are not all bundled; simulator dependencies and model access are external. No deployment or real-world transfer was reproduced.*

- **[2026-11-23] GameCrafter: An Agentic Framework for Multi-Gameplay Game World Generation** — `Construction`\
  Coordinates asset and gameplay production through a shared specification and dependency graph, assembling exploration and combat in one Unreal runtime. Visual review and playtests guide localized repairs, while the same world yields synchronized observation buffers.\
  [Paper](https://arxiv.org/abs/2612.31544) · [Project](https://teawhite.cn/GameCrafter/)\
  *Scope and release note: The arXiv v1 history and citation metadata report November 23 despite the 2612 identifier. The project provides demonstrations; its Code, Checkpoints, and Dataset buttons return to the project page rather than verified releases.*

- **[2026-11-22] GameAnything: From Any Inspirations to Playable Game Worlds** — `Construction`\
  Adapts multimodal references into executable game modifications, using independent playtesting, recorded development state, and reusable lessons to revise mechanics and events while checking preservation of existing behavior.\
  [Paper](https://arxiv.org/abs/2611.29238) · [Project](https://huggingface.co/spaces/GameAnything/GameAnything) · [Repository](https://github.com/AetherLabsAI/GameAnything) · [Benchmark repository](https://github.com/AetherLabsAI/GameAnything-Bench)\
  *Release note: Toolkit and evaluation source are available; full evaluation requires game environments, external model services, and reference media. The commercial track requires separately obtained game copies.*

- **[2026-11-21] ViTrust: Learning 3D Observation Trust for Deformable Physical World Models** — `Construction`\
  Learns observation weights from visual and contact histories while fitting spring stiffness and collision parameters, then freezes the fitted simulator to predict deformable-object responses under subsequent controls.\
  [Paper](https://arxiv.org/abs/2611.28815)\
  *Scope and release note: The spring graph, masses, controller links, and force-law family are supplied; the method calibrates an executable physical twin rather than synthesizing new dynamics code. No official implementation destination was verified.*

- **[2026-11-20] From Manufacturing Event Logs to Simulation: Enabling SMEs with Agentic AI for SimPy Simulation Generation** — `Construction` · **GenAI4SimPy**\
  Extracts resource topology, routing, and timing distributions from manufacturing logs, then generates and repairs SimPy process models through specialized agents and human validation gates.\
  [Paper](https://arxiv.org/abs/2611.27483) · [Repository](https://github.com/RaikoPipe/genai4simpy)\
  *Scope note: The reported models retain routing and observation-window errors; accurate activity parameters do not establish system-level behavioral fidelity.*

- **[2026-11-19] ChatAtom: A Multi-Agent LLM System for Molecular Dynamics Simulation and Visualization** — `Construction`\
  Converts approved material-study plans into reviewed LAMMPS input programs and OVITO visualization scripts, executing simulations with selected OpenKIM potentials and retaining feedback for subsequent runs.\
  [Paper](https://arxiv.org/abs/2611.26782) · [Repository](https://github.com/mirage-scidac/chatatom)\
  *Scope note: The generated programs configure a supplied molecular-dynamics engine and potential library; they do not discover new interatomic laws.*

- **[2026-11-19] PlayCraft: Designing Engaging Games from Agent Play Experience** — `Construction`\
  Revises executable game mechanics from a visual player agent’s episode reports, then tests the changed game through builds and play, using improvement across repeated attempts as a proxy for mastery.\
  [Paper](https://arxiv.org/abs/2611.26624) · [Project](https://playcraft.cheng.website) · [Repository](https://github.com/xt4d/PlayCraft)\
  *Scope and release note: The release includes construction and play-loop source; model access and Chromium are required. Agent learning curves do not establish human engagement.*

- **[2026-11-19] OceanCoder: A Verification-Guided Large Language Model for Automated Simulation Modelling in Ocean Engineering** — `Construction`\
  Trains a model to write OrcaFlex programs for offshore structures, loads, and analyses, using checks on saved models, completed solves, and physical responses to supply graded training rewards.\
  [Paper](https://arxiv.org/abs/2611.26333)\
  *Scope and release note: The engine supplies physical laws, and evaluation allows one generation attempt without simulator-feedback repair. Weights and benchmark specifications are promised upon publication; no implementation destination was verified.*

- **[2026-11-19] MorphTwin: Enriching Deformable Material Responses from Videos for Morphable and Interactive Physical Twins** — `Construction`\
  Reconstructs deformable objects as explicit spring graphs with additional internal nodes, fitting motion and calibrating separate volume and shape responses before executing material edits and new interactions.\
  [Paper](https://arxiv.org/abs/2611.25963)\
  *Scope and release note: Constructs and calibrates an executable physical representation under supplied spring laws; it does not synthesize general-purpose dynamics code. No official implementation destination was verified.*

- **[2026-11-19] PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds** — `Construction`\
  Predicts an object-specific linear deformation space from static geometry, then evolves its coordinates with supplied Lagrangian mechanics and applied forces using precomputed operators instead of repeated neural prediction.\
  [Paper](https://arxiv.org/abs/2611.25500)\
  *Scope and release note: The learned representation feeds an explicit physics integrator; topology changes and untrained material behaviors remain outside its scope. No official implementation destination was verified.*

- **[2026-11-19] SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video** — `Construction`\
  Coordinates agents that write parameterized Blender scene programs from video measurements, fitting object motion and retaining revisions through scene checks and independent render comparisons.\
  [Paper](https://arxiv.org/abs/2611.25340)\
  *Scope and release note: Its executable animation replays fitted motion from new cameras; it does not discover interaction laws. The harness and scene release is announced, without a verified implementation destination.*

- **[2026-11-19] Coda-DaVinci: Reimagining Video Generation with Code2Video** — `Construction`\
  Selects between direct video generation and executable Blender proxies, adapts object detail and physical simulation to the task, and preserves scene assets while visual feedback guides program and rendering revisions.\
  [Paper](https://arxiv.org/abs/2611.26595) · [Project](https://coda-davinci.github.io/) · [Announcement repository](https://github.com/FrankYang-17/Coda)\
  *Scope and release note: The shared Coda repository provides this paper’s overview and media; Coda-DaVinci implementation is marked coming soon. Its separate CodeCap-Bench directory is not the method release.*

- **[2026-11-18] VOL-Agent: Programming Your Film via Video Orchestration Language Agentic System** — `Construction`\
  Builds reusable Blender scene, motion, and camera programs within a compiled film-production workflow, renders them as video-generation conditions, and carries final proxy states into subsequent shots.\
  [Paper](https://arxiv.org/abs/2611.23950)\
  *Scope note: Inclusion concerns the evaluated Blender workflow; general shot orchestration and textual memory alone do not establish executable world dynamics. No official implementation destination was verified.*

- **[2026-11-18] GTA: Generative Tower of Agents for Scalable Holonic Scene Generation** — `Construction`\
  Recursively constructs and assembles Blender scenes through parallel agents with shared hierarchical interfaces, then integrates scene-guided animated humans, garment simulation, and contact adjustments.\
  [Paper](https://arxiv.org/abs/2611.23727) · [Project](https://zt-zeng-tao.github.io/GTA/)\
  *Scope and release note: Dynamics come from a separate motion-generation and simulation stage, not discovered transition rules. The project provides demonstrations; an implementation release was not verified.*

- **[2026-11-17] Reliability by Architecture: Agentic Workflows for Validated Multi-Physics Simulation from Natural Language** — `Construction`\
  Constructs and repairs executable GEOS simulation setups by combining language-model interpretation with deterministic mesh, material, and control configuration, checking physical consistency separately from agreement with the requested experiment.\
  [Paper](https://arxiv.org/abs/2611.23473)\
  *Scope note: GEOS supplies the governing equations; experts supply construction rules and acceptance checks for the tested configurations. No official harness implementation destination was verified.*

- **[2026-11-17] RFW-S: Everyday Deformable Objects with Independent Simulation Verification** — `Construction`\
  Builds deformable assets with structure-specific geometry and physical settings, calibrates effective solver parameters with language-model assistance, and screens frozen configurations on interactions distinct from calibration.\
  [Paper](https://arxiv.org/abs/2611.23056) · [Project](https://sjijs.github.io/RFW-S_website/)\
  *Release and scope note: Public asset and implementation links remain pending. Acceptance is configuration-specific; the deformation-derived integrity score is not a fracture simulation or a quantitative real-world transfer guarantee.*

- **[2026-11-17] MAVE: Reconstructing Editable 3D Blockouts from Film Shots** — `Construction`\
  Recovers cameras and human motion from film shots, then executes Blender edits to build an environment consistent with depth, support, and occlusion evidence. Editable animated blockouts support camera and character-path changes and provide controls for video generation.\
  [Paper](https://arxiv.org/abs/2611.22464) · [Project](https://yfchang-cv.github.io/MAVE/) · [Repository](https://github.com/yfChang-cv/MAVE) · [Benchmark annotations](https://huggingface.co/datasets/yfChang/MAVE)\
  *Scope and release note: Reconstruction fixes recovered camera and pose tracks while refining geometry and per-track scale; it does not learn interaction dynamics. Pipeline and evaluation source plus benchmark annotations are available. Film media is gated, and full execution requires Blender, perception models, and model services.*

- **[2026-11-16] EmbedGym: Letting Coding Agents Develop and Debug Embedded Firmware Without Physical Hardware** — `Construction`\
  Synthesizes and tests executable peripheral state machines from datasheets and driver examples, couples them to MCU emulators and circuit/network models, and builds timed interaction tasks for firmware agents.\
  [Paper](https://arxiv.org/abs/2611.21845) · [Project and benchmark explorer](https://embedgym.github.io/)\
  *Scope and release note: Included for generated external-device behavior beyond instruction emulation. The website exposes task data and selected browser demonstrations; a complete simulator source release was not verified.*

- **[2026-11-16] GranularGPT: Natural-Language-Driven End-to-End Discrete Element Method Simulations** — `Construction`\
  Translates granular-simulation requests into validated schemas for geometry, materials, contacts, and boundary conditions, then deterministically generates and executes LIGGGHTS cases with bounded repairs and persistent outputs.\
  [Paper](https://arxiv.org/abs/2611.20551)\
  *Scope note: The supplied solver and supported contact laws determine dynamics; the method constructs simulation cases rather than discovering new physical laws.*

- **[2026-11-13] TelePhysica: Agentic Reconstruction of Physically Interactive Scenes** — `Construction`\
  Reconstructs procedural meshes and declarative physical models from one photograph, repairs them through silhouette and gravitational-equilibrium checks, and executes force interventions in a supplied solver to condition video generation.\
  [Paper](https://arxiv.org/abs/2611.18078) · [Project](https://interactive4d.vercel.app/)\
  *Scope and release note: The project page provides demonstrations, but its linked repository returned HTTP 404 on November 17, 2026; a runnable implementation was not verified.*

- **[2026-11-12] BWM-Forge: Agentic World Programming for Embodied Intelligence** — `Construction`\
  Builds editable Blender scene, robot-motion, and camera programs from multimodal task inputs, revising them through review and reusable experience before sending proxy videos to an appearance generator.\
  [Paper](https://arxiv.org/abs/2611.16221) · [Project](https://bwm-forge.github.io/) · [Repository](https://github.com/Lcixs/BWM-Forge)\
  *Release and scope note: Pipeline and local interface source are available; the documented Windows-oriented setup requires Blender, robot assets, and external model services. This constructs controlled robot videos rather than discovering general transition laws.*

- **[2026-11-09] HolidayFactory 1.0: Simulating, Generating, and Evaluating Industrial Robot Tasks** — `Construction`\
  Generates simulation assets, scene variants, and typed workplace process logic, then compiles human-confirmed evaluation specifications into executable checks; introduces persistent-job evaluation in 24/7-Bench.\
  [Paper](https://arxiv.org/abs/2611.11789)\
  *Scope and release note: The paper does not yet establish end-to-end generation of all seven benchmark worlds or policy comparisons over persistent runs; no official implementation destination was verified.*

- **[2026-11-09] MechFoundry: An agentic loop that poses and performs engineering analyses and optimization of real-world objects** — `Construction`\
  Builds physical analysis cases from object descriptions using generated boundary-selection programs, part materials, and loads, then executes a supplied differentiable finite-element solver and uses its sensitivities for shape or topology optimization.\
  [Paper](https://arxiv.org/abs/2611.14571) · [Repository](https://github.com/LuoXueling/MechFoundry)\
  *Scope and release note: This constructs nonlinear elastostatic models, not learned temporal dynamics. Source and setup instructions are available; the workflow requires a configured GPU solver stack, external models, and model services.*

- **[2026-11-09] PneuGen: Task-Driven Agentic Co-Design of Soft Pneumatic Robots** — `Construction`\
  Generates soft-robot design programs specifying components, geometry, arrangement, and actuation, compiles them into finite-element scenes, and uses simulated diagnostics plus fitted module responses to revise the designs.\
  [Paper](https://arxiv.org/abs/2611.13344)

- **[2026-11-08] SoftPAT3D: Physics-Augmented Text-to-3D Scene Generation with Deformables** — `Construction`\
  Constructs deformable rest shapes, materials, collision supports, and initial placements from text, then uses unified contact simulation and placement or material optimization to produce editable scenes that support robot manipulation.\
  [Paper](https://arxiv.org/abs/2611.11087)

- **[2026-11-07] Agentic discrete-event simulation for manufacturing system design: an open 3D simulator, a benchmark and an industrial case** — `Construction` · **SimuLean**\
  Lets agents assemble manufacturing processes through domain commands over a shared discrete-event engine, executing the resulting models in Unity or headlessly and checking their outputs against independent references; the engine supplies the simulation semantics.\
  [Paper](https://arxiv.org/abs/2611.10602) · [Repository](https://github.com/simulean/SimuLean)

- **[2026-10-29] DyCraft: An Agentic System for Long-Horizon 4D Scene Generation** — `Construction`\
  Builds editable Blender worlds through verified 3D storyboards, then authors local motions between key states using kinematics and simulation, checking physical constraints across long animations.\
  [Paper](https://arxiv.org/abs/2610.40754) · [Project](https://dy-craft.github.io/) · [Repository](https://github.com/jefftan969/dycraft) · [Films and assets](https://huggingface.co/datasets/jefftan969/dycraft-films)\
  *Release note: Source, installation documentation, and benchmark films are available as of November 11, 2026; generation requires Blender, external assets, and an authenticated coding-agent backend. The pipeline was not run during curation.*

- **[2026-10-29] RFW-A: Agentic Procedural Generation of 400K Articulated Assets over 500 Categories** — `Construction`\
  Builds reusable category-level programs from articulated assets, validates sampled configurations and motion states, and executes the generators to produce simulation-ready variants with explicit joints and physical attributes.\
  [Paper](https://arxiv.org/abs/2610.40333) · [Project](https://brain-labbb.github.io/RFW_A_web/)

- **[2026-10-29] Gym-Anything for Robotics: Scaling physical simulations with digital agents** — `Construction`\
  Builds robot environments with task-specific physical mechanisms and state-based verifiers, iterating through independent audits of simulated behavior, evidence, infrastructure, and exploitable actions; introduces RoboWorld.\
  [Paper](https://arxiv.org/abs/2610.40565) · [Project](https://gym-anything.github.io/robotics) · [Repository](https://github.com/gym-anything/robotics)\
  *Scope and release note: Construction, evaluation, and environment source are available; camera rendering requires a separate Isaac Sim installation and a compatible NVIDIA GPU. No simulation was run for this check.*

- **[2026-10-28] Cinematize from Unreal: Agentic Choreography for Controllable World Simulation** — `Construction` · **CineU**\
  Writes and verifies Unreal Engine operations over persistent scene and timeline state, coordinating asset placement, entity motion, and camera choreography with localized repair of failed edits.\
  [Paper](https://arxiv.org/abs/2610.38468)

- **[2026-10-26] SceneAgent: An Agentic Pipeline from 3D and 4D Captures to Simulation Environments** — `Construction`\
  Coordinates reconstruction tools and simulator inspection to turn captures or dynamic videos into interactive scenes, adding articulation, approximate physical properties, scene variants, and scripted demonstrations.\
  [Paper](https://arxiv.org/abs/2610.34745)

- **[2026-10-23] SceneBloom: Agentic Indoor Environment Generation with Realistic and Diverse Layouts for Embodied Learning** — `Construction`\
  Samples visual proposals for functional room zones, compiles their object relations into fitted 3D layouts, and evaluates the resulting environments through physical settling and robot-navigation training.\
  [Paper](https://arxiv.org/abs/2610.32978) · [Project](https://tinaliu0123.github.io/scenebloom/) · [Repository](https://github.com/Tinaliu0123/scenebloom)\
  *Scope and release note: This constructs environments under supplied physics rather than learning transition laws. Generation and Habitat-export source are available; the released Habitat export is a combined scene mesh, distinct from the paper’s object-level stability evaluation.*

- **[2026-10-22] WorldMirror: Agentic Real-to-Sim Generation of Interactive Worlds from In-the-Wild Robot Demonstrations** — `Construction`  
  Reconstructs robot demonstrations as executable world programs, combining camera-anchored scene decomposition, specialist reconstruction tools, and verification-guided repair to support physical interaction and trajectory replay.  
  [Paper](https://arxiv.org/abs/2610.31834) · [Project](https://worldmirror-page.github.io/)

- **[2026-10-21] Template-Guided General-Purpose Agent for Closed-Loop TCAD Device Optimization** — `Construction`\
  Uses executable semiconductor-device templates to guide a coding agent that edits geometry and simulation parameters, runs Sentaurus, repairs failures, and revises device designs from electrical-response feedback.\
  [Paper](https://arxiv.org/abs/2612.25247)\
  *Scope and release note: Sentaurus supplies the physics and templates bound the design space; the method does not learn new device laws. No paper-specific implementation release was verified. The abstract and v1 history report October 21, 2026 despite the December identifier.*

- **[2026-10-20] NeoWorld-3: From Pixels to Code-Defined Physical Worlds** — `Construction`  
  Reconstructs objects and scenes as tunable geometry programs, combining agentic code revision, differentiable parameter fitting, and articulation checks to prepare interactive digital twins.  
  [Paper](https://arxiv.org/abs/2610.27690) · [Project](https://neoworldproject.github.io/Studio/) · [Announcement repository](https://github.com/NeoWorldProject/NeoWorldStudio)  
  *Release note: the Studio repository currently contains documentation, not implementation source or an installable application.*

- **[2026-10-20] WorldStream: Streaming Interactive 3D Worlds with Hierarchical Planning and Persistent State** — `Construction`  
  Compiles hierarchical semantic plans into streamed terrain and entities using deterministic local code, retaining identities, edits, and boundary commitments in a persistent record for interaction and revisits.  
  [Paper](https://arxiv.org/abs/2610.28827) · [Project](https://krennic999.github.io/WorldStream/)  
  *Release note: the author-linked repository presents demonstrations and marks code as coming soon.*

- **[2026-10-20] SceneRig: An Agentic System for Simulation-Ready 3D Scene Reconstruction from Single Images** — `Construction`\
  Reconstructs object geometry and support relations from an image, edits persistent Blender scene code, and accepts pose refinements only after geometric alignment and physics-settling checks.\
  [Paper](https://arxiv.org/abs/2610.28585) · [Project](https://red-fairy.github.io/SceneRig/) · [Repository](https://github.com/Red-Fairy/SceneRig)\
  *Scope and release note: Robot-policy evaluation uses a supplied simulator rather than learned transition laws. Construction source is available; execution requires external models, agent access, Blender, and Isaac Sim, and the documented local smoke-test images are not bundled.*

- **[2026-10-17] SpriteStage: Long Horizon Animation Generation via Progressive Scene Programming and Replay** — `Construction`\
  Builds animations by executing scene programs from retained spatial and narrative checkpoints, repairing actions using runtime and visual feedback, and transferring accepted motion and timing into engine assets for replay.\
  [Paper](https://arxiv.org/abs/2610.24869)\
  *Scope and release note: The draft uses Python/Pillow and explicit geometry, attachments, and event timing. Final output replays an accepted performance rather than supporting arbitrary new interactions; no official implementation destination was verified.*

- **[2026-10-16] Self-Building Labs** — `Construction`\
  Builds laboratory digital twins by generating equipment geometry, joints, and simulated device interfaces, then refines scene poses from robot observations and uses the twin for motion planning.\
  [Paper](https://arxiv.org/abs/2610.23826) · [Project](https://self-building-labs.github.io/)\
  *Scope and release note: Inclusion concerns executable twin construction alongside the broader laboratory automation system. The project provides demonstrations; no complete system implementation destination was verified. October 30 and November 13 are revisions.*

- **[2026-10-13] Physical-Field-Bridged Material Parameter Inference from Multi-View Deformation Videos** — `Construction`\
  Predicts contact, motion, and stress evidence from deformation videos, uses that evidence to infer a constitutive family and material parameters, and replays the resulting objects in an MPM simulator.\
  [Paper](https://arxiv.org/abs/2610.17591) · [Dataset](https://huggingface.co/datasets/HandsomeHusky/DeformFieldBench)\
  *Scope and release note: Recovers one effective parameter set per object under supplied constitutive laws. Replay agreement does not establish true material recovery. The dataset archive is listed, but its contents were not downloaded; the paper-linked code destination was unavailable.*

- **[2026-10-13] RoboSimStudio: An Interactive Toolkit for Human and Agent Rapid Real2Sim of Robot Manipulation Tasks** — `Construction` · **RSS**  
  Provides editable solver, contact-model, and physical-parameter interfaces for humans and coding agents to iteratively reconstruct robot tasks using visual, force, and simulation feedback within existing physics engines.  
  [Paper](https://arxiv.org/abs/2610.18835) · [Project](https://robosimstudio.github.io/) · [Repository](https://github.com/robosimstudio/robosimstudio)

- **[2026-10-13] Code2Worlds-2: Physically Plausible Agent Harness for Embodied World Simulation** — `Construction`  
  Compiles generated scenes into MuJoCo worlds with collision geometry and physical attributes, then refines rigid and articulated behavior using simulator feedback; introduces SimCode4D state-based evaluation.  
  [Paper](https://arxiv.org/abs/2610.17651) · [Project](https://aigeeksgroup.github.io/Code2Worlds-2/) · [Repository](https://github.com/AIGeeksGroup/Code2Worlds-2) · [Dataset](https://huggingface.co/datasets/AIGeeksGroup/SimCode4D)  
  *Release note: the repository includes the DEV15 runtime packages; its 225/225 reference-package check is not a success rate for method-generated worlds.*

- **[2026-10-13] CityCode: Building Agent-Operable 3D Cities from Sparse Aerial Observations** — `Construction`\
  Converts sparse aerial observations into entity-linked city geometry and road graphs, executes dependency-aware edits with geometric checks, and preserves versioned snapshots for queries and restoration.\
  [Paper](https://arxiv.org/abs/2610.18342)\
  *Scope and release note: The executable component manages city edits, routing, and spatial queries; it does not learn physical dynamics. No official implementation destination was verified; November 27 is v2.*

- **[2026-10-12] Game-Creation-Agents: Autonomous Game Production** — `Construction`\
  Compiles game designs into Phaser runtime scaffolds, interaction contracts, and tests, coordinating scene and asset creation before checking mechanics through browser interaction and revising failed artifacts.\
  [Paper](https://arxiv.org/abs/2610.16776) · [Repository](https://github.com/Tencent/Game-Creation-Agents)

- **[2026-10-11] Inverse Garment Design with Visual Agents** — `Construction` · **DressAgent**\
  Recovers layered sewing-pattern programs from an image, then alternates pattern edits, cloth simulation, and visual or geometric critique while retaining checkpoints for rollback.\
  [Paper](https://arxiv.org/abs/2610.15582) · [Project](https://nxjiang-jnx.github.io/dress-agent)\
  *Scope and release note: A supplied Warp-based cloth solver executes stitching, draping, and layer contacts. The project provides demonstrations; no method implementation destination was verified.*

- **[2026-10-11] From Description to Interactive VR Scene: An LLM Agent for Authoring Immersive Experiences** — `Construction`\
  Authors Unity scenes through a Python agent and visual feedback, compiling object affordances and sequential story beats into explicit trigger-response maps. The runtime applies user actions to animations and state transitions without further language-model calls. Uses the reported October 11 first-submission date despite its December arXiv identifier.\
  [Paper](https://arxiv.org/abs/2612.23044)

- **[2026-10-09] VETR: Execution-Grounded Self-Improving Agent for Symbolic Graphics Reasoning** — `Construction`  
  Refines Blender scene-editing programs using captured writes, state, and resource bindings, checking realized changes and preservation of captured properties before visual verification; it does not learn physical transition dynamics.  
  [Paper](https://arxiv.org/abs/2610.13098)

- **[2026-10-09] Deep Monkey Studio: An AI-Native Platform for Programmable 3D Worlds** — `Construction`\
  Connects programmable scene objects, agent-operated editing tools, and simulation sessions through shared scene and execution contracts, with reset, step, observation, and snapshot operations over a headless physics runtime.\
  [Paper](https://arxiv.org/abs/2612.25151) · [Repository](https://github.com/fatasia/DeepMonkey-Studio)\
  *Scope and release note: A platform using supplied physics, not learned dynamics. Engine/application source and deployment guides are available; supported runtime profiles and external dependencies constrain capabilities. The explicit arXiv v1 date is October 9 despite the December identifier.*

- **[2026-10-08] USDCraft: Geometrically Grounded Programmatic Modeling of Articulated 3D Assets for Simulation** — `Construction`  
  Writes and revises executable asset programs from partial geometric evidence, producing articulated USD assets with explicit physical properties for simulation.  
  [Paper](https://arxiv.org/abs/2610.11322) · [Project](https://xingyoujun.github.io/usdcraft/)

- **[2026-10-08] GATOR: Generative and Agentic 3D Object Reconstruction From Casual Images** — `Construction`\
  Generates scene-aligned object assets from casual images, revises their geometry and textures with an agentic edit-render loop, and evaluates reconstructed scene objects through rigid-body settling.\
  [Paper](https://arxiv.org/abs/2610.11215) · [Organization project page](https://research.nvidia.com/labs/lpr/gator/)\
  *Scope and release note: Included for its explicit PyBullet stability experiment, beyond static reconstruction. Masses, collision approximations, and physics settings are supplied; code is marked coming soon.*

- **[2026-10-07] LLM-Assisted Generation of Transparent, Open-Source Multiphysics Models of Electrochemical Devices** — `Construction`\
  Turns researcher-specified transport, reaction, and charge-balance equations into staged Julia solvers for an electrochemical reactor, using physical checks and reference-model comparisons to audit generated implementations.\
  [Paper](https://arxiv.org/abs/2610.10320) · [Repository](https://github.com/Sebobbit/CO2R-Bulk-Scale-Model)\
  *Scope and release note: The demonstrated model is one-dimensional, steady-state, and isothermal; it constructs coupled physical mechanisms rather than learning temporal dynamics. Some released plotting scripts require an omitted helper.*

- **[2026-10-04] Code2Games: Enabling Coding Agents for Gaming World Generation** — `Construction`\
  Grounds gameplay objectives and interactive entities in a shared Blender scene representation, then reconstructs Unreal Engine projects using compilation, execution, and playtesting feedback; introduces GameCode4D.\
  [Paper](https://arxiv.org/abs/2610.05033) · [Project](https://aigeeksgroup.github.io/Code2Games/) · [Repository](https://github.com/AIGeeksGroup/Code2Games) · [Benchmark assets](https://huggingface.co/datasets/AIGeeksGroup/GameCode4D)\
  *Release note: The inspected source implements Blender-world staging, motion, and video generation. A complete released Unreal reconstruction pipeline was not verified as of November 24, 2026.*

- **[2026-10-04] ArticuTable: Generating Instance-Level Interactive Rigid-Articulated 3D Tabletop Scenes from a Single Image** — `Construction`\
  Recovers object parts, joint axes, and motion limits from image-generated meshes, exports articulated URDF assets, and aligns them into tabletop scenes for physical interaction.\
  [Paper](https://arxiv.org/abs/2610.05249) · [Project](https://johnnyboy1013.github.io/articutable-project/) · [Repository](https://github.com/bryceyin13/articutable-code)\
  *Scope and release note: Construction and articulation source are available; external perception/generation models, model services, Blender, and simulation tools are required. Joint fitting configures supplied physics rather than discovering physical laws.*

- **[2026-10-03] EnvDreamer: Large-Scale Multimodal-to-Environment Generation for Embodied AI** — `Construction`  
  Compiles language- and image-conditioned scene plans and task specifications into executable Unreal Engine environments, iteratively checking playability, physical consistency, and task completion.  
  [Paper](https://arxiv.org/abs/2610.04301)

- **[2026-10-02] I2CD: Direct Image-to-Convex Decomposition for Simulation-Ready Collision Geometry** — `Construction`\
  Adapts a frozen image-to-3D model to output convex collision parts directly, assembles them into simulator scenes, and tests their use in physical rollouts and clutter-aware robot motion planning.\
  [Paper](https://arxiv.org/abs/2610.03453)\
  *Scope and release note: Included for collision-model construction and demonstrated simulator use, not static visual geometry alone. Physics and planning algorithms are supplied; no official implementation destination was verified.*

- **[2026-10-02] RoboChemGym: A Protocol-Driven Generative Simulation Framework for Long-Horizon Chemical Manipulation** — `Construction`\
  Instantiates laboratory scenes and executable manipulation sequences from protocols, refining asset placement and controller parameters through simulation feedback to generate demonstrations; physical laws and action primitives come from existing components.\
  [Paper](https://arxiv.org/abs/2610.02708)

- **[2026-10-01] TouchTherm: Building Multimodal Digital Twins of Objects for Tactile and Thermal Rendering** — `Construction`\
  Combines scanned collision geometry, contact-scale tactile surface fields, and fitted thermal coefficients into object twins that render touch and advance surface temperatures during simulated interaction.\
  [Paper](https://arxiv.org/abs/2610.01943) · [Paper-linked project](https://anonymous-research1.github.io/)\
  *Scope and release note: The thermal fitting network is discarded for runtime numerical integration. The project is anonymous but linked by the paper; demonstrations are available without a verified implementation release.*

- **[2026-10-01] LiteReality-Agent: An Agentic System for Interactable 3D Indoor Scene Reconstruction** — `Construction`\
  Reconstructs rooms from RGB-D scans by revising a persistent Python scene program, generating articulated objects, checking supports and collisions, and exporting bodies, joints, and physical parameters to MuJoCo.\
  [Paper](https://arxiv.org/abs/2610.01863) · [Project](https://litereality.github.io/agent/) · [Repository](https://github.com/LiteReality/LiteReality-Agent/)\
  *Scope and release note: Source includes reconstruction and physical-scene export; execution requires external agent/model services and Blender. Missing object physics falls back to estimated properties, so simulator compatibility does not establish a calibrated physical twin.*

- **[2026-09-29] Real2Gym: Building Gyms from Videos, Bringing Skills to Robots** — `Construction`  
  Reconstructs Blender and MuJoCo environments from human or robot demonstrations, validates interactions and scene variations through native physics, and uses the resulting gyms for feedback-driven manipulation skill development.  
  [Paper](https://arxiv.org/abs/2609.37089) · [Project](https://real2gym.github.io/) · [Real2Sim repository](https://github.com/real2gym/Real2Gym) · [Agent repository](https://github.com/real2gym/R2G_Agent)  
  *Release note: the agent repository provides continuous stage-code execution, not the paper's persistent experience library; scene assets and external perception/model services are required.*

- **[2026-09-29] Text2Sim: Agentic Physics-Based Simulation Generation with Distilled Expertise** — `Construction`\
  Converts text into editable Genesis simulation programs through specialized writers and a critic, using distilled simulation guidance and execution evidence to repair assets, dynamics, and controls.\
  [Paper](https://arxiv.org/abs/2609.36593)

- **[2026-09-28] VideoPhysEdit: Physical Counterfactual Video Editing via Rigid-Body Physical Scene Reconstruction** — `Construction`\
  Fits an executable PyBullet scene to observed rigid-body motion, applies object or physical-parameter interventions, and uses the simulated consequences to guide video editing; introduces PCVE-RigidBench and retains the engine's supplied dynamics.\
  [Paper](https://arxiv.org/abs/2609.35134) · [Project](https://videophysedit.github.io/) · [Announcement repository](https://github.com/Hammour-steak/VideoPhysEdit) · [Benchmark code](https://github.com/Hammour-steak/PCVE-RigidBench) · [Benchmark data](https://huggingface.co/datasets/ccmoony/PCVE-RigidBench)\
  *Release note: The method implementation remains marked coming soon as of November 12, 2026; benchmark construction/evaluation source and data are available separately.*

- **[2026-09-28] CoDimRecon: Agentic Reconstruction of Sim-Ready 3D Scenes with Deformable Curves, Surfaces, and Volumes** — `Construction`\
  Constructs editable rigid, articulated, and deformable scenes, initializes geometry-specific simulation models, and uses behavioral probes to revise motion, geometry, numerical settings, or material mechanisms.\
  [Paper](https://arxiv.org/abs/2609.36024) · [Project](https://shuzhaoxie.github.io/CoDimRecon/)\
  *Scope and release note: Physical parameters are effective simulation configurations rather than recovered measurements. Project demonstrations are available; no official method implementation destination was verified.*

- **[2026-09-27] WorldAgent: Verification-Guided Agentic Physical World Construction** — `Construction`\
  Expands text into entity contracts, scene relations, and causal event requirements, then constructs and simulates the world while geometry and state checks guide specification repair and re-execution.\
  [Paper](https://arxiv.org/abs/2609.33208)

- **[2026-09-22] Agent-E2MD: Autonomous Translation of Interatomic Potential Equations into Physically Validated Pair Styles for Molecular Dynamics in LAMMPS** — `Construction`\
  Translates supplied interatomic potential equations into LAMMPS force kernels, repairs compilation and execution errors, and checks energies, forces, material properties, and molecular-dynamics rollouts against references.\
  [Paper](https://arxiv.org/abs/2609.26657)\
  *Scope and release note: This implements specified physical mechanisms under a supplied simulation engine rather than discovering new laws. The paper-linked repository returned HTTP 404 on November 30, 2026; no available implementation destination was verified.*

- **[2026-09-21] Fysiverse-3D-SimReady Technical Report: Agentic Physical Simulation for Pragmatic 3D World Reconstruction** — `Construction`\
  Aligns image-generated objects with gravity and the source camera, repairs contact geometry, and turns scene-specific goals into validated physical parameters and initial conditions for simulated rollouts.\
  [Paper](https://arxiv.org/abs/2609.31715) · [Project](https://fysics-ai.github.io/Fysiverse-3D-project-page/) · [Repository](https://github.com/Fysics-AI/Fysiverse-3D-SimReady)\
  *Scope and release note: Reconstruction and simulation-assistance source are available; SAPIEN and Blender supply execution. The runner requires a complete local scene session, while the lightweight viewer package can omit collision inputs; external models and services are required.*

- **[2026-09-19] DiagGen: Agentic Generation of Deformable Assets with Sim-based Diagnostics for Robotic Simulation** — `Construction`\
  Builds part-aware deformable assets with physical parameters, probes selected regions in a simulator, and routes observed response failures back to geometry, material, or mesh generation before exporting the revised asset.\
  [Paper](https://arxiv.org/abs/2609.23103) · [Project](https://diaggen.github.io/)\
  *Release note: The project page is available, but its linked repository returned HTTP 404 on November 16, 2026; an implementation release was not verified.*

- **[2026-09-16] Track, Articulate, Act: Generating Articulation from Casual Human Videos** — `Construction`\
  Recovers object parts, joint axes, and hand motion from monocular interaction video, then builds an articulated model for contact-based replay in MuJoCo.\
  [Paper](https://arxiv.org/abs/2609.19119) · [Project](https://track-articulate-act.github.io/) · [Repository](https://github.com/brains-bots-n-behavior/track-articulate-act)\
  *Scope and release note: Fits kinematics under supplied simulator physics rather than discovering general transition laws. Pipeline source is available; external perception models, checkpoints, and stage-specific setup are required.*

- **[2026-09-10] Recursive Code World Models: Building Complex Worlds through Recursive Scene Programs** — `Construction` · **RCWM**  
  Reconstructs a complex 3D scene from a reference image through recursive scene programs and nested render–compare–edit loops.  
  [Paper](https://arxiv.org/abs/2609.11499)

- **[2026-09-08] RoboCousin: Build Your Own Simulation Playground for Robust Bimanual Robotic Manipulation** — `Construction`\
  Turns object and scene observations into collision-aware assets, grasp annotations, and executable bimanual tasks, then varies compatible objects and layouts to generate related simulation environments.\
  [Paper](https://arxiv.org/abs/2609.08339) · [Repository](https://github.com/Tele-DLife/RoboCousin)\
  *Scope and release note: Builds on RoboTwin and existing physics rather than learning environment laws. Asset preparation, scene/task generation, and rollout source are available; full use requires external assets, models, and simulator dependencies.*

- **[2026-09-07] PhysMAS: Physics-Grounded Multi-Agent Synthesis of Compositional 4D Gaussians** — `Construction`\
  Grounds persistent object-part identities in a Gaussian scene, assigns material profiles and bounded actions, and compiles them into shared-domain MPM simulations screened through execution records.\
  [Paper](https://arxiv.org/abs/2609.07174)\
  *Scope and release note: Geometry, run settings, and constitutive solver families are supplied; this constructs executable physical configurations rather than discovering new laws. No official implementation destination was verified.*

- **[2026-09-04] SceneMosaic: Efficient and Diverse Simulation-Ready Scene Generation via Hybrid Agentic Layout Evolution** — `Construction`\
  Reconstructs object-centric scene layouts, groups objects by support relations, and uses local agent edits plus collision and gravity simulation to produce and combine stable layout variants.\
  [Paper](https://arxiv.org/abs/2609.05594) · [Project](https://rxjfighting.github.io/SceneMosaic/) · [Repository](https://github.com/rxjfighting/SceneMosaic)\
  *Scope and release note: Supplied rigid-body dynamics validate arrangements; this does not learn transition laws. Reconstruction, evolution, and SAPIEN simulation source are available, requiring external models, model-service access, and a compatible GPU environment.*

- **[2026-08-25] NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation** — `Construction`\
  Translates a monocular image into object and scene programs with geometry, articulation, and physical properties, refining them through object-level and assembled-scene simulation feedback.\
  [Paper](https://arxiv.org/abs/2608.24212) · [Project](https://neoworldproject.github.io/neoworld-pro-website/) · [Repository](https://github.com/NeoWorldProject/NeoWorld-Pro)\
  *Scope and release note: Source is available with external Blender, Isaac Sim, model-service, and GPU requirements. The paper covers rigid and articulated scenes under quasi-static physics; October and November revisions are not new papers.*

- **[2026-08-19] Beyond Placement and Articulation: Usage-Driven Code Scenes for Embodied Interaction** — `Construction` · **RoomWright**\
  Generates room and asset programs around intended uses, compiles cross-object dependencies into trigger–condition–effect rules, and executes the resulting state changes in an embodied simulator.\
  [Paper](https://arxiv.org/abs/2608.18840)\
  *Scope and release note: Interaction rules extend placement and articulation under supplied engine physics. No official implementation destination was verified.*

- **[2026-08-18] aDSL: Agentic 3D Creation via Joint Agent-Program Design** — `Construction`\
  Generates Python-embedded scene and asset programs with named part hierarchies, spatial constraints, and explicit joint axes and limits, repairing them through execution and exporting articulated models to URDF.\
  [Paper](https://arxiv.org/abs/2608.17975) · [Project](https://dylanwrh.github.io/aDSL/) · [Repository](https://github.com/sig-pku/aDSL)

- **[2026-08-12] D3D-GEN: Robot-Aware Domain-Grounded Interactive 3D World Generation for Social Robotics** — `Construction`\
  Generates domain-grounded floorplans, object placements, robot-operation regions, and scenario specifications for interactive worlds in Isaac Sim and Gazebo.\
  [Paper](https://arxiv.org/abs/2608.11876)\
  *Scope note: Builds simulator scenes and behavior context using supplied engines; it does not discover transition laws. No official implementation destination was verified on the inspected paper pages.*

- **[2026-08-01] ParticleGen: A Multi-Agent System for Particle Effects Generation** — `Construction`\
  Synthesizes editable particle-emitter modules and parameters, compiles them into Unreal Niagara simulations, and uses rendered feedback with diagnostic rules to revise the procedural effects.\
  [Paper](https://arxiv.org/abs/2608.00629)\
  *Scope and release note: This authors dynamic visual effects in a supplied particle engine; it does not recover general physical laws. No official implementation destination was verified.*

- **[2026-07-23] GS-Agent: Creating 4D Physical Worlds With Generative Simulation** — `Construction`\
  Coordinates specialist agents that write physics-engine code for assets, materials, placement, motion, and rendering, refining interacting rigid, deformable, and fluid worlds through multimodal feedback.\
  [Paper](https://arxiv.org/abs/2607.21522) · [Project](https://umass-embodied-agi.github.io/gs-agent/)

- **[2026-07-17] PhysAgent: Reflective Agentic Physics Control for Physically Plausible Video Generation** — `Construction`\
  Reconstructs scene state and scheduled physics-control programs from images and instructions, repairs them through staged simulation checks, and renders accepted motion as a prior for video generation.\
  [Paper](https://arxiv.org/abs/2607.16355) · [Project](https://iapple233.github.io/PhysAgent) · [Repository](https://github.com/IApple233/PhysAgent)\
  *Scope and release note: Single-case agent and simulation source are available; external reconstruction models, Genesis, video weights, and model-service access are required. Distinct from the June PhysAgent paper below.*

- **[2026-07-08] EmbodiedGen V2: An Agentic, Simulation-Ready 3D World Engine for Embodied AI** — `Construction`\
  Composes task-conditioned scene graphs, physical assets, and interaction affordances into simulator environments, maintaining editable world state through bounded tool calls and geometry and physics checks.\
  [Paper](https://arxiv.org/abs/2607.07459) · [Project](https://horizonrobotics.github.io/EmbodiedGen) · [Repository](https://github.com/HorizonRobotics/EmbodiedGen)\
  *Scope and release note: Generation, editing, export, and parallel-simulation source are available, with external models and simulator dependencies. This constructs worlds under supplied dynamics; July 12 and August 18 are revisions of the July 8 submission.*

- **[2026-07-02] SimWorlds: A Multi-Agent System for Dynamic 3D Scene Creation** — `Construction`\
  Generates editable dynamic Blender scenes through staged planning, coding, and review, using a deterministic scene protocol and runtime inspection to detect motion and mechanism failures; introduces 4DBuildBench.\
  [Paper](https://arxiv.org/abs/2607.01766) · [Project](https://dynsimworlds.github.io/)

- **[2026-06-23] PatternGSL: A Structured Specification Language for Template-Free and Simulation-Ready 3D Garments** — `Construction`\
  Predicts a structured sewing specification with panel geometry and explicit stitch connections from an image, decodes it with deterministic validity checks, and simulates draping and pattern edits under a fixed cloth protocol.\
  [Paper](https://arxiv.org/abs/2606.24564) · [Project](https://lagrangeli.github.io/PatternGSL/) · [Placeholder repository](https://github.com/Lagrangeli/PatternGSL)\
  *Scope and release note: The representation specifies a deformable physical asset rather than learning cloth dynamics. The linked repository contains the project website and a brief implementation README; method code and data-processing scripts remain unverified.*

- **[2026-06-16] MagicSim: A Unified Infrastructure for Executable Embodied Interaction** — `Construction`\
  Constructs executable worlds from declarative content, layout, behavior, and agent-interface specifications, coordinating reset/step state, robot controllers, planning, evaluation, and trajectory recording through a shared simulation runtime.\
  [Paper](https://arxiv.org/abs/2606.17511)\
  *Scope note: The proposed infrastructure supplies physics and execution semantics; it does not discover unknown transition laws. No official implementation destination was verified.*

- **[2026-06-07] PhysAgent: Automating Physics-Based 4D Synthesis via Trajectory-Grounded Multi-Agent Feedback** — `Construction`\
  Selects force-field types and parameters for supplied Gaussian objects and material estimates, executes the resulting MPM configuration, and revises it using trajectory-derived motion feedback.\
  [Paper](https://arxiv.org/abs/2606.08688)\
  *Scope and release note: The agent configures a supplied force library and physics solver; it does not synthesize new constitutive laws. No official implementation destination was verified.*

- **[2026-05-27] VFEAgent: A Multimodal Agent Framework for End-to-End Automated Finite Element Analysis** — `Construction`\
  Extracts geometry, materials, boundary conditions, and loads from diagrams into a structured model, generates Abaqus simulation scripts, and repairs execution failures using solver feedback and stored constraints.\
  [Paper](https://arxiv.org/abs/2605.28978)\
  *Scope and release note: The evaluation concerns structural finite-element analysis under supplied mechanics, not learned interaction dynamics. No official implementation destination was verified.*

- **[2026-05-20] Δynamics: Language-Based Representation for Inferring Rigid-Body Dynamics From Videos** — `Construction`\
  Infers YAML scene configurations from video and motion evidence, converts geometry and materials to MuJoCo models, and initializes poses and velocities for rollout. Sampling and evolutionary search refine reconstruction; edited physical parameters generate new trajectories for video editing.\
  [Paper](https://arxiv.org/abs/2605.20576) · [Project](https://iandrover.github.io/2026_dynamics/)\
  *Scope and release note: Recovers simulator parameters and initial conditions rather than discovering new physical laws. The author page provides demonstrations; no implementation release was verified.*

- **[2026-05-20] SubTGraph: Large-Scale Subterranean Environment Synthesis with Controllable Topological Variability for Robotic Autonomy Validation** — `Construction`\
  Procedurally assembles subterranean worlds from topology constraints and reusable tiles, exports their geometry, and uses the resulting Gazebo environments to test navigation, mapping, and multi-agent planning.\
  [Paper](https://arxiv.org/abs/2605.20917) · [Repository](https://github.com/LTU-RAI/SubTGraph)\
  *Scope and release note: This constructs configurable simulation environments with supplied physics, not learned dynamics. Generator source is available and external tile assets are required; the paper and repository describe different dataset sizes, so no release-size claim is made.*

- **[2026-05-19] SceneCode: Executable World Programs for Editable Indoor Scenes with Articulated Objects** — `Construction`\
  Compiles room layouts and object requests into part-wise Blender programs, repairs them through execution, and exports articulated simulation assets linked by a persistent scene-state registry.\
  [Paper](https://arxiv.org/abs/2605.19587) · [Project](https://scene-code.github.io/) · [Repository](https://github.com/wangpuyi/SceneCode)

- **[2026-05-14] ChronoAgentic: A Code-based Multi-Agent World Simulator for Physically Grounded Simulation Construction** — `Construction`\
  Turns user-reviewed plans into PyChrono programs specifying bodies, constraints, controllers, and sensors, then repairs them using rendered rollouts and trajectory-based physics checks within the supplied engine.\
  [Paper](https://arxiv.org/abs/2605.14398) · [Project](https://uwsbel.github.io/chrono-agentic-website/)

- **[2026-05-14] SR-Platform: An Agentic Pipeline for Natural Language-Driven Robot Simulation Environment Synthesis** — `Construction`\
  Combines language-guided scene planning, generated CAD assets, and layout checks with deterministic MJCF assembly and robot-model integration to produce editable MuJoCo workspaces.\
  [Paper](https://arxiv.org/abs/2605.14700)\
  *Scope and release note: The supplied engine owns dynamics; complete tasks, rewards, and demonstrations are not generated. Reported end-to-end latency is estimated from telemetry, and no official implementation destination was verified.*

- **[2026-05-10] SimWorld Studio: Automatic Environment Generation with Evolving Coding Agent for Embodied Agent Learning** — `Construction`\
  Uses an evolving coding agent to create and repair Unreal environments through compilation, physics, and visual feedback, exporting Gym-style tasks and adapting the generated curriculum to learner performance.\
  [Paper](https://arxiv.org/abs/2605.09423)

- **[2026-04-07] CoEnv: Code-Driven Exploration in Real-to-Sim Digital Twins for Multi-Arm Manipulation** — `Construction`\
  Rebuilds observed workcells as queryable physics simulations with collision geometry and aligned cameras, then uses those twins to test and revise complete multi-arm control programs before deployment.\
  [Paper](https://arxiv.org/abs/2604.05484) · [Project](https://faceong.github.io/CoEnv/) · [Repository](https://github.com/MARS-EAI/CoEnv)\
  *Scope note: Construction uses supplied simulation dynamics and category-level physical attributes; the coding agent revises robot behavior rather than learning the engine's transition laws.*

- **[2026-03-25] Sketch2Simulation: Automating Flowsheet Generation via Multi Agent Large Language Models** — `Construction`\
  Converts process diagrams into component-and-stream graphs, generates Python programs that instantiate and connect Aspen HYSYS models, and uses execution and structural checks to repair the flowsheets.\
  [Paper](https://arxiv.org/abs/2603.24629) · [Partial implementation](https://github.com/OptiMaL-PSE-Lab/Sketch2Simulation)\
  *Scope and release note: Agent and orchestration source are available, but required HYSYS instruction files are omitted; execution also needs a licensed HYSYS installation with COM access and external model services.*

- **[2026-03-07] AutoUE: Automated Generation of 3D Games in Unreal Engine via Multi-Agent Systems** — `Construction`\
  Builds procedural scene graphs and C++ gameplay modules from text, binds object interactions to those modules, and generates runtime playtests using engine documentation and design constraints.\
  [Paper](https://arxiv.org/abs/2603.07106) · [Repository](https://github.com/Pluto156/AutoUE)

- **[2026-02-27] Agentic Scientific Simulation: Execution-Grounded Model Construction and Reconstruction** — `Construction`\
  JutulGPT translates reservoir descriptions into Julia simulation programs, retrieves simulator documentation, and revises model choices using static checks and solver diagnostics. Reconstruction experiments expose how omitted assumptions lead to different executable physical models.\
  [Paper](https://arxiv.org/abs/2603.00214) · [Repository](https://github.com/SINTEF-agentlab/JutulGPT)\
  *Scope and release note: JutulDarcy supplies conservation equations and numerical solvers; successful execution does not establish a unique intended model. Agent source and examples are available with Python, Julia, simulator, and model-service dependencies. The abstract reports February 27 despite the 2603 identifier.*

- **[2026-02-16] PhyScensis: Physics-Augmented LLM Agents for Complex Physical Scene Arrangement** — `Construction`\
  Proposes object arrangements as spatial and physical predicates, resolves them with geometry and simulation checks, and samples perturbations to control stability in scenes used for robot manipulation.\
  [Paper](https://arxiv.org/abs/2602.14968) · [Project](https://physcensis.github.io/)\
  *Scope and release note: Physics comes from a supplied engine; the contribution is simulation-grounded scene arrangement. The project provides demonstrations, without a verified implementation destination.*

- **[2026-02-12] Code2Worlds: Empowering Coding LLMs for 4D World Generation** — `Construction`  
  Generates simulation code with separate object and environment construction, then refines dynamics through physics-aware visual feedback; includes Code4D evaluation.  
  [Paper](https://arxiv.org/abs/2602.11757) · [Project](https://aigeeksgroup.github.io/Code2Worlds/) · [Repository](https://github.com/AIGeeksGroup/Code2Worlds)

- **[2026-02-10] SAGE: Scalable Agentic 3D Scene Generation for Embodied AI** — `Construction`\
  Uses an agent to assemble task-conditioned layouts and objects with estimated physical properties, revises them through visual and simulator feedback, and expands validated scenes for robot-policy training.\
  [Paper](https://arxiv.org/abs/2602.10116) · [Project](https://research.nvidia.com/labs/cosmos-lab/sage/) · [Dataset](https://huggingface.co/datasets/nvidia/SAGE-10k)\
  *Scope and release note: Dynamics are supplied by existing simulators. The official dataset contains scene assets and conversion kits; no generation-pipeline repository was verified on the current project page. February 20 is v2.*

- **[2026-02-02] Learn2Fold: Structured Origami Generation with World Model Planning** — `Construction`\
  Constructs origami folding programs over explicit crease graphs, filters proposed folds through a deterministic constraint simulator, and ranks valid candidates with a learned graph-state rollout model.\
  [Paper](https://arxiv.org/abs/2603.29585)\
  *Scope and release note: The verifier is supplied and the lookahead dynamics are neural; inclusion concerns procedural folding construction. No official implementation destination was verified. February 2 is the reported v1 date despite the March identifier.*

- **[2026-01-16] Vision-as-Inverse-Graphics Agent via Interleaved Multimodal Reasoning** — `Construction`\
  Alternates scene-program execution with visual inspection and accumulated repair feedback; its dynamic-scene mode assigns physical properties and constructs simulated interactions from an initial image and an instruction.\
  [Paper](https://arxiv.org/abs/2601.11109) · [Project](https://fugtemypt123.github.io/VIGA-website/) · [Repository](https://github.com/Fugtemypt123/VIGA)\
  *Scope and release note: Included for executable 4D physical-interaction construction, not its static graphics or document tasks alone. Agent tools and a dynamic-scene runner are available, requiring Blender, separate perception components, environments, and model services. January 16 is v1; later revisions are not new papers.*

- **[2026-01-14] World Craft: Agentic Framework to Create Visualizable Worlds via Text** — `Construction`\
  Generates structured layouts, assets, and interaction properties from narrative requests, repairs spatial constraints, and assembles navigable Godot scenes through a supplied world scaffold.\
  [Paper](https://arxiv.org/abs/2601.09150) · [Repository](https://github.com/HerzogFL/World-Craft)\
  *Scope and release note: Preliminary Python generation and Godot runtime source are available; data, model checkpoints, deployment instructions, and separately licensed visual assets are not a complete bundled release. Interaction logic remains scaffold-limited.*

- **[2025-03-26] PhysGen3D: Crafting a Miniature Interactive World from a Single Image** — `Construction`\
  Reconstructs objects and physical properties from a single image, converts them into material-point simulation inputs, and renders trajectories under user-selected velocities and materials.\
  [Paper](https://arxiv.org/abs/2503.20746) · [Project](https://by-luckk.github.io/PhysGen3D/) · [Repository](https://github.com/by-luckk/PhysGen3D)\
  *Scope and release note: Physical evolution uses a supplied Taichi-based solver. Perception, simulation, and rendering source are available; execution requires external reconstruction assets and rendering dependencies.*

- **[2024-11-12] LLMPhy: Parameter-Identifiable Physical Reasoning Combining Large Language Models and Physics Engines** — `Construction`\
  Iteratively generates Python scene programs with estimated physical parameters and object layouts, uses reconstruction errors to revise them, and executes the fitted scene in a supplied physics engine to predict outcomes.\
  [Paper](https://arxiv.org/abs/2411.08027) · [Organization project page](https://www.merl.com/research/highlights/LLMPhy) · [Repository](https://github.com/merlresearch/llmphy)\
  *Scope and release note: The described parameter-estimation experiment uses simulator-extracted trajectories. Core source and data-generation tools are available; the repository's benchmark-download link remains a TODO.*

- **[2024-10-22] The Scene Language: Representing Scenes with Programs, Words, and Embeddings** — `Construction`\
  Represents scenes with compositional entity programs, semantic names, and identity embeddings, then maps them to graphics renderers. A temporal entity-list extension generates animated 4D scenes with shared transformations and explicit correspondence across frames.\
  [Paper](https://arxiv.org/abs/2410.16770) · [Project](https://ai.stanford.edu/~yzzhang/projects/scene-language/) · [Repository](https://github.com/zzyunzhi/scene-language)\
  *Scope and release note: A historical backfill supported by the executable 4D DSL and an official PyBullet export example; it does not identify unknown dynamics. Released source supports text/image-conditioned 3D generation and export, while other paper tasks and renderers remain pending.*

- **[2024-10-03] Articulate-Anything: Automatic Modeling of Articulated Objects via a Vision-Language Foundation Model** — `Construction`\
  Generates compact Python programs for object-part placement and joint articulation, compiles them into URDF models, and revises the programs using rendered simulation feedback.\
  [Paper](https://arxiv.org/abs/2410.13882) · [Project](https://articulate-anything.github.io/) · [Repository](https://github.com/vlongle/articulate-anything)

- **[2024-09-27] PhysGen: Rigid-Body Physics-Grounded Image-to-Video Generation** — `Construction`\
  Infers object boundaries and physical properties from an image, executes force- and torque-conditioned rigid-body simulation, and refines the rendered motion with video diffusion.\
  [Paper](https://arxiv.org/abs/2409.18964) · [Project](https://stevenlsw.github.io/physgen/) · [Repository](https://github.com/stevenlsw/physgen)\
  *Scope and release note: Uses supplied 2D Pymunk dynamics rather than synthesized laws or a full 3D physical reconstruction. Perception, simulation, and rendering source are available; custom images require configuration and external model assets.*

- **[2024-06-12] Real2Code: Reconstruct Articulated Objects via Code Generation** — `Construction`\
  Reconstructs object-part meshes from visual observations and predicts joint structure as Python code from oriented bounding boxes, producing articulated models executable in a physics simulator.\
  [Paper](https://arxiv.org/abs/2406.08474) · [Project](https://real2code.github.io/) · [Repository](https://github.com/MandiZhao/real2code)

- **[2024-05-24] OMNI-EPIC: Open-endedness via Models of human Notions of Interestingness with Environments Programmed in Code** — `Construction`\
  Generates and repairs Python environments with task-specific objects, dynamic behaviors, rewards, and termination rules, using an expanding task archive and learner feedback within a supplied PyBullet simulator.\
  [Paper](https://arxiv.org/abs/2405.15568) · [Repository](https://github.com/maxencefaldor/omni-epic)

- **[2023-12-14] Holodeck: Language Guided Generation of 3D Embodied AI Environments** — `Construction`\
  Converts language prompts into room layouts, asset selections, and spatial constraints, then builds executable AI2-THOR environments for navigation using supplied collision and interaction semantics.\
  [Paper](https://arxiv.org/abs/2312.09067) · [Project](https://yueyang1996.github.io/holodeck/) · [Repository](https://github.com/allenai/Holodeck)

- **[2023-11-21] GPT4Motion: Scripting Physical Motions in Text-to-Video Generation via Blender-Oriented GPT Planning** — `Construction`\
  Turns text prompts into Blender physics scripts for rigid, cloth, and liquid motion, then uses simulated edge and depth sequences to condition video generation while the engine supplies physical dynamics.\
  [Paper](https://arxiv.org/abs/2311.12631) · [Project](https://GPT4Motion.github.io) · [Repository](https://github.com/jiaxilv/GPT4Motion)

- **[2023-11-02] RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation** — `Construction`\
  Proposes robot tasks, generates simulator scene configurations with assets and articulated states, and writes training supervision for skill learning in existing physics engines; the generated environment differs from a learned transition law.\
  [Paper](https://arxiv.org/abs/2311.01455) · [Project](https://robogen-ai.github.io/) · [Repository](https://github.com/Genesis-Embodied-AI/RoboGen)\
  *Release note: The official repository documents a PyBullet implementation for rigid manipulation and locomotion; the full soft-body pipeline described in the paper is not included in that release.*

- **[2023-10-02] GenSim: Generating Robotic Simulation Tasks via Large Language Models** — `Construction`\
  Generates robot-task programs that initialize objects, poses, and goals in a supplied manipulation simulator, checks them through execution, and reuses accepted tasks for demonstrations and policy training.\
  [Paper](https://arxiv.org/abs/2310.01361) · [Project](https://liruiw.github.io/gensim) · [Repository](https://github.com/liruiw/GenSim)\
  *Scope and release note: Generation and simulation source are available; the demonstrated task family is tabletop manipulation under existing physics, and generated tasks can require manual filtering.*

- **[2020-11-02] ProbRobScene: A Probabilistic Specification Language for 3D Robotic Manipulation Environments** — `Construction`\
  Samples robotic manipulation scenes from probabilistic programs with relational geometric constraints, instantiates them in CoppeliaSim, and executes a supplied controller to expose perception, reachability, and grasp failures.\
  [Paper](https://arxiv.org/abs/2011.01126) · [Repository](https://github.com/craigiedon/ProbRobScene)\
  *Scope note: The programs specify distributions of simulator environments; they do not learn transition dynamics. Simulation requires the external CoppeliaSim and PyRep stack.*

**Naming caution:** *Code2World* is the GUI paper; *Code2Worlds* is the 4D generation paper. *WorldCoder-Bench* below is a separate paper from the 2024 *WorldCoder* agent.

## Related symbolic and neurosymbolic planning

These works are included for their explicit transition representations and verification or planning interfaces, not because all of them synthesize general-purpose simulators.

- **[2026-12-30] Rethinking 4D Occupancy Forecasting as Structured Scene Evolution** — `Related`\
  Associates occupied instances across observations, chooses analytical motion rules by replaying held-out portions of their histories, and combines extrapolated instances with ego-motion-adjusted background occupancy.\
  [Paper](https://arxiv.org/abs/2612.47956)\
  *Scope and release note: MotionWorld selects from supplied stationary, velocity, acceleration, turning, and smoothing rules; MotionWorld-Refine adds learned corrections. This is explicit kinematic forecasting, not synthesized general interaction dynamics. No official implementation destination was verified.*

- **[2026-12-29] Bridging Perceptual and Analytic Dynamics via Function Alignment** — `Related`\
  Couples a learned perceptual predictor with a separate rule-based physical solver through independently trained adapters, letting each correct the other while both generate future trajectories from an initial paired history.\
  [Paper](https://arxiv.org/abs/2612.47187)\
  *Scope and release note: Function Alignment preserves supplied analytic dynamics, including collision rules and numerical integration, rather than learning a world program. No official implementation destination was verified.*

- **[2026-12-24] Guiding the Blind: Planning with Non-deterministic Actions without State Observability** — `Related`\
  Represents a known nondeterministic environment as a finite automaton and constructs regular sets of action sequences that avoid dead ends and reach goals without observing successor states.\
  [Paper](https://arxiv.org/abs/2612.40123)\
  *Scope and release note: Plans over supplied symbolic dynamics rather than learning a world model. Termination depends on the stated fairness conditions; robot-arm and grid examples test the construction. No official implementation link was verified.*

- **[2026-12-23] Task and Motion Planning on Scene Graphs for Long-Horizon Object Rearrangement** — `Related` · **G-TAMP**\
  Models rearrangement states as augmented contact graphs whose edit operations encode pick, place, open, and close transitions. Synthesizes physically feasible goal graphs, orders the required edits, and checks their realization through collision-free robot motion.\
  [Paper](https://arxiv.org/abs/2612.38731) · [Project](https://g-tamp.pages.dev/)\
  *Scope and release note: Uses specified symbolic and geometric transition constraints rather than learning a general simulator. The author project provides the paper and demonstrations; no official implementation destination was verified.*

- **[2026-12-22] Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning** — `Related`\
  Compares domain-specific reinforcement learning, joint training, and distillation for producing plans from supplied PDDL domains and problems. Executable plan validation supplies binary rewards and checks transfer to larger tasks and unseen domains.\
  [Paper](https://arxiv.org/abs/2612.36734)\
  *Scope and release note: Uses known symbolic transition rules rather than learning a world model. Linked planning benchmarks and training libraries are dependencies; no paper-specific implementation release was verified.*

- **[2026-12-22] Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception** — `Related`\
  Combines language-model opponent likelihoods with exact symbolic beliefs over hidden roles and one-step belief-space planning. Recurring-player profiles update across games while known rules determine legal actions and state progression.\
  [Paper](https://arxiv.org/abs/2612.36094)\
  *Scope and release note: Uses a supplied game model and an approximate fixed-opponent POMDP formulation, not synthesized simulator rules. No official implementation destination was verified.*

- **[2026-12-22] maPO-Exec: An Execution Ontology for Efficient Multi-Agent Plan Execution and Fault Diagnosis** — `Related`\
  Builds execution knowledge graphs that distinguish observed facts, rule-derived facts, and model-dependent inferences. Timing and clearance knowledge from earlier runs changes the cost and constraints of multi-robot path repair, while rule-based diagnoses retain their supporting evidence.\
  [Paper](https://arxiv.org/abs/2612.38064)\
  *Scope and release note: Included for executable graph rules and model-grounded replanning under supplied grid transitions and controller synchronization. It does not synthesize physical laws or a complete simulator. No paper-specific official implementation destination was verified.*

- **[2026-12-20] Learning to Decompose and Act: Landmark-Based Manager--Worker Policies for Generalized Planning at Scale** — `Related` · **Landmarker**\
  Extracts necessary intermediate facts from supplied PDDL domains and trains separate relational policies to choose these subgoals and execute their primitive actions. Symbolic preconditions and goal checks constrain autoregressive action selection across larger task instances.\
  [Paper](https://arxiv.org/abs/2612.33585)\
  *Scope and release note: Assumes a known symbolic transition model rather than learning one. The paper-linked Mymyr library is planning infrastructure; a paper-specific Landmarker implementation was not verified.*

- **[2026-12-20] NeSyKC: Neurosymbolic Knowledge Compilation For Lifelong Learning Embodied Agents** — `Related`\
  Generalizes observed transitions into PDDL-style action schemas, validates their preconditions and effects against accumulated episodes, and grounds successful procedures through symbolic planning. Those procedures are incrementally compiled into neural adapters for later tasks.\
  [Paper](https://arxiv.org/abs/2612.32773)\
  *Scope and release note: The explicit rule base models task-level transitions; neural adapters compile ways of acting. No paper-specific implementation destination was verified.*

- **[2026-12-18] Learning-Guided Formal Abstractions for Policy Synthesis in Stochastic Systems** — `Related`\
  Uses reinforcement-learning rollouts to select a sparse region of state-action space, constructs a finite set-valued transition model through reachability bounds, and synthesizes a policy with a conservative reach-avoid probability bound.\
  [Paper](https://arxiv.org/abs/2612.29810) · [Repository](https://github.com/tbadings/LGA)\
  *Scope and release note: Builds a symbolic abstraction of supplied stochastic dynamics rather than discovering their laws. Abstraction, planning, benchmark, and experiment source are available with pinned dependencies; no results were reproduced.*

- **[2026-12-17] MosaicPFN: Behavioral Operator Tables for Agent World Modeling** — `Related`\
  Infers missing rows of finite-state transition and observation tables from partial interaction traces, separating reusable object rules from the graph that connects objects and testing transfer of inferred tables between layouts.\
  [Paper](https://arxiv.org/abs/2612.28765)\
  *Scope and release note: The representation is a bounded symbolic lookup table predicted by a neural model, not synthesized general-purpose code. Transfer is evaluated on fixed trajectories rather than closed-loop control. The paper-linked repository returned HTTP 404, so no implementation release is linked.*

- **[2026-12-17] HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks** — `Related`\
  Maintains robot geometry, measured scene objects, and grasp ownership in a shared Python state, checks candidate motions against that state before moving, and revises it using visual measurements and contact feedback.\
  [Paper](https://arxiv.org/abs/2612.29099)\
  *Scope and release note: WorldRUA supplies geometric and grasp/release rules rather than learning physical laws; its zero-step checks test motion feasibility, not full contact-dynamics rollouts. The paper announces code without a verified implementation destination.*

- **[2026-12-17] Do LLMs Need a Domain? Learning Action Models for Generalized Planning** — `Related`\
  Learns PDDL action models from observed state-action trajectories and uses their preconditions and effects to guide and validate LLM-synthesized planning programs across new instances of the same domain.\
  [Paper](https://arxiv.org/abs/2612.28069)\
  *Scope and release note: Compares symbolic action-model learners with LLM-written domains and trajectory-only prompting; it does not introduce a physical simulator. No official paper-specific implementation destination was verified.*

- **[2026-12-17] The Verified Limit Order Book: Formal Proofs, Near-Zero Extraction Tax, and Asynchronous Shells for Market Simulation** — `Related`\
  Specifies order-book state and message-driven queue transitions in Rocq, proves preservation and trace-refinement properties, and extracts an OCaml replay engine for market backtesting.\
  [Paper](https://arxiv.org/abs/2612.29770) · [Repository](https://github.com/firoozye/verified_market_simulator)\
  *Scope and release note: A supplied executable market model, not learned trading dynamics; exchange matching arrives through the historical feed, and the orchestration shell lies outside the proof boundary. Source and proof scripts require Rocq/OCaml tooling and separately obtained market data. The current title corrects v1's “New-Zero” to “Near-Zero”; December 22 is v2, not a new paper.*

- **[2026-12-17] Admissible Over Winning: Rational Reactive Synthesis in Robotics** — `Related`\
  Combines a supplied robot–environment game graph with a finite-trace task automaton, then synthesizes strategies that seek cooperation, preserve task feasibility, or retain a chance of success when guaranteed winning is impossible.\
  [Paper](https://arxiv.org/abs/2612.29641)\
  *Scope and release note: Plans over known symbolic transitions rather than learning world dynamics. A fixed-point construction is evaluated in gridworld and manipulation domains; no official implementation destination was verified.*

- **[2026-12-14] Non-Deterministic Planning with Axioms** — `Related`\
  Extends a nondeterministic planner to evaluate derived-state axioms and conditional action outcomes, with game and planning domains that test the resulting symbolic policy representation.\
  [Paper](https://arxiv.org/abs/2612.23362)\
  *Scope and release note: The PR2χ planner executes supplied symbolic domain models rather than learning environment laws. The paper introduces seven benchmark domains; no official implementation destination was verified.*

- **[2026-12-10] Planning with Horn Inclusions under Coherence Update Semantics in DL-Lite (Extended Version)** — `Related`\
  Defines priority-based updates for ontology-backed action models and compiles their preconditions, effects, and inferred consequences into PDDL for symbolic planning.\
  [Paper](https://arxiv.org/abs/2612.17000)\
  *Scope and release note: This is formal execution semantics for supplied knowledge and actions, not learned dynamics. The abstract-page title is retained despite the HTML’s “Supplementary Material” subtitle; no implementation destination was verified.*

- **[2026-12-09] cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents** — `Related`\
  Stores typed entities and relations in a world graph, then plans over immutable snapshots using supplied action preconditions and fact-changing effects; language models translate inputs into this symbolic interface.\
  [Paper](https://arxiv.org/abs/2612.15388) · [Repository](https://github.com/polycog/cognition) · [Documentation](https://docs.polycog.ai)\
  *Scope and release note: Planner source, documentation, and examples are available under a fair-source license. Action models are supplied by domain designers; no deployment was reproduced.*

- **[2026-12-09] Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net Planner over a Property-Graph Operational Memory** — `Related` · **SPELL**\
  Couples a typed Colored Petri Net of capability requirements and possible outcomes to observation-backed property-graph memory, using binding checks and dependency search to propose cyber-operation plans.\
  [Paper](https://arxiv.org/abs/2612.15265)\
  *Scope and release note: The model uses supplied capability contracts; concrete execution bindings and temporal revalidation remain limitations. The paper-linked repository returned 404, so no implementation is linked.*

- **[2026-12-08] Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization** — `Related` · **SLING**\
  Learns mappings from visual latents to symbolic predicates and from planned operators to latent subgoals, combining symbolic search with continuous-action planning and observation-based replanning.\
  [Paper](https://arxiv.org/abs/2612.12812)\
  *Scope and release note: SLING assumes predefined predicates, preconditions, and effects alongside a frozen latent world model. It learns grounding interfaces rather than the symbolic action domain; no official implementation destination was verified.*

- **[2026-12-08] WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents** — `Related`\
  Builds a graph of observed webpage states and action-labeled transitions, expands it through browser exploration, and traverses verified edges to synthesize coherent tasks and training trajectories.\
  [Paper](https://arxiv.org/abs/2612.13085) · [Repository](https://github.com/QMMMS/WebLinker)\
  *Scope and release note: The graph records observed transitions rather than reconstructing the application or learning general transition rules. Discovery, graph expansion, and synthesis source are available; browser environments and model services are external.*

- **[2026-12-07] Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin** — `Related`\
  Rehearses generated robot programs in a camera-built twin, predicting object settling, key-pose feasibility, and task duration before searching alternative placements and execution orders.\
  [Paper](https://arxiv.org/abs/2612.12095)\
  *Scope and release note: Supplied simulation handles object effects; program rehearsal omits full arm motion and checks it later at skill level. No official implementation destination was verified.*

- **[2026-12-06] Zero-Shot Control from Latent World Models via Compiled Transition Memory** — `Related`\
  Merges observations using a frozen visual encoder and compiles only recorded action transitions into an empirical MDP, then solves new rewards and reachability queries on that shared graph.\
  [Paper](https://arxiv.org/abs/2612.09657) · [Partial repository](https://github.com/fndrkanlayte/jepa_cts)\
  *Scope and release note: JEPA-CTS is a support-limited graph model, not synthesized simulator code; its guarantees concern the compiled abstraction. Core graph/solver source is available, while the paper leaves the full pipeline and diagnostics for a later release.*

- **[2026-12-06] Learning First-Order Symbolic Visual World Models for Multi-Skill Robot Manipulation** — `Related`\
  Discovers object representations from RGB-D skill transitions and uses constraint solving to learn lifted predicates, target bindings, and STRIPS operators for planning between images.\
  [Paper](https://arxiv.org/abs/2612.09464)\
  *Scope and release note: Skills and low-level control are supplied; the learned world model describes their symbolic preconditions and effects. No official implementation destination was verified.*

- **[2026-12-04] Neuro-Simulator: first principle modeling for city crowds** — `Related`\
  Learns individual movement policies from simulated trajectories and aggregate crowd counts, while an explicit executor enforces movement, population, and facility rules to produce reusable crowd rollouts.\
  [Paper](https://arxiv.org/abs/2612.07028)\
  *Scope and release note: Behavioral decisions are neural and execution rules are supplied. The paper describes structured map interventions and plan comparison, but experiments evaluate occupancy forecasting; no official implementation destination was verified.*

- **[2026-12-03] Laal: An Architecture for Causally-Grounded Generative Agent Simulation** — `Related`\
  Parses stock-and-flow equations into a runtime world model, exposes selected state to language-model agents, and feeds feasibility-checked actions back into the next simulation step.\
  [Paper](https://arxiv.org/abs/2612.06607)\
  *Scope and release note: The evaluated supply-chain equations are hand-authored, not synthesized or learned. Reproducing qualitative inventory effects does not establish human-equivalent behavior; no official code or validation-archive destination was verified.*

- **[2026-12-01] From Demonstrations to Symbolic Planning: Robotic Scene Graph Generation via Symbolic-Consistent Temporal Abstraction** — `Related`\
  Segments demonstrations into stable symbolic states, constructs grounded scene graphs, and lifts their changes into reusable PDDL action preconditions and effects for new manipulation tasks.\
  [Paper](https://arxiv.org/abs/2612.01741) · [Project](https://tuwien-asl.github.io/sg2sp-humanoids-2026/)\
  *Scope and release note: The learned representation supplies task-level planning operators, not continuous physical dynamics. The author page provides demonstrations; no implementation destination was verified.*

- **[2026-12-01] MetaBioFab: towards a world model for self-building and self-planning biofoundries** — `Related`\
  Executes a shared laboratory model to schedule assays, replay container locations and liquid contents, and compare plans under alternative equipment configurations.\
  [Paper](https://arxiv.org/abs/2612.01229)\
  *Scope and release note: Registered methods and supplied event semantics govern the prototype; it does not yet learn laboratory dynamics or certify geometric collision avoidance. No official implementation destination was verified.*

- **[2026-12-01] ORCAs: Orchestrated Coding Agents for Scalable Demonstration Generation via Planning Program Synthesis** — `Related`\
  Authors and repairs PDDL task models together with Python predicate tests, motion samplers, and trajectory checkers, then executes the validated planning programs to generate demonstrations.\
  [Paper](https://arxiv.org/abs/2612.00846)\
  *Scope and release note: Agents synthesize task-level preconditions and effects while an existing simulator supplies physical dynamics. No official implementation destination was verified.*

- **[2026-11-30] FormalGen: Agentic formalization and verification of physical mechanisms for compositional design** — `Related`\
  Composes literature-derived physical laws into typed models, checks their assumptions and response claims in Lean, and generates finite-element tests of selected mechanism designs.\
  [Paper](https://arxiv.org/abs/2611.41809)\
  *Scope and release note: Formal certificates apply to encoded laws and assumptions, not empirical physical truth. The paper-linked repository was unavailable during verification, so only the paper is linked.*

- **[2026-11-30] WorldCompiler: Learn What the View Shows, Execute How the World Changes** — `Related`\
  Converts visual predictions into typed transactions and executes declared temporal operators over persistent predicates, separating observed evidence from its accumulated state consequences.\
  [Paper](https://arxiv.org/abs/2611.41237)\
  *Scope and release note: The supplied operators govern task-relative state updates, not general action-conditioned physical simulation. No official implementation destination was verified.*

- **[2026-11-30] SCAPE: Condition-Checked Story Graphs for Interactive Video World Models** — `Related`\
  Compiles an authored narrative into a directed scene graph and executes only permitted transitions after visual checks confirm that the player reached the corresponding landmark.\
  [Paper](https://arxiv.org/abs/2611.40523)\
  *Scope and release note: The graph governs narrative progression; geometry and within-scene motion remain generated by a video model. No official implementation destination was verified.*

- **[2026-11-29] STRING: A Schema-Thinking Robot Agent That Learns from Embodied Experience in a Multiphysics World** — `Related`\
  Rehearses manipulation in an explicit multiphysics simulator, abstracts roles and force-grounded predicates into phase schemas, and reuses those schemas to diagnose failures and select subgoals.\
  [Paper](https://arxiv.org/abs/2611.39251)\
  *Scope and release note: The simulator supplies material laws; the agent fits scene parameters and learns reusable relational schemas. No official implementation destination was verified.*

- **[2026-11-28] Learning in the Tropics: Max-Plus Algebra as a Fast Simulator for Reinforcement Learning** — `Related`\
  Uses compiled max-plus recursions as exact transition models for scheduling environments, supporting both reinforcement-learning rollouts and candidate-schedule evaluation.\
  [Paper](https://arxiv.org/abs/2611.38683)\
  *Scope and release note: The algebraic dynamics are supplied for a restricted class of discrete-event systems rather than synthesized from observations. No official implementation destination was verified.*

- **[2026-11-26] Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework** — `Related` · **LLM-DMGR**\
  Extracts action semantics from descriptions, generates PDDL predicates and action schemas, and alternates action-level checks with multi-agent refinement informed by symbolic planner failures.\
  [Paper](https://arxiv.org/abs/2611.36182)\
  *Scope and release note: Semantic consistency checks rely partly on language models; planner success alone does not establish fidelity to the intended environment. No official implementation destination was verified.*

- **[2026-11-19] DARSY: A Tool for Data-Driven Abstraction and Policy Synthesis for Stochastic Systems with Unknown Dynamics** — `Related`\
  Builds finite interval-MDP abstractions from sampled simulator transitions and Lipschitz bounds, then performs robust dynamic programming for temporal-logic objectives with statistical satisfaction bounds.\
  [Paper](https://arxiv.org/abs/2611.25654) · [Repository](https://github.com/tbadings/darsy)\
  *Scope and release note: Learns a bounded symbolic abstraction of a supplied simulator rather than synthesizing its dynamics; guarantees depend on the stated sampling and regularity assumptions.*

- **[2026-11-18] Plan your Self-Adaptation! Ontology-Mediated Task and Architecture Co-adaptation Planning for Robots** — `Related`\
  Compiles robot architecture requirements expressed in OWL into PDDL predicates and managed actions, enabling joint task and reconfiguration planning with runtime precondition checks and replanning.\
  [Paper](https://arxiv.org/abs/2611.25254) · [OWL-to-PDDL source](https://github.com/remaro-network/dlToPlanning)\
  *Scope and release note: Uses supplied task semantics and ontology requirements rather than inducing action laws. The linked translator has source and build instructions; this alone does not establish a complete PLANTA robot deployment. November 20 is a revision of November 18 v1.*

- **[2026-11-17] Perception into Imagination: Executable Memory for World Models** — `Related` · **EPM**\
  Propagates remembered landmark or contact relations with explicit updates alongside neural imagined dynamics, using the evolving state for reward and policy learning; a symbolic instance executes known card-game rules under partial knowledge.\
  [Paper](https://arxiv.org/abs/2611.22294)\
  *Scope note: The explicit update structure and game rules are supplied; the method does not synthesize unknown transition programs.*

- **[2026-11-12] NSDL: Neuro-Symbolic Division of Labor for Multi-Robot Task Planning** — `Related`\
  Trains a visual model to judge goals and write robot-assigned plan sketches, then expands and schedules them under a supplied STRIPS-style action model; introduces LOCUS-Bench to separate state-judgment errors from structural planning failures.\
  [Paper](https://arxiv.org/abs/2611.16671) · [Repository](https://github.com/Xincheng-Tan/NSDL)\
  *Scope note: Evaluation uses symbolic replay. Solver acceptance depends on the sketch’s asserted state and does not repair incorrect scene judgments or establish physical robot execution.*

- **[2026-11-11] BiPOP: Partial-Order Planning for Long-Horizon Bimanual Robotic Manipulation** — `Related`\
  Grounds instructions and scene objects in a supplied temporal PDDL model of reachability, shared workspace, and arm coordination, delegating action applicability and concurrent scheduling to a symbolic planner.\
  [Paper](https://arxiv.org/abs/2611.15317) · [Placeholder repository](https://github.com/Kchu/BiPOP)\
  *Release and scope note: The author-linked repository contains only a short README as of November 14, 2026; an implementation release was not verified. The shared action domain is supplied rather than learned.*

- **[2026-11-08] Spatial Harness: Grounding Spatial Reasoning in Executable World States with Physics Engines** — `Related`\
  Estimates a shared object-and-camera layout from images and language, instantiates proxies in MuJoCo, and answers spatial questions through executable viewpoint changes, measurements, and rendered feedback; the scene itself remains static.\
  [Paper](https://arxiv.org/abs/2611.11344) · [Repository](https://github.com/tmlr-group/Spatial-Harness)\
  *Release note: As of December 19, 2026, the author-linked repository provides scene-state, perception, reasoning, evaluation, and MuJoCo source plus setup guides. Execution requires external vision/language models, benchmark inputs, and rendering dependencies; no end-to-end run was reproduced.*

- **[2026-11-02] Creating Hybrid Interactive Narrative Systems with LLM: From Formal Description to Evaluation** — `Related`\
  Runs interchangeable narrative managers over shared symbolic facts, action preconditions, effects, and goals, enforcing operation applicability and comparing the resulting state-transition traces.\
  [Paper](https://arxiv.org/abs/2611.02807)

- **[2026-10-31] WorldSketch: Sketching World Models for Zero-Shot Mobile Manipulation** — `Related`\
  Constructs task-focused kinematic models from perception queries, represents uncertain joint mechanisms as hypotheses, and updates them through execution feedback while a geometric planner computes contact and robot motion.\
  [Paper](https://arxiv.org/abs/2611.00513)

- **[2026-10-22] SCOPE: Scene-graph Construction Optimized by Plan Error-correction for Robot Long-term Planning Datasets** — `Related`\
  Generates symbolic scene graphs and task instructions, compiles them into PDDL problems, and repairs missing scene attributes from planner failures to produce executable planning examples under a supplied action domain.\
  [Paper](https://arxiv.org/abs/2610.31518) · [Project](https://scope-page.github.io/)\
  *Scope and release note: Scene repair changes the generated initial state, not the domain’s transition rules; planner solvability does not establish physical fidelity. The project marks code as coming soon.*

- **[2026-10-21] MemPlan: Memory-Conditioned PDDL Planning for Partially Observable Text Environments** — `Related`  
  Reconstructs PDDL problems from observations and interaction memory while keeping domain rules fixed, using positive memory to prioritize hypotheses and negative memory to exclude refuted assumptions.  
  [Paper](https://arxiv.org/abs/2610.30379) · [Repository](https://github.com/tewiSong/MemPlan)

- **[2026-10-18] LLM Agents as Suppliers of Physical System Models: Calibration and Acceptance in Modelica** — `Related`  
  Builds and calibrates executable Modelica component models from device descriptions and measurements, separating behavioral fit from structural acceptance, physical invariants, and transfer to device variants.  
  [Paper](https://arxiv.org/abs/2610.25019) · [Repository](https://github.com/jfrochte/agents-as-modelica-suppliers)

- **[2026-10-14] Neurosymbolic Learning of Interpretable World Models** — `Related` · **CGWM**  
  Learns visual concept grounding while supplied temporal-logic rules define symbolic transitions, then plans through differentiable goal satisfaction; the transition rules themselves are not learned.  
  [Paper](https://arxiv.org/abs/2610.19955)

- **[2026-10-13] From Pixels to Executable Physics: Behavior-Grounded World Models for Embodied Action Consequence Prediction** — `Related` · **DR-WM**  
  Infers terrain geometry and calibrated contact parameters for a fixed Genesis simulator, whose action rollouts condition video prediction and subsequent terrain updates; it does not synthesize new dynamics code.  
  [Paper](https://arxiv.org/abs/2610.17630)

- **[2026-10-12] D-World: An Explicit World-Language-Action Model with Recursive Self-Improvement under Dual Control** — `Related`  
  Constructs executable robot-scene twins with generated perception code, plans in simulation, and revises states and named physical parameters through measurement-grounded replay checks, rebuilding the scene when structure is inadequate.  
  [Paper](https://arxiv.org/abs/2610.17114)

- **[2026-10-09] RoleWorld: Knowledge Transfer in World Modeling with Functional Role Abstractions** — `Related`  
  Induces reusable role prototypes and executable DSL transition rules from source-world interactions, then adapts object-role assignments and parameters through target-world feedback while keeping the shared rules fixed.  
  [Paper](https://arxiv.org/abs/2610.13172)

- **[2026-10-02] CVE2AP: Automated Generation of PDDL-Encoded Attack Paths via Large Language Models** — `Related`  
  Generates domain-specific PDDL attack models from vulnerability descriptions, refining action preconditions and effects through planner feedback; this is symbolic cybersecurity planning rather than physical simulator learning.  
  [Paper](https://arxiv.org/abs/2610.03383) · [Repository](https://github.com/LincuiDudu/pddl-ap-generation)

- **[2026-09-30] Asking the World: Generalist Physical Reasoning through Agentic World Modeling and Probing** — `Related` · **ATW**  
  Constructs, calibrates, and probes task-relevant worlds through semantic operations on the fixed PolyWorld physics engine, using simulation and interventions for physical reasoning rather than synthesizing new engine dynamics.  
  [Paper](https://arxiv.org/abs/2609.39135) · [Project](https://asking-the-world.github.io/) · [Repository](https://github.com/PIER-Lab/Asking-the-World)\
  *Release note: The author project now links modeling, probing, evaluation, and installation source. Full use requires external perception assets, CLEVRER/ContPhy data, model services, CUDA, and PolyWorld dependencies; no end-to-end run was reproduced.*

- **[2026-09-25] Representation-Guided Generation and Integration of Executable Programs for Robot Manipulation** — `Related` · **RIVET**  
  Generates reusable perception, rendering, relation-inference, and planning programs around shared object poses and a relation graph; the planner encodes task-level action preconditions and state transitions for manipulation.  
  [Paper](https://arxiv.org/abs/2609.31337)

- **[2026-09-22] Neurosymbolic Action Model Learning under Partial Observability** — `Related` · **NeSyAM**\
  Learns visual state grounding and probabilistic action preconditions and effects from incomplete observation sequences, enforcing Boolean STRIPS semantics when computing symbolic successor states.\
  [Paper](https://arxiv.org/abs/2609.25766)

- **[2026-09-16] GAVEL: Graph World Models for Verified and Efficient Long-Horizon LLM Task Planning** — `Related`  
  Uses a graph model of relations, action conditions/effects, and uncertain object locations to verify, repair, and reorder long-horizon plans.  
  [Paper](https://arxiv.org/abs/2609.19315)

- **[2026-09-10] NDT Factory: Synthesizing Verified Network Digital Twins from Semantic Models via Multi-Agent LLM** — `Related`\
  Compiles expert-authored semantic specifications into cached network-twin executables that project post-admission resource use and latency, test service constraints, and support deterministic admission decisions.\
  [Paper](https://arxiv.org/abs/2609.12170)\
  *Scope and release note: The case study implements supplied network and queueing rules, with test-based validation rather than a formal correctness proof. No official implementation destination was verified.*

- **[2026-09-02] What Is Worth Representing? Representational Empowerment for Continual Model Construction** — `Related`\
  Proposes and probes symbolic predicates and operators, retaining reusable model components according to the goals they enable under execution and their representation cost.\
  [Paper](https://arxiv.org/abs/2609.02322)\
  *Scope and release note: The open-vocabulary experiment builds grounded PDDL libraries in two gridworld families; the human study uses a fixed vocabulary. No official implementation destination was verified, and transfer beyond these settings was not established.*

- **[2026-08-31] Learning Action Models with Conditional and Quantified Effects via Uncertainty-Guided Exploration** — `Related` · **OHCAM**\
  Maintains competing symbolic action models with conditional and quantified effects, selects interactions that distinguish their predictions, and expands hypotheses when noisy execution evidence no longer supports simpler rules.\
  [Paper](https://arxiv.org/abs/2608.30955)

- **[2026-08-21] A Neurosymbolic Approach for Constructing Planning Domain Models from Clinical Narratives** — `Related` · **NSPIN**\
  Induces PPDDL action preconditions and probabilistic observation effects from extracted and completed narrative sequences, validates LLM-proposed precondition revisions, and uses the resulting rules to constrain workflow sampling.\
  [Paper](https://arxiv.org/abs/2608.21186) · [Repository](https://github.com/s-ranveer/nspin_ppddl)\
  *Scope and release note: Supplementary induction and refinement source, a PPDDL runtime, and model artifacts are available. Source notes and grounded sequences are omitted; external model services are required. Evaluation concerns reconstructed workflows and held-out narrative sequences.*

- **[2026-08-18] LLM-Only PDDL Domain Repair with Open-Weight Models** — `Related`\
  Evaluates LLM edits to corrupted PDDL action preconditions and effects, comparing domain-only prompts with positive and negative execution traces while measuring both structural recovery and satisfaction of behavioral constraints.\
  [Paper](https://arxiv.org/abs/2608.17341)

- **[2026-08-17] PDDL-ART: Autonomous Symbolic Abstraction From Demonstration For Long-Horizon Robotic Manipulation Using Vision-Language Models** — `Related`\
  Infers PDDL domains and problems from a demonstration, task description, and action names, then repairs them through syntax, planning, and robot-execution checks supported by visual and geometric predicate grounding.\
  [Paper](https://arxiv.org/abs/2608.17146)

- **[2026-08-17] PDDLCoder: Agentic PDDL Generation for LLM-Assisted Symbolic Planning** — `Related`\
  Generates and revises PDDL domains and problems through parser, planner, and semantic feedback, then evaluates mapped plans in held-out executable environments; introduces NL-pddlgym without claiming equivalence to the reference domains.\
  [Paper](https://arxiv.org/abs/2608.16637) · [Repository](https://github.com/vDawgg/PDDLCoder)

- **[2026-07-31] Symbolic Attack Chain Generation from Atomic Red Team Techniques: An Empirical Study of Predicate Representation Granularity** — `Related`\
  Translates documented security-test behavior and execution evidence into human-checked PDDL preconditions and effects, then examines whether alternative predicate groupings preserve meaningful host-state distinctions for planning.\
  [Paper](https://arxiv.org/abs/2608.00143)\
  *Scope and release note: Plan validity and cost are identical by construction in the relabeling comparison, and one chain-ordering dependency is manually imposed. No official method implementation destination was verified.*

- **[2026-07-09] GATS: Graph-Augmented Tree Search with Layered World Models for Efficient Agent Planning** — `Related`\
  Searches over symbolic states using supplied action preconditions and effects, transition statistics from execution logs, and cached language-model predictions when the lower-cost layers lack coverage.\
  [Paper](https://arxiv.org/abs/2607.08894) · [Repository](https://github.com/MMWilliams/gats)\
  *Scope and release note: The repository separates its current MCTS implementation from the paper’s early synthetic evaluation and withdraws broad success and planning-superiority interpretations of those experiments. Its verification record also reports legacy test failures.*

- **[2026-07-07] Hypothesis-driven Model Expansion under Uncertainty for Open-World Robot Planning** — `Related` · **HUME**\
  Expands a symbolic world model with hypotheses about missing objects, attributes, and action effects, plans verification alongside task actions through PDDL, and rejects or revises hypotheses using execution feedback.\
  [Paper](https://arxiv.org/abs/2607.06501) · [Project](https://open-world-planning.github.io/) · [Repository](https://github.com/threefruits/HUME)\
  *Scope and release note: The released implementation covers block processing and simulated mobile manipulation; real-robot and appliance-operation components are excluded.*

- **[2026-07-03] Object-Centric Environment Modeling for Agentic Tasks** — `Related` · **OCM**\
  Accumulates Python object classes encoding environment constraints and mechanisms, requires reusable procedures to execute against that model, and reveals relevant source progressively during later agent decisions.\
  [Paper](https://arxiv.org/abs/2607.02846)

- **[2026-06-14] PO-PDDL: Learning Symbolic POMDPs from Visual Demonstrations for Robot Planning Under Uncertainty** — `Related`\
  Reconstructs symbolic trajectories from robot demonstrations, learns stochastic action effects and observation rules, and compiles reusable PO-PDDL domains for online belief-space planning under execution and perception uncertainty.\
  [Paper](https://arxiv.org/abs/2606.15654) · [Project](https://roboticsjtu.github.io/PO-PDDL/) · [Repository](https://github.com/RoboticSJTU/PO_PDDL)

- **[2026-06-05] STRIPS-WM: Learning Grounded Propositional STRIPS-style World Models from Images** — `Related`\
  Learns binary visual predicates and grounded action preconditions and add/delete effects from image transitions, then executes the symbolic operators in graph search between start and goal images.\
  [Paper](https://arxiv.org/abs/2606.06832) · [Placeholder project](https://elpislab.org/projects/strips-wm/)\
  *Release and scope note: The author project is under construction as of November 15, 2026. Operators are deterministic and tied to supplied action labels, without lifted generalization to new object sets.*

- **[2026-06-01] From Capability Models to Automated Planning: An AAS-Native Approach for Automatic PDDL Generation** — `Related`\
  Resolves references across industrial asset descriptions and compiles their types, capabilities, preconditions, effects, and instance states into PDDL models for comparing production layouts through symbolic planning.\
  [Paper](https://arxiv.org/abs/2606.02167) · [Repository](https://github.com/hsu-aut/AAS2PDDL)\
  *Scope and release note: Domain mechanics come from supplied capability models rather than learned dynamics. Transformation source and example assets are available; the pipeline was not run during curation.*

- **[2026-05-15] SWoMo: Neuro-Symbolic World Model for Cataract Surgery Simulation** — `Related`\
  Uses a rule-based Godot simulator to advance explicit tool and anatomical configurations, then conditions video synthesis on simulated frames and scene graphs; tissue appearance and deformation remain learned visual outputs.\
  [Paper](https://arxiv.org/abs/2605.16530) · [Project](https://ssharvienkumar.github.io/SWoMo/) · [Repository](https://github.com/MECLabTUDA/SWoMo) · [Models and processed data](https://huggingface.co/SsharvienKumar/SWoMo)\
  *Release note: Training and inference source for video synthesis are available; a complete Godot simulator release was not verified on November 13, 2026.*

- **[2026-05-15] Deterministic Event-Graph Substrates as World Models for Counterfactual Reasoning** — `Related`\
  Represents state as typed event logs and answers interventions through deterministic forks, replay, and causal-ancestor traversal, using domain-specific interpreters and kinematic heuristics for visual counterfactual reasoning.\
  [Paper](https://arxiv.org/abs/2605.15967)\
  *Scope note: Exactness relies on closed-event assumptions; newly created interactions require additional heuristics, and domain vocabularies are hand-authored. No official implementation destination was verified.*

- **[2026-05-13] Differentiable Learning of Lifted Action Schemas for Classical Planning** — `Related` · **DIAS**\
  Learns lifted action preconditions and add/delete effects while inferring missing action arguments from symbolic transitions, then exports PDDL schemas and evaluates their successor states on larger held-out problems.\
  [Paper](https://arxiv.org/abs/2605.13282) · [Repository](https://github.com/jonaslreiter/DIAS)\
  *Scope note: States and unary/binary predicates are supplied; the method assumes injective action bindings and excludes conditional effects and numerical fluents.*

- **[2026-05-10] NEXUS: Learning Safety Constraints and Action Models for Safe and Robust Embodied Planning** — `Related`\
  Repairs PDDL action schemas from execution failures while separately accumulating temporal-logic constraints from hazards, enforcing both during symbolic search and distinguishing model-relative infeasibility from constraint-induced refusal.\
  [Paper](https://arxiv.org/abs/2605.09387)

- **[2026-04-29] AGEL-Comp: A Neuro-Symbolic Framework for Compositional Generalization in Interactive Agents** — `Related`\
  Maintains action-outcome knowledge as Horn clauses in a causal program graph, proposes new rules from contrasting experiences, and checks language-model subgoals through neural theorem proving before execution.\
  [Paper](https://arxiv.org/abs/2604.26522) · [Partial implementation](https://github.com/Place-Beyond-Bytes/AGEL-Comp)\
  *Scope and release note: The paper studies a supplied game and symbolic vocabulary. Unity source is available, but the inspected grounding uses hand-coded templates and proof expansion remains skeletal; the release does not establish the complete described induction-and-proving method.*

- **[2026-04-09] RAMP: Hybrid DRL for Online Learning of Numeric Action Models** — `Related`\
  Alternates reinforcement-learning exploration with planning over learned numeric action schemas, refitting preconditions and effects from accumulated trajectories; Numeric PDDLGym executes supplied domains through a Gym interface.\
  [Paper](https://arxiv.org/abs/2604.08685) · [Environment code](https://github.com/SPL-BGU/NumericPDDLGym)\
  *Scope and release note: The evaluated learner assumes full, noise-free symbolic states and linear numeric constraints. The linked environment is not a verified release of the complete RAMP training pipeline.*

- **[2026-04-09] Model Space Reasoning as Search in Feedback Space for Planning Domain Generation** — `Related`\
  Builds PDDL action domains from language descriptions and searches alternative revisions using parser errors, plan-validation failures and action landmarks as feedback, evaluating whether generated domains preserve valid plans.\
  [Paper](https://arxiv.org/abs/2604.08712)\
  *Scope and release note: No official implementation destination was verified. April 20 and 21, 2026 are revisions; the entry uses the April 9 first-submission date.*

- **[2026-04-04] Build on Priors: Vision--Language--Guided Neuro-Symbolic Imitation Learning for Data-Efficient Real-World Robot Manipulation** — `Related`\
  Builds a symbolic state-transition graph from demonstrations and vision-language skill labels, synthesizes a PDDL domain with answer-set programming, and uses the learned operators to select relevant observations and controls for imitation learning.\
  [Paper](https://arxiv.org/abs/2604.03759)\
  *Scope and release note: Learns task-level action abstractions alongside skill policies rather than general physical dynamics. No official paper-specific implementation destination was verified.*

- **[2026-03-25] Language Models as Higher-Order Planning Formalizers** — `Related`\
  Generates compact Python programs that expand recurring structure in natural-language tasks into PDDL problem instances, then uses symbolic solvers to plan over the resulting worlds.\
  [Paper](https://arxiv.org/abs/2603.23844)\
  *Scope and release note: Ground-truth domain action rules are supplied, so the generated code formalizes objects, initial states, and goals. The current title belongs to the March 25 submission, originally titled “Language Model Planners do not Scale, but do Formalizers?”; later revisions are not new papers.*

- **[2026-03-11] Novelty Adaptation Through Hybrid Large Language Model (LLM)-Symbolic Planning and LLM-guided Reinforcement Learning** — `Related`\
  Repairs incomplete planning domains by proposing missing operators with preconditions and effects, then generates reward functions and trains control policies to realize the new operators.\
  [Paper](https://arxiv.org/abs/2603.11351) · [Project](https://helenlu66.github.io/hybridLLMguided/) · [Repository](https://github.com/helenlu66/NoveltyAdapt)\
  *Scope and release note: Symbolic operator discovery is distinct from the learned low-level policies. Effect checks use simulator ground truth. Planning and learning source are available with external simulator dependencies and model services; September and October revisions retain the March 11 v1 date.*

- **[2026-02-11] Neuro-Symbolic Synergy for World Modeling** — `Related`\
  Learns weighted Python rules that score candidate next states and rewards, alternating rule refinement with neural-model training on transitions the rules cover poorly.\
  [Paper](https://arxiv.org/abs/2602.10480) · [Repository](https://github.com/tianyi-lab/NeSyS)\
  *Scope and release note: Rules rerank neural candidates rather than supply a complete standalone transition simulator. Rule/evaluation source and saved logs are available; fresh neural inference needs external models. The repository title adds “Interactive,” but the arXiv title is retained.*

- **[2026-02-09] UniPlan: Vision-Language Task Planning for Mobile Manipulation with Unified PDDL Formulation** — `Related`\
  Rewrites learned tabletop PDDL domains to add navigation, door-state effects, and arm-specific constraints, then combines them with visually grounded objects and a compressed topological map. Deterministic syntax-tree transformations create the expanded action model for joint mobile-manipulation planning; navigation rules are supplied rather than learned from interaction.\
  [Paper](https://arxiv.org/abs/2602.08537)

- **[2026-01-12] Executable Ontologies in Game Development: From Algorithmic Control to Semantic World Modeling** — `Related`\
  Expresses survival-game state, action eligibility, and resource updates as declarative event-graph rules, with an interpreter propagating changes and triggering reactions when their conditions become true.\
  [Paper](https://arxiv.org/abs/2601.07964)\
  *Scope and release note: The paper demonstrates handwritten rules and small prototypes; LLM-driven model generation and production-engine integration are future directions. No official implementation destination was verified.*

- **[2025-11-06] GraSP-VLA: Graph-based Symbolic Action Representation for Long-Horizon Planning with VLA Policies** — `Related`\
  Aggregates scene relations across demonstration frames, extracts PDDL action preconditions and effects from relational changes, and uses those operators to coordinate pretrained low-level manipulation policies.\
  [Paper](https://arxiv.org/abs/2511.04357)\
  *Scope and release note: The learned symbolic model describes demonstrated object interactions; it is distinct from the VLA controllers that execute actions. No official paper-specific implementation destination was verified.*

- **[2025-10-23] Using Large Language Models for Abstraction of Planning Domains - Extended Version** — `Related`\
  Prompts a language model to abstract supplied PDDL domains and problems around a stated objective, combining or hiding actions, predicates, and parameters before symbolic and expert checks.\
  [Paper](https://arxiv.org/abs/2510.20258)\
  *Scope and release note: Produces abstract action models from an existing concrete domain. The reported checks do not establish a general proof of abstraction soundness; no paper-specific implementation destination was verified.*

- **[2025-09-30] ExoPredicator: Learning Abstract Models of Dynamic Worlds for Robot Planning** — `Related`\
  Learns Python state predicates and symbolic causal processes with stochastic delays, combining Bayesian inference and language-model proposals to plan around both robot actions and autonomous mechanisms such as heating or falling dominoes.\
  [Paper](https://arxiv.org/abs/2509.26255) · [Repository](https://github.com/BasisResearch/predicators)

- **[2025-09-25] Self-CriTeach: LLM Self-Teaching and Self-Critiquing for Improving Robotic Planning via Automated Domain Generation** — `Related`\
  Generates symbolic planning domains and reuses them to produce problem-plan supervision and step-level rewards, training a planner through self-teaching and self-critique.\
  [Paper](https://arxiv.org/abs/2509.21543) · [Project](https://markli1hoshipu.github.io/Plan_LLM/) · [Partial repository](https://github.com/markli1hoshipu/Plan_LLM)\
  *Scope and release note: The current title is Self-CriTeach; v1 was titled Plan2Evolve. Training/evaluation source is available, but repository documentation still marks automated domain generation pending. Later revisions are not additional papers.*

- **[2025-09-16] From Next Token Prediction to (STRIPS) World Models** — `Related`\
  Learns propositional action models from traces using structured or standard transformers, then extracts symbolic STRIPS preconditions and effects for execution by existing planners.\
  [Paper](https://arxiv.org/abs/2509.13389) · [Repository](https://github.com/TheAeryan/strips-transformer)\
  *Scope and release note: The extracted rules, rather than the neural predictor alone, support symbolic planning. The v1 title included “-- Preliminary Results”; this entry uses the current title and original September 16, 2025 date. Training and PDDL-export source are available.*

- **[2025-06-25] PSALM-V: Automating Symbolic Planning in Interactive Visual Environments with Large Language Models** — `Related`\
  Infers PDDL problem states and action preconditions and effects from visual interaction, maintains competing rule hypotheses, and tests sampled domains through symbolic lookahead and environment execution.\
  [Paper](https://arxiv.org/abs/2506.20097) · [Project](https://psalmv.github.io/)\
  *Scope and release note: Action signatures and low-level execution capabilities are supplied. The project offers demonstrations and supplementary material; no working method-code destination was verified.*

- **[2025-04-22] WALL-E 2.0: World Alignment by NeuroSymbolic Learning improves World Model-based LLM Agents** — `Related`  
  Extracts symbolic environment knowledge from exploration and encodes it as executable rules to align an LLM world model for model-predictive control.  
  [Paper](https://arxiv.org/abs/2504.15785) · [Repository](https://github.com/elated-sawyer/WALL-E)

- **[2025-02-18] Integrating Reinforcement Learning, Action Model Learning, and Numeric Planning for Tackling Complex Tasks** — `Related`\
  Learns numeric PDDL preconditions and effects from Minecraft trajectories, plans with the recovered model, and couples online model learning with reinforcement learning and model-based trajectory shortening.\
  [Paper](https://arxiv.org/abs/2502.13006) · [Repository](https://github.com/SPL-BGU/PolyPlan)\
  *Scope and release note: Uses supplied symbolic state/action mappings. Experiment source is available with external Polycraft, Numeric-SAM, and planner dependencies; this earlier Minecraft study is distinct from the separately listed 2026 RAMP paper.*

- **[2025-02-07] Generating Symbolic World Models via Test-time Scaling of Large Language Models** — `Related`  
  Combines candidate sampling with iterative refinement to generate PDDL domains usable by classical planners.  
  [Paper](https://arxiv.org/abs/2502.04728) · [Project](https://vmlpddl.github.io/) · [Repository](https://github.com/VMLPDDL/VML_PDDL)

- **[2025-02-03] PDE-Controller: LLMs for Autoformalization and Reasoning of PDEs** — `Related`\
  Translates natural-language heat and wave control problems into temporal-logic constraints, proposes intermediate subgoals, and generates Python programs that encode the supplied physical system for simulation and mixed-integer optimization.\
  [Paper](https://arxiv.org/abs/2502.00963) · [Project](https://pde-controller.github.io/) · [Repository](https://github.com/delta-lab-ai/pde-controller)\
  *Scope and release note: Uses known PDE dynamics rather than discovering physical laws. Training and evaluation source are available; utility evaluation additionally requires Gurobi and a separate legacy Python 2/Femformal environment. The June 2025 revision is not a new paper.*

- **[2024-12-31] From Pixels to Predicates: Learning Symbolic World Models via Pretrained Vision-Language Models** — `Related` · **pix2pred**\
  Proposes and evaluates visual predicates with a vision-language model, selects a compact predicate set while learning PDDL-style skill operators, and plans for new goals through the resulting abstract transition model.\
  [Paper](https://arxiv.org/abs/2501.00296)\
  *Scope and release note: Low-level skills and initial goal predicates are supplied; visual predicate classifiers remain neural. December 31, 2024 is the explicit v1 date despite the January identifier; no official implementation destination was verified.*

- **[2024-11-29] PDDLFuse: A Tool for Generating Diverse Planning Domains** — `Related`\
  Fuses PDDL domains and randomizes action preconditions and effects, then executes sampled action sequences to construct reachable goals for evaluating planners on new symbolic transition systems.\
  [Paper](https://arxiv.org/abs/2411.19886)\
  *Scope and release note: This constructs formal domains from supplied ones rather than learning real-world dynamics; generated rules need not preserve physical meaning. No official implementation destination was verified.*

- **[2024-10-30] VisualPredicator: Learning Abstract World Models with Neuro-Symbolic Predicates for Robot Planning** — `Related`\
  Invents Python predicates that combine visual queries with logical computation, learns action preconditions and effects from successful and failed interactions, and uses the resulting abstract transition model for robot planning with supplied motor skills.\
  [Paper](https://arxiv.org/abs/2410.23156) · [Repository](https://github.com/BasisResearch/predicators)

- **[2024-07-17] Leveraging Environment Interaction for Automated PDDL Translation and Planning with Large Language Models** — `Related`\
  Generates PDDL domains and problem descriptions from language, probes discrepancies through exploratory action sequences, and repairs symbolic transition rules using environment feedback.\
  [Paper](https://arxiv.org/abs/2407.12979) · [Repository](https://github.com/BorealisAI/llm-pddl-planning)\
  *Scope and release note: Source and example domains are available; execution requires external planners, validators, and model access. The November 2024 update is a revision of the July submission.*

- **[2024-04-15] Action Model Learning with Guarantees** — `Related` · **VSLAM**\
  Tracks the precondition and effect hypotheses consistent with observed transitions, then extracts symbolic action models that under- or over-approximate the unknown transition system for planning.\
  [Paper](https://arxiv.org/abs/2404.09631)\
  *Scope and release note: The guarantees assume fully observed classical-planning dynamics. Sound models can omit feasible plans, while complete models can admit infeasible ones; no official implementation destination was verified.*

- **[2024-03-22] Safe Learning of PDDL Domains with Conditional Effects -- Extended Version** — `Related` · **Conditional-SAM**\
  Eliminates incompatible action preconditions and conditional-effect hypotheses from observed transitions, then constructs conservative PDDL operators whose plans respect the unknown model under stated assumptions.\
  [Paper](https://arxiv.org/abs/2403.15251)\
  *Scope and release note: Safety is conditional on the paper’s representational and observation assumptions; it is not a general guarantee for learned environments. No official method implementation destination was verified.*

- **[2024-02-16] On Automating Video Game Regression Testing by Planning and Learning** — `Related`\
  Learns and incrementally corrects PDDL gameplay models from instrumented state-change logs, then generates goal-directed regression tests and checks them against the implemented game.\
  [Paper](https://arxiv.org/abs/2402.12393)\
  *Scope and release note: Developers and a planning expert supply predicates, logging, and model corrections. The paper demonstrates a Unity RPG workflow; no official implementation destination was verified.*

- **[2023-12-17] Learning Safe Numeric Planning Action Models** — `Related` · **N-SAM / N-SAM\***\
  Constructs numeric action preconditions from observed-state convex hulls, estimates numeric effects by regression, and translates the learned constraints and updates into executable planning domains.\
  [Paper](https://arxiv.org/abs/2312.10705) · [Repository](https://github.com/SPL-BGU/numeric-sam)\
  *Scope and release note: Safety depends on the stated observation, function-class, and numerical assumptions. Source is available and requires external planning tools; July 2025 is a revision, not a new paper.*

- **[2023-06-22] From Word Models to World Models: Translating from Natural Language to the Probabilistic Language of Thought** — `Related`\
  Translates language into probabilistic programs for inference over possible worlds, including explicit physical simulation and goal-directed planning, and demonstrates extending or constructing small domain models from descriptions.\
  [Paper](https://arxiv.org/abs/2306.12672) · [Example-code repository](https://github.com/gabegrand/world-models)\
  *Release note: The repository archives manually run examples and prompts, not a complete automated world-modeling system.*

- **[2023-05-24] Leveraging Pre-trained Large Language Models to Construct and Utilize World Models for Model-based Task Planning** — `Related`\
  Constructs PDDL action models from language, revises them using syntax checks and human feedback, and delegates task planning to an external symbolic planner.\
  [Paper](https://arxiv.org/abs/2305.14909) · [Project](https://guansuns.github.io/pages/llm-dm) · [Repository](https://github.com/GuanSuns/LLMs-Domain-Models)\
  *Scope and release note: Construction and correction source, example domains, and tasks are available. The household state-to-PDDL-problem conversion script is omitted; model services and planning dependencies are separate.*

- **[2023-01-16] Neuro-Symbolic World Models for Adapting to Open World Novelty** — `Related` · **WorldCloner**\
  Learns condition–effect rules over observed state features, revises their applicability regions when environment mechanics change, and simulates transitions through the updated rules to adapt a neural policy with fewer real interactions.\
  [Paper](https://arxiv.org/abs/2301.06294)

- **[2022-08-12] RLang: A Declarative Language for Describing Partial World Knowledge to Reinforcement Learning Agents** — `Related`\
  Compiles declarative state, effect, and reward specifications into queryable partial world models, allowing reinforcement-learning agents to combine supplied transition knowledge with learned behavior.\
  [Paper](https://arxiv.org/abs/2208.06448) · [Documentation](http://rlang.ai/master/) · [Repository](https://github.com/brownirl/rlang)

- **[2022-04-16] What If: Generating Code to Answer Simulation Questions** — `Related` · **SimQA**\
  Translates chemical-process descriptions and changed conditions into executable DSL programs with variables, loops, and branches, training generation with syntactic similarity and agreement between intermediate program states.\
  [Paper](https://arxiv.org/abs/2204.07835) · [Repository](https://github.com/galprz/SimQA)\
  *Scope and release note: These are question-specific process simulations under supplied textual rules, not recovered chemical kinetics. DSL execution and training source are available; dataset and pretrained-model downloads are external and were not verified.*

- **[2022-03-07] Self-directed Learning of Action Models using Exploratory Planning** — `Related`\
  Uses lifted relational contexts as exploration goals, learns action preconditions from encountered states, derives effects from state differences, and reuses the learned domain for further exploratory planning.\
  [Paper](https://arxiv.org/abs/2203.03485)\
  *Scope and release note: Assumes fully observable deterministic worlds with supplied objects, predicates, action signatures, and types. No official implementation destination was verified.*

- **[2021-12-08] TempAMLSI : Temporal Action Model Learning based on Grammar Induction** — `Related`\
  Converts observed temporal action sequences into classical traces, learns preconditions and effects through grammar induction, and reconstructs durative PDDL operators that support overlapping actions.\
  [Paper](https://arxiv.org/abs/2112.04286)\
  *Scope and release note: Action names and constant durations are supplied; the learned model concerns temporal conditions and effects. No official implementation destination was verified.*

- **[2021-11-09] Learning Numerical Action Models from Noisy Input Data** — `Related` · **PlanMiner-N**\
  Filters noisy action traces, infers arithmetic state changes through symbolic regression, and reconciles rule-based pre-state and post-state descriptions into numeric planning operators.\
  [Paper](https://arxiv.org/abs/2111.04997)\
  *Scope and release note: Learns symbolic transition models from structured traces, with evaluation in supplied planning domains. No official implementation destination was verified.*

- **[2021-03-09] Towards Action Model Learning for Player Modeling** — `Related`\
  Learns STRIPS-style action preconditions and effects from game traces, using failed actions and inferred invariants to refine the Blackout model. Compares recovered rules with reference mechanics to estimate a player’s understanding. The symbolic model represents game transitions but is not guaranteed sound.\
  [Paper](https://arxiv.org/abs/2103.05682)

- **[2020-11-26] AMLSI: A Novel Accurate Action Model Learning Algorithm** — `Related`\
  Queries an environment with feasible and failing action sequences, induces a state machine, and refines lifted PDDL preconditions and effects to support planning from partial or noisy observations.\
  [Paper](https://arxiv.org/abs/2011.13277)\
  *Scope and release note: The model uses a supplied proposition/action vocabulary; no official implementation destination was verified.*

- **[2020-01-30] STRIPS Action Discovery** — `Related`\
  Compiles action-model induction into a planning problem, searches for STRIPS action signatures and effects from execution traces, and validates the recovered schemas on additional problem instances.\
  [Paper](https://arxiv.org/abs/2001.11457)\
  *Scope and release note: The input predicate vocabulary is supplied; action signatures may be unknown. February 2020 and March 2021 updates are revisions, and no official implementation destination was verified.*

- **[2019-12-30] World Programs for Model-Based Learning and Planning in Compositional State and Action Spaces** — `Related`\
  Formulates world-program induction from graph-state transitions, learning graph-rewrite actions and transition feasibility for model-based search, with chemical synthesis planning as the worked application.\
  [Paper](https://arxiv.org/abs/1912.13007)

- **[2019-12-11] Neural-Symbolic Descriptive Action Model from Images: The Search for STRIPS** — `Related` · **DSAMA**\
  Learns discrete states and action clusters from image transitions, fits random-forest transition classifiers, and compiles their decisions into explicit PDDL preconditions and conditional effects.\
  [Paper](https://arxiv.org/abs/1912.05492) · [Repository](https://github.com/guicho271828/latplan)\
  *Scope and release note: The paper reports that large compiled formulas hinder standard planning despite accurate predictions. The shared LatPlan repository spans multiple papers; current code is not a pinned reproduction of this study.*

- **[2017-04-29] Classical Planning in Deep Latent Space: Bridging the Subsymbolic-Symbolic Boundary** — `Related` · **LatPlan**\
  Encodes images as propositional states and plans between visual goals using either an enumerated PDDL transition model or a learned neural successor function, then decodes intermediate states for inspection.\
  [Paper](https://arxiv.org/abs/1705.00154) · [Repository](https://github.com/guicho271828/latplan)\
  *Scope and release note: The PDDL variant enumerates observed transitions rather than learning generalized action rules; the neural variant uses an implicit successor model. The reported v1 is April 29, 2017, despite the May identifier.*

## Benchmarks and evaluation

- **[2026-12-30] StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving** — `Benchmark`\
  Combines reconstructed street assets, programmable traffic policies, Bullet state updates, and synchronized rendering behind a step/reset interface for closed-loop evaluation of driving agents.\
  [Paper](https://arxiv.org/abs/2612.47804) · [Project](https://zju3dv.github.io/StreetWorld/) · [Repository](https://github.com/zju3dv/StreetWorld) · [Assets](https://huggingface.co/datasets/lvchangfu/streetworld-benchmark)\
  *Scope and release note: The benchmark supplies executable environments rather than learning their dynamics. Simulator source and asset listings are available; deployment requires CUDA/rendering dependencies and external scene assets. Project coverage claims exceed the paper’s, and no full deployment was reproduced.*

- **[2026-12-29] MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World** — `Benchmark`\
  Evaluates teams building specified structures in a shared Minecraft world, measuring final block placement and rendered-view fidelity against blueprints while retaining execution traces for coordination analysis.\
  [Paper](https://arxiv.org/abs/2612.46738) · [Project](https://masbench-project.netlify.app/) · [Repository](https://github.com/YsTvT/MAS-World) · [Dataset](https://huggingface.co/datasets/YsTuT/MAS-World)\
  *Scope and release note: MAS-World supplies game dynamics and tests state-grounded construction rather than world-model synthesis. Evaluation/data-reader source and dataset listings are available; full runs require a separate Minecraft server, Java/Node dependencies, and model access. Training jobs and weights are omitted.*

- **[2026-12-29] HomeHazard3D: Benchmarking Robot Safety and Reliabilityin Reconstructed 3D Household Scenes** — `Benchmark`\
  Compiles image-grounded object, support, and hazard specifications into interactive OmniGibson scenes, revises them through independent audits and physical rollouts, and measures risky actions and task failures.\
  [Paper](https://arxiv.org/abs/2612.46049)\
  *Scope and release note: HomeHazard3D evaluates agents in reconstructed executable environments with supplied physics. The arXiv title’s “Reliabilityin” spelling is preserved. No official implementation or dataset destination was verified.*

- **[2026-12-28] CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis** — `Benchmark`\
  Pairs intended-shot recordings with seekable Three.js reference programs, checks world events and their camera visibility, and separately scores generated videos for task completion and fidelity to rendered guides.\
  [Paper](https://arxiv.org/abs/2612.45348)\
  *Scope and release note: CodeWorld-Bench evaluates executable scene construction and downstream rendering, including controlled event edits. The paper states that code and data are released, but no official download destination was verified on the inspected pages.*

- **[2026-12-28] webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?** — `Benchmark`\
  Tests whether agents can reconstruct live applications through black-box interaction, using linked checks of browser behavior, service responses, and persistent database changes to reject frontend-only replicas.\
  [Paper](https://arxiv.org/abs/2612.44359) · [Project](https://webprogrambench.com/) · [Repository](https://github.com/NJUNLP/webProgramBench)\
  *Scope and release note: Evaluates executable application behavior rather than screenshot matching alone. The paper covers 40 applications; released image catalogs cover 20. Harness and evaluation source are available, requiring Docker, PostgreSQL, model services, and access to external GHCR images.*

- **[2026-12-24] 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements** — `Benchmark`\
  Tests generated browser games against the requirements still active at each saved build, using prepared states, player inputs, and observed effects to track regressions and distinguish requested rule changes from failures.\
  [Paper](https://arxiv.org/abs/2612.41291) · [Project](https://3dgameagentbench.github.io/) · [Repository](https://github.com/suyoumo/3DGameAgentBench)\
  *Scope and release note: Evaluates executable game mechanics across 65 games and 529 requests. Runner, evaluator, and synthetic examples are available; full benchmark inputs, scoring packs, submissions, browser dependencies, and model services are separate. Some verdicts use model judges rather than deterministic checks alone.*

- **[2026-12-23] Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space** — `Benchmark`\
  Evaluates metric-scale Blender programs reconstructed from real images, then tests whether plans developed in reconstructed driving, navigation, and manipulation scenes transfer to the original simulator or physical setup.\
  [Paper](https://arxiv.org/abs/2612.39846) · [Project](https://ganwanshui.github.io/Spatial-Coding-First-Exam/) · [Repository](https://github.com/GANWANSHUI/Spatial-Coding-First-Exam)\
  *Scope and release note: The simulation and action-transfer studies establish the executable-world connection beyond static reconstruction. Scoring, replay, example programs, and model-evaluation source are available; full datasets, Blender, scoring dependencies, and model access are separate.*

- **[2026-12-22] Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning** — `Benchmark`\
  Evaluates coding agents on supplied humanoid worlds with controlled access to simulator source, motion abstractions, and controller-training tools. Its hardware loop uses observed failures to modify simulation disturbances and revise executable skills before redeployment.\
  [Paper](https://arxiv.org/abs/2612.37604) · [Project](https://jaraxxus-me.github.io/BoTBench/)\
  *Scope and release note: BoTBench defines 20 task domains, with preliminary simulation results on eight. BoTSys explicitly refines simulation as well as policy code; the project page does not establish a released benchmark or deployment implementation.*

- **[2026-12-21] GRACE-Bench: Can Coding Agents Make Game Systems Work Together?** — `Benchmark`\
  Evaluates repairs and extensions to Godot games with runtime checks of mechanics and cross-system behavior. Probes drive shared world state through spawning, movement, resource, and lifecycle events to expose failures that isolated mechanism checks miss.\
  [Paper](https://arxiv.org/abs/2612.34164) · [Tasks and evaluation resources](https://huggingface.co/datasets/skylenage-ai/GraceBench)\
  *Scope and release note: Supplied game worlds and executable checks evaluate behavioral modifications rather than learned dynamics. Task archives and verifier resources are listed; running them requires Godot and Docker/Harbor dependencies.*

- **[2026-12-21] ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?** — `Benchmark`\
  Tests black-box reconstruction of 37 GUI and terminal applications through complete interaction episodes. A shared interface drives references and generated replicas; frontend behavior and backend-state checkpoints must all match within each scenario.\
  [Paper](https://arxiv.org/abs/2612.33947) · [Project](https://lab.einsia.ai/programbench-pro) · [Repository](https://github.com/Einsia/ProgramBench-Pro) · [Task assets](https://huggingface.co/datasets/Einsia/ProgramBench-Pro)\
  *Scope and release note: Included for executable app-behavior reconstruction, not generic feature coding or screenshot similarity. Task and verifier source are available; runs require Linux, Docker, external reference assets, and model access.*

- **[2026-12-21] Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization** — `Benchmark`\
  Asks coding agents to implement board-game state and rule engines from written specifications, then compares submitted and reference engines under identical action histories chosen to exercise interacting rules.\
  [Paper](https://arxiv.org/abs/2612.34655) · [Placeholder repository](https://github.com/NineAbyss/BG-100)\
  *Scope and release note: BG-100 evaluates executable environment rules, legal actions, turn progression, and outcomes rather than generic code correctness. The author-linked repository contains a coming-soon notice; no runnable benchmark release was verified.*

- **[2026-12-21] Image-Space Physical Problem Solving** — `Benchmark`\
  Tests image editors on paired physical puzzles by extracting added stroke geometry and executing it in the original simulated scene. Separate conditions compare intervention construction, physical choice, supplied-solution reproduction, and visual matching.\
  [Paper](https://arxiv.org/abs/2612.35777)\
  *Scope and release note: WISP-Physics uses fixed Pymunk worlds and goal predicates; it evaluates executable interventions rather than image similarity alone. Unreadable outputs and geometry-extraction errors limit the conclusions. No official benchmark release was verified.*

- **[2026-12-20] Plan Length Is Not Difficulty: Matched Planning Tasks and Weisfeiler-Leman Limits for Learned Heuristics** — `Benchmark` · **Trident**\
  Generates matched STRIPS planning tasks with equal optimal plan lengths but different dependencies and dead ends. Replayed witness plans and landmark lower bounds certify length, allowing search difficulty and representation limits to be studied separately.\
  [Paper](https://arxiv.org/abs/2612.33608) · [Partial release](https://github.com/khvedant02/pddl-twins)\
  *Scope and release note: The release supplies sample PDDL tasks, certificates, run records, and checking scripts. The task generator, experiment pipeline, and remaining matched tasks are not included.*

- **[2026-12-20] Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation** — `Benchmark`\
  Generates editable robot-task packages containing scene, physical mechanisms, controls, reset logic, and deterministic scoring code. Independent critics review the packages, which form RoboCha-40 and support versioned task edits and robot-agent evaluation.\
  [Paper](https://arxiv.org/abs/2612.33569) · [Project](https://ys-imtech.github.io/projects/EmbodiedStudio/) · [Repository](https://github.com/YS-IMTech/EmbodiedStudio) · [Benchmark packages](https://huggingface.co/datasets/ysmikey/RoboCha-40)\
  *Scope and release note: Uses Blender and Isaac Sim to construct executable tasks under supplied engine dynamics. Authoring/evaluation source and benchmark package listings are available; deployment requires a compatible Linux GPU host, simulator dependencies, downloaded assets, and model access.*

- **[2026-12-20] W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents** — `Benchmark`\
  Synthesizes six legacy-style enterprise applications with database state, business logic, and interactive views, then refines them using automated checks. Successful workflows seed 165 tasks whose verifiers compare resulting application-state changes.\
  [Paper](https://arxiv.org/abs/2612.33378)\
  *Scope and release note: Evaluates agents in generated executable applications; fidelity to the original enterprise systems is not independently established. No official benchmark or implementation destination was verified.*

- **[2026-12-18] Pirates of America: A Simulated Environment for Evaluating Agentic Systems in Conflict Scenarios** — `Benchmark`\
  Supplies a naval grid-world simulator with persistent resources, limited visibility, and ordered action resolution for evaluating single- and multi-agent planning. Candidate actions are checked on cloned states before commitment; trace-derived strategies test how agent procedures affect later play.\
  [Paper](https://arxiv.org/abs/2612.31562) · [Placeholder repository](https://github.com/yaitalam/Pirates-of-America)\
  *Scope and release note: The simulator provides the world rules; extracted strategies do not synthesize new dynamics. The official repository contains only a notice that public release is pending approval.*

- **[2026-12-18] Thaw: A Continuous-Time World for Cooperative AI Research** — `Benchmark`\
  Provides a deterministic cooperative world with configurable resource rules, threats, and observation limits, comparing agents under paused and moving clocks while recorded episodes support replay and counterfactual branches.\
  [Paper](https://arxiv.org/abs/2612.31169) · [Repository](https://github.com/jeffreykentjr/thaw)\
  *Scope and release note: Supplies executable world rules rather than learning them. Simulator, scenario, adapter, and viewer source plus a desktop game release are available; building and model evaluation require separate toolchains and model access. No episode was run.*

- **[2026-12-17] DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language** — `Benchmark`\
  Evaluates coding agents that reconstruct executable Blender driving scenes from video or an image with language, scoring time-dependent fidelity, geometry, ego motion, and traffic plausibility before testing edited scenes with driving policies.\
  [Paper](https://arxiv.org/abs/2612.29442) · [Project](https://h-embodvis.github.io/DriveMirror/) · [Repository](https://github.com/H-EmbodVis/DriveMirror)\
  *Scope and release note: Benchmark annotations, rubric banks, prompts, generation tasks, and evaluation source are available. Original driving recordings are not redistributed; full use requires external datasets, Blender, an agent harness, and model access.*

- **[2026-12-17] GameEvoBench: Evaluating Multimodal Coding Agents under Evolving Game Requirements** — `Benchmark`\
  Evaluates successive edits to playable Godot games as mechanics are added, changed, or withdrawn, combining behavioral validators with gameplay-image checks against the requirements active at each stage.\
  [Paper](https://arxiv.org/abs/2612.28293) · [Project](https://zhouthic13.github.io/GameEvoBench-website/)\
  *Scope and release note: Included for checks of generated interaction rules, state transitions, and player feedback. The project provides benchmark details and demonstrations; no official task or implementation download destination was verified.*

- **[2026-12-16] 3DSceneBench: Can Coding Agents Build Functional and Versatile 3D Worlds?** — `Benchmark`\
  Tests whether one agent-built simulated room supports varied object interactions and multistage activities, comparing geometry, appearance, and executed outcomes with a human-checked reference world.\
  [Paper](https://arxiv.org/abs/2612.25847) · [Project](https://pranalabs.github.io/3DSceneBench/) · [Repository](https://github.com/PranaLabs/3DSceneBench)\
  *Scope and release note: Evaluates constructed worlds using supplied simulation, not learned laws. Grading source and the seven-room mini release are documented; the remaining 42 rooms are pending. Full evaluation requires external assets, perception models, and simulation dependencies.*

- **[2026-12-16] Can LLM Agents Design Real Machines? A Reference-Free Benchmark for Mechanical Assemblies** — `Benchmark` · **WatchYourSTEP**\
  Evaluates agent-designed mechanical assemblies with deterministic geometry, motion, load, and assembly checks, including admissible joint motion and collision sweeps through required ranges.\
  [Paper](https://arxiv.org/abs/2612.26367) · [Project](https://maxileutschafft.github.io/WatchYourStep/) · [Tasks and harness](https://github.com/maxileutschafft/WatchYourStep-code)\
  *Scope and release note: Included for executable mechanism checks beyond static CAD similarity. Tasks, agent tools, and submission-client source are available; the full validator runs on the benchmark server and is not supplied in this repository.*

- **[2026-12-16] Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?** — `Benchmark`\
  Uses browser-executable toy environments to separate perception and control from hidden-state exploration and action-effect rule induction, with visual observations and checked interaction outcomes.\
  [Paper](https://arxiv.org/abs/2612.26079) · [Repository](https://github.com/bijiaxihh/Toy-Challenge)\
  *Scope and release note: Coding agents construct the supplied Three.js/Canvas tasks, with Rapier physics where needed; evaluated agents act inside them rather than generate the world model. Task, oracle, verifier, and runner source are available; execution requires browser/container dependencies.*

- **[2026-12-16] ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation** — `Benchmark`\
  Uses a shared PDDL task specification to generate block-manipulation demonstrations, execute hierarchical skills in physics simulation, and evaluate policies with state predicates and controlled task holdouts.\
  [Paper](https://arxiv.org/abs/2612.27334) · [Repository](https://github.com/allenai/ToyBlocks)\
  *Scope and release note: Supplies executable task models and physical worlds rather than learning their dynamics. Generation, training, and evaluation source are available; running the framework requires Isaac Sim/Isaac Lab, external assets, and compatible GPUs.*

- **[2026-12-15] Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle** — `Benchmark`\
  Evaluates how visual driving policies change surrounding traffic in reconstructed, rendered scenes. Explicit car-following and lane-change rules make background vehicles react to ego actions, while matched initial states and time windows support comparisons of traffic disturbances and collision aftermath. Supplies reactive dynamics for evaluation rather than learning them.\
  [Paper](https://arxiv.org/abs/2612.24753)

- **[2026-12-15] MATE-CAD: Mechanical Assembly Testing and Evaluation for CAD Generation** — `Benchmark`\
  Scores generated CAD programs for part geometry, connectivity, physical consistency, and joint motion, and tests mechanisms against executable specifications that vary design parameters and drive inputs.\
  [Paper](https://arxiv.org/abs/2612.24648) · [Project](https://562590763.github.io/MATE-CAD-Benchmark/) · [Repository](https://github.com/562590763/MATE-CAD-Benchmark)\
  *Scope and release note: The behavior-specification and motion tests establish the executable-world connection. Scoring source and 57 functional cases are available; CAD backend dependencies and separate assembly archives are required for broader evaluation.*

- **[2026-12-15] Can LLMs Plan Without PDDL Post-Training?** — `Benchmark`\
  Audits public Olmo 3 training corpora and compares post-training checkpoints on 977 supplied IPC planning tasks. Generated action sequences are checked against domain schemas and validated with VAL, separating plan validity from simple answer matching.\
  [Paper](https://arxiv.org/abs/2612.25471)\
  *Scope and release note: Evaluates reasoning in existing PDDL transition systems rather than learning or synthesizing those systems. Corpus searches do not rule out indirect exposure through related puzzles. No paper-specific implementation destination was verified.*

- **[2026-12-14] An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems** — `Benchmark`\
  Evaluates sequential diagnosis and repair through programmatically instantiated engineered systems, injected faults, and costed interventions whose observations and restored functions are computed by simulation.\
  [Paper](https://arxiv.org/abs/2612.22815)\
  *Scope and release note: Supplies the environment mechanisms rather than learning them. An LLM translates between natural-language actions and the simulator, so the interface is not fully deterministic. No official implementation destination was verified.*

- **[2026-12-14] 4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling** — `Benchmark`\
  Tests whether coding agents can reconstruct an observed Blender world and continue its evolution toward a goal, scoring scene construction separately from transitions with program checks and multiple rendered views.\
  [Paper](https://arxiv.org/abs/2612.22564)\
  *Scope and release note: Allows keyframes, procedural animation, and physical solvers; it does not require learned dynamics. The paper-linked dataset returned HTTP 401 during verification, so only the paper is linked.*

- **[2026-12-14] Ontology-Guided Memory for Consequence-Aware Visual Task Planning** — `Benchmark`\
  Introduces PackGAME, which executes packing and delivery plans in physics simulation and scores breakage against delivery time; OntoGAME retrieves past outcomes to calibrate a plan-cost proxy.\
  [Paper](https://arxiv.org/abs/2612.21501)\
  *Scope and release note: Included for state-grounded evaluation under supplied physics. The agent’s memory and cost estimator do not synthesize transition laws, and the physics simulator evaluates final plans rather than every internal draft. No implementation destination was verified.*

- **[2026-12-14] PhysAgentGym: Physical-Law Verifiers for Training Small Code-Reasoning Agents** — `Benchmark`\
  Tests agents that write and execute Python simulations of point-mass mechanics, then revise them using trajectory checks compiled from physical-law statements. Exact solutions are withheld from agents and verifiers and used for auditing. Also trains smaller models on verifier-selected rollouts; task data, verifier, and training source are available.\
  [Paper](https://arxiv.org/abs/2612.23406) · [Project](https://lamawmouk.github.io/PhysAgentGym/) · [Repository](https://github.com/lamawmouk/PhysAgentGym)

- **[2026-12-13] Seeing Is Not Repairing: Benchmarking Feedback for 3D Programs** — `Benchmark`\
  Introduces SeeFixBench, which injects structural and joint-motion defects into executable Three.js asset programs and measures how controlled verifier feedback helps agents repair them.\
  [Paper](https://arxiv.org/abs/2612.20801) · [Author-linked prototype](https://github.com/jwj1342/SeeFixBench)\
  *Scope and release note: The linked repository identifies itself as TurnItOver and exposes rendering, checking, and repair infrastructure. Its documentation describes smaller preliminary experiments and incomplete verifier training; the paper’s full benchmark and trained verifiers were not verified released.*

- **[2026-12-12] BlenderArena: A Professional-Pipeline Benchmark for 3D Agents** — `Benchmark`\
  Evaluates Blender asset handoffs across modeling, rigging, animation, and playable-character integration, checking native deliverables for structural validity, motion fidelity, and downstream usability.\
  [Paper](https://arxiv.org/abs/2612.19785) · [Repository](https://github.com/SeeleAI/BlenderArena) · [Task dataset](https://huggingface.co/datasets/SEELE-AI/BlenderArena)\
  *Scope and release note: Included for executable articulation, motion, and engine-integration tasks within a broader graphics benchmark; it does not evaluate learned world dynamics. Evaluator and container source plus task listings are available, with external runtimes and model services required; no evaluation was reproduced.*

- **[2026-12-12] ChemVerse: Benchmarking Scientific Discovery within Random Worlds** — `Benchmark`\
  Generates hidden chemical reaction worlds with explicit laboratory state and operating rules, then evaluates agents on experiments, constrained synthesis, and recognizing infeasible goals against simulator ground truth.\
  [Paper](https://arxiv.org/abs/2612.19752) · [Environment repository](https://github.com/FutureAGI/Xenoverse) · [Agent and evaluation source](https://github.com/WorldEditors/chemical_discovery_agents)\
  *Scope and release note: Reaction rules and chemical properties define synthetic worlds, not validated real chemistry. Environment and agent source are available; evaluation requires dependencies and model services, and no benchmark run was reproduced.*

- **[2026-12-12] CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication** — `Benchmark`\
  Separately tests executable scene reconstruction, response simulation, control, and diagnosis, measuring submitted programs against geometry, motion, new inputs, and physical outcomes.\
  [Paper](https://arxiv.org/abs/2612.19738) · [Project](https://caesr-bench.github.io/)\
  *Scope and release note: Tasks distinguish replaying observations from predicting responses to new controls. The project is accessible, but its linked implementation repository returned HTTP 404; no runnable benchmark release was verified.*

- **[2026-12-11] A$\tau$A: A Benchmark for Multi-Agent Interaction in Agentic Economies** — `Benchmark`\
  Evaluates interacting user and provider agents in a shared flight-booking world whose inventory changes with purchases, scoring completed bookings against hidden budgets, preferences, and attainable joint outcomes.\
  [Paper](https://arxiv.org/abs/2612.19026) · [Project](https://dvattk.github.io/ataua/) · [Placeholder repository](https://github.com/dvattk/AtauA-bench)\
  *Scope and release note: This supplies a stateful marketplace for evaluating decisions rather than learning its dynamics. The paper-linked repository is empty; the project page is an announcement, not a runnable benchmark release.*

- **[2026-12-10] Physics First Exam: Can Frontier Agents Complete Foundational Physics Experiments?** — `Benchmark`\
  Tests agents in code-driven 3D laboratories where JavaScript physics backends govern apparatus and noisy measurements, requiring visual interaction and experimental procedures, including measurement of altered constants.\
  [Paper](https://arxiv.org/abs/2612.17605)\
  *Scope and release note: The benchmark supplies executable laboratory laws and checks outcomes; it does not evaluate simulator synthesis. No official implementation destination was verified.*

- **[2026-12-09] RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring** — `Benchmark`\
  Constructs interactive digital twins from single images and synthesizes deterministic scoring programs over simulator state, evaluating robot policies through physical milestones, terminal success, and continuous task progress.\
  [Paper](https://arxiv.org/abs/2612.15479) · [Project](https://robotarena360.github.io/) · [Repository](https://github.com/pcseanlo/RobotArena360) · [Scene assets](https://huggingface.co/datasets/pcseanlo/RobotArena360_Assets)\
  *Scope and release note: The simulator supplies dynamics while generated programs score state. Evaluation source and scene-asset listings are available, with external simulator and policy dependencies; current repository defaults differ from the paper’s protocol.*

- **[2026-12-09] RoboExam: A Shared-Task Benchmark for Robotic Components and Systems** — `Benchmark`\
  Evaluates robot agents, video predictors, and policies on shared manipulation tasks, then replays decisions from restored simulator states to test whether forecasts support executable corrections under fixed physical goals and action budgets.\
  [Paper](https://arxiv.org/abs/2612.15228)\
  *Scope and release note: Included for restored-state planning and executable-repair evaluation; simulation dynamics are supplied and forecasting models are neural. No official implementation destination was verified.*

- **[2026-12-08] CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs** — `Benchmark`\
  Tests generated standalone robot programs under altered development inputs and deployment scenes, separately grading task completion and persistent safety violations from executed trajectories and privileged simulator state.\
  [Paper](https://arxiv.org/abs/2612.13899)\
  *Scope and release note: Isaac Sim supplies the world dynamics; generated programs control the robot. The benchmark checks physical state and rollout invariants, and the paper-linked repository was unavailable during verification.*

- **[2026-12-07] WorldTruth: Benchmarking Failure Fidelity in Robotic World Models** — `Benchmark`\
  Builds reusable robot-failure programs through simulation and agent review, then compares generated futures with executed failures to test whether world models preserve failed actions and their consequences.\
  [Paper](https://arxiv.org/abs/2612.11851) · [Project](https://worldtruth-benchmark.github.io/) · [Placeholder repository](https://github.com/worldtruth-benchmark/WorldTruth)\
  *Scope and release note: Included for executable failure-template construction and simulator-grounded evaluation. The repository contains only a license; benchmark and harness implementation availability was not established.*

- **[2026-12-07] VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures** — `Benchmark`\
  Compiles object, entity, and scene specifications into material-specific simulations and evaluates generated futures against their trajectories, with appearance translation and physical-observable scoring.\
  [Paper](https://arxiv.org/abs/2612.11319)\
  *Scope and release note: The benchmark supplies reference dynamics rather than learning executable models; photorealistic translation and tracking introduce separate evaluation assumptions. No official implementation or dataset destination was verified.*

- **[2026-12-07] UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification** — `Benchmark`\
  Evaluates generated playable games through requirement-linked action trajectories and checkpoints, separating evidence collection from review of mechanics, state progression, and runtime behavior.\
  [Paper](https://arxiv.org/abs/2612.10323)\
  *Scope and release note: This evaluates executable game systems, not ordinary code completion. Checkpoint judgments use visual and runtime evidence; no official implementation destination was verified.*

- **[2026-12-06] Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth** — `Benchmark`\
  Tests experimental discovery in six hidden-rule simulations, scoring both submitted policies and executable outcome predictors against held-out engine behavior and counterfactual interventions.\
  [Paper](https://arxiv.org/abs/2612.09581) · [Repository](https://github.com/xieTwim/Lab-Games) · [Session records](https://huggingface.co/datasets/xieTwim/Lab-Games)\
  *Scope and release note: Launcher, tests, and sealed environment archives are available; session records are gated. Predictor agreement measures tested mechanisms, not unrestricted world-model correctness.*

- **[2026-12-05] The Idea Gap: Why Open LLM Agents Fail New Environments** — `Benchmark`\
  Replays agent failures in unseen games and compares supplied engine simulators, generated step functions, fitted rule libraries, and task hints to diagnose the limits of model-based planning.\
  [Paper](https://arxiv.org/abs/2612.08999) · [Repository](https://github.com/maestrosatyam/arc-prize-2026)\
  *Scope and release note: The real-engine simulator is a privileged diagnostic; generated models are checked on limited observed transitions. Analysis and study records are available, but live reruns need external games, models, and dependencies.*

- **[2026-12-05] LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?** — `Benchmark`\
  Places agents in software, games, and robot simulations that continue advancing during deliberation, aligning actions and world events on one clock for state-grounded outcome and timing checks.\
  [Paper](https://arxiv.org/abs/2612.08593)\
  *Scope and release note: The benchmark supplies live environments rather than learned or generated world models. The paper-linked repository was unavailable during verification.*

- **[2026-12-05] GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement** — `Benchmark`\
  Requires agents to probe games without source access and construct runnable replicas, scores interaction logic separately from rendering, and evolves reconstruction strategies using functional feedback.\
  [Paper](https://arxiv.org/abs/2612.08539) · [Announcement repository](https://github.com/learnmorezhan/GameRecon)\
  *Scope and release note: GameRecon-Bench and ReconEvolve-rsi are described in one paper. The repository offers documentation and comparison videos; task packages, evaluators, and the reconstruction framework remain pending.*

- **[2026-12-03] TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation** — `Benchmark`\
  Authors physical scenarios with explicit equations and a rigid-body simulator, then compares tracked video trajectories against admissible simulated references for path, law, motion, and event-timing errors.\
  [Paper](https://arxiv.org/abs/2612.06538)\
  *Scope and release note: This version validates the measurement pipeline on controlled clips; video-generator scores remain pending, and tracking errors cause false positives. No official implementation or dataset destination was verified.*

- **[2026-12-02] CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models** — `Benchmark`\
  Transfers unsafe interactions from dashcam footage into generated driving videos, uses an agent to reconstruct simulator logs, and evaluates ego policies while replaying the recovered surrounding-vehicle trajectories.\
  [Paper](https://arxiv.org/abs/2612.03058) · [Project](https://kensukenk.github.io/CrashTransfer/) · [Gated scene dataset](https://huggingface.co/datasets/nvidia/PhysicalAI-Autonomous-Vehicles-Halos-Scenario-Transfer)\
  *Scope and release note: Non-ego trajectories are fixed during policy evaluation, not reactive traffic models. The linked 26.12 release lists 379 scene archives, distinct from the paper's 235-scenario evaluation; access conditions and external AlpaSim/NuRec dependencies apply, and no replay was run.*

- **[2026-12-02] Measuring Agentic Physical Reasoning** — `Benchmark` · **APRO**\
  Separates physical-property inference, prediction from prior trials, and active experimentation in supplied simulators, using hidden physical state and task outcomes to evaluate agent reasoning.\
  [Paper](https://arxiv.org/abs/2612.03204) · [Project](https://kyunnilee.github.io/blog/2026/apro/) · [Repository](https://github.com/Kyunnilee/apro)\
  *Scope and release note: The benchmark supplies executable worlds rather than learning them. Evaluation and interaction source are available; data, simulator runtimes, and model services are separate dependencies.*

- **[2026-12-02] ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments** — `Benchmark`\
  Evaluates agents in simulated companies with persistent enterprise records, scripted colleagues, timed events, and executable checks on intermediate states, obligations, and prohibited changes.\
  [Paper](https://arxiv.org/abs/2612.04464)\
  *Scope and release note: Supplies the stateful worlds and response rules rather than learning them. No official benchmark implementation destination was verified.*

- **[2026-12-01] PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization** — `Benchmark`\
  Evaluates executable Blender previsualizations at three levels of detail, separately measuring proxy correctness, downstream rendering fidelity, and fulfillment of the final video task.\
  [Paper](https://arxiv.org/abs/2612.02018) · [Project](https://previsworld.github.io) · [Repository](https://github.com/PrevisWorld/PrevisWorld)\
  *Scope and release note: Evaluation source, task definitions, and rubrics are available. Reference media must be prepared separately, and generation/judging requires external engines and model services.*

- **[2026-12-01] 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities** — `Benchmark`\
  Tests generated games through executable prototypes, asset integration, and repeated playtesting, using runtime evidence to distinguish missing mechanics from working but incomplete builds.\
  [Paper](https://arxiv.org/abs/2612.01413) · [Benchmark repository](https://github.com/YF0224/GameFactory-3A-game-bench) · [Framework](https://github.com/OpenDCAI/GameFactory-3A)\
  *Scope and release note: Benchmark tasks, rubrics, and generation/evaluation source are available; engines, model services, and large game assets are separate dependencies. This is distinct from the earlier 3AGameFactory-Motion paper.*

- **[2026-12-01] RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?** — `Benchmark`\
  Tests whether agents reconstruct usable simulator scenes, objects, and demonstrations from real observations, checking loading, contact stability, articulation, grasping, and robot replay separately from visual fidelity.\
  [Paper](https://arxiv.org/abs/2612.00957) · [Project](https://robosimready.github.io) · [Repository](https://github.com/RoboSimReady/code)\
  *Scope and release note: Generation and evaluation source are available; benchmark archives, simulator installations, and model services are external. The abstract page reports December 1 for v1 despite a November 30 search listing.*

- **[2026-11-30] Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models** — `Benchmark`\
  Evaluates sketch-to-Exudyn program generation using an intermediate mechanical representation and checks execution, system topology, physical parameters, and simulated trajectories against reference models.\
  [Paper](https://arxiv.org/abs/2611.41871) · [Repository](https://github.com/tmoeltnerUIBK/sketch2sim)\
  *Scope and release note: Code, prompts, sketches, and analysis artifacts are available; execution requires Exudyn, model backends, and rendering dependencies.*

- **[2026-11-30] WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation** — `Benchmark`\
  Builds and validates executable manipulation references, repairs evaluation tools under fixed scoring rules, and compares model rollouts through geometry, interaction, and continuous action measurements.\
  [Paper](https://arxiv.org/abs/2611.41757) · [Project](https://alibaba-damo-academy.github.io/WorldOlympiad/) · [Repository (v2)](https://github.com/alibaba-damo-academy/WorldOlympiad/tree/v2)\
  *Scope and release note: The executable-world connection is its scene-generation and physics-verification harness. The v2 source requires separate simulator assets, model weights, services, and GPU runtimes.*

- **[2026-11-30] GameRecreationBench: Can Multimodal Coding Agents Recreate Games through Interactive Play?** — `Benchmark`\
  Tests whether agents can infer game behavior through screen-and-input interaction and reproduce it in standalone Godot programs, using matched gameplay scenarios to compare mechanics and progression.\
  [Paper](https://arxiv.org/abs/2611.41733) · [Project](https://GameRecreationBench.github.io) · [Repository](https://github.com/GameRecreationBench/GameRecreationBench)\
  *Scope and release note: Harness and evaluation source are available; reference-game packages, Godot/runtime components, and external model services are required.*

- **[2026-11-30] RIFT: How Faithfully Can Agents Reconstruct Interactive Worlds?** — `Benchmark`\
  Evaluates single-image reconstruction into executable simulator scenes across appearance, geometry, articulation, reproducibility, and robot-contact interaction.\
  [Paper](https://arxiv.org/abs/2611.41314) · [Project](https://rift-team.github.io) · [Repository](https://github.com/JunhaoWu7/RIFT)\
  *Scope and release note: Source and evaluation configurations are available. The public data provides 34 complete tasks; 66 additional tasks require separately obtained ScanNet++ assets and local generation.*

- **[2026-11-30] ClayBench: Evaluating Text-to-Clay-to-Video Generation** — `Benchmark`\
  Evaluates agent-written Three.js and Blender temporal scene programs and their generative video renders against a shared checklist, separating construction errors from rendering failures across controlled spatial and temporal constraints.\
  [Paper](https://arxiv.org/abs/2611.40848) · [Project](https://mrakas.github.io/claybench/) · [Announcement repository](https://github.com/Mrakas/claybench) · [Gated benchmark data](https://huggingface.co/datasets/marcuskwan/ClayBench)\
  *Scope and release note: The benchmark evaluates code-built motion and camera timelines rather than learned physical dynamics. Project demonstrations and a gated benchmark-data listing are available; evaluation code is marked coming soon. Dataset contents and complete reproduction were not verified.*

- **[2026-11-29] FoLaSim: A Form-Law Twin Simulator for Dynamics Understanding in World Action Models** — `Benchmark`\
  Constructs simulator mechanisms that preserve a physical law across different forms or vary the law within one form, then tests forecast responses to controlled interventions using motion and effort.\
  [Paper](https://arxiv.org/abs/2611.39527)\
  *Scope and release note: Certified twins are built on MuJoCo and explicit model descriptions; the benchmark supplies physical laws rather than learning them. No official implementation destination was verified.*

- **[2026-11-28] AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?** — `Benchmark`\
  Evaluates generated playable games against reference games using synchronized play traces, human ratings, and a learned reviewer, with separate analyses of mechanics and player experience.\
  [Paper](https://arxiv.org/abs/2611.38800) · [Project](https://bench.cardinal-agi.com/aaaworld)\
  *Scope and release note: The project exposes benchmark results; no standalone official implementation destination was verified. The benchmark evaluates constructed interactive worlds rather than learned dynamics.*

- **[2026-11-28] VEDIT-Bench: A Unified Benchmark for Evaluating Coding Agents on Programmatic Video Editing from Undescribed Instructions** — `Benchmark`\
  Tests reconstruction and editing of executable dynamic scenes from rendered videos, measuring whether explicit edits propagate to dependent behavior while preserving unaffected content.\
  [Paper](https://arxiv.org/abs/2611.38660) · [Project](https://haoyuyao.github.io/VEDIT-Bench) · [Repository](https://github.com/HaoyuYao/VEDIT-Bench)\
  *Scope and release note: Its physical and rule-governed animation tasks qualify; static charts and ordinary interface edits alone would not. Evaluation source is available, with benchmark data and model services required separately.*

- **[2026-11-28] FireGround: Benchmarking Embodied Decision-Making in Dynamic Residential Fires** — `Benchmark`\
  Supplies an executable residential-fire environment where suppression changes hazard progression and evacuation changes exposure outcomes, comparing agents under visual and symbolic observations.\
  [Paper](https://arxiv.org/abs/2611.38438) · [Project](https://zuwq.github.io/FireGround/)\
  *Scope and release note: Unreal Engine and explicit hazard rules supply the world dynamics; the benchmark evaluates state-grounded intervention decisions rather than simulator synthesis.*

- **[2026-11-26] VideoCoS: When Do Executable World States Help Video Reasoning and Generation?** — `Benchmark`\
  Reconstructs reusable Blender scene programs from video, separates state queries from executable edits and simulation, and evaluates when these representations help geometric reasoning, planning, and future generation.\
  [Paper](https://arxiv.org/abs/2611.35375) · [Project](https://videocos.github.io/) · [Repository](https://github.com/Yui010206/VideoCoS-code)\
  *Scope and release note: The study reports benefits and failures across seven task families. Source and demo data are available, but evaluation scripts are omitted; the existing project row is retained separately.*

- **[2026-11-26] GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development** — `Benchmark`\
  Evaluates staged game-asset construction through executable artifact checks, including timestamp-aligned skeletal motion, contacts, scene layouts, and camera reconstruction, with feedback for iterative code repair.\
  [Paper](https://arxiv.org/abs/2611.36351) · [Repository](https://github.com/AllSpark-Research/GameAtlas)\
  *Scope and release note: Included for executable 4D animation and scene tasks within a broader graphics suite; it does not test learned transition laws or whole-game interaction fidelity. The harness requires separate task packages and runtime dependencies.*

- **[2026-11-25] Real2SimLab: A Unified Platform for Real-to-Simulation Transfer** — `Benchmark`\
  Standardizes simulation-program submissions across reconstruction benchmarks, freezes and reruns delivered programs outside the authoring session, and scores their outputs through benchmark-specific adapters while filtering training recordings for overlap.\
  [Paper](https://arxiv.org/abs/2611.34849) · [Project](https://real2simhub.github.io/) · [Repository](https://github.com/Real2SimHub/Real2SimLab)\
  *Scope and release note: Platform source is available; full runs require external benchmarks, runtimes, and model access. Its IRIS adapter measures trajectory reproduction rather than the original parameter-recovery objective.*

- **[2026-11-25] Do We Still Need Reinforcement Learning When We Can Read the World Model?** — `Benchmark`\
  Evaluates coding agents that read supplied environment dynamics and reward code to build policies, measuring control performance and development experience with and without access to the world implementation.\
  [Paper](https://arxiv.org/abs/2611.34656)\
  *Scope and release note: The world model is supplied source code; the generated artifact is a policy. Included for its direct test of readable-world-model utility, not as a dynamics-learning method. No official implementation destination was verified.*

- **[2026-11-25] ProxyGenBench: Benchmarking Proxy-Guided Video Generation** — `Benchmark`\
  Tests whether video generators preserve motion and event structure from coarse animated scenes, complete missing visual detail, and bind text, image, and audio references to the intended entities across controlled proxy variations.\
  [Paper](https://arxiv.org/abs/2611.34457) · [Project](https://2kxx.github.io/ProxyGenBench/) · [Announcement repository](https://github.com/2kxx/ProxyGenBench)\
  *Scope and release note: The benchmark explicitly includes agent-authored 3D animation and game proxies. Project demonstrations are available; evaluation code and the dataset are announced for after review.*

- **[2026-11-25] SysBio-SR: Benchmarking Symbolic Regression for Trajectory Fidelity and Mechanism Recovery in Systems Biology** — `Benchmark`\
  Evaluates recovered biological ODE programs by rerunning them from observed and shifted initial conditions, separately scores reaction-mechanism recovery, and introduces a search over structured kinetic models.\
  [Paper](https://arxiv.org/abs/2611.34106) · [Repository](https://github.com/hengrao02/SysBio-SR-KineSelect) · [Dataset](https://huggingface.co/datasets/HengRao/SysBio-SR)\
  *Scope and release note: Source and benchmark files are available. Trajectory scoring covers 198 systems, while reaction scoring is limited to 161; matching trajectories does not establish recovery of the true mechanism.*

- **[2026-11-25] Asset4D-Bench: Benchmarking Coding Agents for Editable 3D and 4D Reconstruction** — `Benchmark`\
  Asks coding agents to reconstruct editable Blender scenes from visual references, independently reopens their outputs, and measures geometry, motion, contact, support, identity, and event order against native reference states.\
  [Paper](https://arxiv.org/abs/2611.33728)\
  *Scope and release note: Starter-asset conditions differ in more than mesh availability, and archived execution differences limit causal comparisons. No official benchmark implementation or dataset destination was verified.*

- **[2026-11-25] ForecastBench-Sim: Forecasting Simulated Worlds** — `Benchmark`\
  Generates forecasting questions from repeated city, strategy-game, and epidemic simulations, using branched rollouts to score rare events, conditional outcomes, and causal interventions against simulator-derived distributions.\
  [Paper](https://arxiv.org/abs/2611.35160) · [Benchmark repository](https://github.com/forecastingresearch/forecastbench-sim) · [Analysis repository](https://github.com/forecastingresearch/forecastbench-sim-paper/tree/arxiv)\
  *Scope and release note: The benchmark supplies executable worlds rather than learning their dynamics. Public code and analysis are available; complete refreshes also require external engines, data, and model services.*

- **[2026-11-25] Counterfactual Debugging the World Model Transfer Gap** — `Benchmark`\
  Attributes policy transfer failures to individual transition or reward errors by replaying counterfactual trajectories with selected errors repaired, using recursive grouping to reduce attribution cost.\
  [Paper](https://arxiv.org/abs/2611.35226) · [Project](https://mingxuan.me/debugwm.html)\
  *Scope and release note: Included for controlled perturbations of executable game dynamics and rewards. Learned-model examples are separate, and exact replay assumptions limit application to real environments; code is marked coming soon.*

- **[2026-11-24] SofaSpace: A Benchmark for Executable Visual Spatial Reasoning in Continuous Motion and Environment Construction** — `Benchmark`\
  Evaluates motion plans and generated layouts through continuous full-body collision checks, timed gates, and coordinated transport constraints, distinguishing endpoint agreement from executable paths and functional environment design.\
  [Paper](https://arxiv.org/abs/2611.32285)\
  *Scope and release note: This supplies explicit geometric and temporal worlds rather than learning dynamics. No official benchmark implementation or dataset destination was verified.*

- **[2026-11-24] Reproducing History Is Not Enough: Intervention-Level Assurance for LLM-Generated Simulators** — `Benchmark` · **Vouch**\
  Tests individual counterfactual answers from generated process simulators using structured interventions, historical replay, and targeted behavioral checks, retaining failure records to govern later reuse and abstention.\
  [Paper](https://arxiv.org/abs/2611.31736)\
  *Scope and release note: The benchmark covers generated operational-process dynamics; passing these checks is not a general correctness proof. The paper-linked artifact returned HTTP 403 on November 26, 2026, so its release contents were not verified.*

- **[2026-11-24] Watch, Don't Glance: A Procedurally Generated Video Benchmark for Temporal Geometric and Physical Reasoning** — `Benchmark` · **GRIP-V**\
  Generates videos and intervention questions from deterministic physical and rule-based scenes, derives answers from simulator state, and checks them through separate validators and frame-consistency tests.\
  [Paper](https://arxiv.org/abs/2611.38033) · [Project](https://grip-v.github.io/) · [Repository](https://github.com/grip-v/grip-v-scripts)\
  *Scope and release note: Generation and validation source is available with rendering dependencies. The supplied simulations ground evaluation; evaluated models do not synthesize those programs.*

- **[2026-11-23] GameDojo: Benchmarking Real-Time Interactive Agents in Video Games** — `Benchmark`\
  Reconstructs boss encounters as executable games with explicit combat rules and state machines, then evaluates agents under matched action interfaces, timing modes, and difficulty settings with simulator-derived outcomes.\
  [Paper](https://arxiv.org/abs/2611.30771) · [Project](https://gamedojo-benchmark.github.io/) · [Repository](https://github.com/THUSI-Lab/GameDojo) · [Environment bundle](https://huggingface.co/datasets/THUSI-Lab/GameDojo)\
  *Scope and release note: Inclusion rests on reconstructed game mechanics, not controller generation alone. Harness source and separate game runtimes are available; the full 600-hour trajectory dataset remains marked pending as of November 25, 2026.*

- **[2026-11-23] VeriWorld: A Verifiable Visual SWE-Bench for Spatial Reasoning in 3D Environments** — `Benchmark`\
  Instantiates symbolic task specifications as interactive 3D worlds, compares visual and structured observations on matched instances, and verifies navigation, manipulation, and physical outcomes through deterministic runtime checks.\
  [Paper](https://arxiv.org/abs/2611.30226) · [Task repository](https://github.com/VITA-Group/VeriWorld) · [Task metadata](https://huggingface.co/datasets/yanyanzheng96/VeriWorld)\
  *Scope and release note: Task source is available with a separately distributed engine runtime. Solvability certificates cover selected families only; runtime compatibility checks do not reproduce every paper task, seed, or model result.*

- **[2026-11-22] PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics** — `Benchmark`\
  Builds material-specific scene programs and branches simulations at physical interventions to create counterfactual references, then measures whether edited videos reproduce the resulting rigid, deformable, and fluid responses.\
  [Paper](https://arxiv.org/abs/2611.29184) · [Project](https://phycove.github.io/) · [Repository](https://github.com/Hammour-steak/PhyCoVE) · [Dataset](https://huggingface.co/datasets/ccmoony/PhyCoVE)\
  *Scope and release note: Scene-generation and evaluation source plus benchmark data are available; simulation and evaluation require external solvers, assets, and model dependencies. The executable-world connection is the constructed counterfactual reference, not a learned program in each evaluated video model.*

- **[2026-11-20] $\gamma$-Scape: An Agent-Centric World for Mobile Embodied Intelligence** — `Benchmark`\
  Compiles authored task templates into persistent physical worlds, reference programs, and state-based evaluators, repairing resource bindings and layouts through simulation checks for mobile-manipulation evaluation.\
  [Paper](https://arxiv.org/abs/2611.27306)\
  *Scope and release note: BenchForge instantiates supplied task families and engine dynamics. The paper describes an evaluation package, but no official download destination was verified.*

- **[2026-11-19] TuringSpace: Grounding Spatial Intelligence in Action with Interactive CAPTCHAs** — `Benchmark`\
  Uses reviewed task programs to generate interactive browser puzzles with state checkers and oracle action sequences, including object manipulation, multi-step physical processes, and time-dependent scenes.\
  [Paper](https://arxiv.org/abs/2611.25387)\
  *Scope and release note: Inclusion rests on the state-changing tasks, not the static-question subsets. The paper announces a future release without a verified resource destination.*

- **[2026-11-19] TwinLab-Bench: Evaluating AI Scientists in Agentic Twins of Real Labs** — `Benchmark`\
  Evaluates experimental design in laboratory twins whose record-derived calculators produce observations and whose runtime tracks budgets and material use, with final reports judged against hidden laboratory evidence.\
  [Paper](https://arxiv.org/abs/2611.26248)\
  *Scope and release note: Calculators extend recorded conditions locally while an LLM mediates requests and observations; this is not unrestricted mechanistic simulation. No official benchmark implementation destination was verified.*

- **[2026-11-19] Efficient Multimodal Agents for Auditing 3D Worlds** — `Benchmark`\
  Trains small agents to navigate and trigger defects in executable 3D environments using engine-verified trajectories, then combines their recorded evidence for a larger model to audit on WorldAuditBench.\
  [Paper](https://arxiv.org/abs/2611.25543) · [Placeholder repository](https://github.com/UCSB-NLP-Chang/WorldAuditor)\
  *Scope and release note: The author-linked repository is empty as of November 21, 2026. Evaluation reuses WorldAuditBench; this paper is a separate auditor method.*

- **[2026-11-19] A four-level executable validation protocol for evaluating LLM-generated topology specifications of physics-based HVAC digital twins** — `Benchmark`\
  Executes generated HVAC topology specifications through static checks, model construction, convergence, and response comparison with hidden references, distinguishing runnable models from behaviorally matching twins.\
  [Paper](https://arxiv.org/abs/2611.25471)\
  *Scope and release note: Equivalence is judged against reference simulations within calibrated tolerances, not fresh plant measurements; no official evaluation-code destination was verified.*

- **[2026-11-18] Local AI Agents in Power Electronics Simulation: Deployment, Measurements and Costs** — `Benchmark`\
  Measures correctness and inference costs for agents that construct, repair, or extend executable converter models, checking simulated behavior at withheld operating points and separately studying tasks over fixed power-system models.\
  [Paper](https://arxiv.org/abs/2611.24880)\
  *Scope note: The converter-construction and model-editing tasks establish relevance; fixed-model controller tuning alone would not. Energy measurements cover the inference device, not the simulator host.*

- **[2026-11-18] Openhagen Worlds: Calibrated Environments for Measuring and Training Scientific Discovery Agents** — `Benchmark`\
  Evaluates budgeted experiment selection in generated worlds with hidden causal or physical mechanisms, deterministic answer checks, and calibrated difficulty, including multi-stage campaigns on one persistent hidden system.\
  [Paper](https://arxiv.org/abs/2611.24711) · [Hosted evaluation](https://eval.openhagen.ai/) · [Public sample](https://eval.openhagen.ai/sample/)\
  *Scope and release note: World mechanisms are supplied rather than synthesized by evaluated agents. The public sample covers two families; hosted core-tier access requires a token, and full generators were not verified as public. Frontier difficulty was tuned using a reported model’s evaluation outcomes.*

- **[2026-11-18] Movie2Game-Bench: Holistic Evaluation of Film-to-Game Adaptation Beyond Playability** — `Benchmark`\
  Evaluates film-to-game adaptations by connecting source-specific content to observed player actions, state changes, and implementation evidence, combining game-quality judgments with GUI-agent playtesting.\
  [Paper](https://arxiv.org/abs/2611.24669)\
  *Scope note: Most scores use model judgments over recorded evidence, with limited programmatic checks; this is not comprehensive formal verification of generated gameplay. No official implementation destination was verified.*

- **[2026-11-18] 3D GameDev Arena: Benchmarking Coding Agents That Plan, Build, and Playtest extreme Long-Horizon Browser Games** — `Benchmark`\
  Evaluates complete browser-game construction with specification-derived tests of production game-state logic, recorded agent playtesting, and human preference comparisons across 108 tasks.\
  [Paper](https://arxiv.org/abs/2611.24073)\
  *Scope and resource note: Some playtesting states are reached through evaluation adapters, and unevaluated functional criteria are omitted from scores. The paper-linked arena could not be verified as an accessible application on November 20, 2026.*

- **[2026-11-18] How Complete Must an Environment Be to Train a Capable GUI Agent?** — `Benchmark` · **MobileGym-Lite**\
  Varies reward-path coverage, application records, and executable feature availability in mobile GUI environments, then tests trained policies in the full environment to isolate the effects of construction choices.\
  [Paper](https://arxiv.org/abs/2611.23946) · [Repository](https://github.com/Hydr0pon1c/Mobilegym-lite)\
  *Scope and release note: Browser-simulator and training source are available, with separate data and accelerator requirements. Reported benefits of feature pruning depend on episode weighting and do not establish that less complete environments are universally better.*

- **[2026-11-18] RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop** — `Benchmark`\
  Evaluates robot hardware and control-program co-design through simulation and physical builds, allowing agents to fit missing simulator mechanisms from measurements and revise simulator code after filmed real-world failures.\
  [Paper](https://arxiv.org/abs/2611.23855) · [Project](https://ghadinehme.com/robobuilder.github.io/) · [Repository](https://github.com/ghadinehme/RoboBuilder) · [Dataset](https://huggingface.co/datasets/DeCoDELab/RoboBuilder)\
  *Scope and release note: Simulator and benchmark source are available. Each later simulator correction targets one failed design and is not checked against other filmed runs; it does not establish a generally improved shared model.*

- **[2026-11-18] Phantom Success, Silent Failure: Auditing the Success Checkers of Simulated Manipulation Benchmarks** — `Benchmark` · **SimAudit**\
  Generates executable probes that expose disagreements between task instructions and simulator success checkers, validates the resulting states, and evaluates repaired predicates alongside the original checker.\
  [Paper](https://arxiv.org/abs/2611.25179)\
  *Scope and release note: Probes test physically executed or settled states, and repairs undergo expert-trajectory and defect-regression checks; this audits supplied worlds rather than learning dynamics.*

- **[2026-11-16] Solver to System: LLM Reasoning Across Representations and Execution in Scientific Simulation** — `Benchmark` · **Solver2System**\
  Tests whether models reconcile PDE solver code with equations, descriptions, and trajectories, and whether executing deliberately corrupted solvers helps identify physical invalidity and its causal defects.\
  [Paper](https://arxiv.org/abs/2611.21964) · [Repository](https://github.com/RohanS14/solver2system) · [Cross-representation data](https://huggingface.co/datasets/bermaneh/pde-llm-eval-cross-representation-dataset) · [Code-validity data](https://huggingface.co/datasets/bermaneh/pde-llm-eval-code-perturbation-dataset)

- **[2026-11-15] The Flip Test: Video World Models Fail to Learn the World State** — `Benchmark`\
  Probes physical outcome boundaries with minimal image pairs, matched controls, and dense sweeps, comparing video prediction with code-based measurement and agent-built MuJoCo scene rollouts.\
  [Paper](https://arxiv.org/abs/2611.19822) · [Author project page](https://romyluo.com/blog/fliptest/)\
  *Scope note: Simulation adds little over measurement in the reported comparison; inclusion does not imply that engine execution explains the coding agent's advantage.*

- **[2026-11-13] OCTAVE: A Capability-Resolved Benchmark for End-to-End HTML5 Game Generation** — `Benchmark`\
  Evaluates complete HTML5 game generation against public mechanics and hidden system requirements across eight capability dimensions, using static source-code judgments with a limited human play-testing cross-check.\
  [Paper](https://arxiv.org/abs/2611.17681) · [Project](https://rezona-ai.github.io/benchmark-site/) · [Repository](https://github.com/rezona-ai/octave-bench) · [Dataset](https://huggingface.co/datasets/rezonalab/game-benchmark)\
  *Scope and release note: Its runnability gate and main requirement scores come from source inspection, not automated runtime verification. Tasks, evaluation source, and recorded judgments are available.*

- **[2026-11-12] WorldDraft: If Code Builds the World, Can Video Models Just Render It?** — `Benchmark`\
  Tests generative renderers on 432 paired drafts from 48 executable 4D worlds, varying geometric detail and appearance cues while holding dynamics fixed to measure world preservation and target-appearance realization.\
  [Paper](https://arxiv.org/abs/2611.16217) · [Project](https://haroldchen19.github.io/WorldDraft-site/) · [Repository](https://github.com/KevinHuge/WorldDraft) · [Dataset](https://huggingface.co/datasets/KevinHuge/WorldDraft)\
  *Release and scope note: Evaluation source, drafts, ground truth, and optional Blender scenes are available; full evaluation requires external model weights and GPU resources. WorldDraft-Primer is a component of this paper, not a separate entry.*

- **[2026-11-11] VibePrevisBench: Evaluating Agentic Coding for 4D Scene Generation in Blender** — `Benchmark`\
  Evaluates 242 brief-to-Blender tasks by replaying delivered programs, checking exported scene states against hidden facts, and assessing whether correctly constructed events remain recognizable in rendered proxy videos.\
  [Paper](https://arxiv.org/abs/2611.15789) · [Project](https://vibeprevisbench.github.io/) · [Repository](https://github.com/vibeprevisbench/vibeprevisbench) · [Dataset](https://huggingface.co/datasets/AidanYuzhe/vibeprevisbench)\
  *Release and scope note: Evaluation source and annotations are available; third-party input media must be retrieved separately, with some requiring authorized dataset access. The release and paper protocols differ for photo tasks.*

- **[2026-11-10] Evaluating LLM-Generated World Models for Neuro-Symbolic Reasoning** — `Benchmark`\
  Evaluates generated multi-agent stochastic worlds encoded as explicit JSON transitions or executable Python, separating mechanical validity, reference-relative structure, and automated semantic diagnostics across 44 scenarios; successful execution alone does not establish fidelity to the intended situation.\
  [Paper](https://arxiv.org/abs/2611.14419) · [Repository](https://github.com/GaganaMD/world-model-suite/)

- **[2026-11-06] Frontier3DBench: Benchmarking Coding Agents for 3D Creation across Objects, Scenes, and Interactive Open Worlds** — `Benchmark`\
  Evaluates code-authored objects, scenes, and interactive worlds, with the world tasks checking traversal, local mechanisms, and persistent multi-step workflows alongside appearance and structural fidelity.\
  [Paper](https://arxiv.org/abs/2611.09017)

- **[2026-11-05] Interactive Visual Gym: Evaluating Visual Interaction Models with Simulated Users in Interactive Worlds** — `Benchmark` · **IVG-Bench**\
  Evaluates visual assistants with simulated users acting in executable cooking, household, and phone environments, deriving task progress and reference facts from scene state and recorded transitions.\
  [Paper](https://arxiv.org/abs/2611.08286) · [Project](https://interactive-visual-gym.salesforceairesearch.com/) · [Repository](https://github.com/SalesforceAIResearch/Interactive-Visual-Gym)

- **[2026-11-04] SimPhysQA: Evidence-Bound Language Annotation of Physical Simulations for Grounded Scientific Question Answering** — `Benchmark`\
  Binds language annotations to simulator-state evidence and builds observation, prediction, counterfactual, explanation, and clarification questions, using matched re-simulation to establish intervention outcomes.\
  [Paper](https://arxiv.org/abs/2612.30746) · [Repository](https://github.com/chirix33/simphysqa)\
  *Scope and release note: MuJoCo and PyBullet supply the dynamics; evaluated language models answer without tools. Annotation, scoring, and simulator-interface source is available, but the README requires an external source dataset and still marks paper-level audit/results and enriched-language artifacts pending. The v1 date is November 4 despite the December identifier.*

- **[2026-10-27] ScIntBench: Physical Interaction Plausibility in 3D Scene Generation** — `Benchmark`\
  Executes standardized manipulations in generated 3D scenes to measure interaction capability, task success, and physical violations, and uses that feedback to repair scene programs.\
  [Paper](https://arxiv.org/abs/2610.37326) · [Project](https://scintbench.github.io)\
  *Scope and release note: This evaluates active interaction rather than only static scene quality. October 27 is arXiv v1; November 26 is v2. No official implementation destination was verified.*

- **[2026-10-26] UnityBench-Mini3D: Evaluating LLM Agents for 3D Game Development in Unity** — `Benchmark`\
  Evaluates edits to Unity projects with held-out milestone tests over scene structure and runtime behavior, including collision, physical motion, animation, and interactive mechanisms.\
  [Paper](https://arxiv.org/abs/2610.35980) · [Announcement repository](https://github.com/Unity-China/UnityBench-Mini3D)\
  *Scope and release note: Included for executable game-scene and behavior evaluation within a broader engine-development benchmark. The repository supplies a challenge gallery; task projects and the evaluation framework remain pending.*

- **[2026-10-19] From Code to Playable Systems: CEGame-Bench for Long-Horizon Game Creation Agents** — `Benchmark` · **CEGame-Bench**  
  Evaluates complete-game creation across five production engines using hidden play-based contracts for gameplay, completion, and saved-world restoration, distinguishing build success from executable game behavior.  
  [Paper](https://arxiv.org/abs/2610.26098)

- **[2026-10-17] Beyond Next-Screen Prediction: The Decision Value of GUI World Models** — `Benchmark`\
  Tests the action-selection value of Code2World next-screen predictions by holding candidates fixed and comparing prompted lookahead with matched direct and prediction-augmented evaluators; the conclusions concern one-step GUI decisions.\
  [Paper](https://arxiv.org/abs/2610.24372)

- **[2026-10-15] Testing the Planning Claims of LLM-Based Agents against Formal Semantics** — `Benchmark`  
  Evaluates offline plans and online agents against hidden PDDL transition models, checking action applicability, goal achievement, sensing behavior, and recognition of unsolvable tasks.  
  [Paper](https://arxiv.org/abs/2610.22469)

- **[2026-10-14] SynthDCB: World Distillation for Scalable Device Control Benchmarking** — `Benchmark`\
  Synthesizes device properties, Python functions, and environmental effects, composes them into stateful Home, Car, and Phone worlds, and evaluates tool-driven tasks through state checks and execution traces.\
  [Paper](https://arxiv.org/abs/2611.18639) · [Project](https://x-lance.github.io/SynthDCB/) · [Announcement repository](https://github.com/X-LANCE/SynthDCB)\
  *Date and release note: The abstract page reports October 14 as v1 despite the November identifier. Code and data remain marked coming soon as of November 18, 2026.*

- **[2026-10-13] AMPLIFIED: A Modular Toolchain for Evaluating Deliberative Planning and Verifiable Execution in Robotics** — `Benchmark`\
  Connects symbolic planners, sensed world state, robot skill contracts, and simulation in a modular evaluation toolchain; Petri-net models check generated behavior for reachability and failures before execution.\
  [Paper](https://arxiv.org/abs/2612.25167) · [Repository and results](https://gitlab.com/webots_plugins/amplified_bringup)\
  *Scope and release note: Evaluates supplied planning/execution models rather than learning dynamics. Launch source and container-build guidance are available; ROS2, Webots, planners, and other components require separate setup. October 13 is the explicit v1 date despite the December identifier.*

- **[2026-10-12] PhysCodeGym: Benchmarking Coding Agents for Physically Verifiable 4D Reconstruction** — `Benchmark`  
  Evaluates video-to-Blender reconstruction across 156 tasks using visual rubrics, program and scene inspection, and counterfactual physical interventions to distinguish replay fidelity from robust simulation.  
  [Paper](https://arxiv.org/abs/2610.17288) · [Repository](https://github.com/ShaoShuai0605/PhysCodeGym)

- **[2026-10-12] CineRecon: Benchmarking Frontier Models for Agentic Cinematic Reconstruction** — `Benchmark`\
  Tests agents that write and revise animated Blender scenes from complete reference videos, comparing timestamped camera, object, and interaction evidence across three levels of reconstruction detail.\
  [Paper](https://arxiv.org/abs/2610.16577) · [Project](https://cinerecon.github.io/) · [Repository](https://github.com/Unc1eW4ng/CineRecon)\
  *Scope and release note: Reference media, annotations, prompts, and evaluation source are available; reconstruction requires Blender and agent tools, and scoring requires a model service. Executable animation reconstruction does not establish learned transition dynamics.*

- **[2026-10-11] PhySimCode: A Benchmark and Evaluation Method for Physics Video to Code Generation** — `Benchmark`  
  Evaluates reconstruction of physics videos as runnable Python simulations, separately measuring governing-law inference, numerical parameter recovery, code execution, and simulation equivalence.  
  [Paper](https://arxiv.org/abs/2610.15722) · [Project](https://sourajakundu.github.io/PhySimCode/) · [Repository](https://github.com/SourajaKundu/PhySimCode) · [Evaluation dataset](https://huggingface.co/datasets/SourajaKundu123/PhySimCode)  
  *Release note: the linked public evaluation subset contains 2,430 videos; it is not the full 160.6K-sample corpus described in the paper.*

- **[2026-10-10] ExeWorldBench: Benchmarking Code-Based Executable 3D World Modeling** — `Benchmark`  
  Tests executable realization of individual mechanisms, composed causal systems, and goal-specified 3D worlds, combining program execution with structural and behavioral evaluation.  
  [Paper](https://arxiv.org/abs/2610.15166) · [Project](https://helen1p.github.io/ExeWorldBench/) · [Dataset](https://huggingface.co/datasets/HelenPeng/ExeWorldBench)  
  *Release note: the project and dataset are available; the linked GitHub repository currently provides an overview rather than a verified evaluation-code release.*

- **[2026-10-07] DrugTargetWorld: A Synthetic Biobank for Training and Benchmarking AI Scientists** — `Benchmark`\
  Generates synthetic biobanks from hidden structural causal programs, executes budgeted experimental interventions, and scores agents’ causal conclusions against the same world’s concealed ground truth.\
  [Paper](https://arxiv.org/abs/2610.09558) · [Project](https://DrugTargetWorld.vercel.app/) · [Documentation repository](https://github.com/sammargolis/DrugTargetWorld/)\
  *Scope and release note: The repository contains documentation and reserved training/testing folders; generator, oracle, scorer, and harness source remain pending. A prebuilt benchmark route is documented but was not run; the causal mechanisms are designed, not recovered biological laws.*

- **[2026-10-07] WorldBench: Evaluating LLMs on Three.js Voxel World Generation** — `Benchmark`\
  Evaluates generated Three.js voxel worlds by combining source inspection with browser exploration, motion bursts, and clock-controlled rendering to check spatial content and evolving world behavior.\
  [Paper](https://arxiv.org/abs/2610.10622) · [Repository](https://github.com/KrishBakshi/worldbench)\
  *Scope and release note: Uses one world-generation prompt, with model-based judgments that can still credit dormant code; it is not a general dynamics-fidelity benchmark. Evaluation source, rubrics, and example outputs are available, with browser and model-service dependencies.*

- **[2026-10-06] WorldSolver: Can LLM Agents Simulate the Physical Dynamics via Solver Generation?** — `Benchmark`  
  Evaluates generated numerical solvers on 168 tasks across seven physical domains within fixed scene scaffolds, separately checking execution, rendered behavior, and physical plausibility of state trajectories.  
  [Paper](https://arxiv.org/abs/2610.08720) · [Repository](https://github.com/sirujiang/WorldSolver)

- **[2026-10-06] RenderBench: Benchmarking Render-to-Real Video Transfer with Reconstructed Digital Twins** — `Benchmark`\
  Pairs real videos with editable digital twins and matched proxy renders, using scene annotations to evaluate whether render-to-real models preserve geometry, articulation, and motion.\
  [Paper](https://arxiv.org/abs/2610.08684)\
  *Scope and release note: The benchmark tests rendering of reconstructed scene evolution rather than learned dynamics. Its paper describes released assets, but no official dataset or implementation destination was verified.*

- **[2026-10-03] Video2World: Benchmarking Coding Agents for Interactive World Modeling from Embodied Videos** — `Benchmark`  
  Evaluates coding agents that reconstruct executable environments and robot behavior from embodied videos, separating geometric fidelity, dynamic fidelity, and functional correctness across 222 instances from 189 videos.  
  [Paper](https://arxiv.org/abs/2610.04432) · [Project](https://aetherlabsai.github.io/Video2World) · [Repository](https://github.com/AetherLabsAI/Video2World)

- **[2026-10-03] Spec2Game: Can LLMs Generate Complete Playable Games from Detailed Specifications?** — `Benchmark`\
  Tests generated Pygame worlds against detailed specifications and controlled rule variants, using execution, source, and visual evidence to assess mechanics, state evolution, and termination.\
  [Paper](https://arxiv.org/abs/2610.04253) · [Repository](https://github.com/Aurora1094/Spec2Game-Bench)\
  *Scope and release note: Task specifications, checkpoints, generation and evaluation source are available. Full evaluation needs external model providers; executing a game does not establish that it implements its rules correctly.*

- **[2026-10-02] 4DCodeBench: Benchmarking Agents on Inverse Graphics of Dynamic Scenes** — `Benchmark`  
  Evaluates dynamic-scene reconstruction as executable graphics programs, checking rendered appearance, geometry, motion, and physical plausibility across real and synthetic videos; implementations can use analytic motion or simulation.  
  [Paper](https://arxiv.org/abs/2610.03715) · [Repository](https://github.com/4DCodeBench/4DCodeBench)

- **[2026-10-02] Ego2World: Compiling Egocentric Cooking Videos into Executable Worlds for Belief-State Planning** — `Benchmark`\
  Compiles annotated cooking activities into executable symbolic worlds with separate hidden state and agent belief, tracing action validity, goal attainment, and information reuse across continuing tasks.\
  [Paper](https://arxiv.org/abs/2610.02715)\
  *Version note: this replaces the withdrawn May 13 submission under arXiv:2605.13335; October 2 is the replacement record's v1 date, not a newly counted paper.*

- **[2026-10-02] WebUIProof: Benchmarking WebUI Code Generators with UI-Agent Execution Harness** — `Benchmark`\
  Tests generated browser applications through actions and resulting-state assertions, including a dedicated set of interactive Three.js physics and particle scenes.\
  [Paper](https://arxiv.org/abs/2610.02617) · [Partial repository](https://github.com/yunyuntsai/webuiproof-benchmark)\
  *Scope and release note: Inclusion concerns the executable 3D simulation tasks rather than ordinary webpage generation. The official repository exposes evaluation source and 149 general UI tasks; release of the paper’s 70 simulation tasks was not established.*

- **[2026-10-01] World Editing: Intervening on Executable Worlds at Increasing Depth** — `Benchmark` · **IGMWorld / IGMBench**  
  Evaluates coding agents that modify properties, entities, dynamics, and systems in existing executable games, checking requested behavior and preservation of unaffected properties at runtime.  
  [Paper](https://arxiv.org/abs/2610.02331) · [Project](https://vinesmsuic.github.io/IGMWorld/) · [Repository](https://github.com/vinesmsuic/IGMWorld/)  
  *Release note: the repository still announces a forthcoming code release as of October 28, 2026.*

- **[2026-10-01] PROWBench: Do Video Models Render What the Program Specifies?** — `Benchmark`  
  Tests whether generated videos realize program-specified states and interactions, comparing rendered observations with replayable world records and timestamped events.  
  [Paper](https://arxiv.org/abs/2610.02205) · [Project](https://alaya-lab.github.io/PROWBench/) · [Repository](https://github.com/AlayaLab/PROWBench) · [Dataset](https://huggingface.co/datasets/AlayaLab/PROWBench)  
  *Release note: engine recordings, example representations, and evaluation code are available; the world-generation pipeline remains on the release roadmap. Resource status was rechecked October 28, 2026; evaluations were not run.*

- **[2026-09-30] WorldAuditBench: Interactive 3D World Auditing with Multimodal Agents** — `Benchmark`\
  Tests whether agents can expose and document injected collision, temporal, spatial, and semantic defects by navigating and interacting with executable Unreal Engine and Three.js worlds.\
  [Paper](https://arxiv.org/abs/2609.40325) · [Project](https://ucsb-nlp-chang.github.io/WorldAuditBench/) · [Repository](https://github.com/UCSB-NLP-Chang/WorldAuditBench)\
  *Scope and release note: Auditing and evaluation source is available, with environment downloads and external model clients required. Most tasks contain one hinted anomaly, and reports are graded by a model.*

- **[2026-09-28] LEGO-Anything: Coding Agents for 3D Scene Reconstruction** — `Benchmark` · **LEGO-Bench**\
  Evaluates generated Blender scene programs against known geometry and appearance, with a separate articulation protocol grounded in human-reviewed URDFs and simulator-executed joint motions.\
  [Paper](https://arxiv.org/abs/2609.36380)\
  *Scope and release note: The executable-world connection is the articulated-asset protocol; its pilot evaluates one frozen scene and does not establish general dynamics recovery. No official implementation destination was verified.*

- **[2026-09-28] GPUPhysBench: Benchmarking Coding Agents for Correct and Efficient GPU Physics Simulation** — `Benchmark`\
  Tests generated CUDA implementations of physical simulation operators and complete simulators, checking numerical correctness and runtime under specified governing equations and fixed execution budgets.\
  [Paper](https://arxiv.org/abs/2609.35639)

- **[2026-09-27] ArticulateArena: A Metric for Articulated Kinematics** — `Benchmark`\
  Evaluates articulated simulator assets by comparing the motions encoded by joints and kinematic trees, accounting for equivalent parameterizations; introduces ArticulateArena-20K and reassesses reconstruction methods.\
  [Paper](https://arxiv.org/abs/2609.33931) · [Project](https://heyumeng.com/ArticulateArena-web/) · [Repository](https://github.com/YumengHe/ArticulateArena)\
  *Release note: Metric implementation, examples, and rendering utilities are available; the complete 19,977-object dataset release was not verified.*

- **[2026-09-26] The GUI Is Not the State: Diagnosing State Aliasing in GUI World Models** — `Benchmark` · **StateAliasBench**\
  Pairs identical GUI observations and actions with different hidden states to test next-screen models, including Code2World and gWorld; a history-based estimator supplies state to a fixed interface that resolves action consequences before rendering.\
  [Paper](https://arxiv.org/abs/2609.32679)\
  *Scope and release note: The state interface includes family-specific transition logic and rendering constraints; gains do not isolate hidden-state estimation alone. No official implementation destination was verified.*

- **[2026-09-26] World Agent: Can Language Models Keep a World Running?** — `Benchmark`  
  Evaluates sustained maintenance of explicit world states and action-conditioned deduction through executable world interfaces, event contracts, and deterministic reference dynamics; it does not evaluate generated simulator code.  
  [Paper](https://arxiv.org/abs/2609.32692) · [Repository](https://github.com/HCPLab-SYSU/WorldAgent-Benchmark)  
  *Release note: benchmark cases and evaluation scripts are available; playback, rendering, and the playable demo remain on the release roadmap. Resource status was rechecked October 28, 2026; evaluations were not run.*

- **[2026-09-18] GameLogicBench: Evaluating Coding Agents on Runtime Game Logic with Tick-Level State Assertions** — `Benchmark`\
  Evaluates generated game mechanics in Godot through reproducible state assertions at every simulation tick, varying scenarios and testing whether evaluators reject deliberately broken implementations.\
  [Paper](https://arxiv.org/abs/2609.21562) · [Evaluation framework](https://github.com/NJU-LINK/GameLogicBench)\
  *Scope and release note: The runner and engine interface are available, but the task library, frozen judges, reference solutions, and vendored engine/agent binaries must be supplied separately. September 21 is v2.*

- **[2026-09-14] BVB: Benchmarking Agentic Video Understanding via Programmatic Reconstruction in Blender** — `Benchmark`  
  Evaluates agents that reconstruct videos as executable animated Blender scenes, measuring retained spatiotemporal facts and perceptual similarity under a shared execution budget.  
  [Paper](https://arxiv.org/abs/2609.15478) · [Project](https://yoloytang.me/BVB/) · [Repository](https://github.com/yunlong10/BVB)

- **[2026-08-30] GUI-CC: Benchmarking Contextual Consistency of GUI World Models as Agent Environments** — `Benchmark`\
  Tests whether GUI world models, including HTML-generating Code2World and gWorld, preserve context and action effects when their predictions are reused across reference-action and agent-driven rollouts.\
  [Paper](https://arxiv.org/abs/2609.00048) · [Repository](https://github.com/Fu-Fu-Fu-Fu/GUI-CC) · [Dataset](https://huggingface.co/datasets/minuzero/GUI-CC)

- **[2026-08-28] An Enclosed Mode Is a Gauge Choice: Topology Relative to Reach in Certified Code World Models** — `Benchmark`\
  Studies when unreachable regions make errors in synthesized dynamics untestable yet harmless, using controlled ring environments to separate sampling coverage, planner reachability, model repair, and the consequences of incorrect geometry.\
  [Paper](https://arxiv.org/abs/2608.28541) · [Repository](https://github.com/JaviMaligno/code-world-models)

- **[2026-08-18] An Omitted Mode Is a Rare Rule: The Sampling-Verification Danger Law in Continuous Code World Models** — `Benchmark`\
  Tests how sampled transition checks miss rare mode changes in continuous executable models, separating acceptance probability from planning regret and examining when additional evidence can repair missing rules.\
  [Paper](https://arxiv.org/abs/2608.17956) · [Repository](https://github.com/JaviMaligno/code-world-models)

- **[2026-08-12] ToolHazard: Scaling Adversarial Environments for Security Evaluation and Alignment of LLM-based Agents** — `Benchmark`\
  Synthesizes stateful tool environments with executable operations and constraints, generates tasks from their states, and checks agent outcomes under controlled environmental instruction attacks.\
  [Paper](https://arxiv.org/abs/2608.11878) · [Repository](https://github.com/MurrayTom/ToolHazard)\
  *Scope and release note: The modeled worlds are API-based service environments, not rendered GUIs. Environment-building and evaluation source are available; some scripts retain experiment-specific paths and training requires separate dependencies.*

- **[2026-08-11] ChemWorld: Programmable Chemical Worlds for Controlled and Replayable Agent Experimentation** — `Benchmark`\
  Compiles reusable chemical process and observation components into executable experimental worlds, separating public agent interfaces from private laws and supporting transactional replay and controlled rule interventions.\
  [Paper](https://arxiv.org/abs/2608.10792) · [Repository](https://github.com/sunyrain/ChemWorld-Public)

- **[2026-08-06] GAUGE: A Measurement-Grounded Benchmark for Physical Fidelity in Simulation Engines and Video World Models** — `Benchmark`\
  Compares executable physics-engine rollouts and video-model predictions with calibrated real trajectories, diagnosing rigid-body, textile, and deformable-material behavior through task-specific measurements.\
  [Paper](https://arxiv.org/abs/2608.05948)\
  *Scope and release note: Evaluates supplied simulators rather than learned code generation. The paper-linked project returned 404, so no accessible official dataset or implementation release was verified.*

- **[2026-07-31] Simulation Code Generation for Fluid Systems using Large Language Models: Benchmarking Models and Prompting Strategies** — `Benchmark`\
  Evaluates generated translators from component graphs to WNTR and Modelica fluid-system programs, comparing code structure, parameter agreement, and simulated behavior against reference models.\
  [Paper](https://arxiv.org/abs/2607.29389)\
  *Scope and release note: Physical equations come from supplied simulator libraries; the benchmark tests executable model construction rather than dynamics discovery. No official implementation destination was verified.*

- **[2026-07-26] E-Bench: Benchmarking Multi-Step Tool-Use Agents in Real-World Product Scenarios** — `Benchmark`\
  Synthesizes reusable relational service environments and state-changing tasks, constrains agents to public tools, and evaluates their multi-step actions against deterministic database-state differences.\
  [Paper](https://arxiv.org/abs/2607.23722)\
  *Scope and release note: The generated worlds are database-backed service environments, and evaluation checks their state changes; this does not establish transition-code discovery or GUI reconstruction. No official implementation destination was verified.*

- **[2026-07-16] Do Coding Agents Need Executable World Models, Simplification, and Verification to Solve ARC-AGI-3?** — `Benchmark`\
  Compares textual and executable game-model agents with separate simplification and replay-verification treatments, measuring public-game performance and resource use without claiming held-out generalization.\
  [Paper](https://arxiv.org/abs/2607.15439) · [Author-linked repository](https://github.com/astroseger/arc-3-agents-baseline1)

- **[2026-07-15] When a Verified World Model Still Loses: Play-Adequacy vs Prediction-Accuracy in LLM-Synthesized Code World Models** — `Benchmark`\
  Studies executable game models that pass sampled prediction checks yet mislead search, analyzing rare transition errors and hidden-state inference failures against their consequences for actual play.\
  [Paper](https://arxiv.org/abs/2607.14169) · [Repository](https://github.com/JaviMaligno/code-world-models)

- **[2026-06-30] ScratchWorld: Evaluating If World Models Compute Executable Consequences** — `Benchmark`\
  Uses replayable Scratch worlds to evaluate action-conditioned state changes, hidden state, causal traces, and counterfactuals, scoring correctly computed changes separately from unchanged-state copying.\
  [Paper](https://arxiv.org/abs/2606.31689)

- **[2026-06-29] Toward Secure and Reliable PDDL Formalization of Large Language Models with Planner-in-the-Loop Feedback** — `Benchmark`\
  Evaluates language-to-PDDL problem construction under fixed action domains, using planner diagnostics for localized repair and measuring solvability and agreement with reference plans across object-count difficulty levels.\
  [Paper](https://arxiv.org/abs/2606.29700) · [Repository](https://github.com/ibasicplan/NL-PDDL-Bench)\
  *Scope and release note: Evaluation and repair source plus a 1,000-instance test archive are available; the full dataset, fine-tuned weights, and complete training configurations remain pending. The task generates problem states and goals, not domain dynamics.*

- **[2026-06-16] GameCraft-Bench: Can Agents Build Playable Games End-to-End in a Real Game Engine?** — `Benchmark`\
  Tests complete Godot game construction across 140 tasks, requiring both an executable project and replayable player inputs. Evaluation launches the game, records its responses, and scores mechanics, content, and presentation against task-specific rubrics.\
  [Paper](https://arxiv.org/abs/2606.17861) · [Project](https://tongxuluo.github.io/gamecraft-bench-website/) · [Repository](https://github.com/FreedomIntelligence/gamecraft-bench)\
  *Scope and release note: Evaluates generated interactive worlds, including rules and state management, rather than isolated code snippets. Tasks and replay/evaluation source are available; Godot, display/recording tools, the agent harness, and model services are required. The author-linked repository redirects to this organization.*

- **[2026-06-12] SIMMER: Benchmarking Latent Failures in LLM Executable Planning with a World Model** — `Benchmark`\
  Executes household plans against curated action and object rules, tracking both immediate precondition violations and delayed, potentially irreversible failures; evaluates counterfactual state reasoning against the supplied kitchen model.\
  [Paper](https://arxiv.org/abs/2606.14574) · [Repository](https://github.com/psunlpgroup/SIMMER)

- **[2026-06-01] WorldCoder-Bench: Benchmarking Physically Grounded 3D World Synthesis** — `Benchmark`  
  Evaluates generated interactive 3D programs using StateProbe runtime-state and transition contracts, beyond screenshots or DOM inspection alone.  
  [Paper](https://arxiv.org/abs/2606.01869) · [Author-linked anonymous resource](https://anonymous.4open.science/r/WorldCoder-Bench/)

- **[2026-06-01] MPMWorlds: Material-Point-Method Simulations for Inferring and Extrapolating Physical Dynamics** — `Benchmark`\
  Compares executable MPM simulation synthesis with video continuation on deformable and fluid dynamics, varying available scene information to separate parameter recovery from long-horizon physical extrapolation.\
  [Paper](https://arxiv.org/abs/2606.01538) · [Project](https://zzigak.github.io/mpmworlds/)\
  *Release note: The project page marks the dataset as coming soon; a public dataset release was not verified on November 10, 2026.*

- **[2026-05-08] EnvSimBench: A Benchmark for Evaluating and Improving LLM-Based Environment Simulation** — `Benchmark`\
  Tests predicted tool feedback and state edits against executor-produced service-environment transitions, supplying each sample with its true starting state and implementation context to isolate one-step simulation fidelity.\
  [Paper](https://arxiv.org/abs/2605.07247) · [Repository](https://github.com/cookieApril/EnvSimBench)\
  *Scope and release note: Benchmark data and evaluation source are available, but the README launcher path differs from the checked tree. Samples reset to recorded states, so the protocol does not measure compounding rollout error.*

- **[2026-05-07] MANTRA: Synthesizing SMT-Validated Compliance Benchmarks for Tool-Using LLM Agents** — `Benchmark`\
  Generates service-procedure transition systems and independent tool-trace checks from manuals, compiles both into bounded SMT constraints, and uses counterexamples to repair agent-evaluation tasks.\
  [Paper](https://arxiv.org/abs/2605.06334) · [Benchmark and evaluation source](https://huggingface.co/datasets/mantra-anon/MANTRA)\
  *Scope and release note: Bounded consistency checks do not prove faithfulness to the source manual. Evaluation source, environment packages, and test cases are available; the benchmark-generation and SMT-validation pipeline is not part of the inspected release.*

- **[2026-04-26] PhysCodeBench: Benchmarking Physics-Aware Symbolic Simulation of 3D Scenes via Self-Corrective Multi-Agent Refinement** — `Benchmark`\
  Tests text-to-simulation programs across rigid, soft-body, fluid, and mechanical scenarios, measuring execution and rendered fidelity alongside engine-state assertions and conservation diagnostics; a cross-engine subset separates physical reasoning from API familiarity.\
  [Paper](https://arxiv.org/abs/2604.23580)

- **[2026-02-09] VisPhyWorld: Probing Physical Reasoning via Code-Driven Video Reconstruction** — `Benchmark`\
  Requires models to reconstruct observed physical scenes as executable simulation programs, then evaluates rendered appearance and motion across physics and graphics backends; VisPhyBench exposes inferred mechanisms rather than relying only on verbal answers.\
  [Paper](https://arxiv.org/abs/2602.13294) · [Project](https://tiger-ai-lab.github.io/VisPhyWorld/) · [Repository](https://github.com/TIGER-AI-Lab/VisPhyWorld)

- **[2026-01-29] World of Workflows: A Benchmark for Bringing World Models to Enterprise Systems** — `Benchmark`\
  Evaluates action prediction, database-state changes, and constrained task execution in a ServiceNow environment with cascading business rules and workflows. Table audits expose transition consequences that ordinary tool responses can hide.\
  [Paper](https://arxiv.org/abs/2601.22130) · [Repository](https://github.com/Skyfall-Research/world-of-workflows)\
  *Scope and release note: The executable enterprise rules are supplied, not learned by the benchmark. Setup and evaluation source plus stored trajectories are available; live runs require a ServiceNow developer instance, credentials, and model access. Paper and repository workflow totals differ, so no combined total is asserted.*

- **[2025-10-22] Benchmarking World-Model Learning with Environment-Level Queries** — `Benchmark` · **WorldTest / AutumnBench**\
  Separates reward-free exploration from tests of environment-level knowledge in interactive grid worlds written in the Autumn language. Modified observations, dynamics, and objectives probe prediction, change detection, and planning without requiring a particular learned representation.\
  [Paper](https://arxiv.org/abs/2510.19788) · [Interactive environment](https://autumn.basis.ai) · [Interpreter](https://github.com/BasisResearch/Autumn.cpp) · [Evaluation framework](https://github.com/BasisResearch/MARAProtocol)\
  *Scope and release note: The environments supply executable causal rules; agents are evaluated behaviorally rather than required to emit code. The current title extends the original “Benchmarking World-Model Learning”; October 22, 2025 remains its v1 date. Interpreter and evaluation source are available; benchmark data and model access are separate.*

- **[2025-10-16] Compositional Machine Design as Program Synthesis with LLMs** — `Benchmark` · **BesiegeField**\
  Evaluates programs that assemble and actuate mechanical components, compiles them into simulated machines, and returns physical rollout rewards and state feedback for iterative design or reinforcement learning.\
  [Paper](https://arxiv.org/abs/2510.14980) · [Project](https://besiegefield.github.io/) · [Repository](https://github.com/Godheritage/BesiegeField)\
  *Scope and release note: Besiege supplies the physics and evaluation uses a fixed actuation schedule. Source is available, but deployment requires the purchased game and a separately linked plugin; the plugin binary was not verified.*

- **[2025-02-18] Text2World: Benchmarking Large Language Models for Symbolic World Model Generation** — `Benchmark`  
  Evaluates text-to-PDDL world-model generation across diverse domains with multiple execution-based criteria.  
  [Paper](https://arxiv.org/abs/2502.13092) · [Project](https://text-to-world.github.io/) · [Repository](https://github.com/Aaron617/text2world)

- **[2023-05-24] ByteSized32: A Corpus and Challenge Task for Generating Task-Specific World Models Expressed as Text Games** — `Benchmark`\
  Provides 32 Python text-game worlds and evaluates generated task simulations for executable validity, requested objects and actions, physical constraints, and winnability, including interpreter-guided repair.\
  [Paper](https://arxiv.org/abs/2305.14879) · [Repository](https://github.com/cognitiveailab/BYTESIZED32)

Also see **CWMB** in the GIF-MCTS paper, **CombatStateBench** in Programmable World Model, and **Code4D** in Code2Worlds. These are not counted as additional papers.

## Adjacent renderers, perspectives, and data engines

- **[2026-12-29] Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy** — `Perspective`\
  Compiles executable scene programs into per-frame geometry and attributes, learns a 3D encoder that supplies reference latents to a frozen video backbone, and adapts that encoder using real-video supervision.\
  [Paper](https://arxiv.org/abs/2612.45812)\
  *Scope and release note: PROFIT replaces proxy rendering at inference while retaining an explicit upstream scene program. It is rendering infrastructure rather than a learned transition model; no official implementation or model release was verified.*

- **[2026-12-28] GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction** — `Perspective`\
  Maintains a reference sequence across interactive requests and uses a causal audiovisual renderer to combine appearance references, source video, and structural proxies, with cached history supporting streamed output.\
  [Paper](https://arxiv.org/abs/2612.45408)\
  *Scope and release note: Included for the explicit simulator/engine-proxy rendering path described in the method. The reference sequence is not itself an executable dynamics model, and broader audiovisual tasks remain distinct. No official implementation or weights destination was verified.*

- **[2026-12-25] ProxyAnything: Scalable Video-to-Proxy Synthesis for Code World Models** — `Perspective`\
  Learns to convert footage into simplified geometry proxies, filters misaligned training pairs using motion, and trains a renderer that can subsequently follow proxies produced by executable Three.js scenes.\
  [Paper](https://arxiv.org/abs/2612.42000) · [Project](https://wangpuyi.github.io/ProxyAnything-page/) · [Placeholder repository](https://github.com/wangpuyi/ProxyAnything)\
  *Scope and release note: A data and rendering pipeline explicitly connected to code-defined worlds; it does not recover executable dynamics from the source videos. The repository says code awaits approval, and no downloadable model or dataset release was verified.*

- **[2026-12-24] PixRenderer: VAE-Free Streaming Generative Reference Rendering** — `Perspective`\
  Renders streaming geometry proxies with a compact structure encoder, a causal video backbone, and a decoder that maps backbone features directly to pixels; an adherence control adjusts how closely output follows the proxy.\
  [Paper](https://arxiv.org/abs/2612.41443) · [Project](https://enderfga.cn/PixRenderer) · [Repository](https://github.com/Enderfga/PixRenderer) · [Models](https://huggingface.co/Enderfga/PixRenderer)\
  *Scope and release note: Rendering infrastructure for upstream game engines and code-defined worlds; dynamics remain upstream. Inference/training source and model-file listings are available, requiring external base components and a documented 24 GB CUDA GPU for streaming. The paper’s two-GPU optimized engine is not released; no deployment was reproduced.*

- **[2026-12-24] WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity** — `Perspective`\
  Uses executable scene geometry and persistent surface correspondences to align past appearance with new views, while region-weighted training preserves text and hand structure in proxy-conditioned video.\
  [Paper](https://arxiv.org/abs/2612.41293)\
  *Scope and release note: The scene program supplies object identities, camera paths, and motion; the learned component renders observations rather than discovering transition laws. No paper-specific official project, implementation, or dataset destination was verified.*

- **[2026-12-24] MoRA-World: A World Robots Can Practice In** — `Perspective`\
  Combines synchronized robot-view rendering with explicit geometric guidance; a coding agent turns demonstrations into task programs whose varied layouts and contact sequences are checked in physics simulation before producing training observations.\
  [Paper](https://arxiv.org/abs/2612.40964) · [Project](https://morphi-ai.github.io/world-engine/) · [Repository](https://github.com/morphi-ai/MoRA-World) · [Model card](https://huggingface.co/morphi-data/MoRA-World)\
  *Scope and release note: The physics engine supplies transitions in the simulation-backed workflow; sparse action-map generation alone is not executable dynamics. Inference/training source is available, while adapter access is gated and MiniMax-H3 components and compute are required. The full OMP construction pipeline was not verified as released.*

- **[2026-12-24] SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation** — `Perspective`\
  Aligns generated Gaussian scenes with robot workspaces and collision proxies, records manipulation trajectories in Isaac Sim, and recomposites their synchronized foregrounds across new backgrounds while retaining state–action labels.\
  [Paper](https://arxiv.org/abs/2612.40948) · [Project](https://vpx-ecnu.github.io/SplatWorlds-web)\
  *Scope and release note: An engine-backed data pipeline: existing physics governs interactions, and offline background changes do not resimulate new dynamics. The author project is available; no official code or dataset destination was verified.*

- **[2026-12-24] TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments** — `Perspective`\
  Generates tasks and success specifications from executable service state, rolls out user–agent interactions, and filters or masks faulty steps using tool checks, policy invariants, and observation-grounded verification.\
  [Paper](https://arxiv.org/abs/2612.40269)\
  *Scope and release note: Uses existing Python tool/database environments from EnvScaler, EnvFactory, and related benchmarks; it does not synthesize their transition rules. The paper states that code is public, but no paper-specific official repository was verified.*

- **[2026-12-24] InteractionGym: Closed-Loop Simulation for Real-Time Omni Agents** — `Perspective`\
  Places callers, agents, tools, and interactive environments on a shared event clock, separating computation delay from action duration and recording which observations were available before each decision.\
  [Paper](https://arxiv.org/abs/2612.40251)\
  *Scope and release note: Supplied desktop, robot, and game adapters execute actions and expose state checks; this is simulation and training-data infrastructure rather than learned dynamics. The report leaves detailed evaluation and RL methods for future work; no standalone implementation repository was verified.*

- **[2026-12-23] StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render** — `Perspective`\
  Streams semantic maps from a deterministic code game engine into a MiniMax-H3 renderer, keeping world rules and geometry separate from appearance. Windowed diffusion, distillation, and a causal decoder support repeated interactive rendering with persistent context.\
  [Paper](https://arxiv.org/abs/2612.39090) · [Project](https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/) · [Runtime source](https://github.com/NVlabs/Sana/tree/sol-engine/models/streamrender_h3) · [Model assets](https://huggingface.co/Efficient-Large-Model/StreamRender-H3)\
  *Scope and release note: Rendering infrastructure for supplied executable dynamics, not learned world rules. Runtime source and model-file listings are available, with an eight-GPU deployment profile and substantial external assets. This paper accompanies the existing StreamRender-H3 release row; no deployment was reproduced.*

- **[2026-12-23] Visual Coding: From Human Intent to Executable Visual Artifacts** — `Perspective`\
  Surveys visual-program representations, execution feedback, and editing workflows across interfaces, scenes, animation, and games. Its treatment of interactive behavior connects game-state transitions, physical reasoning programs, and engine-based verification to broader visual authoring.\
  [Paper](https://arxiv.org/abs/2612.39129) · [Survey resources](https://github.com/micky-li-hd/visual-coding-survey)\
  *Scope and release note: A broad perspective included for its explicit executable-world discussion, especially Section 6.5.2; ordinary graphics and document generation do not independently qualify. The author repository contains survey material with placeholder resource buttons, not a released world-model implementation.*

- **[2026-12-22] VoxelMem: video generation with 4D voxel control and memory** — `Perspective`\
  Uses moving voxels to guide video layout and retrieve local appearance and earlier frames. Its simulation and streaming-game applications convert PyBullet trajectories or agent-authored Three.js game state into voxel controls for rendering.\
  [Paper](https://arxiv.org/abs/2612.36479) · [Project](https://bestzzhang.github.io/VAM/)\
  *Scope and release note: Included for the explicit simulator and executable-game interfaces in Appendix A.6; upstream systems supply dynamics. The project shows demonstrations but its Code link has no implementation destination.*

- **[2026-12-21] Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds** — `Perspective` · **PRIME**\
  Uses coding agents and human review to author procedural MuJoCo environments whose programs sample scenes, specify tasks, and check success. These executable worlds supply outcome rewards for training a robot agent that writes measurement and control programs.\
  [Paper](https://arxiv.org/abs/2612.33800) · [Project](https://umass-embodied-agi.github.io/PRIME/) · [Inference repository](https://github.com/UMass-Embodied-AGI/PRIME) · [Model](https://huggingface.co/zhouqh/PRIME-27B)\
  *Scope and release note: Included for generated environment programs, not the code-action policy alone. Inference/evaluation source and model files are available; the full 512-environment training collection and training pipeline were not verified. Deployment requires external simulator assets and GPU/model dependencies.*

- **[2026-12-21] Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment** — `Perspective`\
  Provides a shared interface for agent-authored simulation scenes, physics checks, rendering, and robot workflows. Scene repair preserves mobility and collision constraints, while declarative task predicates evaluate live trajectories or replayed logs.\
  [Paper](https://arxiv.org/abs/2612.34431)\
  *Scope and release note: Infrastructure composes existing physics engines rather than learning transition laws. The paper-linked repository returned HTTP 404; no public implementation release is advertised here.*

- **[2026-12-21] RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering** — `Perspective`\
  Renders engine depth and object-ID buffers using separately assigned appearance references, routing reference features to the corresponding objects. An Unreal benchmark tests object fidelity and selective appearance changes against shared scene structure.\
  [Paper](https://arxiv.org/abs/2612.35623)\
  *Scope and release note: Rendering infrastructure for engine-defined worlds, not learned executable dynamics. No paper-specific implementation or benchmark-download destination was verified.*

- **[2026-12-21] Motion Planning Before Pixel Synthesis in Image-to-Video Generation** — `Perspective`\
  Builds ChainReaction-52K from parameterized scene programs executed in Genesis and rendered in Blender, then trains Augur to predict object motion before synthesizing video. Recorded trajectories support collision-outcome evaluation.\
  [Paper](https://arxiv.org/abs/2612.34189) · [Repository](https://github.com/SJTU-DeepDeltaLab/Augur) · [Dataset](https://huggingface.co/datasets/deepdeltalab/ChainReaction-52K) · [Models](https://huggingface.co/deepdeltalab/Augur)\
  *Scope and release note: Included for the executable simulation/data pipeline; Augur itself is a learned video model. Generation/training source, data-shard listings, and adapter files are available, requiring external base models, Genesis, Blender, and GPU resources. Release guides conflict with current code/weight availability; no end-to-end run was reproduced.*

- **[2026-12-20] Code2Anything: Agent Harness and World Model Co-Evolution** — `Perspective`\
  Organizes research on joint revision of executable world models and the procedures agents use to observe, plan, and gather feedback. Distinguishes what systems retain and proposes matched evaluations that separate world-model changes from agent-procedure changes.\
  [Paper](https://arxiv.org/abs/2612.32888) · [Project](https://aigeeksgroup.github.io/Code2Anything/) · [Survey resources](https://github.com/AIGeeksGroup/Code2Anything)\
  *Scope and release note: A survey and research perspective, not a newly demonstrated dynamics architecture or runnable co-evolution system.*

- **[2026-12-18] NeuRender: Photorealistic Generative Rendering from Engine Signals** — `Perspective`\
  Trains a streaming video renderer on paired real-video and estimated engine signals, accepting either geometry/material buffers or engine-rendered frames. Tests input fidelity on native Unreal output while leaving scene evolution to the upstream engine.\
  [Paper](https://arxiv.org/abs/2612.31579)\
  *Scope and release note: Directly connected rendering infrastructure, not executable-dynamics learning. No paper-specific project, implementation, or weight release was verified.*

- **[2026-12-18] InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation** — `Perspective`\
  Writes task programs that sample scene layouts, compose robot-native interaction skills, and check physical rollouts. Critiques become reusable measurements, and retained body–object trajectories are replayed in furnished scenes to generate aligned visual and action data.\
  [Paper](https://arxiv.org/abs/2612.29980)\
  *Scope and release note: An engine-verified data pipeline with executable scene sampling; MuJoCo and supplied trackers govern motion. Replaying verified contacts in new backgrounds does not resimulate arbitrary new interactions. No official implementation destination was verified.*

- **[2026-12-17] Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics** — `Perspective`\
  Uses coding agents to specialize dynamics, collision, and training kernels for a GPU physics engine, while calibrated scene snapshots support policy previews and comparison with observed robot motion.\
  [Paper](https://arxiv.org/abs/2612.29337)\
  *Scope and release note: Included as infrastructure connected to agent-built simulators and a prototype RoboSimStudio bridge. Dynamics build on supplied Bullet/TDS algorithms; the bridge has limited scene support, and no paper-specific engine release or reported speedup was independently verified.*

- **[2026-12-16] AuraWorld: An Agent Harness for Self-Evolving Code to World** — `Perspective`\
  Builds and checks executable scene/task proxies, reviews their generated videos, and iteratively trains a world-specific renderer adapter on accepted pairs, using failures to guide subsequent tasks and repairs.\
  [Paper](https://arxiv.org/abs/2612.26709) · [Project](https://auraworld-project.github.io/) · [Repository](https://github.com/NoizAI/AuraWorld) · [Renderer adapters](https://huggingface.co/NoizAI/AuraWorld)\
  *Scope and release note: The main learned component adapts rendering of code-defined state; physics uses supplied primitives. Harness, training/inference source, and four LoRA files are available. Full use requires external H3 components, model services, and compatible GPUs; no deployment was reproduced.*

- **[2026-12-16] StyleRecall: Long-Term Appearance Consistency for Rendered Video Stylization** — `Perspective`\
  Uses geometry, material appearance, and RGB correspondences to retrieve earlier stylized patches when scene content reappears, then fuses those references into video generation conditioned on rendered source observations.\
  [Paper](https://arxiv.org/abs/2612.31079) · [Project](https://flzcn.github.io/StyleRecall-site/)\
  *Scope and release note: Included for its explicit Unreal Engine scene-buffer interface and matched replay of camera, geometry, and animation states. The learned component renders appearance, not transitions. Project demonstrations are available; no implementation release was verified.*

- **[2026-12-15] CSVR: Code as a World Simulator, Video Models as Real-Time Renderers** — `Perspective`\
  Executes a shared 3D simulation and renders each player’s camera through a causal video model conditioned on current coarse RGB guides and view-specific history. Studies off-screen action consequences and streaming delivery; the program supplies state transitions, while the learned component renders them. Simulation and renderer source plus adapters are available.\
  [Paper](https://arxiv.org/abs/2612.25010) · [Project](https://yisuanwang.github.io/CSVR/) · [Repository](https://github.com/yisuanwang/CSVR) · [Models](https://huggingface.co/yisuanwang/CSVR)

- **[2026-12-14] UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing** — `Perspective`\
  Creates paired editing videos by modifying selected parameters of executable Unreal Engine scenes while retaining the baseline configuration, timing, and untargeted motion, then trains video editing on the rendered pairs.\
  [Paper](https://arxiv.org/abs/2612.21694)\
  *Scope and release note: Included as an engine-grounded data pipeline, not a learned transition model. Scene selection and engine dynamics are supplied; no official implementation or UE-Edit-410K download destination was verified.*

- **[2026-12-11] Synthetic Physics as Supervision: Learning Real-World Physical Reasoning in Vision-Language Models** — `Perspective`\
  Generates rigid-body and fluid scenes with supplied simulators, reads physical answers from executed state, and uses those answers for supervised training and verifiable-reward refinement of a vision-language model.\
  [Paper](https://arxiv.org/abs/2612.19218) · [Repository](https://github.com/QuantumByte-01/PhysSim-VLM) · [Dataset](https://huggingface.co/datasets/Swastikr/PhysSim-VLM-Dataset)\
  *Scope and release note: This is simulator-grounded supervision rather than executable dynamics learned by the VLM. Data-generation and evaluation source are available; training uses an external hosted service, and no reported result was reproduced.*

- **[2026-12-10] 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications** — `Perspective`\
  Surveys executable spatial representations from geometry and articulation to persistent state transitions, connecting program synthesis, coding agents, generative renderers, and separate checks of execution and visual fidelity.\
  [Paper](https://arxiv.org/abs/2612.17181) · [Project](https://halley-lab.github.io/3d-coding/) · [Bibliography](https://github.com/Halley-Lab/Awesome-3D-Coding)\
  *Scope and release note: Included for its explicit treatment of code world models and simulation, rather than static graphics alone. The author project and bibliography are survey resources, not a new runtime or benchmark implementation.*

- **[2026-12-09] Object Anchor:Scaling Instance-Centric Generative Video Rendering** — `Perspective`\
  Conditions generative rendering on instance identity and fixed world-space anchors alongside engine-rendered geometry, preserving object correspondence across motion and revisits.\
  [Paper](https://arxiv.org/abs/2612.14777) · [Project](https://genuxtech.com/research/object-anchor/) · [Normal-control adapter](https://huggingface.co/GenuX-Tech/object-anchor) · [Partial HyperScene dataset](https://huggingface.co/datasets/GenuX-Tech/hyperscene)\
  *Scope and release note: The scene and simulator supply motion. A normal-control adapter and partial HyperScene data are available, but the author-linked implementation repository returned 404; external MiniMax-H3 components are required.*

- **[2026-12-08] WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models** — `Perspective`\
  Maintains explicit scene geometry and observation memory, rehearses camera and actor trajectories as rendered references, and uses generated frames to update the world for subsequent video segments.\
  [Paper](https://arxiv.org/abs/2612.13168) · [Project](https://worldrehearsal.github.io/) · [Demo harness source](https://github.com/byb-eng/WorldRehearsal/tree/code)\
  *Scope and release note: Controls reference construction and memory rather than learning physical laws. The linked code branch contains a demo harness despite the project’s coming-soon label; live generation requires prepared scenes, perception services, model weights, and external workers.*

- **[2026-12-08] Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models** — `Perspective`\
  Uses a shared renderable twin to condition paired egocentric videos, reads object poses back from generated views, and writes accepted changes into the twin for later observations; real-room examples use agent-authored geometry.\
  [Paper](https://arxiv.org/abs/2612.13701) · [Project](https://twin-in-the-loop.github.io/)\
  *Scope and release note: Interaction dynamics remain in the video generator; the procedural twin stores and renders recovered state rather than executing learned transition rules. The project marks code as coming soon.*

- **[2026-12-08] RobotDLSS: Sim-to-Real Rendering from Reference Images** — `Perspective`\
  Uses simulated RGB and optional scene buffers plus reference photos to render robot trajectories for synthetic policy training and simulation-based policy evaluation.\
  [Paper](https://arxiv.org/abs/2612.14021) · [Project](https://allenai.github.io/RobotDLSS/) · [Inference repository](https://github.com/allenai/RobotDLSS) · [Model](https://huggingface.co/allenai/RobotDLSS)\
  *Scope and release note: The simulator supplies dynamics. Inference source, a dataset-rendering workflow, and model files are available; training code is pending, and rendering requires external FLUX.2 components and a compatible CUDA GPU.*

- **[2026-12-07] EdenLive: Real-Time Generative Rendering from Any Visual Reference** — `Perspective`\
  Converts code- or engine-rendered reference streams into detailed video through a shared visual conditioner and a distilled streaming generator, while upstream programs retain interaction logic and world state.\
  [Paper](https://arxiv.org/abs/2612.11880) · [Project](https://vast-eden.ai/?p=edenlive) · [Repository](https://github.com/VAST-AI-Research/EdenLive) · [Models](https://huggingface.co/VAST-AI/EdenLive)\
  *Scope and release note: This renderer also accepts recorded video; it does not recover executable dynamics. Offline and streaming source, model files, and integration guides are available. Its previously listed project release is counted separately; no deployment was reproduced.*

- **[2026-12-07] WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling** — `Perspective`\
  Pairs agent-authored Blender proxies at several detail levels with synchronized scene buffers and revisit trajectories, and trains a geometry-guided memory renderer with appearance-recall evaluation.\
  [Paper](https://arxiv.org/abs/2612.11702) · [Project](https://luocfprime.github.io/WorldRender/) · [Repository](https://github.com/TencentARC/WorldRender) · [Gated model](https://huggingface.co/TencentARC/WorldRender)\
  *Scope and release note: WorldRender supplies rendering data and memory infrastructure rather than learned dynamics. Inference and evaluation source are available; the LoRA requires access approval, and full training data remain pending.*

- **[2026-12-07] WorldBind: Explicit Correspondence Makes 4D Composition Easy** — `Perspective`\
  Renders composed 4D scenes using paired appearance and world-coordinate guidance that binds moving regions to references, with an agent-assisted Blender workflow for authoring motion and camera paths.\
  [Paper](https://arxiv.org/abs/2612.11686) · [Project](https://worldbind.github.io/)\
  *Scope and release note: The authoring layer uses keyframes or tracked motion, not learned interaction laws. The project provides demonstrations; no implementation or model destination was verified.*

- **[2026-12-07] LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction** — `Perspective`\
  Couples a director model with audiovisual generation that accepts code-authored 3D proxies, preserving their camera and simulation timing while refining appearance and streaming output.\
  [Paper](https://arxiv.org/abs/2612.11071) · [Repository](https://github.com/LynnReal-AI/LynnReal)\
  *Scope and release note: Included for its executable-proxy rendering pathway. Runtime, creation-workspace source, and model download guides are available; physical state evolution remains upstream and a full deployment was not reproduced.*

- **[2026-12-04] Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds** — `Perspective` · **Onto**\
  Renders a persistent geometric scaffold with depth-conditioned video generation and scene-attached appearance memory, while upstream programs, game logic, and physics engines drive scene changes.\
  [Paper](https://arxiv.org/abs/2612.07009) · [Project](https://yihua7.github.io/OnTo-website/)\
  *Scope and release note: An optional scene harness assembles geometry through parameterized construction functions; the renderer does not discover executable dynamics. Project demonstrations are available, without a verified code or weights destination.*

- **[2026-12-04] Code-As-Policy Towards Agentic Generative Intelligence** — `Perspective` · **CAP**\
  Uses executable drafts to guide visual generation and, in its video extension, reconstructs robot and object motion as time-parameterized Python programs to supervise a draft-conditioned renderer.\
  [Paper](https://arxiv.org/abs/2612.06940)\
  *Scope and release note: Inclusion concerns the executable motion-draft extension beyond the broader image-generation study. These programs reconstruct trajectories rather than learn action-conditioned physical laws; no official implementation destination was verified.*

- **[2026-12-03] MemCWM: Memory for Revisits in Code World Models** — `Perspective`\
  Uses code-world depth and camera state to reproject prior generated keyframes into a renderer's reference channel, selectively restoring appearance when surfaces are revisited.\
  [Paper](https://arxiv.org/abs/2612.06486) · [Project](https://leduy99.github.io/MemCWM/) · [Placeholder repository](https://github.com/leduy99/MemCWM)\
  *Scope and release note: This adds visual memory to an existing code-world renderer, not transition-rule learning. The inspected repository contains a README and ignore file; training and inference code are announced for later release.*

- **[2026-12-03] InterPlay: Bridging Physical Simulation and Flexible Video Generation** — `Perspective`\
  Builds and revises a structured physical scene, simulates selected objects with Genesis, and conditions video generation on their trajectories while allowing unsimulated elements to evolve freely.\
  [Paper](https://arxiv.org/abs/2612.05419) · [Project](https://genintel.github.io/InterPlay/)\
  *Scope and release note: Supplied solvers govern only the selected objects; the video model generates remaining motion and effects. The project provides demonstrations and marks code coming soon.*

- **[2026-12-02] UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory** — `Perspective`\
  Extends a procedural parkour course through validated agent plans and renders its engine-controlled motion with a causal video model whose appearance memory is selected by surface visibility.\
  [Paper](https://arxiv.org/abs/2612.02942) · [Project](https://yeyinglab.github.io/UnboundRun/) · [Repository](https://github.com/YeyingLab/UnboundRun)\
  *Scope and release note: The engine owns gameplay and world state. Inference, browser, training, and data-preparation source are available; neural rendering requires separate weights and GPU resources.*

- **[2026-12-02] DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory** — `Perspective`\
  Reconstructs editable Python blocks worlds with persistent object identities and trajectories, then conditions driving-video generation on their projections and retrieves appearance memory per instance.\
  [Paper](https://arxiv.org/abs/2612.04169) · [Project](https://minseop-kwak.github.io/DriveBlox/) · [Announcement repository](https://github.com/minseop-kwak/DriveBlox)\
  *Scope and release note: The program specifies scene geometry and motion rather than discovering traffic dynamics. The repository contains documentation and visual assets; implementation and checkpoints remain pending.*

- **[2026-12-01] Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond** — `Perspective`\
  Surveys video models as renderers of externally specified content, separating fixed and streamed proxies and examining state ownership, conditioning interfaces, and adherence evaluation.\
  [Paper](https://arxiv.org/abs/2612.02428) · [Project](https://genrender-hub.github.io/) · [Survey repository](https://github.com/GenRender-Hub/Awesome-Generative-Renderers)\
  *Scope and release note: A survey and literature hub, not a newly released dynamics model. Its internal November date does not replace the December 1 arXiv first submission.*

- **[2026-12-01] Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data** — `Perspective`\
  Converts human videos into executable scene-and-task specifications, compiles and verifies humanoid motion within those scenes, and renders aligned demonstrations with controlled layout and appearance variations.\
  [Paper](https://arxiv.org/abs/2612.01632)\
  *Scope and release note: ReEnact uses supplied skills, assets, and a deterministic motion compiler; accepted motion follows the instantiated scene rather than recovering exact observed trajectories. No official implementation destination was verified.*

- **[2026-12-01] Code World Models: Architectures, Capabilities, and Evaluation** — `Perspective`\
  Reviews how code-world systems divide rules, simulation, scene proxies, verification, memory, and authoring between executable runtimes and learned video generation.\
  [Paper](https://arxiv.org/abs/2612.01249)\
  *Scope and release note: A review with an illustrative evaluation case study, not a new general-purpose world-model architecture. No official implementation destination was verified.*

- **[2026-11-30] Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds** — `Perspective`\
  Binds cached per-object appearance references to structural proxies at anchor frames, then renders code-defined scene trajectories while preserving instance identity across newly revealed views.\
  [Paper](https://arxiv.org/abs/2611.41277) · [Project](https://aawangas.github.io/ref-renderer/) · [Announcement repository](https://github.com/Aawangas/ref-renderer)\
  *Scope and release note: Scene programs provide structure and motion; the model supplies appearance. The repository contains paper assets and documentation, with code and checkpoints coming soon.*

- **[2026-11-29] SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance** — `Perspective`\
  Conditions video generation on simulated object trajectories, physical parameters, and local scene relations, using a code-driven rigid-body data engine and one-parameter intervention tests.\
  [Paper](https://arxiv.org/abs/2611.39719) · [Project](https://scenario-video.github.io) · [Repository](https://github.com/Hammour-steak/SCENARIO) · [Data pipeline](https://github.com/Hammour-steak/SCENARIO-Data)\
  *Scope and release note: Explicit simulation supplies guidance and ground truth; predicted visual dynamics remain neural. Inference, evaluation, and data-generation source require external weights and rendering assets.*

- **[2026-11-27] MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory** — `Perspective`\
  Uses engine-provided geometry and object coordinates to retrieve appearance patches from a persistent memory bank, conditioning streaming video on those patches and introducing CodeMemBench for revisits and object motion.\
  [Paper](https://arxiv.org/abs/2611.37359) · [Project](https://dantargaryen.github.io/memorenderer-project-page/) · [Placeholder repository](https://github.com/DanTargaryen/MemoRenderer)\
  *Scope and release note: The upstream engine supplies world state and dynamics. The project links a README-only announcement whose code release is pending.*

- **[2026-11-27] Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation** — `Perspective` · **ParForce**\
  Constructs physical scene conditions from an image and action, simulates particle and depth trajectories to guide a video teacher, and distills that guidance into a student that generates without simulation.\
  [Paper](https://arxiv.org/abs/2611.37479)\
  *Scope and release note: The executable connection is the teacher’s external scene constructor and simulator; the distilled student has no explicit runtime world program. No official method implementation destination was verified.*

- **[2026-11-27] VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation** — `Perspective`\
  Executes generated scene programs to inspect persistent object and camera states, then uses geometric and temporal checks to filter training trajectories and refine the video-directing workflow.\
  [Paper](https://arxiv.org/abs/2611.38151) · [Project](https://steller-chen.github.io/VideoRSI/) · [Repository](https://github.com/Steller-Chen/VideoRSI-code)\
  *Scope and release note: Inference and 4D-checking source are available with external director, image, and video models required. The checks do not certify complete physical correctness; training and harness-evolution code were not found in the inspected tree.*

- **[2026-11-26] MaLiang: Painting Playable Game Worlds from Numbers** — `Perspective`\
  Renders game-state integer maps through a compact class encoder and a streaming video model, allowing upstream game rules to edit objects and effects without producing a separate RGB proxy video.\
  [Paper](https://arxiv.org/abs/2611.35782) · [Project](https://yeyinglab.github.io/MaLiang/) · [Repository](https://github.com/YeyingLab/MaLiang)\
  *Scope and release note: Rules and state transitions remain upstream. Training, distillation, and inference source plus checkpoints are available; execution requires external backbone assets and compatible GPU resources.*

- **[2026-11-26] ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation** — `Perspective`\
  Pairs real videos with editable temporal scene proxies and distills repeated agent repairs into a reusable construction workflow, supporting video-to-proxy reconstruction and proxy-guided rendering.\
  [Paper](https://arxiv.org/abs/2611.36315) · [Project](https://garfield-kh.github.io/ProxyVerse-15K/) · [Partial repository](https://github.com/Garfield-kh/ProxyVerse-15K)\
  *Scope and release note: Baseline training/inference source is available, but the construction harness, proxy renderer, and full test inputs are not included. Recorded object trajectories do not supply new-action dynamics.*

- **[2026-11-26] BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving** — `Perspective`\
  Renders synchronized surround-camera video from maps and object boxes projected by an explicit traffic simulator, separating rule-based state evolution from autoregressive appearance generation.\
  [Paper](https://arxiv.org/abs/2611.36334) · [Project](https://jiangchaokang.github.io/boschdreams-7v-report/)\
  *Scope and release note: Traffic reactions follow supplied policies rather than learned driver dynamics. The author page provides demonstrations and the technical report; no implementation or model-weight release was verified.*

- **[2026-11-25] Neural Rendering Compiler: Generative Video Models as Programmable Renderers** — `Perspective` · **NeurCo**\
  Profiles frozen video models, compiles requested controls into compatible prompts or visual conditions, and generates checked Blender motion programs when proxy video or depth provides a suitable rendering interface.\
  [Paper](https://arxiv.org/abs/2611.34680) · [Project](https://openraiser.github.io/NeurCo/) · [Announcement repository](https://github.com/OpenRaiser/NeurCo)\
  *Scope and release note: The executable-world connection is its Blender proxy backend; other paths only rewrite prompts or construct images. The linked repository contains project assets and documentation, with placeholder author fields and no verified compiler implementation.*

- **[2026-11-25] DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering** — `Perspective`\
  Reconstructs task-relevant simulation scenes and interaction programs, executes them to obtain synchronized robot actions and proxy videos, and trains a renderer that converts these rollouts into visual demonstrations for policy learning.\
  [Paper](https://arxiv.org/abs/2611.34671) · [Project](https://robbinw.github.io/DemoFoundry-Web/) · [Repository](https://github.com/RobbinW/DemoFoundry) · [Renderer adapter](https://huggingface.co/RobbinWang123/demofoundry-h3) · [Dataset](https://huggingface.co/datasets/RobbinWang123/DemoFoundry)\
  *Scope and release note: A stacking example, rendering source, adapter weights, and paired-video files are available; external models and simulation dependencies remain required. Simulator action labels do not guarantee that every generated frame matches the executed state.*

- **[2026-11-24] A Mesh to Remember: Persistent Appearance for Interactive Video Worlds** — `Perspective` · **M2R**\
  Renders code-authored mesh worlds while storing generated features in object-local surface cells, retrieving shared appearance memory as objects move, viewpoints return, or multiple agents observe the same surfaces.\
  [Paper](https://arxiv.org/abs/2611.32445) · [Project](https://research.nvidia.com/labs/sil/projects/m2r/)\
  *Scope and release note: Geometry and world evolution remain upstream; this is appearance rendering and memory. The official project provides demonstrations without a verified implementation or weights destination.*

- **[2026-11-24] PlayRender: Streaming Neural Rendering for Interactive Worlds** — `Perspective`\
  Renders streaming game video from engine-rasterized untextured proxies and appearance references, distilling a bidirectional teacher into a causal chunk generator.\
  [Paper](https://arxiv.org/abs/2611.38025)\
  *Scope and release note: The game engine owns articulated motion, contacts, and camera state; the renderer does not infer those rules. No official implementation destination was verified.*

- **[2026-11-21] Eidetic Code World Model** — `Perspective` · **Paintress**\
  Couples executable proxy geometry with persistent Gaussian appearance memory, refining a temporary reader map to condition future rendering while newly emitted views update the retained map; Expedition-33 tests appearance on revisits.\
  [Paper](https://arxiv.org/abs/2611.28878) · [Project](https://gabrielinger.github.io/Eidetic-Code-World-Model/) · [Benchmark and evaluation source](https://huggingface.co/datasets/Winking-Tian/expedition33-bench-v1)\
  *Scope and release note: Evaluation uses static scenes and compares each system with its own first visit; this studies rendering memory rather than learned interaction dynamics. The author-linked Expedition-33 release now provides benchmark files and evaluation source; generation requires an external model adapter, and optional judge thresholds still need calibration. Paintress implementation and model weights remain unverified as of December 18, 2026.*

- **[2026-11-19] ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds** — `Perspective`\
  Renders engine-provided proxies with chunk-wise prompt and subject-reference updates, compressed visual history, and alignment across proxy formats; WorldPrism supplies paired observations from several world sources.\
  [Paper](https://arxiv.org/abs/2611.25838) · [Project](https://rainzor.github.io/contextrenderer/)\
  *Scope and release note: World state and interaction rules remain upstream. The project provides demonstrations; implementation, weights, and dataset-release destinations were not verified.*

- **[2026-11-18] Game2Player: Scaling Gameplay Experience for Visual Agents through Environment-Player Co-Development** — `Perspective`\
  Adapts existing web games into state-observable task environments, uses player feedback to repair their implementations and verifiers, and collects progress-labeled trajectories for visual-policy training; introduces PlayerBench.\
  [Paper](https://arxiv.org/abs/2611.24154) · [Project](https://game2player.github.io/) · [Repository](https://github.com/game2player/Game2Player)\
  *Release and scope note: Environment-building, rollout, and training source are available; third-party game builds and assets are excluded and must be reconstructed from their sources. This is an executable-environment data engine, not a learned dynamics model.*

- **[2026-11-17] Code World Model 2.0: Towards Infinite Controllable Video Generation** — `Perspective` · **Invoker-Render**\
  Renders engine-defined proxy streams at varying geometric detail through bidirectional and causal video models, progressively training few-step generation on increasingly self-generated histories while world rules remain upstream.\
  [Paper](https://arxiv.org/abs/2611.22925) · [Project](https://www.inclusion-ai.org/CodeWorldModel/) · [Repository](https://github.com/inclusionAI/CodeWorldModel) · [Models](https://huggingface.co/inclusionAI/invoker-render-1.0)

- **[2026-11-17] When the World Is the Test Suite: Agentic Intelligence for the Physical World** — `Perspective`\
  Surveys how agents construct and verify physical programs, including generated training worlds, distinguishing execution, task feasibility, and intended physical behavior while examining how accepted programs become reusable experience.\
  [Paper](https://arxiv.org/abs/2611.22291) · [Project](https://physicalworldagent.github.io/) · [Companion reading list](https://github.com/PhysicalWorldAgent/Awesome-PhysicalWorldAgent)

- **[2026-11-11] CoCode-World: Shared 3D Proxy Representation for Multi-Player World Models** — `Perspective`\
  Jointly renders two player views from a shared geometric proxy and appearance references, adapting a video model to coordinate cross-view identity while game-engine state supplies layout, motion, and occlusion.\
  [Paper](https://arxiv.org/abs/2611.15602) · [Project](https://iapple233.github.io/CCW/) · [Repository](https://github.com/IApple233/CoCode-World)\
  *Release and scope note: This is the paper associated with the separately tracked CoCode-World release above; new-action dynamics remain outside the renderer.*

- **[2026-11-09] PhysOPSD: Code as Privilege for Physically Plausible Video Generation** — `Perspective`\
  Constructs verified simulation programs and paired physical variations to supervise on-policy video-model self-distillation, transferring draft-conditioned physical guidance into a generator that runs without the simulator at inference.\
  [Paper](https://arxiv.org/abs/2611.12411) · [Project](https://haroldchen19.github.io/PhysOPSD-site/) · [Announcement repository](https://github.com/aigc3d/PhysOPSD)\
  *Release and scope note: The repository provides paper resources; training and inference code are pending approval, and pretrained weights are not included as of November 14, 2026.*

- **[2026-11-08] From Game Generation to Game Playing: Fully Automated Ability Training for Vision-Language-Action Models** — `Perspective` · **Script2Play**\
  Uses coding agents to build skill-conditioned games, scene generators, rule mirrors, and state-based verifiers, then records successful programmatic teachers to train a visual game policy by behavior cloning.\
  [Paper](https://arxiv.org/abs/2611.11136)

- **[2026-11-02] Isekai3D SDG: A Platform for Diverse Synthetic Gameplay Visual Data** — `Perspective`\
  Records configurable Unreal gameplay state, actions, and camera paths, then replays the same simulation under varied rendering and capture settings to produce aligned training data; coding assistants can configure and inspect generation runs.\
  [Paper](https://arxiv.org/abs/2611.03626) · [Organization page](https://research.nvidia.com/publication/2026-10_isekai3d-sdg-platform-diverse-synthetic-gameplay-visual-data)

- **[2026-10-29] Video Generation Meets Agent Harness: Agentic Video Generation, Agentic World Modeling and Recursive Self-Improvement** — `Perspective`\
  Surveys agent runtimes around video generation, including hybrid designs where engines or written programs maintain world state, and distinguishes output revision from changes to models and improvement procedures.\
  [Paper](https://arxiv.org/abs/2610.40191) · [Project](https://agentic-videogen.github.io/)

- **[2026-10-29] Assuring Learning-Enabled Cyber-Physical Systems with Foundation Models: A Neuro-Symbolic Agenda for Testing, Verification, and Runtime Assurance** — `Perspective`\
  Proposes shared symbolic world representations, contracts, and domain-specific specifications as the basis for scenario generation, conformance testing, compositional verification, and runtime monitoring of physical systems.\
  [Paper](https://arxiv.org/abs/2610.39547)\
  *Scope and release note: A research agenda connecting structured world models to executable tests and verified synthesis, not a released world-model architecture or established system-wide guarantee. No paper-specific implementation destination was verified.*

- **[2026-10-23] Tempo-Zero: Recursive Self-Play in Executable Worlds for Video Reasoning** — `Perspective`  
  Uses executable event worlds to generate videos with exact answers and evidence intervals, training a shared questioner–solver policy whose validated rule changes alter later self-play environments.  
  [Paper](https://arxiv.org/abs/2610.32433) · [Project](https://alchemist-jo.github.io/tempo-zero/)

- **[2026-10-22] AnyGameRenderer: Entity-Consistent Generative Rendering Across Games and an Entity-Level Benchmark** — `Perspective`\
  Adapts a video renderer to coarse recordings from agent-built games and engines, evaluating entity identity, count, position, and timing while leaving gameplay state and rules in upstream programs.\
  [Paper](https://arxiv.org/abs/2610.31466) · [Project](https://alaya-lab.github.io/AnyGameRenderer) · [Repository](https://github.com/AlayaLab/AnyGameRenderer)

- **[2026-10-21] NeuralSRender: G-Buffer Guided Video Diffusion for Sim-to-Real Rendering** — `Perspective`\
  Conditions video diffusion on simulator-exported geometry and material buffers, then adapts appearance with a separate real-video stage while retaining the upstream scene and motion controls.\
  [Paper](https://arxiv.org/abs/2610.29200) · [Repository](https://github.com/WHU-USI3DV/NeuralSRender)\
  *Scope and release note: Training/inference source and author-linked LoRA files are available; base models and inputs remain external, and GenReal is still unchecked on the release list. The simulator supplies dynamics.*

- **[2026-10-20] SolarRenderer: Few-Step Generative Reference Rendering** — `Perspective`  
  Adapts a frozen video backbone with control and acceleration LoRAs to render structural videos from engines or agents, including a causal streaming variant; world-state evolution remains upstream.  
  [Paper](https://arxiv.org/abs/2610.28630) · [Repository](https://github.com/Enderfga/SolarRenderer) · [Models](https://huggingface.co/Enderfga/SolarRenderer)

- **[2026-08-31] WebWorld: The Browser as a World Model for Self-Improving Web Code** — `Perspective`  
  Treats the browser as an existing executable simulator and admits code-improvement supervision through behavior-verifying interaction contracts. It does not learn the browser's dynamics.  
  [Paper](https://arxiv.org/abs/2608.30530)

- **[2026-08-27] Magpie: Real-Time World Renderer for Interactive Games** — `Perspective`\
  Keeps authored gameplay rules and persistent state in a game engine, streams its white-box observations to a video renderer, and retrieves viewpoint-relevant visual history while the engine resolves player actions.\
  [Paper](https://arxiv.org/abs/2608.27168)\
  *Scope note: Reported rendering throughput excludes chunk collection and transfer; the paper estimates approximately 1.55 seconds of action-to-observation latency. No official implementation destination was verified.*

- **[2026-08-26] Agentic Game Development as a Verifiable Trajectory Data Engine for Scaling World Models** — `Perspective`  
  Proposes human–engine verification as a source of grounded feedback and trajectory data for world-model training, rather than introducing another learned transition model.  
  [Paper](https://arxiv.org/abs/2608.25518)

- **[2026-08-05] Reasoning Core: Designing Broad Procedural Data for Completion-Supervised Reasoning Training** — `Perspective`\
  Generates verifiable reasoning data, including sampled symbolic planning domains with executable preconditions and effects and adversarial games with generated rule systems; search and semantic scorers supply checked targets.\
  [Paper](https://arxiv.org/abs/2608.05148) · [Repository](https://github.com/sileod/reasoning-core)\
  *Scope and release note: Included for domain and transition-rule generation within a broader training-data library, not its generic coding tasks. Generator and scorer source is available; the current repository has evolved beyond the paper snapshot, and no training run was reproduced.*

- **[2026-07-30] Video Models as Native 4D Renderers: World-Grounded Conditioning from Animated Mesh** — `Perspective` · **DAR**\
  Conditions a video renderer on persistent surface identities, world positions, normals, and camera rays from animated meshes, using programmatically assembled Blender and Unreal scenes; the upstream scene specifies motion rather than the renderer learning executable transition rules.\
  [Paper](https://arxiv.org/abs/2608.00094)

- **[2026-07-23] Closing the Loop: Training-Free Revisit Consistency for Autoregressive Generative Rendering** — `Perspective`\
  Retrieves earlier video latents by camera pose and uses depth reprojection to guide attention when revisiting engine-defined scenes, improving rendering consistency while leaving world geometry and dynamics upstream.\
  [Paper](https://arxiv.org/abs/2607.21848) · [Project](https://wenchao-m.github.io/ClosetheLoop.github.io/)\
  *Release note: The project provides demonstrations, but its Code button has no implementation destination as of November 16, 2026.*

- **[2026-07-21] Generative World Renderer at the Speed of Play** — `Perspective` · **AlayaRenderer-Flash**\
  Streams generative RGB rendering from a game engine’s geometry and material buffers using autoregressive history compression, few-step diffusion, and distilled codecs.\
  [Paper](https://arxiv.org/abs/2607.18703)\
  *Scope and release note: The upstream engine executes interaction rules and physics. The paper-linked project site returned HTTP 530; no accessible official implementation destination was verified.*

- **[2026-07-15] From Pixels to States: Rethinking Interactive World Models as Game Engines** — `Perspective`\
  Examines interactive world models through the action–state–observation loop of game engines and describes a gameplay data engine that aligns actions, engine-exported state, and video.\
  [Paper](https://arxiv.org/abs/2607.14076)\
  *Scope and release note: A perspective and data-engine paper, not a synthesized dynamics architecture. No official dataset or implementation destination was verified.*

- **[2026-07-14] The GEST-Engine: From Event Graphs to Synthetic Video. A Full Technical Report** — `Perspective`\
  Compiles event graphs into coordinated actor actions in a scripted game engine, retaining object state, temporal constraints, and frame-aligned annotations. A language-model director builds graphs through operations checked by the same state backend. This supplies executable video-generation and data infrastructure using an existing engine, not learned physical dynamics.\
  [Paper](https://arxiv.org/abs/2607.12231)

- **[2026-07-04] ProxyUp: Training-Free Proxy-Conditioned Video Generation for Controllable Dynamics** — `Perspective`\
  Transfers motion from coarse simulation or recorded proxies into generated video by preserving selected proxy latents, adding noise to regions being regenerated, and relaxing the combined latent before sampling. Its simulation subset uses authored Blender dynamics.\
  [Paper](https://arxiv.org/abs/2607.03732) · [Project](https://zanue.github.io/proxyup/) · [Repository](https://github.com/Zanue/ProxyUp)\
  *Scope and release note: Included as rendering infrastructure for externally supplied dynamics; it does not identify transition rules. Inference source, configurations, and proxy examples are available, with external Wan2.2 weights and dependencies required.*

- **[2026-06-10] Agentic Environment Engineering for Large Language Models: A Survey of Environment Modeling, Synthesis, Evaluation, and Application** — `Perspective`\
  Surveys environment modeling, synthesis, evaluation, and co-evolution, distinguishing explicit code- and rule-driven transition systems from neural simulators and reviewing how generated environments are validated.\
  [Paper](https://arxiv.org/abs/2606.12191)\
  *Scope and release note: Included for its treatment of symbolic environment synthesis and executable transition semantics within a broader survey. Cited third-party systems are not a release of the survey itself; only the paper is linked.*

- **[2026-06-08] Bridging the Agent-World Gap: Language World Models for LLM-based Agents** — `Perspective`\
  Surveys language-based environment models across construction, planning, training, and evaluation, explicitly contrasting neural state prediction with programs that execute environment transitions.\
  [Paper](https://arxiv.org/abs/2606.09032) · [Author bibliography](https://github.com/sustech-nlp/awesome-text-world-models)\
  *Scope and release note: A survey, not a new dynamics implementation. The v1 title used “Text World Models”; the current abstract uses “Language World Models,” while the current HTML heading differs. The December 13 revision retains the June 8 first-submission date.*

- **[2026-05-18] Scalable Environments Drive Generalizable Agents** — `Perspective`\
  Distinguishes collecting more trajectories from expanding executable environment rule sets, and discusses programmatic generators, controllable rule variation, and checks on transitions and feedback.\
  [Paper](https://arxiv.org/abs/2605.18181)\
  *Scope and release note: A position paper on environment scaling and evaluation, not a released world-model architecture. No paper-specific implementation destination was verified.*

- **[2026-04-24] Agentic World Modeling: Foundations, Capabilities, Laws, and Beyond** — `Perspective`\
  Surveys predictive, rollout, and model-revision capabilities across physical, digital, social, and scientific environments. Its digital-world discussion connects synthesized transition programs, executable app replicas, and renderable GUI code. Included as a broader perspective containing these mechanisms, not as a new executable world-model architecture.\
  [Paper](https://arxiv.org/abs/2604.22748) · [Author bibliography](https://github.com/matrix-agent/awesome-agentic-world-modeling)

- **[2026-04-02] Generative World Renderer** — `Perspective`\
  Collects synchronized gameplay RGB and geometry/material buffers to train inverse and forward video renderers, enabling appearance edits while the upstream game engine defines scene evolution.\
  [Paper](https://arxiv.org/abs/2604.02329) · [Project](https://alaya-studio.github.io/renderer/) · [Repository](https://github.com/AlayaLab/AlayaRenderer)\
  *Scope and release note: Rendering source and fine-tuned checkpoints are available, with external base-model dependencies. The gameplay dataset and collection toolkit remain pending; this is distinct from AlayaRenderer-Flash.*

- **[2026-03-24] RealMaster: Lifting Rendered Scenes into Photorealistic Video** — `Perspective`\
  Builds paired engine-rendered and enhanced videos through keyframe editing and structural propagation, then trains an adapter to translate game-engine sequences while retaining their scene layout and motion.\
  [Paper](https://arxiv.org/abs/2603.23462) · [Project](https://danacohen95.github.io/RealMaster/)\
  *Scope and release note: The explicit connection is rendering existing game worlds; this does not discover executable dynamics or establish an interactive streaming runtime. No official implementation or weights destination was verified.*

- **[2026-03-06] Physical Simulator In-the-Loop Video Generation** — `Perspective`\
  Reconstructs objects and scene motion from a template video, initializes a physical simulator, and uses simulated trajectories and pixel correspondences to guide video generation and texture-consistency refinement.\
  [Paper](https://arxiv.org/abs/2603.06408) · [Project](https://vcai.mpi-inf.mpg.de/projects/PSIVG/) · [Repository](https://github.com/MarkHershey/PSIVG)\
  *Scope and release note: Uses a supplied MPM simulator rather than synthesized laws. Reference pipeline source is available; the setup documents multiple environments, external checkpoints, Linux, and an H100 GPU. No full run was reproduced.*

- **[2026-02-27] Foundation World Models for Agents that Learn, Verify, and Adapt Reliably Beyond Static Environments** — `Perspective`\
  Proposes persistent world models that combine calibrated abstractions, formal rewards, and reusable dynamics programs. Its test-time loop generates formal environment models, checks them against specifications, and revises them using counterexamples and new interactions.\
  [Paper](https://arxiv.org/abs/2602.23997)\
  *Scope and release note: A research agenda: the proposed PRISM-model and verifier loop is not an implemented or independently validated foundation world model. No official implementation destination was verified.*

- **[2026-01-29] Coarse-to-Real: Generative Rendering for Populated Dynamic Scenes** — `Perspective` · **C2R**\
  Conditions video generation on coarse simulation or game renders that specify scene layout, camera motion, and crowd trajectories, while learning appearance and finer visual motion from real footage.\
  [Paper](https://arxiv.org/abs/2601.22301) · [Project](https://gonzalognogales.github.io/coarse2real/) · [Inference repository](https://github.com/GonzaloGNogales/coarse2real/)\
  *Scope and release note: Inference source is available; the model inventory is manually gated and external Wan2.1 and DINOv3 assets are required. The method is non-autoregressive, with interactive real-time rendering left for future work.*

- **[2025-12-18] FrameDiffuser: G-Buffer-Conditioned Diffusion for Neural Forward Frame Rendering** — `Perspective`\
  Renders successive Unreal Engine frames from geometry and material buffers while conditioning on the previous generated frame. Separate structural and temporal controls support scene edits while the engine retains responsibility for geometry and interaction.\
  [Paper](https://arxiv.org/abs/2512.16670) · [Project](https://framediffuser.jdihlmann.com/)\
  *Scope and release note: Environment-specific neural rendering, not learned world dynamics. The paper reports roughly one frame per second on its consumer-hardware setup; real-time operation remains future work. The project provides demonstrations, but no paper-specific implementation destination was verified.*

- **[2025-09-25] ControlHair: Synergizing Physics Simulator and Video Diffusion for Controllable Dynamic Hair Rendering** — `Perspective`\
  Runs a physics simulator to produce hair motion, extracts strand-orientation and pose controls, and conditions video diffusion on those controls and a reference appearance. Users alter simulated forces and material settings upstream of rendering.\
  [Paper](https://arxiv.org/abs/2509.21541) · [Project](https://linwk20.github.io/controlhair-web/) · [Repository](https://github.com/MTLab/ControlHair)\
  *Scope and release note: The simulator supplies dynamics. Inference, training, and simulation-wrapper source is available, but the README marks the ControlHair checkpoint and dataset private; the optional physics workflow has additional restricted assets. The current title differs from v1; September 25, 2025 remains its first-submission date.*

- **[2025-03-22] LLMs as Planning Formalizers: A Survey for Leveraging Large Language Models to Construct Automated Planning Models** — `Perspective`\
  Reviews language models that construct and refine planning specifications, separating problem formulation, action-domain modeling, and hybrid workflows with planner or execution feedback.\
  [Paper](https://arxiv.org/abs/2503.18971)\
  *Scope and release note: A survey of symbolic modeling rather than a new executable world architecture. The current title uses “Formalizers”; March 22 v1 used “Modelers,” and the October revision is not a separate paper. No paper-specific implementation destination was verified.*

## Research questions

Questions to keep in mind while comparing these approaches:

- **State:** Is it inferred from pixels, exposed by the environment, or manually specified? How is partial observability handled?
- **Dynamics:** Does generated code encode transitions, just render a scene, or invoke an existing simulator?
- **Verification:** Are checks limited to observed traces, or do they test counterfactual actions and long-horizon rollouts?
- **Planning:** Does higher prediction fidelity translate into better action selection?
- **Stochasticity:** Can the representation express uncertainty and probabilistic transitions?
- **Cost:** How much interaction and inference is required to synthesize, repair, and execute the model?
- **Generalization:** Does the program transfer to new goals, levels, objects, or genuinely different rules?
- **Rendering:** Is the visual observation consistent with the executable state, including off-screen entities?

## Contributing

Paper and project suggestions, corrections, and verified official resources are welcome. A paper is not required for a project release. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open an issue or pull request.

Run the local structural checks before submitting:

```bash
python3 scripts/check_readme.py
```

The check validates entry structure, dates, duplicates, ordering, and local links; it does not certify scientific claims or external-link availability.

## Acknowledgements

Inspired by [Awesome-World-Models](https://github.com/knightnemo/Awesome-World-Models), with a dedicated focus on **code as the world representation**.

- [knightnemo/Awesome-World-Models](https://github.com/knightnemo/Awesome-World-Models) inspired the repository layout and supplied initial discovery leads.
- The researchers and maintainers who publish papers, code, environments, and benchmarks.

Descriptions here are newly written summaries. Papers, project pages, code, and trademarks remain the property of their respective owners.

## License

The original list, summaries, and repository tooling are dedicated to the public domain under [CC0 1.0](LICENSE). Linked resources retain their own licenses.
