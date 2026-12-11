# Search Log & Quality Control

## Source chunks (raw research output)

| Chunk | Records | Description |
|---|---|---|
| `01_seed.md` | 201 | Seed list from YanjieZe/awesome-humanoid-robot-learning |
| `02_hoi_motion.md` | 113 | HOI motion generation + object-aware human motion synthesis |
| `03_wbc_tracking.md` | 218 | Whole-body motion tracking and imitation |
| `04_loco_manip.md` | 186 | Whole-body control and loco-manipulation |
| `05_foundation.md` | 87 | Humanoid foundation models and generalist VLAs |
| `06_retarget_teleop.md` | 95 | Human-to-humanoid retargeting + teleop |
| `07_data_bench_s2r.md` | 111 | Datasets, benchmarks, sim-to-real, contact metrics |
| `08_loco_anim.md` | 62 | Locomotion + physics-based character animation |

**Total unique papers after deduplication: 874**

## Per-Category Counts

- Human-Object Interaction Motion Generation: 73
- Object-Aware Human Motion Synthesis: 27
- Whole-Body Motion Tracking and Imitation: 263
- Whole-Body Control and Loco-Manipulation: 180
- Humanoid Foundation Models and Generalist Policies: 101
- Human-to-Humanoid Retargeting: 35
- Teleoperation and Demonstration Collection: 45
- Datasets and Benchmarks: 79
- Evaluation Metrics and Contact Modeling: 14
- Sim-to-Real and Deployment Systems: 26
- Related Character Animation and Physics-Based Motion Generation: 31

## Code-Status Histogram

| Status | Count |
|---|---|
| ❌ No Code | 306 |
| ⭐ Code | 261 |
| 🌐 Project Page | 220 |
| ⏳ Code Coming Soon | 52 |
| 📦 Dataset | 21 |
| 🧩 Partial Code | 13 |
| 🔁 Unofficial Code | 1 |

## Search Queries Used (representative)

### arXiv / Google Scholar / Papers with Code / OpenReview
```
"human-object interaction generation" motion
"human object interaction" "motion generation" arXiv
"human-object interaction" "whole-body" "generation"
"whole-body control" humanoid robot learning arXiv
"whole-body loco-manipulation" humanoid
"humanoid loco-manipulation" "whole-body control"
"motion tracking" humanoid robot "human motion"
"motion imitation" humanoid "whole-body"
"human motion retargeting" humanoid robot
"object-aware human motion generation"
"contact-aware motion generation" human object interaction
"egocentric video" humanoid whole-body control
"teleoperation" humanoid "whole-body control"
"sim-to-real" humanoid "loco-manipulation"
"foundation model" humanoid robot control
"GR00T N1" OR "OpenVLA" OR "pi0" humanoid
"OmniH2O" OR "HOVER" OR "ASAP" OR "ExBody2"
"OmniRetarget" OR "GMR" OR "Kimodo" OR "SONIC"
"AnyTeleop" OR "Open-TeleVision" OR "ACE Teleop"
```

### GitHub verification queries
```
site:github.com "<paper-title>"
site:github.com "<method-name>" humanoid
<author-last-name> "<method-name>" github
```

## Conferences / Venues Covered

ICRA, IROS, CoRL, RSS, NeurIPS, CVPR, ICCV, ECCV, SIGGRAPH/SIGGRAPH Asia, ICLR, ICML, Science Robotics, IJRR, T-RO, Humanoids.

## Quality-Control Protocol Followed

1. Each paper required at least one of: arXiv ID, paper URL, or project URL.
2. ⭐ Code awarded only after confirming repo is reachable AND contains actual implementation files (training/inference/eval/data scripts).
3. When chunks disagreed on the same paper, the chunk that performed direct GitHub HTTP checks won.
4. Forward-dated arXiv IDs from the seed (e.g., 2603.xxxxx) were dropped or marked unverified.
5. Papers without an external link were excluded.
6. Per-category dedup uses normalized lowercase title; cross-references retained in CSV via the `category` field only (one canonical category per paper).

## Unresolved / Status Uncertain

See `no_code_or_uncertain.md` for the explicit list. Categories with most uncertainty:
- 2026 arXiv pre-prints with project pages but no code yet (HOMIE, BeyondMimic follow-ups, late-2025 retarget systems).
- HOI synthesis papers that ship dataset + viz only (e.g. CG-HOI, GRIP, COUCH, SViMo, HUMOTO).
- Closed-source industrial systems (RT-2, RT-H, Helix, Gemini Robotics, GR-2, Humanoid-VLA, MotionGPT-2).

## How to Reproduce This List

1. Re-run the eight chunk-research agents (HOI, WBC tracking, loco-manip, foundation, retarget+teleop, datasets+sim2real, locomotion+animation, plus seed extraction).
2. Run `python build.py` from the repo root to dedup and emit deliverables.
3. Review `no_code_or_uncertain.md` and re-check status of pending repos.


## Weekly Digest Runs

### 2026-12-11 — 14 new, 0 updated
- Window: 2026-12-04T00:00Z → 2026-12-11T23:59Z.
- Sources searched: pulled `origin/main`; screened submitted-date arXiv API results for cs.RO (200), cs.CV (200), and cs.GR (70), plus the cs.LG RSS feed (363). The submitted-date cs.LG API request was rate-limited; RSS screening filled that category coverage. Candidate IDs were deduplicated against `papers.csv` and all `research_chunks/*.md`, then abstracts, project pages, and the official Emelia repository were inspected.
- Counts: 14 new in-scope records added; 0 existing records received a verified revision or code-status change. Touched sections: `02_hoi_motion.md`, `03_wbc_tracking.md`, `04_loco_manip.md`, `07_data_bench_s2r.md`, and `08_loco_anim.md`.
- New entries by source chunk:
  - `02_hoi_motion.md` — 2 entries: UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction (2612.17239), EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation (2612.15791).
  - `03_wbc_tracking.md` — 6 entries: CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids (2612.17317), BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion (2612.16671), TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback (2612.16392), Reflexshield: force-estimated action blending for compliant humanoid control (2612.16264), LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze (2612.15247), Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies (2612.13867).
  - `04_loco_manip.md` — 2 entries: Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation (2612.16207), OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation (2612.16075).
  - `07_data_bench_s2r.md` — 2 entries: FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions (2612.15683), The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real (2612.14294).
  - `08_loco_anim.md` — 2 entries: SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking (2612.14127), From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel (2612.14151).
- Verified official code repos: none. https://github.com/Nangongyeee/Emelia was inspected and currently contains only a README and project-site material, so it remains `⏳ Code Coming Soon`.
- Unresolved code-status URLs: https://canonmimic.github.io/ (code and policy announced as coming soon); https://nangongyeee.github.io/Emelia/ and https://github.com/Nangongyeee/Emelia (release announced, implementation not yet present); https://nvidia-isaac.github.io/FORM-HOI/ and https://huggingface.co/datasets/nvidia/form-hoi (dataset preview released, no method code); https://yhc-1.github.io/SoLO/ and https://aliarb.github.io/humanoid-ride/ (code announced as coming soon). No official implementation was found for the remaining retained records.
- Inspected but excluded: Generative Action Synthesis (2612.17334), DexReach (2612.17331), REVEAL (2612.16866), REUSE (2612.16579), DexCoRe (2612.14623), and TACT (2612.14276) as hand-only or arm-only manipulation; MiDiVLA (2612.16918), MIRACLE (2612.16936), and generic VLA/world-model/robot-agent work as insufficiently humanoid- or HOI-specific; quadruped, soft-robot, aerial, medical, and generic reconstruction papers were likewise excluded.

### 2026-12-04 — 8 new, 0 updated
- Window: 2026-11-28T00:00Z → 2026-12-04T23:59Z.
- Sources searched: pulled `origin/main`; arXiv's submitted-date API was rate-limited, so screened the 2026-12-04 category RSS feeds for cs.RO, cs.CV, cs.LG, and cs.GR (952 total feed records: 175, 391, 368, and 18 respectively), then deduplicated retained arXiv IDs against `papers.csv` and `research_chunks/*.md`. Direct abstract/project inspection was used for status verification.
- Counts: 8 new in-scope records added; 0 existing records received a verified revision or code-status change. Touched sections: `02_hoi_motion.md`, `03_wbc_tracking.md`, `04_loco_manip.md`, `05_foundation.md`, and `07_data_bench_s2r.md`.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation (2612.05040).
  - `03_wbc_tracking.md` — 4 entries: MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions (2612.05191), Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers (2612.05294), Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control (2612.05318), Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors (2612.05666).
  - `04_loco_manip.md` — 1 entry: ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors (2612.05833).
  - `05_foundation.md` — 1 entry: RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model (2612.06159).
  - `07_data_bench_s2r.md` — 1 entry: HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions (2612.05026).
- Verified code repos: none. `BAAI-AETHER/Thor2` was checked and contains only the project website/assets, so it remains project-only.
- Unresolved code-status URLs: https://zero-tracker.github.io/; https://github.com/BAAI-AETHER/Thor2; https://Robo-Mo.github.io; https://scholarchoi-yjchoi.github.io/HuGEM/. No official method implementation was exposed during inspection.
- Inspected but excluded: StyleWarp (2612.06111) as primarily a stylized robot-character locomotion method with only a secondary simulated-humanoid experiment; Clay4D (2612.06274) as human-motion reconstruction rather than HOI generation/control; generic quadruped locomotion, hand-only manipulation, navigation, and non-humanoid world-model work.

### 2026-11-27 — 18 new, 0 updated
- Window: 2026-11-20T00:00Z → 2026-11-27T23:59Z.
- Counts: 2,718 category records returned (481 cs.RO, 1,168 cs.CV, 1,033 cs.LG, 36 cs.GR), yielding 2,366 cross-list-unique records; 18 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation (2611.34884).
  - `03_wbc_tracking.md` — 5 entries: Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain (2611.34569), DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking (2611.32944), BARE: Body-Aware Reflexive Evasion for Humanoid Robots (2611.32642), Trust What Repeats: Capped World-Model Policy Gradients for Humanoid Motion Tracking (2611.27648), S-BFM: A Behavioral Foundation Model for Humanoid Control from Sparse Spatiotemporal Goals (2611.27552).
  - `04_loco_manip.md` — 8 entries: Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid (2611.33828), EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances (2611.32260), Ada-BFM: Adapting Behavior Foundation Models for Humanoid Scene Interaction (2611.31863), CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors (2611.30449), PushMimic: Learning Adaptive Humanoid Box Pushing via Dynamic Motion Augmentation and Reference Distillation (2611.30077), CarlHOI: Counterfactual Predictive Imagination for Generalizable Multi-Humanoid Object Interaction under Constrained Environments (2611.29749), Latent Jacobian Steer: Eliciting Contact-Rich Out-of-Distribution Behaviors from Pretrained Humanoid Controllers (2611.27338), BeyondEgo: Learning to Act Beyond Egocentric Perception via Humanoid Ego-Exo Foresight (2611.27047).
  - `05_foundation.md` — 3 entries: DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models (2611.32665), ζ₀: A Framework for World Action Models with Joint Scene and Body Foresight in Humanoid Control (2611.29277), Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control (2611.29897).
  - `07_data_bench_s2r.md` — 1 entry: Arcadian: Open-Source Humanoid Ecosystem for Accessible and Customizable Research and Education (2611.29868).
- Verified code repos: https://github.com/chenyizhi123/Zeta0; https://github.com/AIGeeksGroup/MotionMamba2.0; https://github.com/kscalelabs/kbot.
- Unresolved code-status URLs: official coming-soon placeholders https://github.com/zyjOrz/FineDex and https://github.com/EgoLoAF/EgoLoAF-Official; project-only pages https://fly-pigTH.github.io/wave_rider/, https://ada-bfm.github.io/, https://han-li-jun.github.io/CHAMP/index.html, https://silvery107.github.io/pushmimic/, https://carlhoi.github.io/, and https://latent-jacobian-steer.github.io/.
- Inspected but excluded: human-motion-only generation/editing, hand-only reconstruction/manipulation, generic arm/mobile-manipulation VLAs, quadruped systems, and generic world-model papers without a direct HOI or humanoid whole-body contribution.

### 2026-11-20 — 26 new, 0 updated
- Window: 2026-11-13T00:00Z → 2026-11-20T23:59Z.
- Sources searched: pulled `origin/main`; queried arXiv's submitted-date API across cs.RO, cs.CV, cs.LG, and cs.GR; screened titles and abstracts for HOI generation, humanoid whole-body tracking/control, loco-manipulation, retargeting, and humanoid foundation-policy work; deduplicated retained IDs against `papers.csv` and `research_chunks/*.md`; inspected arXiv-linked project pages and GitHub repository metadata and root trees.
- Counts: 2,643 category records returned (446 cs.RO, 1,001 cs.CV, 1,159 cs.LG, 37 cs.GR) before cross-list deduplication; 26 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `02_hoi_motion.md` — 2 entries: CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations (2611.25166), Inhabitant: An Agent Framework for Long-Horizon Human-Scene Interaction with Spatial Control and Quantitative Feedback (2611.25005).
  - `03_wbc_tracking.md` — 11 entries: MixReact: Physics-Based Reactive Humanoid Control from Multimodal Cues via a Discrete-Continuous Mixture of Transformers (2611.26218), SemPhys: Semantic-Physical Co-Learning for Humanoid Motion Generation via Differentiable World Models (2611.24074), ReLoco: Unified Humanoid Locomotion and Fall Recovery via Behavior-Conditioned Motion Priors (2611.23916), Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration (2611.22275), ALERT: Extending Humanoid Motion Trackers with a General and Lightweight Human Avoidance Pipeline (2611.22258), Driving the Style: Velocity-Conditioned Whole-Body Control from Motion Demonstrations (2611.20888), QTOP: Scaling Humanoid Motion Tracking with Quantile Critics (2611.20791), XMimic and XSoma: Learning Humanoid Motion Tracking and Locomotion in Under a Minute (2611.20452), MoViC: Real-Time Humanoid Whole-Body Control from Monocular Video Streams (2611.19998), ImpedanceMimic: Learned Impedance as Action Space for Force-Accurate Motion Imitation (2611.19153), Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints (2611.18003).
  - `04_loco_manip.md` — 9 entries: PGX: Physically Grounded Execution for Long-Horizon Humanoid Loco-Manipulation (2611.26596), Reference-Free Humanoid Skateboarding via Termination-Shaped Reinforcement Learning (2611.26054), WEVO: World Model-Enabled VLA Optimization for Whole-Body Loco-Manipulation (2611.25251), Body Schema Policy: Body as the Vision-Action Interface for Efficient Robot Loco-Manipulation (2611.22713), Autonomous Track Racing with a Commercially Available Humanoid: System Design and Real-World Deployment (2611.22445), Ego2Sim2Humanoid: Agentic Real-to-Sim for Learning Loco-Manipulation VLAs without Robot Demonstrations (2611.19196), Leaning Over to Reach Far-Away Objects (2611.19100), TMA: Sim-to-Real Forceful Humanoid Manipulation via Tactile-Driven Motor Adaptation (2611.18976), When Will You Hand It Over? A Hidden Start Delay Makes Self-Play Handover Robust to Unfamiliar Partners (2611.18491).
  - `05_foundation.md` — 2 entries: Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience (2611.26420), ECHO: In-Context Behavior Foundation Model for Humanoid Whole-Body Control (2611.25778).
  - `06_retarget_teleop.md` — 1 entry: Fast and Accurate Body Estimation in Pixels, World Space and Scenes (2611.25801).
  - `07_data_bench_s2r.md` — 1 entry: LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Whole-Body Control (2611.26293).
- Verified code repos: https://github.com/noahcao/FAB (official active Apache-2.0 implementation with model, training, dataset, demo, and test code); https://github.com/robfiras/loco-mujoco (official active benchmark repository with package, examples, scripts, docs, and tests); https://github.com/mkhoshnam/Selfplay-PPO-handover (official active release with training/evaluation scripts, checkpoints, and task sources).
- Unresolved code-status URLs: https://heaveho-humanoid.github.io/ and https://impedancemimic.github.io/ImpedanceMimic/ link GitHub repositories containing website/assets only; https://engineai-robotics.github.io/Awaken-HI and https://mwondering.github.io/echo-bfm/ similarly expose project-page repositories rather than a method implementation. https://binlee26.github.io/MixReact_Page/ announces a future code release. https://kl-research.github.io/pgx, https://qianzhong-chen.github.io/wevo.github.io/, https://ryenhails.github.io/Inhabitant/, https://movicproject.github.io/, https://robonana.github.io/ego2sim2humanoid/, https://h12leaner.github.io/, and http://humanoid-tma.github.io/ were reachable project pages without a verified implementation repository.
- Inspected but excluded: Ego2X (2611.24138) and DexFormer 2.0 (2611.20273) as hand/arm-centric rather than humanoid whole-body work; WAM-Policy (2611.24011) as quadruped-only; HOForce (2611.23871) as interaction reconstruction rather than generation/control; generic mobile manipulation, VLA, arm-only, quadruped, exoskeleton, medical, and non-humanoid human-motion matches.

### 2026-11-13 — 10 new, 0 updated
- Window: 2026-11-06T00:00Z → 2026-11-13T23:59Z.
- Sources searched: pulled `origin/main`; queried arXiv's submitted-date API across cs.RO, cs.CV, cs.LG, and cs.GR; screened titles and abstracts for HOI generation, humanoid whole-body tracking/control, loco-manipulation, contact-aware retargeting, and humanoid foundation-policy work; deduplicated retained IDs against `papers.csv` and `research_chunks/*.md`; inspected project pages and checked official GitHub remotes and root trees.
- Counts: 2,316 category records returned (383 cs.RO, 716 cs.CV, 1,189 cs.LG, 28 cs.GR) before cross-list deduplication; 10 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: InfCoiL: Coordinated Planner-Controller Learning for Closed-Loop Physics-Based Human-Object Interaction (2611.11517).
  - `03_wbc_tracking.md` — 5 entries: BlinkMimic: Training a Humanoid Motion Tracker in Minutes on a Single GPU (2611.16422), PERA: Plug-in Experts for Robotic Actions in Continual Whole-Body Control (2611.16188), ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking (2611.14985), RedirectMimic: Local Motion Content Redaction for Humanoid Whole-Body Control (2611.14049), STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards (2611.08857).
  - `04_loco_manip.md` — 3 entries: FORGE: Force-Aware Multi-Granularity Control for Efficient Humanoid Loco-Manipulation (2611.17142), LHNav: Long-Horizon Humanoid Navigation via Multirate Coordination and Physics-Grounded Action Data (2611.12136), Kimodo-Policy: Learning Kinematic Action Models for Humanoid Loco-Manipulation (2611.11554).
  - `06_retarget_teleop.md` — 1 entry: From a Single RGB Image to Robot Execution: Metric Scene Alignment and Contact-Guided Retargeting (2611.14981).
- Verified code repos: https://github.com/bb0928/FORGE (official non-archived repository with simulator, policy, training, and scripts); https://github.com/fuyichen0725/blinkmimic (official non-archived MIT repository with source, scripts, tools, and documentation); https://github.com/kimodo-policy/kimodo-policy (official non-archived MIT repository with training, evaluation, model, data, real-world, and test sources).
- Unresolved code-status URLs: https://xiaopeng-whu.github.io/RedirectMimic/, https://robbyant-research.github.io/LHNav/, and https://infcoil.github.io/ were reachable project pages without a confirmed official method repository; the `robbyant-research/LHNav` GitHub link is a website/media tree only. PERA, ILA, STRIDE, and the single-RGB retargeting pipeline expose no official project/code URL in their arXiv abstracts.
- Inspected but excluded: HALO (2611.16439) as mobile-manipulation rather than a humanoid whole-body system; MotionSkill (2611.16346) as generic bipedal transfer; HEIR (2611.17238), EgoX (2611.16728), and DexSeed (2611.14092) as broad or hand-focused manipulation; plus generic VLA, arm-only, quadruped, rehabilitation, medical, and non-humanoid human-motion matches.

### 2026-11-06 — 16 new, 0 updated
- Window: 2026-10-30T00:00Z → 2026-11-06T23:59Z.
- Sources searched: pulled `origin/main`; queried arXiv's submitted-date API across cs.RO, cs.CV, cs.LG, and cs.GR; screened titles and abstracts for HOI generation, humanoid whole-body tracking/control, loco-manipulation, contact-aware transfer, and humanoid foundation policies; deduplicated retained IDs against `papers.csv` and `research_chunks/*.md`; inspected arXiv-linked project pages and verified candidate GitHub remotes.
- Counts: 2,638 category records returned (422 cs.RO, 836 cs.CV, 1,342 cs.LG, 38 cs.GR) before cross-list deduplication; 16 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `03_wbc_tracking.md` — 5 entries: STEP: Spatiotemporal Training with Explicit Prediction for Perceptive Humanoid Locomotion (2611.08097), Terrain-Indexed Motion Priors and Geometric Support for Extreme Humanoid Parkour (2611.08056), Playing Soccer Like Humans Do: Learning Versatile and Agile Humanoid Soccer via Latent Motion Priors (2611.06564), DiffWBC: Unlocking Steerable General Humanoid Motion Tracking via One-Step Diffusion Whole-Body Control (2610.41354), ROOF: Learning Humanoid Fall Recovery under Overhead Constraints (2610.42097).
  - `04_loco_manip.md` — 6 entries: Social Humanoid: Socially Responsive Human-Humanoid Interaction (2611.08407), AffectiveVLA: Safe and Intent-Aware VLA Control for Human-Humanoid Social Interaction (2611.07712), HLO-AMP: Hierarchical Loco-Manipulation from Object-Aware Motion Priors (2611.05113), Coordinating Humanoid Loco-Manipulation through Action-Conditioned Latent Foresight (2611.04839), ReGATE: Recurrent Gated Visual Fusion for Reactive Humanoid-Object Interaction (2611.02871), HuG: Learning Humanoid Whole-Body Affordance-Aware Grasping with Active Perception (2611.01659).
  - `05_foundation.md` — 3 entries: HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness (2611.08039), Perceptive Humanoid Motion from Simulation (2611.06908), Movens-Zero: Scaling Humanoid Motion Foundation Models with Large-Scale Human Videos (2610.41877).
  - `06_retarget_teleop.md` — 2 entries: GRASP: Gradient-Guided Sampling for Contact-Rich Physics-Based Motion Retargeting (2611.05754), ReContact: Reconstruct and Retarget Human Contacts from Video for Contact-Rich Humanoid Manipulation (2611.02968).
- Verified code repos: https://github.com/apple-aiml-research/ml-halo (official HALO implementation; reachable remote); https://github.com/wendell0218/Movens-Zero (official Movens-Zero implementation; reachable remote); https://github.com/robotmabel/open_mabel was verified as an official remote while screening MABEL, but that platform paper was excluded as a weaker mobile-bimanual fit.
- Unresolved code-status URLs: https://von31.github.io/social-humanoid/, https://diffwbc.github.io/, https://lu-yidan.github.io/ROOF/, https://ju6276.github.io/Action-Grounded-Foresight/, and https://mapo-corl2026.github.io/MAPO/ were reachable project pages but did not expose an official method repository during inspection. Paper-only entries retained in this run have no official project/code URL in their arXiv abstract.
- Inspected but excluded: MAPO (2611.02613), CRISP (2611.07268), H2MARL (2611.06523), PhySA (2611.07679), and Nabla Mimic (2610.41654) as methodologically relevant but weaker deployment/whole-body fit than the retained set; generic dexterous-hand, mobile-manipulation, exoskeleton, ROV teleoperation, and non-humanoid human-motion papers were also excluded.

### 2026-10-30 — 14 new, 0 updated
- Window: 2026-10-23T12:00Z → 2026-10-30T12:00Z.
- Sources searched: pulled `origin/main`; queried arXiv's submitted-date API across cs.RO, cs.CV, cs.LG, and cs.GR; screened titles and abstracts for HOI generation, humanoid whole-body tracking/control, loco-manipulation, and contact-aware transfer; deduplicated retained IDs against `papers.csv` and `research_chunks/*.md`; checked arXiv comments plus reachable project and GitHub pages.
- Counts: 2,134 category records returned (372 cs.RO, 679 cs.CV, 1,053 cs.LG, 30 cs.GR) before cross-list deduplication; 14 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: UniffordInteractor: Reasoning the Unified Affordance for Human and Multi-Object Interaction (2610.39745).
  - `03_wbc_tracking.md` — 7 entries: ViT-H: Generative Video-To-Humanoid Control with Motion Tracking Feedback (2610.32966), FORGE: Feasible Online Reduced-Order Reference Generation and Whole-Body Execution for Agile Humanoid Locomotion (2610.37974), Whole-Body Humanoid Control via Stochastic Motion Tokenization (2610.36452), HumanoidNDM: Closing the Training-Deployment Gap of Motion Tracking via Humanoid Neural Dynamics Model (2610.34126), SONIC-K1: Porting a Universal Humanoid Motion Tracker to a Small Humanoid on a Single GPU (2610.39327), METATRON: A Promptable Whole-Body Execution Layer for Humanoids (2610.38027), GRAFT: Geometry-Aware Residual Adaptation for Foundation Trackers (2610.36507).
  - `04_loco_manip.md` — 4 entries: Learning Force-Reactive Humanoid Loco-Manipulation (2610.35862), Zero-HLM: Generalizable Humanoid Loco-Manipulation without Real Robot Data (2610.35075), ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation (2610.34370), HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience (2610.34186).
  - `06_retarget_teleop.md` — 2 entries: TouchBridge: Tactile-Conditioned Human-to-Robot Transfer for Dexterous Manipulation (2610.40349), Kinematic-Tactile Aligned Dexterous Retargeting with Contact Wrench Space Alignment (2610.39582).
- Verified code repos: https://github.com/Kyk0/sonic-k1 (official, non-archived repository with policy/training/evaluation sources, documentation, and environment tooling); https://github.com/Janebek/AdaDexTrack was also checked as an official full-code repository but its paper was not added because it is hand-only tracking rather than humanoid whole-body control.
- Unresolved code-status URLs: https://awfuact.github.io/vit-h/ (the linked `mileret/ViT-H-release` repository contains a README/assets release only, so ViT-H remains 🧩 Partial Code); https://louis-leee.github.io/FLoRe/, https://research.nvidia.com/labs/par/projects/metatron/, https://graft-humanoid.github.io/, and https://young-bit.github.io/zero-hlm/ (reachable project pages; no full official implementation verified; Zero-HLM's linked repository is a site/template repository).
- Inspected but excluded: generic human-motion generation without HOI or robot-control grounding (ETA-Motion, StepControl, TopX); medical and perception-only whole-body matches; quadruped-only loco-manipulation; navigation-only biped work; dexterous-hand-only systems (AcrossDEX, AdaDexTrack, Catch It All!, CARD); and broad robotics/VLA/world-model papers without a concrete humanoid whole-body-control or HOI-generation contribution.

### 2026-10-23 — 25 new, 0 updated
- Window: 2026-10-16T12:05Z → 2026-10-23T12:00Z.
- Sources searched: pulled `origin/main`; queried arXiv's submitted-date API across cs.RO, cs.CV, cs.LG, and cs.GR; screened cross-listed results by title and abstract; deduplicated every retained ID against `papers.csv` and `research_chunks/*.md`; checked arXiv comments/project links and GitHub API repository metadata/content where an official code link was supplied.
- Counts: 2,564 category records returned (421 cs.RO, 805 cs.CV, 1,301 cs.LG, 37 cs.GR) before cross-list deduplication; 25 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `02_hoi_motion.md` — 5 entries: ULIFLOW: Unified Latent Human-Object Interaction Flow (2610.24286), MOMO: Human Motion from Moving Sounds (2610.24522), BUMP: Body-driven Unified Multi-object Physics for HOI Synthesis (2610.27066), World2HOSI: A Multi-Expert Harness for Long-Horizon Human-Object-Scene Interaction Generation (2610.27725), EmbodyHOI: Embodiment-Aware Generation of Hand-Object Interactions for Humanoid Dexterous Manipulation (2610.27242).
  - `03_wbc_tracking.md` — 9 entries: BeJEPA: A Goal-Conditioned Humanoid Behavior World Model via Unsupervised RL (2610.23127), SWAP: Test-Time Steerable Humanoid Whole-Body Collision Avoidance (2610.25711), OmniInteract: Towards Unified Whole-Body Interaction Control for Dual Humanoids (2610.26043), SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model (2610.28480), Watch Your Step: Anticipated Perception for Humanoid Locomotion (2610.29612), HuMiT: Low-Latency Whole-Body Humanoid Teleoperation via Compact Reference Tracking (2610.29903), Test-Time Motion Steering for Perceptive Humanoid Fall Recovery (2610.30061), Robot Motion Transition with Human Motion Prior (2610.30817), Humanoid Mobility via Attention-based Contacts (2610.31608).
  - `04_loco_manip.md` — 9 entries: DiPLO: Self-distilled Diffusion Planning for Loco-manipulation (2610.24847), Action-Aligned Latent Planning for Versatile Humanoid Loco-Manipulation (2610.24675), Humanoid SRL: Augmenting Humanoids with Supernumerary Limbs for Coordinated Loco-Manipulation (2610.25628), HAF-VLA: Hierarchical Action Flow Framework for Humanoid Vision-Language-Action Control (2610.26584), Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience (2610.26855), LocoPilot: Single-Operator Bilateral Teleoperation for Loco-Manipulation Policy Learning (2610.27998), SP-HLM: Sparse-Pose-Driven Motion Generation and Whole-Body Control for Humanoid Loco-Manipulation (2610.30044), LocoManiLab: A Unified Testbed for Data, Policies, Controllers, and Deployment in Humanoid Loco-Manipulation (2610.30876), Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation (2610.31166).
  - `06_retarget_teleop.md` — 2 entries: Fast Motion Retargeting Pipeline for Scalable Humanoid Robot Learning (2610.28470), SMR: Learning Streaming Motion Retargeting for Humanoids from Human Semantic (2610.29169).
- Verified code repos: https://github.com/Ropedia/ropedia-w0 — official non-archived Apache-2.0 repository linked by the paper; GitHub API confirmed source package, examples, scripts, tools, inference entry point, requirements, and assets.
- Unresolved code-status URLs: https://supermimic.github.io/, https://memory-before-goal.github.io, https://leggedrobotics.github.io/watch-your-step, https://iscoyizj.github.io/SWAP-steerable-humanoid-oa-website/, https://calvinyhli.github.io/omniinteract.github.io/, https://childtoy.github.io/STAMP-project, https://atarilab.github.io/diplo-website/, https://fiberaa.github.io/, https://wonjungwoo.github.io/BUMP/, https://nintreesssss.github.io/World2HOSI, https://embodyhoi.github.io/, https://logosroboticsgroup.github.io/SMR/ — reachable project pages or paper-linked URLs with no official implementation repository verified during this run.
- Inspected but excluded: PiHand (2610.31299), DONIC (2610.29997), and EmbodyHOI-adjacent hand-only dexterous papers where the contribution did not cover full-body HOI synthesis or humanoid WBC; aerial and quadruped loco-manipulation; navigation-only biped papers; generic VLA/world-model/manipulation papers without humanoid whole-body grounding; exoskeleton assistance; and human-motion/HOI detection or reconstruction without generation/control scope.

### 2026-10-16 — 0 new, 2 updated
- Window: 2026-10-09T12:02Z → 2026-10-16T12:05Z.
- Sources searched: pulled `origin/main`; attempted `submittedDate` arXiv API sweeps for cs.RO, cs.CV, cs.LG, and cs.GR (the API returned HTTP 429); attempted the October 2026 category listings for all four categories (each returned HTTP 404); checked every locally tracked 2610.x candidate against `papers.csv` and `research_chunks/*.md`; fetched the reachable project pages and GitHub API metadata/content for the recently added papers.
- Counts: 0 new papers added; 2 existing records received verified code-status updates; no arXiv revision metadata could be established because the current date's category/API source was unavailable.
- Updated entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: MAMHOI (2610.12416).
    - Status: now linked to the official `LeiMingyuan/MAMHOI` repository, which currently contains only a README stating that code is coming soon; it remains marked ⏳ Code Coming Soon.
  - `03_wbc_tracking.md` — 1 entry: MimicX (2610.09055).
    - Status: now marked ⭐ Code with https://github.com/NEBULIS-Lab/MimicX; GitHub confirms a non-archived Apache-2.0 repository pushed on 2026-10-14, with package source, dependency documentation, scripts, tests, CI, and reproduction/policy documentation.
- Verified code repos: https://github.com/NEBULIS-Lab/MimicX.
- Unresolved code-status URLs: https://github.com/LeiMingyuan/MAMHOI (official repository reachable, but only a README and no implementation); https://anonymous.4open.science/r/continual-humanoid-learning-35D3 (reachable anonymous mirror, retained as 🧩 Partial Code); https://hsb0508.github.io/workhorse/ (still HTTP 404). Project pages for CoDance, Dataset-Free Compliant Humanoid Loco-Manipulation, InterMimicGen, Humanoid Horizon, and Precise SE(3) End-Effector Tracking were reachable but did not expose an official implementation repository during inspection.
- Inspected but excluded: all arXiv records in the unavailable date window (no verifiable category/API record); generic GitHub/template links present on some project pages; and the README-only MAMHOI repository as a full-code release.

### 2026-10-09 — 28 new, 0 updated
- Window: 2026-10-02T12:00Z → 2026-10-09T12:00Z, aligned to the prior automation timestamp and current run date.
- Sources searched: pulled `origin/main`; attempted arXiv API `submittedDate` sweeps over cs.RO, cs.CV, cs.LG, and cs.GR, but `export.arxiv.org` returned HTTP 429 / timeout responses; used arXiv October 2026 category listing pages for cs.RO, cs.CV, cs.LG, and cs.GR as the fallback source; fetched arXiv abstract pages for strong candidates; checked `papers.csv` and all `research_chunks/*.md` for arXiv-ID/title duplicates; inspected project pages and GitHub/anonymous code links surfaced by arXiv comments or abstracts.
- Counts: 4 arXiv category listing pages fetched, covering 719 cs.RO entries, 1,183 cs.CV entries, 2,349 cs.LG entries, and 74 cs.GR entries; 3,577 unique October arXiv records parsed after cross-list deduplication; 178 keyword candidates screened; 38 strong humanoid/HOI candidates read at abstract level; 28 in-scope new papers added; 0 existing records updated. Bulk tracked-ID revision checks could not be completed through the arXiv API because of the 429 throttle, so no revision-only local edits were applied.
- Query focus: humanoid whole-body motion tracking from video, continual skill learning, force/terrain-aware tracking, humanoid loco-manipulation under heavy loads and long horizons, human-data foundation policies, tactile/contact navigation, retargeting-free teleoperation, mobile-base humanoid retargeting, and scene-aware HOI generation.
- New entries by source chunk:
  - `02_hoi_motion.md` — 3 entries: From Digital Human Interactions to Physics-Based Humanoid Skills (2610.10322), From Solo to Ensemble (2610.11722), MAMHOI (2610.12416).
  - `03_wbc_tracking.md` — 6 entries: KungfuAthleteBot (2610.03388), Continual Humanoid Motion Learning (2610.04231), BRACE (2610.07052), MimicX (2610.09055), HuMBLE (2610.10489), DAMP (2610.11505).
  - `04_loco_manip.md` — 13 entries: Humanoid Rickshaw Pulling (2610.04238), Exploiting Hierarchical Controller Structure in Contextual Parameter Learning for Humanoid Loco-Manipulation (2610.04609), CoDance (2610.05324), Dataset-Free Compliant Humanoid Loco-Manipulation with Dynamic Online Posture (2610.05678), I-BFM (2610.06129), InterMimicGen (2610.06850), iGPC (2610.08120), Humanoid Horizon (2610.08320), HULK (2610.08970), Workhorse (2610.09117), Precise SE(3) End-Effector Tracking in Whole-Body Humanoid Control (2610.09479), TAPNAV (2610.10748), Co${}^{2}$Skill (2610.09291).
  - `05_foundation.md` — 3 entries: Being-M0.7 (2610.11283), Humanoid World Action Model With Joint State--Action Generation (2610.12026), VioLA (2610.12435).
  - `06_retarget_teleop.md` — 2 entries: Beyond Retargeting (2610.07891), From Legs to Wheels (2610.08381).
  - `07_data_bench_s2r.md` — 1 entry: BiGym 2.0 (2610.07594).
- Verified official full-code repos:
  - https://github.com/swirl-uk/BiGym2 — reachable through GitHub and API; contains implementation structure (`bigym`, `docs`, `examples`, `scripts`, `tests`, `pyproject.toml`, `uv.lock`) for BiGym 2.0.
- Verified partial / anonymous code links:
  - https://anonymous.4open.science/r/continual-humanoid-learning-35D3 — reachable anonymous code mirror linked from arXiv for Continual Humanoid Motion Learning; marked conservatively as partial/anonymous rather than full official GitHub.
- Verified project pages:
  - https://oclo-humanoid.github.io/
  - https://generalroboticslab.com/CoDance
  - https://sirui-xu.github.io/InterMimicGen/
  - https://haozhuo-zhang.github.io/Humanoid-Horizon-project-page/
  - https://resgac.github.io/ResGAC-website/
  - https://nebulis-lab.com/MimicX/
  - https://leimingyuan.github.io/MAMHOI-project-page/
- Unresolved code-status items:
  - https://hsb0508.github.io/workhorse/ — project URL surfaced from arXiv but returned 404 during inspection; Workhorse kept as arXiv-only/no-code.
  - Project pages reachable but no implementation repository surfaced: https://oclo-humanoid.github.io/, https://generalroboticslab.com/CoDance, https://sirui-xu.github.io/InterMimicGen/, https://haozhuo-zhang.github.io/Humanoid-Horizon-project-page/, https://resgac.github.io/ResGAC-website/, https://nebulis-lab.com/MimicX/, https://leimingyuan.github.io/MAMHOI-project-page/.
  - arXiv-only additions with no project or code surfaced: 2610.03388, 2610.04238, 2610.04609, 2610.06129, 2610.07052, 2610.07891, 2610.08120, 2610.08381, 2610.08970, 2610.09291, 2610.10322, 2610.10489, 2610.10748, 2610.11283, 2610.11505, 2610.11722, 2610.12026, and 2610.12435.
- Inspected but excluded: HumanoidTTT (2610.00198), InterEvolve (2610.02196), Filter-Aware Fine-Tuning (2610.02341), and early-October items already outside the post-last-run window or previously covered; Beyond Reward Hacking (2610.03196, conceptual/proxy analysis rather than a concrete WBC method); TAME (2610.04529, text-driven humanoid-skeleton animation editing without control/HOI transfer); DASH (2610.05792, surgical hardware adapter/platform rather than humanoid WBC); Talk, Render, Act (2610.06153, conversational face/gesture system); Human-Object Interaction Detection (2610.06394, detection rather than generation/control); What the Elevation Map Cannot See (2610.07396, navigation-oriented and weaker than WBC/loco-manip additions); PhoneBot (2610.08737, platform note); generic VLA/WAM/action-token papers without humanoid whole-body grounding; hand-only dexterous manipulation/retargeting papers; quadruped, UAV, autonomous-driving, medical, navigation-only, and broad robotics papers matched only by generic motion/action/control terms.
- Notion escalations: not run in this repo-only update.

### 2026-10-02 — 39 new, 0 updated
- Window: 2026-09-25 → 2026-10-02.
- Sources searched: pulled `origin/main`; arXiv API submittedDate sweep over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv id-list revision checks for tracked chunk IDs; arXiv abstracts and PDFs; project pages surfaced in abstracts/PDFs; GitHub API repository/content checks; Hugging Face dataset checks; targeted exact-title web and GitHub searches for surfaced project/code links.
- Counts: 3,892 unique arXiv records fetched in the submittedDate pass across the four categories; 633 tracked arXiv IDs checked for lastUpdatedDate changes; 39 in-scope new papers added; 11 existing records reviewed as updated arXiv revisions, with 0 metadata/title/code-status edits applied.
- Query focus: egocentric human-data pretraining for humanoid loco-manipulation, whole-body VLA/WAM policies, tactile/contact-aware humanoid interaction, humanoid sports and recovery, contact-preserving HOI retargeting, real-time teleoperation, multi-humanoid collaboration, and humanoid tool-use/ladder/sign-language benchmarks.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: PAMI (2609.38466).
  - `03_wbc_tracking.md` — 12 entries: SocialHumanoid (2609.33311), Model-Informed Safe Reinforcement Learning for Bipedal Locomotion (2609.34486), NEXUS (2609.39000), Locomotion-Grounded Humanoid Soccer (2609.38852), CompliantWBC (2609.33310), Humanoid Badminton (2609.31840), Generate, Track, Improve (2609.31577), AMBIT (2609.33484), Passive-Dynamic-Walking-Inspired Dynamics Guidance (2609.35935), VAPS (2610.01397), Reactive Humanoid Multi-Contact (2610.00823), ECHO-G (2609.39575).
  - `04_loco_manip.md` — 15 entries: Towards a General Humanoid Loco-Manipulation Model via Egocentric Whole-Body Human Data Pretraining (2610.00438), DexWeave (2609.34724), WB-WAM (2609.34199), Counterfactual Video Generation Enables Scalable Humanoid Loco-Manipulation (2609.38172), Uni-VLaT (2609.35450), EgoAlign (2609.38046), EgoHumanoid-V2 (2609.37181), DexRoam (2609.35761), Praxis (2609.30735), IronMind (2609.39403), EquivDP3 (2609.36575), MASkillBlender (2610.01102), CEER2 (2609.38709), Humanoid Loco-Manipulation With Discrete VLA Model (2609.35709), KPI (2609.36151).
  - `05_foundation.md` — 2 entries: CrossBFM (2609.38087), Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies (2609.38537).
  - `06_retarget_teleop.md` — 5 entries: OTRetarget (2609.36602), HOI-Retarget (2609.34674), GAE (2609.34233), Dense Temporal Motion Retargeting (2609.38617), Toward Humanoid Robots in Construction (2610.00718).
  - `07_data_bench_s2r.md` — 4 entries: Fiatlux (2609.38216), Traceable Human-to-Humanoid Sign Language Benchmarking (2609.33354), HumanoidToolBench (2610.02089), CoHuB (2609.34782).
- Verified official full-code repos:
  - https://github.com/leggedrobotics/hoi-retarget — reachable and contains implementation structure (`hoi_retarget`, `tests`, `docs`, `assets`, `pyproject.toml`) plus Hugging Face dataset link for HOI-Retarget.
  - https://github.com/zhourui9813/DexRoam and https://github.com/zhourui9813/DexRoam-Policy-Training — reachable and contain alignment/capture code plus GR00T/pi0.5 policy-training code and data scripts.
  - https://github.com/haw-ai-i/fiatlux — reachable and contains Isaac Lab benchmark implementation (`source`, `scripts`, `auto`, `docs`, `pyproject.toml`) plus Hugging Face teleoperation/assets/baseline datasets.
  - https://github.com/SNU-PI/HumanoidToolBench — reachable and contains implementation structure (`src`, `scripts`, `examples`, `tests`, `docs`, `data`) plus Hugging Face dataset/model collection links.
- Verified project pages and dataset/demo pages:
  - https://coral79.github.io/pami/
  - https://rex0191.github.io/SocialHumanoid/
  - https://nexus-humanoid.github.io/
  - https://dotandung.github.io/compliantwbc/
  - https://sunlight02.github.io/humanoid-badminton/
  - https://zolkin1.github.io/generate-track-improve/
  - https://vaps-r-al.github.io/
  - https://dexweave.github.io
  - https://wb-wam.github.io/
  - https://lambdahumanoid.github.io/EgoAlign/
  - https://opendrivelab.com/EgoHumanoid-V2/
  - https://dexroam.github.io/
  - https://edem-ai.github.io/Praxis/
  - https://xpeng-robotics.github.io/ironmind/
  - https://maskillblender.github.io/
  - https://ee-root-compliance.github.io/
  - https://horizonrobotics.github.io/gail/Holo-M/
  - https://kpi-robot.github.io/
  - https://dotandung.github.io/crossbfm/
  - https://maestro-consortium.org/posts/news-post-60/
  - https://shinben0327.github.io/hoi-retarget/
  - https://wangyf0928.github.io/gae-wlrobotics/
  - https://jaeryeongnicolekim.com/
  - https://fiatlux-bench.github.io/
  - https://snu-pi.github.io/HumanoidToolBench/
- Existing-paper revisions reviewed with no applied local edits: EgoPriMo (2606.08495) revised to `v2`; Critic Architecture Matters (2606.11891) revised to `v3`; HANDOFF (2606.06493) revised to `v4`; Collision-Aware Humanoid Whole-Body Control (2609.16405) revised to `v2`; TANGO (2609.09158) revised to `v2`; RoboEdit (2608.18948) revised to `v3`; PAC-MAN (2607.28623) revised to `v2`; WholeBodyWAM (2609.18197) revised to `v2`; Morphometric Imitation (2609.28660) revised to `v2`; FootQuery (2609.21447) revised to `v2`; PredActor (2609.24840) revised to `v2`.
- Unresolved code-status items:
  - https://github.com/Coral79/PAMI-Code — official repository reachable but README says code/checkpoints/evaluation scripts are coming soon; only README/assets at inspection.
  - https://github.com/WU-CVGL/DexWeave — official repository reachable but README/TODO says code will be released soon; only README/assets at inspection.
  - https://github.com/LambdaHumanoid/EgoAlign — official repository reachable but README says code will be released in the future; only README/docs/license at inspection.
  - https://nexus-humanoid.github.io/, https://dotandung.github.io/compliantwbc/, https://sunlight02.github.io/humanoid-badminton/, https://zolkin1.github.io/generate-track-improve/, https://vaps-r-al.github.io/, https://opendrivelab.com/EgoHumanoid-V2/, https://edem-ai.github.io/Praxis/, https://xpeng-robotics.github.io/ironmind/, https://maskillblender.github.io/, https://ee-root-compliance.github.io/, https://horizonrobotics.github.io/gail/Holo-M/, https://kpi-robot.github.io/, https://dotandung.github.io/crossbfm/, https://wangyf0928.github.io/gae-wlrobotics/ — project pages reachable but no implementation repository surfaced.
  - https://wb-wam.github.io/ — project page reachable, no public code/data repository surfaced.
  - https://maestro-consortium.org/posts/news-post-60/ — OTRetarget project/news page reachable, no implementation repo surfaced.
  - arXiv-only additions with no official project or code surfaced: 2609.34486, 2609.38852, 2609.35935, 2610.00823, 2609.39575, 2610.00438, 2609.38172, 2609.35450, 2609.36575, 2610.01102, 2610.00718, 2609.33354, and 2609.34782.
- Inspected but excluded: FlashDexRetarget (2610.01849, dexterous hand retargeting rather than humanoid whole-body control), DexTaG, OccluDex, HACo, FINGR, FoLD, Grasp2Twist, VisTacAlign, TACTIC, and similar hand-only dexterous manipulation papers; Wrench-ACT, Imp-ACT, Impedance Cloning, TaRL, SkillWeaver, FORM, Tactile Curiosity, and other generic contact/manipulation papers without humanoid whole-body scope; Copper-Policy, X-Reset, EmbodiRSI, SplineWAM, LIBERO-Agent, DriftOPD, Q-WAM, CoRe-VLA, EWAM, DSDyn-VLA, and broad generic VLA/WAM/action-token papers not grounded in humanoid WBC; PROMO (quadruped), ReCo (legged manipulation without humanoid-specific WBC), aerial manipulation papers, navigation-only/HRI-only papers; MotionMaestro, Timo, ReFM, BiMoGen, World2Motion, and other general human-motion generators without HOI or humanoid control; DynamicHOI and Exo2EgoHOI (HOI reconstruction/video generation rather than motion generation/control); GestAdapt and Geometry-Preserving Upper-Body Retargeting (upper-body/social gesture focus rather than whole-body humanoid WBC); and broad medical, driving, UAV, molecular, software, and language-model papers matched only by generic action/motion/control terms.
- Notion escalations: not run in this repo-only update.

### 2026-09-25 — 26 new, 3 updated
- Window: 2026-09-18 → 2026-09-25.
- Sources searched: pulled `origin/main`; arXiv API submittedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv id-list revision checks for tracked papers; arXiv abstracts/comments; PDF URL extraction via `pdftotext`; project pages; GitHub API repository/content checks; Hugging Face demo checks; targeted exact-title web and GitHub searches for surfaced project/code links.
- Counts: 1,963 unique arXiv records fetched in the submittedDate pass across the four categories; 607 tracked arXiv IDs checked for lastUpdatedDate changes; 26 in-scope new papers added; 6 existing records reviewed as updated arXiv revisions, with 3 metadata/title updates applied.
- Query focus: perceptive humanoid locomotion, safety-filtered whole-body control, humanoid soccer/contact skills, force-aware and object-transport loco-manipulation, UMI-to-humanoid transfer, humanoid teleoperation/collaboration data, HOI-to-robot retargeting, and monocular-video-to-humanoid retargeting.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: HIGenNTO (2609.22611).
  - `03_wbc_tracking.md` — 15 entries: FootQuery (2609.21447), LIMBO (2609.22075), EmoPose (2609.23414), UniPoint (2609.23666), Smoothness as a Constraint for Stable Humanoid Locomotion (2609.24552), PredActor (2609.24840), PLAT (2609.25754), Sample, Simulate, Select (2609.26420), Humanoid Locomotion with a Fly-Inspired Recurrent Controller (2609.27001), Learning Expressive Humanoid Locomotion from Monocular Runway Videos for Robot Fashion Shows (2609.27003), Banana Kick (2609.27269), DAVIS (2609.28175), ForgetMimic (2609.28378), TactileStep (2609.28959), Echo in the Steps (2609.28960).
  - `04_loco_manip.md` — 7 entries: Learning Distance-Conditioned Object Transport for Humanoid Loco-Manipulation from a Single Motion Clip (2609.21467), FRAMES (2609.22538), Whole-Body UMI (2609.22829), STRIDER (2609.23483), Opt2VLA (2609.23968), HOTICE (2609.25363), Brace Yourself (2609.25486).
  - `06_retarget_teleop.md` — 3 entries: MATE (2609.26520), Morphometric Imitation (2609.28660), BeyondRetarget (2609.29850).
- Verified official full-code repos:
  - https://github.com/panchalutsav/decap — reachable and contains implementation structure (`source`, `deploy`, `scripts`, training/eval shell scripts, `pyproject.toml`) for DeCap / Smoothness as a Constraint.
  - https://github.com/bear-ty/BeyondRetarget — reachable and contains runnable implementation/demo structure (`app`, `lib`, `stream_infer`, `postprocess`, `scripts`, tests, requirements).
- Verified official partial/supporting-code repos:
  - https://github.com/BoosterRobotics/booster_train and https://github.com/BoosterRobotics/booster_deploy — real Booster training/deployment frameworks cited by the runway-locomotion paper, but not a paper-specific policy release.
- Verified project pages and demos:
  - https://higennto.github.io/
  - https://www.max-robotics.com/en/research/publications/cmuba8yjj0005mt42m7wu2goo
  - https://panchalutsav.github.io/decap/
  - https://masteryip.github.io/predactor.github.io/
  - https://wholebody-umi.github.io/
  - https://opt2vla.github.io/
  - https://hotice2027.github.io/
  - https://thusi-lab.github.io/DAVIS/
  - https://tactilestep.github.io/
  - https://echo-in-the-steps.github.io/
  - https://yerik-yu.github.io/MATE/
  - https://morphometricimitation.github.io/
  - https://bear-ty.github.io/Beyondretarget_page/
  - https://huggingface.co/spaces/bear-ty/BeyondRetarget
- Existing-paper updates:
  - ULTRA (2603.03279) revised to `v2` on 2026-09-18; title normalized to `ULTRA: Unified Multimodal Control for Autonomous Humanoid Whole-Body Loco-Manipulation`, with project-page-only status unchanged.
  - LYRIC (2609.19688) revised to `v2` on 2026-09-19; project page still exposes no implementation repository.
  - HOWTransfer (2606.10743) revised to `v2` on 2026-09-19; title updated to `Hand-centric Human-to-Robot Trajectory Transfer from Video Demonstrations via Object Category-agnostic Temporal Localization`.
  - EMoG (2609.14432) revised to `v2` on 2026-09-20; no official project or code surfaced.
  - PAMoR (2608.28213) revised to `v2` on 2026-09-21; no official project or code surfaced.
  - Thor (2510.26280) revised to `v4` on 2026-09-21; title updated to `Thor: Towards Human-Inspired Whole-Body Reactions for Intense Contact-Rich Environments`.
- Unresolved code-status items:
  - https://higennto.github.io/ — code and dataset buttons disabled as available upon publication.
  - https://wholebody-umi.github.io/ — GitHub button marked coming soon; only site/template repository surfaced.
  - https://yerik-yu.github.io/MATE/ — page says paper/code links will be added after release; dataset/code buttons disabled.
  - https://github.com/tsadja/morphometric — reachable but README/assets only and says code will be released soon.
  - https://github.com/Zili1000/ForgetMimic — reachable but README/assets only and says code will be open-sourced soon.
  - https://tactilestep.github.io/ and https://echo-in-the-steps.github.io/ — project pages reachable with disabled `Code Soon` buttons.
  - https://opt2vla.github.io/ — page reachable but code button is forthcoming / points back to the project page.
  - https://masteryip.github.io/predactor.github.io/ — project page reachable but no implementation repository surfaced.
  - https://hotice2027.github.io/ and https://thusi-lab.github.io/DAVIS/ — project pages reachable but no code link surfaced.
  - https://haozhang-thu.github.io/bananakick/ — advertised in the PDF, but returned 404 during inspection.
  - arXiv-only additions with no official project or code surfaced: 2609.21447, 2609.21467, 2609.22538, 2609.23414, 2609.23483, 2609.23666, 2609.25486, 2609.25754, 2609.26420, and 2609.27001.
- Inspected but excluded: When to Waddle (2609.21185, small low-friction biped rather than humanoid WBC), KnowDemo (2609.21229, generic robot demonstration generation without humanoid whole-body scope), FORTE (2609.21497, mobile manipulator force capability), DPed-VLN (2609.21504, humanoid pedestrians in a navigation benchmark rather than humanoid control), SABER (2609.21572, generic legged semantic locomotion), ForceTwin (2609.21751, articulated-object digital twins), Contact-Rich Motion Planning via GPU-Parallel Mode Evaluation (2609.21803, generic contact planning), GALA (2609.21948, generic latent action VLA), SkelWAM (2609.21983, skeleton-guided cross-embodiment manipulation without humanoid WBC), Duty Factor quadruped locomotion (2609.22073), KIWI capture kit (2609.22809, bimanual UMI-style capture without humanoid control), ForceRFT (2609.22840, generic force-guided VLA residual RL), HOIBlender (2609.23431, HOI detection rather than motion generation), RopeFormer (2609.23432, rope manipulation), PRIMO (2609.23610, odometry rather than WBC/control), EgoWild2Dex (2609.23755, dexterous manipulation without humanoid whole-body scope), ReVeal (2609.23910, generic VLA real-to-sim evaluation), What Matters in Designing WAMs (2609.24048, generic WAM study), contact-anchored dexterous manipulation / Touch2Robot / TACIT / DEAL-Grasp style hand-only or generic manipulation papers, MSK-Bench musculoskeletal benchmark, CrossSafe, Rolling-WAM, and broad medical, vision, language, finance, infrastructure, navigation-only, quadruped-only, soft/underwater-robot, and generic VLA papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-09-18 — 20 new, 6 updated
- Window: 2026-09-11 → 2026-09-18.
- Sources searched: pulled `origin/main`; arXiv API submittedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv id-list revision checks for tracked papers; arXiv abstracts/comments; project pages; GitHub API repository/content checks; targeted exact-title web and GitHub searches for surfaced project/code links.
- Counts: 1,826 unique arXiv records fetched in the submittedDate pass across the four categories; 585 tracked arXiv IDs checked for lastUpdatedDate changes; 20 in-scope new papers added; 6 existing records reviewed as updated arXiv revisions.
- Query focus: humanoid obstacle traversal, scene-aligned perceptive traversal, safety filtering, collision-aware WBC, humanoid WAM/foundation models, whole-body dexterous loco-manipulation, multi-humanoid transport, keyframe/VLM humanoid control, body-hand teleoperation, and contact-rich HOI character control.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: LYRIC (2609.19688).
  - `03_wbc_tracking.md` — 8 entries: DWMP (2609.12347), EMoG (2609.14432), Flow-Matched Motion Priors (2609.15631), ResSafe (2609.15988), Collision-Aware Humanoid Whole-Body Control (2609.16405), PASSAGE (2609.18732), Learning Safe Humanoid Navigation from Reduced Order Models (2609.19272), Learning Slope-Adaptive Whole-Body Locomotion for Humanoid Robots in Roofing Construction (2609.20558).
  - `04_loco_manip.md` — 5 entries: Weave (2609.16683), Learning Multi-Humanoid Pickup and Transport (2609.17824), KINO (2609.18869), Learning Holistic Whole-Body Loco-Manipulation with a Bipedal Mobile Manipulator (2609.18930), ViLoMan (2609.19340).
  - `05_foundation.md` — 4 entries: X-WBC (2609.15213), WholeBodyWAM: Generalizing Pre-trained World-Action Priors (2609.16644), XPACE (2609.17372), WholeBodyWAM: Learning Whole-Body World Action Models (2609.18197).
  - `06_retarget_teleop.md` — 1 entry: Gated Residual Body-Hand Coordination (2609.18763).
  - `07_data_bench_s2r.md` — 1 entry: How to Better Train VLAs / REAL-I Challenge (2609.13679).
- Verified official full-code repos:
  - https://github.com/xiaohu-art/Weave — reachable and contains implementation structure (`source`, `configs`, `scripts`, `pyproject.toml`) plus dataset link on the project page.
- Verified project pages:
  - https://xiaohu-art.github.io/Weave/
  - https://zbzyjya.github.io/WholeBodyWAM/
  - https://wholebodywam.github.io/
  - https://viloman-anonymous.pages.dev/
  - https://neu-vi.github.io/LYRIC/
  - https://wdc3iii.github.io/rom-nav/
  - https://decmht.github.io/
- Existing-paper updates:
  - SkillX (2609.06718) revised to `v2` on 2026-09-11; record already had CoRL 2026 and the official project page, with no verified code release.
  - SwingBot (2609.10283) revised to `v3` on 2026-09-13; project page status unchanged and no implementation repository surfaced.
  - GM-Loco (2609.10286) revised to `v2` on 2026-09-14; title updated from the earlier "Learning Terrain-Adaptive..." wording to `GM-Loco: Terrain-Adaptive Humanoid Locomotion on Granular Media`.
  - SafeFlow (2603.23983) revised to `v2` on 2026-09-15; seed-sourced record still has the project page only and no code link surfaced.
  - EgoPHI (2608.13014) revised to `v2` on 2026-09-15; title updated to `Estimating 3D Hand-Object Contact and Force from Egocentric Vision`.
  - GigaBrain-WBC-0.5 (2608.18234) revised to `v4` on 2026-09-17; title updated to `Robust Humanoid Whole-Body Tracking with Environment Interaction`.
- Unresolved code-status items:
  - https://zbzyjya.github.io/WholeBodyWAM/ — project page marks code coming soon.
  - https://wholebodywam.github.io/ — project page reachable, but no implementation link surfaced.
  - https://decmht.github.io/ — project page contains a placeholder/TODO repository link rather than a public implementation.
  - https://viloman-anonymous.pages.dev/ — project page reachable, but no code link surfaced.
  - https://neu-vi.github.io/LYRIC/ — project page has a code button without a repository URL.
  - https://wdc3iii.github.io/rom-nav/ — project page reachable, but no implementation repository surfaced.
  - arXiv-only additions with no official project or code surfaced: 2609.12347, 2609.14432, 2609.15631, 2609.15988, 2609.16405, 2609.15213, 2609.17372, 2609.18732, 2609.18763, 2609.18869, 2609.18930, 2609.20558, and 2609.13679.
- Inspected but excluded: ArtManip (2609.12498, dexterous in-hand manipulation without humanoid whole-body scope), Understanding Whole-Body Robot Teleoperation Strategies (2609.12384, TIAGo mobile manipulator rather than humanoid teleoperation), ConGraspXL (2609.16319, grasp-motion synthesis rather than humanoid/HOI whole-body generation), Track, Articulate, Act (2609.19119, casual-video articulation reconstruction rather than HOI motion/control), Skill Composition for Legged Robot RL (2609.14647, position-style note without a concrete humanoid WBC method), OmniCalib (2609.19582, calibration rather than control/policy learning), TouchSight (2609.20414, tactile/contact prediction rather than HOI motion generation), DATAFARM (2609.12316, tabletop/TAMP VLA fine-tuning without humanoid grounding), World-Action Models survey (2609.16074, broad survey rather than list-specific humanoid contribution), One-Step Drifting Action Heads for GR00T N1.7 (2609.18108, generic LIBERO action-head report), SWIM (2609.17035, soft/continuum robot whole-body manipulation), Towards High-DoF Dexterous Manipulation through VLA Post-Training (2609.19666, dexterous hands without humanoid whole-body scope), and broad medical, driving, UAV, underwater, soft-robot, morphology-only, calibration-only, navigation-only, and generic VLA papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-09-11 — 13 new, 4 updated
- Window: 2026-09-04 → 2026-09-11.
- Sources searched: pulled `origin/main`; arXiv API submittedDate and lastUpdatedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv abstract and HTML pages; project pages; GitHub API repository/content checks; targeted exact-title and project/code searches for surfaced candidates.
- Counts: 1,552 unique arXiv records fetched in the submittedDate pass across the four categories; 574 tracked arXiv IDs checked for lastUpdatedDate changes; 13 in-scope new papers added; 4 existing records updated for arXiv revision or official project metadata changes.
- Query focus: perceptive humanoid motion tracking, terrain-adaptive locomotion, humanoid brachiation, whole-body VLA navigation, global-local loco-manipulation tracking, humanoid soccer, physics-based humanoid interaction priors, humanoid teleoperation, wheeled-humanoid retargeting, and contact-guided HOI retargeting.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: ReCHOIR (2609.10982).
  - `03_wbc_tracking.md` — 7 entries: CAP (2609.11553), SwingBot (2609.10283), Learning Terrain-Adaptive Humanoid Locomotion on Granular Terrain (2609.10286), ViBe (2609.09918), TANGO (2609.09158), PGMT (2609.08511), RoboDreamer (2609.07096).
  - `04_loco_manip.md` — 3 entries: GLoRI (2609.05994), SkillX (2609.06718), Unifying Physics-Based Humanoid Interaction with a Context-Conditioned Interaction Prior (2609.06591).
  - `06_retarget_teleop.md` — 2 entries: Morphology-Aware Human Motion Retargeting for Wheeled-Humanoid Loco-Manipulation (2609.11357), SPOT (2609.07933).
- Verified official full-code repos:
  - None this week. No new repository inspected contained a verified implementation release beyond README/assets/project media.
- Verified project pages:
  - https://luyili.github.io/pgmt/
  - https://hoshi-no-ai.github.io/CAP/
  - https://ttbray.github.io/SwingBot/
  - https://tango-vla.github.io/tango-vla.github.io
  - https://lok-i.github.io/vibe-control/
  - https://yzc0731.github.io/SkillX/
  - https://jiann-li.github.io/chip-project/
  - https://cherry-leki.github.io/projects/ReCHOIR/
  - https://humanoid-gm-locomotion.github.io/HUMANOID-GM/
- Existing-paper updates:
  - Unified Motion Retargeting for Humanoids with Learned Point Cloud Correspondence (2609.02134) revised to `v2` on 2026-09-07; no project or code repository surfaced.
  - HiPHI (2608.16222) revised to `v2` on 2026-09-08 and is now marked CoRL 2026 with the official project page https://noitom-robotics.github.io/hiphi/ while keeping the GitHub and Hugging Face dataset links.
  - SCRIPT (2605.22894) revised to `v3` on 2026-09-04; project page still exposes paper/video only and no implementation link.
  - C2Dex (2608.07045) revised to `v2` on 2026-09-06; linked GitHub repository still contains README/assets only, so status remains `⏳ Code Coming Soon`.
- Unresolved code-status items:
  - https://github.com/Hoshi-No-Ai/CAP — reachable but contains only README/assets; project page labels code coming soon.
  - https://github.com/lok-i/vibe — linked from the ViBe project page as coming soon, but returned not found during inspection.
  - https://jiann-li.github.io/chip-project/ — project page has disabled repository button marked coming soon.
  - https://cherry-leki.github.io/projects/ReCHOIR/ — project page has placeholder code button marked coming soon.
  - https://humanoid-gm-locomotion.github.io/HUMANOID-GM/ — project page marks code coming soon and its arXiv button was a blank placeholder at inspection time.
  - https://arxiv.org/abs/2609.05994, https://arxiv.org/abs/2609.07096, https://arxiv.org/abs/2609.07933, and https://arxiv.org/abs/2609.11357 — no project page or implementation repository surfaced.
- Inspected but excluded: HuRo (2609.10706, broad robotized-human-video VLA pretraining without explicit humanoid whole-body control grounding), SEED-UMI (2609.11753, dexterous-hand exoskeleton demonstration collection rather than humanoid whole-body retargeting/control), Visible-Reachable Workspace for Perception-Aware Humanoid Design (2609.08905, design metric rather than control/policy method), MobileVLA-R1 2.0 (2609.06251, mobile robot VLA rather than humanoid WBC), M3-Tele (2609.07859, wheeled/mobile-manipulation teleoperation without humanoid specificity), CALM (2609.07430, HRI intervention-boundary study), generic VLA/WAM manipulation papers such as UniMPA, FARM, IMLE-VLA, CR-VLA-Force, ICI-VLA, OpenWAM, HaWMPO, and broad medical, driving, UAV, underwater, software, security, and foundation-model papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-09-04 — 10 new, 2 updated
- Window: 2026-08-28 → 2026-09-04.
- Sources searched: pulled `origin/main`; arXiv API submittedDate and lastUpdatedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv abstract and HTML pages; project pages; GitHub repository pages; GitHub API repo/tree checks; arXiv source-package checks for candidate ancillary code; targeted exact-title page and GitHub searches for project/code links.
- Counts: 1,759 unique arXiv records fetched across the four categories and both submitted/updated passes; 10 in-scope new papers added; 2 existing-paper records updated after deduplication and code-status rechecks.
- Query focus: humanoid whole-body tracking and safety, perceptive locomotion over sparse terrain, humanoid loco-manipulation behavior systems, proprioceptive whole-body manipulation, humanoid retargeting, text-conditioned humanoid control, humanoid morphology-control co-design, and humanoid-relevant egocentric world models.
- New entries by source chunk:
  - `03_wbc_tracking.md` — 6 entries: BRIDGE (2609.03497), World-Model-Augmented Visual Locomotion for Humanoids on Foothold-Constrained Terrain (2609.02542), Humanoid Safe Stop (2609.02358), ADAPT: Agile Diffusion Action Priors (2609.00677), Learning Agile Perceptive Traversal of Sparse 3D Structures for Humanoids (2608.29769), PAMoR (2608.28213).
  - `04_loco_manip.md` — 2 entries: Blind Dexterity (2608.29487), Stay Seated (2608.28090).
  - `05_foundation.md` — 1 entry: AnyWorld (2608.29242).
  - `06_retarget_teleop.md` — 1 entry: Unified Motion Retargeting for Humanoids (2609.02134).
- Verified official full-code repos:
  - https://github.com/xpeng-robotics/AnyWorld
- Verified project pages:
  - https://sites.google.com/view/bridgerobot
  - https://junfeng-long.github.io/safestop/
  - https://wuyan01.github.io/ADAPT-project/
  - https://nemantor.github.io/sparse-3d-traversal-website/
  - https://rclab.kookmin.ac.kr/project1/humanoid-robot-rok-3
  - https://xpeng-robotics.github.io/anyworld/
- Existing-paper updates:
  - FetchMan (2608.17027) now has a resolving official GitHub URL at https://github.com/omarrayyann/fetchman, but the repository tree contains only README.md and still says code will be added; the entry was updated from project-page-only to code-coming-soon with the unresolved code URL.
  - A System for Fast, Resilient, and Adaptable Loco-Manipulation Behaviors on Humanoid Robots was already tracked from the 2606.26425 dissertation-lineage record; the duplicate 2609.01518 candidate was folded into the existing record with updated authors, arXiv URL, and IHMC organization-level code link.
- Unresolved code-status items:
  - https://sites.google.com/view/bridgerobot — project page and materials reachable, but the exposed GitHub link resolves to an unrelated legacy account and no paper-specific implementation repo was verified.
  - https://arxiv.org/abs/2609.02542 — WM-LOCO has no project page or official implementation repository surfaced.
  - https://junfeng-long.github.io/safestop/ — project page reachable, but no implementation repository exposed.
  - https://arxiv.org/abs/2609.02134 — UMR has no project page or official implementation repository surfaced; arXiv source contains paper files only.
  - https://github.com/ihmcrobotics — official broad GitHub organization linked for the humanoid behavior system, but no paper-specific implementation repo was surfaced.
  - https://wuyan01.github.io/ADAPT-project/ — project page marks Code Coming Soon.
  - https://nemantor.github.io/sparse-3d-traversal-website/ — project page reachable; arXiv source contains paper/media files only and no method code was verified.
  - https://rclab.kookmin.ac.kr/project1/humanoid-robot-rok-3 — project page/videos reachable, but no paper-specific implementation repository exposed.
  - https://arxiv.org/abs/2608.28213 and https://arxiv.org/abs/2608.28090 — no project page or implementation repository surfaced.
  - https://github.com/omarrayyann/fetchman — now reachable but README-only and still not an implementation release.
- Rechecked prior unresolved items with no verified code-status upgrade: SOLO page still has no official implementation repo; UCAG-P repo remains project/media assets; DreamMimic repo remains README/license only; GOLEM site repo remains project-site assets only; HOIMask project still exposes template placeholder links; GigaBrain-WBC-0.5 page still exposes no code link; HAF page still exposes no method code; C2Dex repo remains README/assets only.
- Inspected but excluded: FWBC-VLA (2609.03889, whole-body loco-manipulation but on wheeled-legged robots rather than humanoids), GraspHOI (2608.28386, static single-image HOI reconstruction rather than HOI motion generation/control), Contact-Guided Exploration for Non-Prehensile Locomanipulation (2608.28140, quadrupedal mobile manipulator validation without humanoid whole-body scope), Contact-Constrained Lower-Limb Joint-Offset Calibration (2609.02306, calibration rather than motion/control method), FOCUS (2609.02222, humanoid odometry rather than WBC/loco-manipulation), humanoid ankle actuator hardware (2608.30832), humanoid HRI engagement dataset (2609.03255), RESELF egocentric scene/self reconstruction (2609.01276), AnyWorld-adjacent generic world-action/VLA papers without explicit humanoid WBC/HOI-control grounding, DemoMimic (2609.01938, dexterous hand manipulation without humanoid whole-body scope), ZETA (2609.02546, tabletop VLA transfer), AdaRoboVLG (2609.04096, grasp synthesis without humanoid whole-body scope), Aero Hand Open (2608.28578, hand hardware/simulator), and broad medical, driving, UAV, soft-robot, industrial-grasping, navigation, graphics, software, and foundation-model papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-08-28 — 10 new, 0 updated
- Window: 2026-08-21 → 2026-08-28.
- Sources searched: pulled `origin/main`; arXiv API submittedDate and lastUpdatedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv abstract and HTML pages; project pages; GitHub repository pages; GitHub API repo/tree checks for implementation files; targeted exact-title page checks for project/code links.
- Counts: 1,545 unique arXiv records fetched across the four categories and both submitted/updated passes; 10 in-scope new papers added; 0 existing-paper revisions or code-status upgrades verified.
- Query focus: HOI motion generation/forecasting, humanoid whole-body tracking and locomotion, recovery primitives, humanoid loco-manipulation, compliance for teleoperation, modular humanoid autonomy, and humanoid-relevant VLA adaptation.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: EMPIRE (2608.22449).
  - `03_wbc_tracking.md` — 4 entries: SOLO (2608.26583), Closing the Loop on the Poppy Humanoid (2608.26505), Demonstration-Guided Humanoid Stand-Up on an Emulated Deformable Surface (2608.20852), Natural Sit-to-Stand Motion Synthesis For Humanoids via Guided Assistance Curricula and Staged Rewards (2608.20823).
  - `04_loco_manip.md` — 3 entries: LAC (2608.25405), DreamMimic (2608.22278), GOLEM (2608.21550).
  - `05_foundation.md` — 2 entries: One Policy, Many Embodiments (2608.26058), V-Link (2608.25308).
- Verified official full-code repos:
  - https://github.com/wangwen-banban/EMPIRE
  - https://github.com/garrettkatz/poppy-muffin
  - https://github.com/lac-humanoid/lac-code
- Verified official partial / evaluation-package repos:
  - https://github.com/andireposit/Stand-Up-Motion-on-Compliant-Surface-for-Humanoid
  - https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids
- Verified project pages:
  - https://sunpihai-up.github.io/solo/
  - https://public-bots.github.io/UCAG-P
  - https://dreammimic.github.io/
  - https://golem-humanoid.github.io
- Existing-paper updates: none verified. The lastUpdatedDate pass over tracked arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found no previously tracked paper with a new revision in the 2026-08-21 → 2026-08-28 window, and targeted unresolved-code rechecks did not expose verified implementation releases.
- Unresolved code-status items:
  - https://sunpihai-up.github.io/solo/ — project page reachable, but no official implementation repository exposed.
  - https://github.com/Public-BOTs/UCAG-P — official repo reachable, but README marks training/inference/evaluation code as release soon and currently contains project/media assets.
  - https://arxiv.org/abs/2608.25308 — V-Link has no project page or official implementation repository surfaced.
  - https://github.com/DreamMimic/DreamMimic — official repo reachable, but README says code is coming soon and contains no implementation files.
  - https://golem-humanoid.github.io and https://github.com/golem-humanoid/golem-humanoid.github.io — project page and site repository reachable, but no paper-specific method code surfaced.
- Rechecked prior unresolved items with no status change: HOIMask project still exposes placeholder/template links; FetchMan linked GitHub repo still unavailable; GigaBrain-WBC-0.5 still marks code coming soon; HAF page exposes no method code; Tac4Loco and EATR-Stereo still had no official implementation repository surfaced.
- Inspected but excluded: Reconstructing Humans and Objects in Interaction using Large Reconstruction Models / MILO (2608.27407, static 3D HOI reconstruction rather than HOI motion generation/control), CLAP (2608.27406, generic cross-embodiment video world model without humanoid WBC or HOI-motion specificity), Tensegrity Continuum Robots Enable Task-Adaptive Morphologies for Cooperative Behaviors (2608.27221, modular continuum robot collectives rather than humanoids), EgoNav (2608.25642, indoor navigation on a humanoid but weak WBC/loco-manipulation specificity), Design of a Biomimetic Joint-Covering Skin (2608.23304, humanoid hardware/proprioception study rather than motion/control), DeMoDiff (2608.23279, generic human motion generation without HOI or robot-control grounding), Physical Agentic AI (2608.22657, multi-robot orchestration with only weak humanoid-control specificity), Identity-Aware Human-Object Interaction Motion Captioning (2608.20690, HOI captioning rather than generation/control), ForeTime-VLA (2608.20735, conveyor-belt manipulation without humanoid scope), and broad navigation, manipulation, medical whole-body imaging, graphics, security, driving, UAV, software, and generic VLA/foundation papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-08-21 — 13 new, 0 updated
- Window: 2026-08-14 → 2026-08-21.
- Sources searched: pulled `origin/main`; arXiv API submittedDate and lastUpdatedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv abstract and HTML pages; project pages; Hugging Face dataset page; GitHub API repo/tree checks; targeted exact-title web search for missing code/project links.
- Query focus: HOI generation, human/video-to-robot retargeting, humanoid whole-body tracking and locomotion, humanoid loco-manipulation, humanoid VLA adaptation, tactile/force/contact-aware control, humanoid datasets, and sim-to-real deployment.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: HOIMask (2608.15141).
  - `03_wbc_tracking.md` — 5 entries: Tac4Loco (2608.15766), RoboStriker (2608.16195), Throwing a Tight Spiral American Football by a Humanoid Robot (2608.16642), GigaBrain-WBC-0.5 (2608.18234), Towards Professional Tennis Styles for Humanoid Robots with Adaptive Motion Planning and Tracking (2608.20087).
  - `04_loco_manip.md` — 2 entries: FetchMan (2608.17027), Hybrid Feedback Sampling for Sample-Efficient Model Predictive Control (2608.19443).
  - `05_foundation.md` — 2 entries: HAF (2608.16837), EATR-Stereo (2608.17453).
  - `06_retarget_teleop.md` — 2 entries: ReForce (2608.15560), RoboEdit (2608.18948).
  - `07_data_bench_s2r.md` — 1 entry: HiPHI (2608.16222).
- Verified official code repos / dataset tooling:
  - https://github.com/noitom-robotics/hiphi
  - https://github.com/noitom-robotics/AdaPT
  - https://github.com/yinkangning0124/RoboStriker-Preview
- Verified project / dataset pages:
  - https://jyhflash.github.io/HOIMask/
  - https://huggingface.co/datasets/noitomrobotics/HiPHI
  - https://orayyan.com/fetchman
  - https://shepherd1226.github.io/gigabrain-wbc-0.5/
  - https://humanoidtennis.github.io/AdaPT/
  - https://grange007.github.io/HAF/
- Existing-paper updates: none verified. The lastUpdatedDate pass over tracked arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found no existing paper revised in the 2026-08-14 → 2026-08-21 window, and targeted unresolved-code rechecks did not expose new implementation releases.
- Unresolved code-status items:
  - https://jyhflash.github.io/HOIMask/ — project page reachable, but arXiv/code links are still template placeholders.
  - https://github.com/omarrayyann/fetchman — linked from the FetchMan project page but returned 404 during inspection.
  - https://shepherd1226.github.io/gigabrain-wbc-0.5/ — project page marks code coming soon.
  - https://grange007.github.io/HAF/ — project page reachable, but no method code repository was exposed.
  - https://arxiv.org/abs/2608.15766 — Tac4Loco says code/configs will be released, but no URL surfaced.
  - https://arxiv.org/abs/2608.17453, https://arxiv.org/abs/2608.16642, https://arxiv.org/abs/2608.19443, https://arxiv.org/abs/2608.15560, and https://arxiv.org/abs/2608.18948 — no official implementation repository surfaced during inspection.
- Rechecked prior unresolved items with no status change: https://github.com/K-Jie/C2Dex_code remains README/assets-only; https://siplab.org/projects/EgoPHI and https://github.com/eth-siplab/EgoPHI still returned 404; HumanoidVLN, Light-Loco-Parkour, confined-space WBP, and SMPC-to-RL pages did not expose paper-specific implementation code.
- Inspected but excluded: HODAgent (2608.17584, arXiv v2 withdrawal/internal-review notice), OpenBelief-Nav (2608.13923, G1 navigation/object-memory paper but weak WBC/loco-manipulation specificity), Robust Brachiation on a Life-Sized Dual-Arm Robot (2608.17320, arm-based locomotion on a dual-arm platform rather than humanoid WBC), Video2DoorTraversal (2608.20251, wheel-legged mobile manipulator), DECOWAM (2608.20114, legged mobile manipulation without humanoid specificity), SCAPE (2608.19425, generic sim-augmented policy evaluation for driving/quadrupeds), AdvDex (2608.14028), SPD (2608.15917), ViHaTeleop (2608.16572), ADEPT (2608.19182), broad dexterous manipulation/teleop papers without humanoid whole-body or HOI-generation specificity, Inter-X++ (2608.20312, human-human interaction), G3Ego (2608.20157, egocentric action understanding), THRIVE (2608.14462, rehabilitation/social robot platform), and broad navigation, appliance manipulation, surgical, UAV, medical, geospatial, software, security, and generic VLA papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-08-14 — 9 new, 0 updated
- Window: 2026-08-07 → 2026-08-14.
- Sources searched: pulled `origin/main`; arXiv API submittedDate and lastUpdatedDate sweeps over cs.RO, cs.CV, cs.LG, and cs.GR; arXiv abstract and experimental HTML pages; exact-title web search; project pages; GitHub repository pages; GitHub API tree checks for implementation files.
- Query focus: HOI generation, hand-object contact/force estimation, human-video-to-robot retargeting, humanoid whole-body planning/control, humanoid loco-manipulation, humanoid VLA manipulation evaluation, and humanoid tracking/navigation benchmarks.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: MAD-HOI (2608.10162).
  - `04_loco_manip.md` — 3 entries: LUCID (2608.07746), Whole-Body Planning for Humanoids Navigating Confined Spaces via Self-Collision Avoidance References (2608.10220), Learning Loco-Manipulation From SMPC Demonstrations With Sparse Offline-to-Online RL (2608.12063).
  - `06_retarget_teleop.md` — 1 entry: C2Dex (2608.07045).
  - `07_data_bench_s2r.md` — 4 entries: HumanTracker (2608.13555), Policy-Induced Hand Priors in Humanoid Dual-Arm Manipulation (2608.11769), HumanoidVLN (2608.12860), EgoPHI (2608.13014).
- Verified official code repos:
  - https://github.com/GalaxyGeneralRobotics/HumanTracker
- Verified project / demo pages:
  - https://k-jie.github.io/C2Dex/
  - https://ananyabal.github.io/MAD-HOI_supplementary_3D_visualizations/visualize_hoi_motions.html
  - https://carlosiglezb.github.io/confined-space-wbp-humanoid/
  - https://pages.rai-inst.com/smpc2rl/
  - https://humanoid-vln.github.io/
  - https://dairuliu.github.io/humantracker
- Existing-paper updates: none verified. The lastUpdatedDate pass over tracked arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found no existing paper revised in the 2026-08-07 → 2026-08-14 window.
- Unresolved code-status items:
  - https://github.com/K-Jie/C2Dex_code — official C2Dex repository is reachable, but currently contains README/assets only and TODOs for releasing reconstruction and retargeting code.
  - https://carlosiglezb.github.io/confined-space-wbp-humanoid/ — project page reachable, but paper/code/data buttons remain marked soon or coming soon.
  - https://pages.rai-inst.com/smpc2rl/ — project page reachable, but no paper-specific code repository was exposed.
  - https://humanoid-vln.github.io/ — project page reachable, but code and dataset are marked soon.
  - https://siplab.org/projects/EgoPHI and https://github.com/eth-siplab/EgoPHI — links surfaced from arXiv HTML, but both returned 404 during inspection.
  - https://arxiv.org/abs/2608.07746, https://arxiv.org/abs/2608.10162, and https://arxiv.org/abs/2608.11769 — no official implementation repository surfaced during inspection.
- Inspected but excluded: NestDex (2608.13362, dexterous manipulation teleoperation without humanoid whole-body or HOI-generation specificity), HandEdit (2608.12122, image-editing benchmark for robot-hand appearance rather than motion/control), Haptic Robot Finger for Guqin Instrument Playing (2608.07002, hardware/tactile finger validation rather than WBC or HOI generation), Real-World Cooperative Bimanual Dexterous Grasp of Large Objects (2608.10383, dual-arm grasping without humanoid or whole-body scope), JEPA-WAM/GWM-VLA/SLIM/WA-SpecDec and similar broad VLA or world-model papers matched only by generic manipulation language, surgical VLA/manipulation papers, human-to-robot handover video generation, broad mobile manipulation, navigation, aerial, underwater, driving, medical, geospatial, software, security, and graphics papers matched only by generic action/contact/motion terms.
- Notion escalations: not run in this repo-only update.

### 2026-08-07 — 18 new, 0 updated
- Window: 2026-07-31 → 2026-08-07.
- Sources searched: arXiv `pastweek` / `recent` listings for cs.RO, cs.CV, cs.LG, and cs.GR; arXiv abstract pages and experimental HTML pages; project pages; Hugging Face dataset page; GitHub search results; GitHub `ls-remote`; GitHub API tree/content checks for implementation files. The arXiv API submittedDate/lastUpdatedDate endpoint timed out repeatedly in this environment, so the week sweep used the arXiv category listing pages plus abstract submission/revision metadata.
- Query focus: humanoid whole-body tracking, recovery and balance, humanoid loco-manipulation, world-action/VLA systems with explicit humanoid deployment, human-to-humanoid retargeting, full-body teleoperation, HOI motion generation, articulated/multi-object HOI, and hand-object contact/pressure estimation.
- New entries by source chunk:
  - `02_hoi_motion.md` — 2 entries: PhotoHOI (2608.01905), Surface Keypoint Representation for Multi-Object and Articulated Human-Object Interaction Generation (2608.03158).
  - `03_wbc_tracking.md` — 6 entries: LooperMuscle (2608.00820), First Deployable Dynamic-CoM (2608.00500), GenTrack (2608.01410), StableMimic (2608.02385), Learning Context-Aware Motion Priors for Humanoid Control (2608.03234), PFM-HR (2608.03227).
  - `04_loco_manip.md` — 5 entries: $omega$-0 (2608.06375), Developing Combined Manipulation and Locomotion Skills with Interaction Representation and Skill Composition (2608.00208), Light-Loco-Parkour (2608.02653), RoboReact (2608.03387), Balancing of Humanoid with Object Mass (2607.29625).
  - `05_foundation.md` — 1 entry: CLIFT (2607.29172).
  - `06_retarget_teleop.md` — 3 entries: Event-Based Upper-Body Humanoid Teleoperation Under Challenging Illumination (2607.29227), Teleopit (2608.01834), Shooting for Contact (2608.03116).
  - `07_data_bench_s2r.md` — 1 entry: HOPE (2608.06192).
- Verified official code repos:
  - https://github.com/LooperMuscle/Code
  - https://github.com/BotRunner64/Teleopit
  - https://github.com/sesteban951/shooting-for-contact
- Verified dataset/project releases:
  - https://huggingface.co/datasets/zhouyikai/FDDC-single-leg-balance
  - https://light-loco-parkour.github.io/
  - https://loopermuscle.github.io/
  - https://botrunner64.github.io/teleopit-page
  - https://shooting-for-contact.github.io/
  - https://neu-vi.github.io/SK-HOI/ and https://www.ericpeng.site/project_websites/SK-HOI
  - https://subin6.github.io/page-hope
- Existing-paper updates: none verified. The arXiv API lastUpdatedDate pass was attempted but unavailable due repeated timeouts; abstract/HTML checks and project/code checks did not surface verified updates to already tracked papers.
- Unresolved code-status items:
  - https://light-loco-parkour.github.io/ — project page reachable, but no code repository was exposed.
  - https://neu-vi.github.io/SK-HOI/ — project page reachable via iframe, but the Code button is a placeholder.
  - https://subin6.github.io/page-hope — project page reachable, but no code repository was found from the page.
  - https://loopermuscle.github.io/ — project page still contains template placeholders, but the linked https://github.com/LooperMuscle/Code repository is reachable and contains implementation files; tracked as verified code with that caveat.
  - https://arxiv.org/abs/2608.06375, https://arxiv.org/abs/2608.01410, https://arxiv.org/abs/2608.02385, https://arxiv.org/abs/2608.03227, https://arxiv.org/abs/2608.03387, https://arxiv.org/abs/2607.29172, https://arxiv.org/abs/2607.29227, and https://arxiv.org/abs/2607.29625 — no official code/project repository surfaced during inspection.
- Inspected but excluded: Learning Panorama-Aware VLA for Mobile Manipulation with Whole-Body Teleoperation (2608.02257, wheeled bimanual mobile manipulator rather than humanoid WBC), MDIR (2607.29271, Franka impedance retargeting without humanoid whole-body specificity), RF-HOI (2608.00289, HOI recognition from RF signals rather than HOI motion generation/control), SiMDex (2608.04196, cross-embodiment dexterous VLA data mining but no explicit humanoid whole-body control and Code button disabled), Ego2Robot (2608.02580, generic robot-arm data synthesis across morphologies without humanoid whole-body focus and Code button placeholder), PanoVLA/BridgeVLA++/Mind-VLA/In-Context VLA and other broad VLA/WAM papers matched only by generic manipulation language, KILVO (2608.05647, humanoid odometry rather than control), whole-body tactile skin (2608.02080, humanoid hardware sensor rather than motion/control/list focus), construction task execution (2608.01600, narrow application paper without code/project release), and broad navigation, driving, medical, geospatial, software, underwater, exoskeleton, HRI, detection, and foundation-model papers matched only by generic keywords.
- Notion escalations: not run in this repo-only update.

### 2026-07-31 — 5 new, 0 updated
- Window: 2026-07-24 → 2026-07-31.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, and cs.GR filtered by submittedDate; arXiv API lastUpdatedDate pass over known chunk arXiv IDs; arXiv abstract/HTML pages; project pages; Hugging Face dataset page; GitHub search results; GitHub `ls-remote`; GitHub tree/content checks for implementation files.
- Query focus: humanoid whole-body control, motion-imitation priors, humanoid parkour/locomotion policy learning, safety-aware CBF-RL, humanoid loco-manipulation, human-object/human-scene interaction datasets, teleoperation, retargeting, and VLA papers with explicit humanoid or HOI relevance.
- New entries by source chunk:
  - `03_wbc_tracking.md` — 1 entry: Learning Reusable Hybrid Motion Priors for Humanoid Locomotion from Motion Imitation (2607.24083).
  - `04_loco_manip.md` — 3 entries: PRISM (2607.23473), P3 (2607.25541), PAC-MAN (2607.28623).
  - `07_data_bench_s2r.md` — 1 entry: ACE-Data-0 (2607.28625).
- Verified official code repos:
  - https://github.com/lsh3163/prism
  - https://github.com/ylyem9x/P3_Open
  - https://github.com/lzyang2000/perceptive_cbf_rl
- Verified dataset/project releases:
  - https://hucebot.github.io/hmp-project/ — project page reachable and explicitly marks code coming soon.
  - https://ace-data-engine.github.io/ACE-Data-0/
  - https://huggingface.co/datasets/ACERobotics/ACE-Data-0
- Existing-paper updates: none verified. A lastUpdatedDate pass over existing arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found no previously tracked paper with a new revision in the 2026-07-24 → 2026-07-31 window.
- Unresolved code-status items:
  - https://hucebot.github.io/hmp-project/ — official project page says code will be released soon; no method repository surfaced.
  - https://ace-data-engine.github.io/ACE-Data-0/ — dataset/project release verified, but no separate method code repository was found or expected from the page.
- Inspected but excluded: AgentHOI (2607.22241, HOI video generation with code but not 3D HOI motion/control, matching prior StreamHOI exclusion policy), Real-Time Human-Centric World Modeling for Upper-Body Human-Object Interaction (2607.23517, upper-body video/world generation rather than 3D motion/control and no code/project release), Hand-Object Interaction in the Age of Large Foundation Models (2607.28394, survey), Speech2Grasp (2607.26567, speech-conditioned grasp detection for humanoid HRI rather than WBC/HOI generation), Design and Human Evaluation of Tactile Withdrawal Reflexes (2607.22249, robot-arm reflex study rather than humanoid whole-body control), Pose-Aware Modeling for Tactile Gloves (2607.22964, sensor modeling), HiFi-UMI (2607.25895, generic robot-free manipulation data), DexDirect (2607.27784, dexterous demo collection without humanoid whole-body focus), Transformer Transformer (2607.25798, broad robot co-design), SymmGrid (2607.26985, generic manipulation on-robot learning), When Does Legacy Data Start to Help? (2607.25593, cross-configuration wheeled-humanoid data reuse but no whole-body-control or HOI focus), and broad VLA/manipulation, navigation, HRI, computer-vision, medical, geospatial, and foundation-model papers matched only by generic keywords.
- Notion escalations: not run in this repo-only update.

### 2026-07-24 — 5 new, 0 updated
- Window: 2026-07-17 → 2026-07-24.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, and cs.GR filtered by submittedDate; arXiv API lastUpdatedDate pass over known chunk arXiv IDs; arXiv abstract/HTML pages; project pages; GitHub search results; GitHub `ls-remote`; GitHub tree/content checks for implementation files.
- Query focus: humanoid whole-body control, general motion tracking, humanoid VLA post-training, retail humanoid deployment, miniature humanoid tele-loco-manipulation, embodied foundation models, recovery from human demonstrations, biped navigation, bimanual object interaction, and HOI generation.
- New entries by source chunk:
  - `03_wbc_tracking.md` — 2 entries: What Matters in Humanoid General Motion Tracking? (2607.19903), Extreme-RGMT (2607.20110).
  - `05_foundation.md` — 2 entries: RynnBrain 1.1 (2607.17977), Closing the Lab-to-Store Gap (2607.20345).
  - `06_retarget_teleop.md` — 1 entry: Towards Miniature Humanoid Tele-Loco-Manipulation (2607.20399).
- Verified official code repos:
  - https://github.com/hucebot/yahmp
  - https://github.com/alibaba-damo-academy/RynnBrain
  - https://github.com/alibaba-damo-academy/RynnScale
- Existing-paper updates: none verified. A lastUpdatedDate pass over existing arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found only v1 records already added in the 2026-07-22 run, with no new revisions or code-status changes.
- Unresolved code-status items:
  - https://zeonsunlightyu.github.io/Extreme-RGMT.github.io/ — project page is reachable, but the surfaced GitHub repository is website/media only.
  - https://arxiv.org/abs/2607.20345 — no project page or code repository found for DEED / Closing the Lab-to-Store Gap.
  - https://arxiv.org/abs/2607.20399 — no project page or code repository found for the miniature humanoid tele-loco-manipulation stack.
  - https://github.com/EgoRecovery/EgoRecovery — linked from the arXiv HTML for EgoRecovery, but returned 404 during inspection.
- Inspected but excluded: EgoRecovery (2607.19745, recovery from egocentric human demonstrations but no humanoid or whole-body-control specificity found, and linked repo returned 404), ZONDA (2607.21025, biped object navigation but not humanoid WBC/loco-manipulation), URF (2607.20912, generic contact-aware manipulation), BiCompoDiff (2607.21341, bimanual manipulation without humanoid/HOI-motion-generation focus), AXIS (2607.21588, broad manipulation data engine), Emergent Compositional Skills in MoE VLAs (2607.20771, generic VLA), StreamHOI (2607.20174, HOI video generation rather than 3D motion/control), Agentic Real2Sim (2607.19190, broad real2sim world modeling), Koopman DCM (2607.18760, biped balancing primitive rather than whole-body humanoid list fit), NICO sim-to-real and gesture-imitation papers (2607.18210, 2607.18197), Motion Primitive Discovery in NICO (2607.18737), and broad navigation, manipulation, driving, UAV, medical, remote-sensing, and foundation-model papers matched only by generic keywords.
- Notion escalations: not run in this repo-only update.

### 2026-07-22 — 9 new, 0 updated
- Window: 2026-07-15 → 2026-07-22.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, and cs.GR filtered by submittedDate; arXiv API lastUpdatedDate pass for existing-paper revisions; arXiv abstract/HTML pages; project pages; GitHub search results; GitHub `ls-remote` and GitHub contents checks for implementation files.
- Query focus: humanoid whole-body control, humanoid behavior foundation models, humanoid VLA loco-manipulation, humanoid navigation with MPC/RL, humanoid teleoperation/retargeting, reconfigurable dexterous humanoid hardware, terrain-traversal datasets, and multi-view HOI synthesis.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: HarmoHOI (2607.17097).
  - `03_wbc_tracking.md` — 2 entries: Semantic Audio-driven Understanding for Dynamic Humanoid Whole Body Control (2607.14182), RAVEN (2607.15701).
  - `04_loco_manip.md` — 2 entries: Handroid (2607.16187), FARO (2607.18362).
  - `05_foundation.md` — 2 entries: Scaling Behavior Foundation Model for Humanoid Robots (2607.15163), Closing the Loop in Humanoid VLA (2607.18016).
  - `06_retarget_teleop.md` — 1 entry: From Sign Language Generation to Humanoid Execution (2607.17769).
  - `07_data_bench_s2r.md` — 1 entry: EgoHTR (2607.13472).
- Verified official code repos:
  - https://github.com/Lab-RoCoCo-Sapienza/semantic-WBC
- Existing-paper updates: none verified. A lastUpdatedDate pass over existing arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found no previously tracked paper with a new revision in the 2026-07-15 → 2026-07-22 window.
- Unresolved code-status items:
  - https://egohtr.github.io — project page has placeholder Dataset and Code buttons marked coming soon, so EgoHTR is `⏳ Code Coming Soon`.
  - https://droliven.github.io/HarmoHOI_project/ — project page links https://github.com/Droliven/HarmoHOI_project, but that repository is website-only and says models/dataset are coming soon.
  - https://handroid.org/ — project page exposes CAD/BOM links, but no method code repository was reachable.
  - https://github.com/Atarilab/faro.io — reachable official FARO webpage repository, not a method implementation.
  - https://arxiv.org/abs/2607.15163 — no project page or code repository found for Scaling Behavior Foundation Model.
  - https://arxiv.org/abs/2607.18016 — no project page or code repository found for POT-VLA / Closing the Loop in Humanoid VLA.
  - https://arxiv.org/abs/2607.15701 — no project page or code repository found for RAVEN.
  - https://arxiv.org/abs/2607.17769 — no project page or code repository found for the sign-language-to-humanoid retargeting system.
- Inspected but excluded: Let the Body Follow (2607.16095, whole-body teleoperation on a TIAGo mobile manipulator rather than humanoid WBC), Human4K (2607.13646, whole-body human reconstruction dataset without robot-control or HOI-generation focus), EgoExoMoCap (2607.15868, general HMD mocap rather than humanoid retarget/control), Reverse to Advance (2607.13455, generic teleoperation-cost reduction for manipulation), Open-AoE (2607.14183, broad egocentric manipulation dataset/toolchain without humanoid specificity), AHEAD (2607.15172, generic hand-driven teleoperation), MIDAS Hand (2607.14487), VTAP Gripper (2607.15448), Optimization of sim-to-real transfer in NICO (2607.18210, semi-humanoid tabletop grasping calibration rather than whole-body control), Imitation of Arm Gestures by NICO (2607.18197), Motion Primitive Discovery in a Humanoid Robot (2607.18737, phase recognition/HRI rather than control), Agentic Real2Sim (2607.19190, broad real2sim world modeling), World Translation (2607.18154, broad sim-to-real dynamics transfer), Safe Execution of RL Policies via Acc-CBF-QP (2607.14488, general safety filter), Human-object Centric Video Personalization (2607.18217, video personalization), HOI detection / activity-recognition papers such as 2607.13881 and 2607.14350, broad VLA manipulation/driving/UAV papers, and medical/remote-sensing/foundation-model papers matched only by generic keywords.
- Notion escalations: not run in this repo-only update.

### 2026-07-03 — 14 new, 0 updated
- Window: 2026-06-27 → 2026-07-03.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, cs.GR filtered by submittedDate; arXiv API listings filtered by lastUpdatedDate for existing-paper revisions; arXiv abstract metadata and comments; project pages; GitHub repository search; GitHub `ls-remote` and GitHub tree checks for implementation files.
- Query focus: humanoid whole-body control, free-form keypoint tracking, reactive humanoid BFMs, humanoid loco-manipulation, human-video transfer, humanoid VLA data conversion, whole-body retargeting, heavy-payload teleoperation, humanoid dexterous datasets, sim-to-real actuator interfaces, HOI contact generation, and physics-based character imitation.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: JointHOI (2607.01768).
  - `03_wbc_tracking.md` — 4 entries: AnyBody (2606.29209), ReactiveBFM (2606.30362), FastDSAC (2606.31691), Reinforcement Learning-Based Control for an Inline Skating Humanoid Robot (2606.31807).
  - `04_loco_manip.md` — 2 entries: Human2Any (2606.28813), VLK (2606.30645).
  - `05_foundation.md` — 1 entry: Human-as-Humanoid (2606.32009).
  - `06_retarget_teleop.md` — 1 entry: HEFT (2607.02332).
  - `07_data_bench_s2r.md` — 3 entries: Labimus (2606.31037), RoboTacDex (2606.31836), Actuator Reality Shaping (2607.02205).
  - `08_loco_anim.md` — 2 entries: GPC (2606.29148), ComplexMimic (2607.02034).
- Verified official code repos:
  - https://github.com/luge66/FastDSAC
- Existing-paper updates: none verified. A lastUpdatedDate pass over existing arXiv IDs in cs.RO/cs.CV/cs.LG/cs.GR found no previously tracked paper with a new revision in the 2026-06-27 → 2026-07-03 window.
- Unresolved code-status items:
  - https://xiao-chen.tech/reactivebfm/ — project page links https://github.com/zjwzcx/ReactiveBFM, but the repository only contained a README/TODO at inspection time, so status is `⏳ Code Coming Soon`.
  - https://vision-language-kinematics.github.io/ — project page says code coming soon; only the website repository was visible.
  - https://zgc-embodyai.github.io/Human-as-Humanoid — linked GitHub repository contains website/media assets only, so status remains `🌐 Project Page`.
  - https://github.com/LuPan23/ComplexMimic — repository reachable, but only README/LICENSE were present at inspection time, so status remains `🌐 Project Page`.
  - https://human2any.github.io/ — project page still contains placeholder GitHub/dataset URLs.
  - https://heft.axell.top/ — project page found, but no code repository surfaced.
  - https://labimus.github.io/ — project page found, but no dataset/code release link surfaced.
  - https://arxiv.org/abs/2606.29209 — no project or code repository found for AnyBody.
  - https://arxiv.org/abs/2606.31807 — result video found, but no code repository found for the inline-skating humanoid controller.
  - https://arxiv.org/abs/2606.31836 — paper says the RoboTacDex dataset will be open-sourced soon, but no dataset URL was available.
  - https://arxiv.org/abs/2607.01768 — no project or code repository found for JointHOI.
  - https://arxiv.org/abs/2606.29148 — no project or code repository found for GPC.
  - https://arxiv.org/abs/2607.02205 — no project or code repository found for Actuator Reality Shaping.
- Inspected but excluded: CoGS (2606.28820, human-object scene reconstruction rather than HOI generation/control), WARP (2606.29940, whole-body mobile-manipulation retargeting but not humanoid), X-Morph (2606.30290, cross-morphology transfer primarily to non-humanoid legged robots), KYON (2606.30243, quadruped/wheel-legged platform rather than humanoid), ViDiHand (2606.30308, hand-motion reconstruction code promised but no robot-action or HOI-generation target), EPIC-Contact (2606.30598, hand-object pose estimation/perception), From Grasps to Dexterity (2606.30749, dexterous tool-use pretraining but not humanoid/HOI generation), VT-WAM (2607.02503), H-Tac (2607.01067), UniTacVLA (2606.31723), TAP-VLA (2606.29089), FurnitureVLA (2607.01212), and other broad tactile/VLA/mobile-manipulation/navigation/aerial/medical/remote-sensing/world-model papers matched only by generic manipulation or embodied-AI terms.
- Notion escalations: not run in this manual repo-only update.

### 2026-06-27 — 20 new, 1 updated
- Window: 2026-06-20 → 2026-06-27.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, cs.GR filtered by submittedDate; arXiv abstract pages for external project links; project pages; GitHub repository search; GitHub `git/trees/HEAD` checks for implementation files; Hugging Face dataset/model landing pages linked from project pages.
- Query focus: humanoid whole-body control, humanoid loco-manipulation, controller-aware humanoid motion generation, humanoid VLA locomotion, HOI generation, dexterous hand-object retargeting, robot-free humanoid demonstration collection, humanoid perception datasets, physics-based motion tracking.
- New entries by source chunk:
  - `02_hoi_motion.md` — 2 entries: IMAGIN-4D (2606.23675), Policy-as-Data (2606.22806).
  - `03_wbc_tracking.md` — 5 entries: TEXEDO (2606.22998), LP-NavOA (2606.23249), RGB (2606.25123), Asynchronous Upper-body Tracking (2606.25706), PressMimic (2606.26741).
  - `04_loco_manip.md` — 6 entries: OpenHLM (2606.22174), CoorDex (2606.23680), OmniContact (2606.26201), TaskNPoint (2606.26215), A System for Fast, Resilient, and Adaptable Loco-Manipulation Behaviors on Humanoid Robots (2606.26425), Humanoid-DART (2606.26855).
  - `05_foundation.md` — 1 entry: WOLF-VLA (2606.25591).
  - `06_retarget_teleop.md` — 3 entries: Wh0 (2606.22136), DexTeleop-0 (2606.23431), HumanoidUMI (2606.27239).
  - `07_data_bench_s2r.md` — 1 entry: Humanoid-OmniOcc (2606.22971).
  - `08_loco_anim.md` — 2 entries: BFMTrack (2606.25056), ICMPG (2606.26981).
- Verified official code repos:
  - https://github.com/JianuoCao/TEXEDO
  - https://github.com/Skevinci/CoorDex
  - https://github.com/chenyt31/Wh0
- Existing-paper updates:
  - TopoRetarget (2606.16272) — arXiv revised to `v2` on 2026-06-22; project page still surfaced only the paper/project assets, so code status remains `🌐 Project Page`.
- Unresolved code-status items:
  - https://imagin4d.github.io — project page says code/models will be released, but no repository was available at inspection time.
  - https://openhlm-project.github.io/ — dataset and checkpoint links are live, but the Code button was still a placeholder (`#`) and GitHub search did not surface a method repo.
  - https://d-robotics-ai-lab.github.io/humanoid-omniocc — project page says code/data coming soon.
  - https://toporetarget2026.github.io/TopoRetarget/ — still project-page only after the v2 arXiv revision.
  - https://arxiv.org/abs/2606.22806 — no project or code repository found for Policy-as-Data.
  - https://arxiv.org/abs/2606.23249 — no project or code repository found for LP-NavOA.
  - https://arxiv.org/abs/2606.25123 — no project or code repository found for RGB.
  - https://arxiv.org/abs/2606.25706 — no project or code repository found for asynchronous upper-body tracking.
  - https://arxiv.org/abs/2606.26741 — no project or code repository found for PressMimic.
  - https://arxiv.org/abs/2606.26201 — no project, dataset, or code repository found for OmniContact.
  - https://arxiv.org/abs/2606.26215 — no project or code repository found for TaskNPoint.
  - https://arxiv.org/abs/2606.26425 — dissertation links a video playlist, but no code repository was found.
  - https://arxiv.org/abs/2606.26855 — no project or code repository found for Humanoid-DART.
  - https://arxiv.org/abs/2606.25591 — WOLF-VLA promises open dataset/model/benchmark release, but no project or repository was found.
  - https://arxiv.org/abs/2606.23431 — no project or code repository found for DexTeleop-0.
  - https://arxiv.org/abs/2606.27239 — no project or code repository found for HumanoidUMI.
  - https://arxiv.org/abs/2606.25056 — no project or code repository found for BFMTrack.
  - https://arxiv.org/abs/2606.26981 — no project or code repository found for ICMPG.
- Inspected but excluded: Scalable Behavior Cloning / ABC (2606.27375, broad manipulation stack without humanoid WBC/HOI focus), VibeAct (2606.27344, dexterous tactile manipulation but not humanoid or HOI generation), FT-WBC (2606.24466, legged manipulator fault tolerance rather than humanoid WBC), HoloAgent-0 (2606.23565, broad agent framework with only loose humanoid-control coupling), LIBERO-Safety (2606.23686, broad VLA safety benchmark), LaST-HD (2606.23685, generic hand-to-robot reasoning outside humanoid/HOI generation scope), AutoDex (2606.23689, dexterous grasp data collection), APR Pianist (2606.23848, dexterous piano-playing hand control), Social Structure HHI (2606.24255, human-human interaction rather than human-object/humanoid control), MANGO (2606.24815, VLA testing/oracle generation), DynaMOMA (2606.25295, mobile manipulation without humanoid focus), Supervise What Survives (2606.24448, broad VLA adaptation from generated robot videos), ABC/WatchAct/SSI-Policy/Play2Perfect and other generic manipulation, medical, remote-sensing, traffic, and world-model papers matched only by generic terms.
- Notion escalations: not run in this manual repo-only update.

### 2026-06-18 — 12 new, 0 updated
- Window: 2026-06-11 → 2026-06-18.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, cs.GR filtered by submittedDate; arXiv HTML/abstract pages for project links; project pages; GitHub `ls-remote` and GitHub tree checks for implementation files; targeted web search for missing project/code pages.
- Query focus: humanoid whole-body control, humanoid locomotion robustness, loco-manipulation, humanoid VLA/motion generation, HOI motion generation, hand-object retargeting, teleoperation/data collection, egocentric humanoid benchmarks, physics-based robot gesture generation.
- New entries by source chunk:
  - `02_hoi_motion.md` — 2 entries: MOCHI (2606.18243), DragMesh-2 (2606.15133).
  - `03_wbc_tracking.md` — 3 entries: ADAPT (2606.16542), VENOM (2606.16696), Whole-Body Impedance MPC (2606.14617).
  - `04_loco_manip.md` — 1 entries: ROVE (2606.17011).
  - `05_foundation.md` — 1 entries: MotionVLA (2606.15142).
  - `06_retarget_teleop.md` — 3 entries: Universal Manipulation Exoskeleton (2606.14218), TopoRetarget (2606.16272), EgoInfinity (2606.17385).
  - `07_data_bench_s2r.md` — 1 entries: HumanoidArena (2606.17833).
  - `08_loco_anim.md` — 1 entries: WaveSync (2606.16600).
- Verified official code repos:
  - https://github.com/AIGeeksGroup/DragMesh-2
  - https://github.com/AIGeeksGroup/MotionVLA
  - https://github.com/pairs-lab/WaveSync
- Existing-paper updates: none verified. No existing arXiv IDs in the current window had a new post-2026-06-12 revision or confirmed new code release that changed repository status.
- Unresolved code-status items:
  - https://jiyewise.github.io/projects/MOCHI/ — project page links https://github.com/jiyewise/MOCHI, but the repo contained only README/assets at inspection time, so status is `🌐 Project Page`.
  - https://xpeng-robotics.github.io/rove — project page and arXiv link found, but no code repository found.
  - https://blyu413.github.io/adapt-locomotion/ — project page found, but no method code repository found.
  - https://humanoidarena.github.io — project page repository is website/media assets only, so status is `🌐 Project Page`.
  - https://toporetarget2026.github.io/TopoRetarget/ — project page found; only web-page repository surfaced, so status is `🌐 Project Page`.
  - https://huggingface.co/spaces/Rice-RobotPI-Lab/EgoInfinity — arXiv-linked Space returned unauthorized in unauthenticated check; no separate code repo verified.
  - https://ume-exo.github.io/ — project page found, but no method code repository found.
  - https://arxiv.org/abs/2606.16696 — no project or code repository found for VENOM.
  - https://arxiv.org/abs/2606.14617 — no project or code repository found for Whole-Body Impedance MPC.
- Inspected but excluded: ORCA (2606.14561, dexterous-hand platform rather than HOI generation or humanoid WBC), Mana (2606.13677, articulated-tool dexterous manipulation but not humanoid whole-body), GeoHAT (2606.13394, mobile-base manipulation without humanoid focus), SimWeaver (2606.15338, deformable manipulation VLA outside humanoid/HOI scope), SAPS (2606.15568, generic VLA steering), V2P-Manip (2606.16436, dexterous manipulation from video without whole-body humanoid focus), MimicIK (2606.15148, useful IK/teleop primitive but no project/code and weaker fit), HATS (2606.16491, multi-arm data collection outside humanoid WBC), EBench (2606.18239, mobile manipulation benchmark), Qwen-RobotManip (2606.17846, broad manipulation foundation model), GeneralVLA-2 (2606.17480, broad VLA planning), GASE/MagicSim/AnnotateAnything (2606.17520/2606.17511/2606.17446, general simulation infrastructure), and broad medical/remote-sensing/world-model/security papers matched only by generic terms.
- Notion escalations: not run in this manual repo-only update.

### 2026-06-12 — 34 new, 1 updated
- Window: 2026-05-07 → 2026-06-12.
- Sources searched: arXiv API listings for cs.RO, cs.CV, cs.LG, cs.GR filtered by submittedDate; project pages from arXiv comments; GitHub repository HEAD/tree checks; targeted web search for missing code links.
- Query focus: humanoid, whole-body control, loco-manipulation, humanoid-object interaction, motion tracking/imitation, fall recovery, retargeting, teleoperation, egocentric humanoid control, humanoid VLA, WAM, sim-to-real.
- New entries by source chunk:
  - `03_wbc_tracking.md` — 12 entries: Stubborn (2606.12814), RoboNaldo (2606.11092), PTDL (2606.08922), EgoPriMo (2606.08495), Mind Your Steps (2606.08253), Predictive Style Matching (2606.07083), LIMMT (2606.06953), LadderMan (2606.05873), M3imic (2606.04829), Bionic Style Transfer (2606.03536), MIND (2605.26006), SCRIPT (2605.22894).
  - `04_loco_manip.md` — 11 entries: WT-UMI (2606.13232), GenHOI (2606.12995), Critic Architecture Matters (2606.11891), VAIC (2606.09286), OASIS (2606.08548), SIMPLE (2606.08278), MotionDisco (2606.06139), HANDOFF (2606.06493), MPC-RL (2606.05687), GRAIL (2606.05160), SplitAdapter (2606.03297).
  - `05_foundation.md` — 5 entries: OMG (2606.10340), MotionWAM (2606.09215), Ego-Pi (2606.08107), Perceptive Behavior Foundation Model (2606.08059), Humanoid-GPT (2606.03985).
  - `06_retarget_teleop.md` — 6 entries: humanoid self-model (2606.13222), HOWTransfer (2606.10743), X-OP (2606.07934), RealDexUMI (2606.06033), Human2Humanoid (2606.03476), ReActor (2605.06593).
- Verified official code repos:
  - https://github.com/Tsinghua-MARS-Lab/OMG
  - https://github.com/GalaxyGeneralRobotics/Humanoid-GPT
  - https://github.com/Renforce-Dynamics/MultiModalWBC
  - https://github.com/TeleHuman/OASIS
  - https://github.com/physical-superintelligence-lab/SIMPLE
  - https://github.com/lzyang2000/HANDOFF
  - https://github.com/junhengl/mpc-rl
  - https://github.com/NVlabs/GRAIL
- Existing-paper updates:
  - RoboNaldo (2606.11092) — arXiv revised from `v1` to `v3` on 2026-06-11; project page still points to a GitHub repo URL that returns `Repository not found`, so code status remains `🌐 Project Page`.
- Unresolved code-status items:
  - https://wt-umi.github.io/WTUMI/ — project page says code coming soon.
  - https://aislab-sustech.github.io/Stubborn/ — project page says code coming soon.
  - https://huangtc233.github.io/human2humanoid_website/ — project page says code coming soon.
  - https://huangtc233.github.io/bionic-style-transfer/ — project page says code coming soon.
  - https://binlee26.github.io/MIND_page/ — project page says code coming soon.
  - https://ladderman-robot.github.io — GitHub repo reachable but only README/assets at inspection time, so not marked code.
  - https://opendrivelab.com/RoboNaldo — project page links GitHub, but the repo returned "Repository not found" at inspection time.
- Inspected but excluded: broad tabletop/mobile/autonomous-driving VLA papers from 2026-06-08 to 2026-06-11 (DAM-VLA, TacCoRL, InDex, World Pilot, APT, CHORUS, muVLA, DuoBench, ERVLA, PHASER, OpenEAI-Platform, TTT-VLA, etc.) unless explicitly humanoid / whole-body / egocentric-humanoid / loco-manipulation relevant.
- Notion escalations: not run in this manual repo-only update.

### 2026-05-07 — 3 new, 0 updated
- Window: 2026-04-30 → 2026-05-07.
- Sources searched: arXiv listings (cs.RO, cs.CV, cs.GR), Google web search, project pages.
- Queries: "humanoid whole-body control 2026", "arxiv 2605 humanoid robot motion tracking", "human motion generation diffusion 2026", "arxiv humanoid retargeting teleoperation 2026", plus existing query bank.
- New entries (added to chunks 04 and 05):
  - MolmoAct 2 (2605.02881) — AI2/UW; 🧩 Partial Code; Foundation.
  - SigLoMa (2605.03846) — Tsinghua; 🌐 Project Page; quadrupedal Loco-Manipulation.
  - BifrostUMI (2605.03452) — affiliations unverified; ❌ No Code; humanoid Loco-Manipulation.
- Existing-paper updates: none verified (no v2/v3 revisions or new code releases observed for the 455 prior entries).
- Unresolved code-status items:
  - https://arxiv.org/abs/2605.03846 — SigLoMa "Code" link is a placeholder ("#"); recheck next week.
  - https://arxiv.org/abs/2605.03452 — BifrostUMI has no project page or repo yet.
- Notion escalations (tier-1 affiliation): MolmoAct 2, SigLoMa.
- Inspected but excluded: 2605.03363 (Reactive Dexterous Grasping, MIT — tabletop arm+hand, out of humanoid-WBC scope), 2605.02742 (Adaptive Interpolation-Synthesis, SIGGRAPH 2026 — production keyframe tooling, affiliations unverified, weak fit), 2605.02600 (CoRAL — generic tabletop manipulation), 2605.02347 (ShapeGrasp — visuo-haptic grasping). InterPhys (2605.01036) already in CSV.

### 2026-11-27 — 18 new, 0 updated
- Window: 2026-11-20T00:00Z → 2026-11-27T23:59Z.
- Sources searched: pulled `origin/main`; queried arXiv's submitted-date API across cs.RO, cs.CV, cs.LG, and cs.GR; screened titles and abstracts for HOI generation, humanoid tracking/control, loco-manipulation, and foundation-policy work; deduplicated against `papers.csv` and all `research_chunks/*.md`; inspected arXiv-linked pages and official GitHub remotes/readmes.
- Counts: 2,718 category records returned (481 cs.RO, 1,168 cs.CV, 1,033 cs.LG, 36 cs.GR), yielding 2,366 cross-list-unique records; 18 new in-scope records added; 0 existing records received a verified revision or code-status change.
- New entries by source chunk:
  - `02_hoi_motion.md` — 1 entry: FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation (2611.34884).
  - `03_wbc_tracking.md` — 5 entries: Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain (2611.34569), DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking (2611.32944), BARE: Body-Aware Reflexive Evasion for Humanoid Robots (2611.32642), Trust What Repeats: Capped World-Model Policy Gradients for Humanoid Motion Tracking (2611.27648), S-BFM: A Behavioral Foundation Model for Humanoid Control from Sparse Spatiotemporal Goals (2611.27552).
  - `04_loco_manip.md` — 8 entries: Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid (2611.33828), EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances (2611.32260), Ada-BFM: Adapting Behavior Foundation Models for Humanoid Scene Interaction (2611.31863), CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors (2611.30449), PushMimic: Learning Adaptive Humanoid Box Pushing via Dynamic Motion Augmentation and Reference Distillation (2611.30077), CarlHOI: Counterfactual Predictive Imagination for Generalizable Multi-Humanoid Object Interaction under Constrained Environments (2611.29749), Latent Jacobian Steer: Eliciting Contact-Rich Out-of-Distribution Behaviors from Pretrained Humanoid Controllers (2611.27338), BeyondEgo: Learning to Act Beyond Egocentric Perception via Humanoid Ego-Exo Foresight (2611.27047).
  - `05_foundation.md` — 3 entries: DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models (2611.32665), ζ₀: A Framework for World Action Models with Joint Scene and Body Foresight in Humanoid Control (2611.29277), Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control (2611.29897).
  - `07_data_bench_s2r.md` — 1 entry: Arcadian: Open-Source Humanoid Ecosystem for Accessible and Customizable Research and Education (2611.29868).
- Verified code repos: https://github.com/chenyizhi123/Zeta0 (official Apache-2.0 release with training, deployment, SDK, real-G1 data and hardware assets); https://github.com/AIGeeksGroup/MotionMamba2.0 (official release with source, models, and data); https://github.com/kscalelabs/kbot (official Arcadian software repository supporting the documented open hardware ecosystem).
- Unresolved code-status URLs: https://github.com/zyjOrz/FineDex and https://github.com/EgoLoAF/EgoLoAF-Official are official placeholders marked coming soon; https://fly-pigTH.github.io/wave_rider/, https://ada-bfm.github.io/, https://han-li-jun.github.io/CHAMP/index.html, https://silvery107.github.io/pushmimic/, https://carlhoi.github.io/, and https://latent-jacobian-steer.github.io/ expose project material but no verified method implementation. The retained paper-only entries expose no verified official code URL.
- Inspected but excluded: human-motion-only generation/editing, hand-only reconstruction/manipulation, generic arm/mobile-manipulation VLAs, quadruped systems, and generic world-model papers without a direct HOI or humanoid whole-body contribution.