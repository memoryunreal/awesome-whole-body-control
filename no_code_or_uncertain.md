# Papers with No Code or Uncertain Status

Papers where official code could not be verified (358 entries). Status is one of: ❌ No Code Found · ⏳ Code Coming Soon · ❓ Uncertain.

## Human-Object Interaction Motion Generation (33)

- ⏳ 🤖 🧍 **[FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation](https://arxiv.org/abs/2611.34884)** `arXiv 2026.11` `HOI-Motion-Gen`
  Yujia Zeng et al..
  Generates full-body, finger-specific HOI motions and uses them as priors for contact-strategy discovery in a physics digital twin.
  Links: [Project](https://finedex.github.io/) · [Code](https://github.com/zyjOrz/FineDex) · [Paper](https://arxiv.org/abs/2611.34884)

- ⏳ 🤖 🧍 **[HIGenNTO: Scalable Humanoid Interaction Generation via Noise-Space Trajectory Optimization](https://arxiv.org/abs/2609.22611)** `arXiv 2026.09` `Unitree G1 / humanoid interaction scenes` `HOI-Motion-Gen`
  Lalit Jayanti et al..
  Optimizes the initial noise of a pretrained text-conditioned motion model under contact, collision, support, and scene constraints to synthesize executable humanoid-scene interaction references.
  Links: [Project](https://higennto.github.io/) · [Paper](https://arxiv.org/abs/2609.22611)

- ⏳ **[HarmoHOI: Harmonizing Appearance and 3D Motion for Multi-view Hand-Object Interaction Synthesis](https://arxiv.org/abs/2607.17097)** `arXiv 2026.07` `hand-object interaction synthesis` `HOI-Motion-Gen`
  Lingwei Dang et al..
  Joint diffusion framework synthesizes synchronized multi-view HOI videos together with globally aligned 3D point tracks.
  Links: [Project](https://droliven.github.io/HarmoHOI_project/) · [Paper](https://arxiv.org/abs/2607.17097)

- ⏳ **[IMAGIN-4D: Image-Guided Controllable Interaction Generation](https://arxiv.org/abs/2606.23675)** `arXiv 2026.06` `HOI-Motion-Gen`
  Sai Kumar Dwivedi et al..
  Diffusion-based HOI generator uses a reference image to specify body pose, object pose, contacts, and spatial layout for a target interaction frame.
  Links: [Project](https://imagin4d.github.io) · [Paper](https://arxiv.org/abs/2606.23675)

- ⏳ 🧍 🧱 **[LYRIC: Language-Driven Physics-Based Character Control for Contact-Rich Whole-Body Object Interaction](https://arxiv.org/abs/2609.19688)** `arXiv 2026.09` `simulated humanoid characters` `HOI-Motion-Gen`
  Zeyu Han et al..
  Uses a flow-matching planner and action generator to turn free-form language plus sparse object goals into closed-loop contact-rich whole-body object interactions.
  Links: [Project](https://neu-vi.github.io/LYRIC/) · [Paper](https://arxiv.org/abs/2609.19688)

- ⏳ **[MAMHOI: Factorizing Scene-Aware Human-Object Interaction through Affordances](https://arxiv.org/abs/2610.12416)** `arXiv 2026.10` `scene-aware human-object interaction generation` `HOI-Motion-Gen`
  Mingyuan Lei et al..
  Factorizes scene-aware HOI generation through an affordance interface: first predict feasible interaction locations and modes, then synthesize affordance-conditioned HOI motion.
  Links: [Project](https://leimingyuan.github.io/MAMHOI-project-page/) · [Code](https://github.com/LeiMingyuan/MAMHOI) · [Paper](https://arxiv.org/abs/2610.12416)

- ⏳ **[PAMI: Part Anchored Motion for Text to Human-Object Interaction Generation](https://arxiv.org/abs/2609.38466)** `arXiv 2026.09` `human-object interaction generation` `HOI-Motion-Gen`
  Chuqiao Li et al..
  Represents object motion through body-part anchored votes, then refines text-conditioned HOI sequences with surface-sensing contact cues.
  Links: [Project](https://coral79.github.io/pami/) · [Code](https://github.com/Coral79/PAMI-Code) · [Paper](https://arxiv.org/abs/2609.38466)

- ⏳ 🧍 **[ReCHOIR: Contact-guided Human Object Interaction Retargeting to Diverse Characters](https://arxiv.org/abs/2609.10982)** `SIGGRAPH Asia 2026 / arXiv 2026.09` `humanoid character interaction retargeting` `HOI-Motion-Gen`
  Chaelin Kim et al..
  Retargets human-object interaction sequences to humanoid characters with different skeletons while preserving object motion, contact cues, and interaction semantics.
  Links: [Project](https://cherry-leki.github.io/projects/ReCHOIR/) · [Paper](https://arxiv.org/abs/2609.10982)

- ❌ **[AnchorHOI: Zero-shot Generation of 4D HOI via Anchor-based Prior Distillation](https://arxiv.org/abs/2512.14095)** `AAAI 2026` `HOI-Motion-Gen`
  (see paper).
  Anchor NeRFs + anchor keypoints distill image and video diffusion priors for 4D HOI.
  Links: [Paper](https://arxiv.org/abs/2512.14095)

- ❌ **[CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations](https://arxiv.org/abs/2611.25166)** `arXiv 2026.11` `HOI-Motion-Gen`
  Zhiwen Qiu et al..
  Generates coordinated full-body human and object trajectories using explicit hand-part interaction relations and task feedback.
  Links: [Paper](https://arxiv.org/abs/2611.25166)

- ❌ **[EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation](https://arxiv.org/abs/2612.15791)** `arXiv 2026.12` `HOI-Motion-Gen`
  Bikram Boote et al..
  Jointly generates egocentric interaction video and 3D bimanual hand trajectories using reconstructed-scene depth and semantics.
  Links: [Paper](https://arxiv.org/abs/2612.15791) · [Dataset](EgoStage-Bench)

- ❌ 🧍 🧱 **[From Digital Human Interactions to Physics-Based Humanoid Skills: Physics-Grounded Post-Training of Interaction Generators](https://arxiv.org/abs/2610.10322)** `arXiv 2026.10` `simulated humanoid interaction skills` `HOI-Motion-Gen`
  Kerui Chen et al..
  Couples a digital interaction generator with a humanoid tracking policy, then post-trains the generator from rollout-derived executability and interaction-fidelity preferences.
  Links: [Paper](https://arxiv.org/abs/2610.10322)

- ❌ 🧍 🧱 **[From Solo to Ensemble: A Hierarchical Framework for Composable Multi-Agent Human-Object Interaction](https://arxiv.org/abs/2610.11722)** `arXiv 2026.10` `physics-based human-object interaction agents` `HOI-Motion-Gen`
  Zekai Deng et al..
  Distills single-agent HOI teachers into object-oriented low-level skills, then composes them with a high-level policy for cooperative multi-agent object interaction.
  Links: [Paper](https://arxiv.org/abs/2610.11722)

- ❌ **[InterPrior - Scaling Generative Control for Physics-Based Human-Object Interactions](https://arxiv.org/abs/2602.06035)** `arXiv 2026.02` `HOI`
  Scaling generative control for physics-based HOI.
  Links: [Paper](https://arxiv.org/abs/2602.06035)

- ❌ **[InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation](https://arxiv.org/abs/2612.05040)** `arXiv 2026.12` `HOI-Motion-Gen`
  Yukang Gao et al..
  Introduces a 24-hour, 54-scene HOSI dataset and a hierarchical diffusion generator for scene-scale motion and fine hand--object contact.
  Links: [Paper](https://arxiv.org/abs/2612.05040)

- ❌ **[JointHOI: Jointly Generating Contact Maps Enhances Hand Object Interaction Generation](https://arxiv.org/abs/2607.01768)** `arXiv 2026.07` `dexterous hand-object interaction` `HOI-Motion-Gen`
  Mingyeong Song et al..
  Single-stage text-driven diffusion model jointly generates hand-object motion and temporally evolving contact maps to reduce penetration and floating.
  Links: [Paper](https://arxiv.org/abs/2607.01768)

- ❌ **[PhotoHOI: Synthesizing 3D Hand-Object Interactions from a Single RGB Photograph](https://arxiv.org/abs/2608.01905)** `arXiv 2026.08` `hand-object interaction synthesis` `HOI-Motion-Gen`
  Zhenhao Zhang et al..
  Synthesizes 3D hand-object interaction sequences from one RGB photograph and an open-vocabulary instruction by planning object motion and contact-conditioned hand motion.
  Links: [Paper](https://arxiv.org/abs/2608.01905)

- ❌ 🧱 **[Policy-as-Data: Learning Generalizable HOI Diffusion Models from Simulated Physics](https://arxiv.org/abs/2606.22806)** `arXiv 2026.06` `HOI-Motion-Gen`
  Shujia Li et al..
  Uses task policies trained in physics simulation as a scalable data source for training generalizable HOI diffusion models.
  Links: [Paper](https://arxiv.org/abs/2606.22806)

- ❌ **[ULIFLOW: Unified Latent Human-Object Interaction Flow](https://arxiv.org/abs/2610.24286)** `arXiv 2026.10` `HOI-Motion-Gen`
  Wenqi Cai et al..
  Models body-surface-marker/object relations jointly with human and object dynamics for variable-length text-conditioned 3D HOI synthesis.
  Links: [Paper](https://arxiv.org/abs/2610.24286)

- ❌ **[UniffordInteractor: Reasoning the Unified Affordance for Human and Multi-Object Interaction](https://arxiv.org/abs/2610.39745)** `SIGGRAPH Asia 2026 (TOG)` `HOI-Motion-Gen`
  Chen Su et al..
  Reasons over unified human-object and object-object affordances, then autoregressively generates long-horizon body, hand, and object interactions.
  Links: [Paper](https://arxiv.org/abs/2610.39745)

- ❌ 🧍 🧱 **[UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction](https://arxiv.org/abs/2612.17239)** `arXiv 2026.12` `HOI-Motion-Gen`
  Junyu Zhang et al..
  Learns one shape-conditioned physics policy that repairs noisy HOI references and executes them with object-relative grasp targets.
  Links: [Paper](https://arxiv.org/abs/2612.17239)

- ❌ **[Auto-Regressive Diffusion for Generating 3D HOIs (ARDHOI)](https://arxiv.org/abs/2503.16801)** `AAAI 2025` `HOI-Motion-Gen`
  Zichen Geng, Zeeshan Hayder, Wei Liu, Ajmal Saeed Mian.
  Continuous-token autoregressive diffusion with Mamba context encoder for long HOI sequences.
  Links: [Paper](https://arxiv.org/abs/2503.16801)

- ❌ **[CoopDiff: Anticipating 3D HOIs via Contact-consistent Decoupled Diffusion](https://arxiv.org/abs/2508.07162)** `arXiv 2025.08` `HOI-Motion-Gen`
  (see paper).
  Contact-consistent decoupled diffusion for 3D HOI anticipation.
  Links: [Paper](https://arxiv.org/abs/2508.07162)

- ❌ **[Decoupled Generative Modeling for HOI Synthesis](https://arxiv.org/abs/2512.19049)** `arXiv 2025.12` `HOI-Motion-Gen`
  (see paper).
  Decoupled generative modeling separates body, object, and contact for HOI synthesis.
  Links: [Paper](https://arxiv.org/abs/2512.19049)

- ❌ **[GentleHumanoid - Learning Upper-body Compliance for Contact-rich Human and Object Interaction](https://arxiv.org/abs/2511.04679)** `arXiv 2025.11` `HOI`
  Learns compliant upper-body humanoid behavior for contact-rich interaction.
  Links: [Paper](https://arxiv.org/abs/2511.04679)

- ❌ **[HDMI - Learning Interactive Humanoid Whole-Body Control from Human Videos](https://arxiv.org/abs/2509.16757)** `arXiv 2025.09` `HOI`
  Interactive humanoid whole-body control learned from human videos.
  Links: [Paper](https://arxiv.org/abs/2509.16757)

- ❌ **[HOI-Dyn: Learning Interaction Dynamics for Human-Object Motion Diffusion](https://arxiv.org/abs/2507.01737)** `arXiv 2025.07` `HOI-Motion-Gen`
  Lin Wu, Zhixiang Chen, Jianglin Lan.
  Lightweight transformer dynamics predicts object reaction; residual dynamics loss.
  Links: [Paper](https://arxiv.org/abs/2507.01737)

- ❌ **[InteractAnything: Zero-shot HOI Synthesis via LLM Feedback and Object Affordance Parsing](https://arxiv.org/abs/2505.24315)** `CVPR 2025` `HOI-Motion-Gen`
  Jinlu Zhang, Yixin Chen, Zan Wang, Jie Yang, Yizhou Wang, Siyuan Huang.
  Open-set 3D HOI synthesis using LLM feedback for relations and 2D diffusion for contacts.
  Links: [Paper](https://arxiv.org/abs/2505.24315)

- ❌ **[LatentHOI: On the Generalizable Hand Object Motion Generation with Latent Hand Diffusion](https://openaccess.thecvf.com/content/CVPR2025/papers/Li_LatentHOI_On_the_Generalizable_Hand_Object_Motion_Generation_with_Latent_CVPR_2025_paper.pdf)** `CVPR 2025` `HOI-Motion-Gen`
  Yifei Li, Sammy Christen, Christoph Gebhardt, Jie Song, Otmar Hilliges.
  Decouples temporal motion from fine-grained spatial hand-object via latent diffusion + GraspVAE.
  Links: [Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Li_LatentHOI_On_the_Generalizable_Hand_Object_Motion_Generation_with_Latent_CVPR_2025_paper.pdf)

- ❌ **[Multimodal priors-augmented text-driven 3D HOI generation](https://arxiv.org/abs/2602.10659)** `Science China Information Sciences 2025` `HOI-Motion-Gen`
  (Science China Information Sciences).
  Augments text-driven 3D HOI generation with multimodal priors.
  Links: [Paper](https://arxiv.org/abs/2602.10659)

- ❌ **[OnlineHOI: Towards Online Human-Object Interaction Generation and Perception](https://arxiv.org/abs/2509.12250)** `ACM MM 2025` `HOI-Motion-Gen`
  Yihong Lin, others.
  Mamba-based online HOI generation and perception with memory mechanism.
  Links: [Paper](https://arxiv.org/abs/2509.12250)

- ❌ **[SimGenHOI - Physically Realistic Whole-Body Humanoid-Object Interaction via Generative Modeling and RL](https://arxiv.org/abs/2508.14120)** `arXiv 2025.08` `HOI`
  Generative-modeling + RL for whole-body human-object interaction.
  Links: [Paper](https://arxiv.org/abs/2508.14120)

- ❌ **[HOIAnimator: Generating Text-prompt Human-object Animations using Novel Perceptive Diffusion Models](https://openaccess.thecvf.com/content/CVPR2024/papers/Song_HOIAnimator_Generating_Text-prompt_Human-object_Animations_using_Novel_Perceptive_Diffusion_Models_CVPR_2024_paper.pdf)** `CVPR 2024` `HOI-Motion-Gen`
  Weilin Wan, Yiming Huang, Shutong Wu, Taku Komura, Wenping Wang, Dinesh Jayaraman, Lingjie Liu.
  Dual perceptive diffusion with cross-modality message passing and Interaction Contact Field.
  Links: [Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Song_HOIAnimator_Generating_Text-prompt_Human-object_Animations_using_Novel_Perceptive_Diffusion_Models_CVPR_2024_paper.pdf)


## Object-Aware Human Motion Synthesis (10)

- ❌ 🤖 🧍 **[DeVI: Physics-based Dexterous HOI via Synthetic Video Imitation](https://arxiv.org/abs/2604.20841)** `arXiv 2026.04` `Object-Aware-Motion`
  (see paper).
  Hybrid 3D-human + 2D-object imitation targets train physics-based dexterous HOI policy.
  Links: [Paper](https://arxiv.org/abs/2604.20841)

- ❌ 🤖 🧍 **[HumanX: Toward Agile and Generalizable Humanoid Interaction Skills from Human Videos](https://arxiv.org/abs/2602.02473)** `arXiv 2026.02` `Object-Aware-Motion`
  (see paper).
  XGen synthesizes humanoid HOI data from monocular videos; XMimic learns interaction skills.
  Links: [Paper](https://arxiv.org/abs/2602.02473)

- ❌ **[InterPhys: Physics-aware Human Motion Synthesis in a Dynamic Scene](https://arxiv.org/abs/2605.01036)** `arXiv 2026.05` `Object-Aware-Motion`
  (see paper).
  Two-stage diffusion with differentiable contact-force model for physically consistent HSI.
  Links: [Paper](https://arxiv.org/abs/2605.01036)

- ❌ **[SceMoS: Scene-Aware 3D Human Motion Synthesis with Geometry-Grounded Tokens](https://arxiv.org/abs/2602.20476)** `arXiv 2026.02` `Object-Aware-Motion`
  (see paper).
  Scene-aware motion synthesis via geometry-grounded planning tokens; SOTA on TRUMANS.
  Links: [Paper](https://arxiv.org/abs/2602.20476)

- ❌ **[DiffGrasp: Whole-Body Grasping Synthesis Guided by Object Motion Using a Diffusion Model](https://arxiv.org/abs/2412.20657)** `AAAI 2025` `Object-Aware-Motion`
  Yonghao Zhang, Qiang He, Yanguang Wan, Yinda Zhang, Xiaoming Deng, Cuixia Ma, Hongan Wang.
  Whole-body grasping diffusion conditioned on object motion with contact-aware losses.
  Links: [Paper](https://arxiv.org/abs/2412.20657)

- ❌ **[SceneAdapt: Scene-Aware Adaptation of Human Motion Diffusion](https://arxiv.org/abs/2510.13044)** `arXiv 2025.10` `Object-Aware-Motion`
  (see paper).
  Adapts pretrained motion diffusion to scene-conditioned generation without retraining.
  Links: [Paper](https://arxiv.org/abs/2510.13044)

- ❌ **[UniHM: Universal Human Motion Generation with Object Interactions in Indoor Scenes](https://arxiv.org/abs/2505.12774)** `arXiv 2025.05` `Object-Aware-Motion`
  (see paper).
  Unified motion generation in indoor scenes with object interactions and waypoints.
  Links: [Paper](https://arxiv.org/abs/2505.12774)

- ❌ **[NL2Contact: Natural Language Guided 3D Hand-Object Contact Modeling](https://arxiv.org/abs/2407.12727)** `ECCV 2024` `Object-Aware-Motion`
  Zhongqun Zhang, Hengfei Wang, Ziwei Yu, Yihua Cheng, Angela Yao, Hyung Jin Chang.
  Language-conditioned hand-object contact modeling with stratified generation.
  Links: [Paper](https://arxiv.org/abs/2407.12727)

- ❌ **[Purposer: Putting Human Motion Generation in Context](https://arxiv.org/abs/2404.12942)** `3DV 2024` `Object-Aware-Motion`
  Nicolas Ugrinovic, Thomas Lucas, Fabien Baradel, Philippe Weinzaepfel, Gregory Rogez, Francesc Moreno-Noguer.
  Generates motions in 3D scenes from sparse goals/keyframes/contact cues.
  Links: [Project](https://europe.naverlabs.com/research/publications/purposer-putting-human-motion-generation-in-context/) · [Paper](https://arxiv.org/abs/2404.12942)

- ❌ **[ManipNet: Neural Manipulation Synthesis with a Hand-Object Spatial Representation](https://dl.acm.org/doi/10.1145/3450626.3459830)** `SIGGRAPH 2021 (TOG)` `Object-Aware-Motion`
  He Zhang, Yuting Ye, Takaaki Shiratori, Taku Komura.
  Spatial-representation neural manipulation synthesis for dexterous hand-object motion.
  Links: [Paper](https://dl.acm.org/doi/10.1145/3450626.3459830)


## Whole-Body Motion Tracking and Imitation (127)

- ⏳ 🤖 🧍 **[ADAPT: Agile Diffusion Action Priors for Robust and Steerable Online Text-Driven Humanoid Control](https://arxiv.org/abs/2609.00677)** `arXiv 2026.09` `Unitree G1` `WBC`
  Yan Wu et al..
  Uses a text-conditioned diffusion action prior plus lightweight residual RL to execute robust 50 Hz humanoid whole-body skills under online prompt switching.
  Links: [Project](https://wuyan01.github.io/ADAPT-project/) · [Paper](https://arxiv.org/abs/2609.00677)

- ⏳ 🤖 🧍 **[Bionic Human-Motion Style Transfer for Physically Executable Whole-Body Control of Humanoid Robots](https://arxiv.org/abs/2606.03536)** `arXiv 2026.06` `Unitree G1` `Motion-Imitation`
  Tianchen Huang et al..
  Physics-aware diffusion transfers exemplar human motion style onto executable humanoid whole-body references.
  Links: [Project](https://huangtc233.github.io/bionic-style-transfer/) · [Paper](https://arxiv.org/abs/2606.03536)

- ⏳ 🤖 🧍 **[CAP: Continuously Adaptive Perception-Blind Humanoid Locomotion via Learned Denoising](https://arxiv.org/abs/2609.11553)** `CoRL 2026 / arXiv 2026.09` `Unitree G1` `WBC`
  Hongjin Chen et al..
  Trains a single G1 locomotion policy whose world-model encoder denoises corrupted depth while a proprioceptive pathway keeps control stable when perception degrades.
  Links: [Project](https://hoshi-no-ai.github.io/CAP/) · [Code](https://github.com/Hoshi-No-Ai/CAP) · [Paper](https://arxiv.org/abs/2609.11553)

- ⏳ 🤖 🧍 **[Echo in the Steps: Learning Perceptive Humanoid Parkour with Gated Memory](https://arxiv.org/abs/2609.28960)** `arXiv 2026.09` `humanoid` `WBC`
  Ming-Ju Lee et al..
  Uses saliency-guided gated visual memory and gait alternation regularization to cross sparse footholds and narrow support regions from onboard depth.
  Links: [Project](https://echo-in-the-steps.github.io/) · [Paper](https://arxiv.org/abs/2609.28960)

- ⏳ 🤖 🧍 **[ForgetMimic: Motion Unlearning for Reinforcement Learning Humanoid Control](https://arxiv.org/abs/2609.28378)** `arXiv 2026.09` `Unitree G1 / H2 humanoids` `WBC`
  Xukun Luan et al..
  Selectively degrades target motions in a multi-motion humanoid RL policy while preserving the remaining repertoire.
  Links: [Code](https://github.com/Zili1000/ForgetMimic) · [Paper](https://arxiv.org/abs/2609.28378)

- ⏳ 🤖 🧍 **[GigaBrain-WBC-0.5: A Behavior World Model for Robust Humanoid Whole-Body Tracking with Environment Interaction](https://arxiv.org/abs/2608.18234)** `arXiv 2026.08` `Unitree G1 / Maker L01` `WBC`
  Ziyang Cheng et al..
  Trains a causal behavior world model that predicts actions, proprioceptive futures, and feasible latent behavior commands for environment-aware WBC.
  Links: [Project](https://shepherd1226.github.io/gigabrain-wbc-0.5/) · [Paper](https://arxiv.org/abs/2608.18234)

- ⏳ 🤖 🧍 **[GM-Loco: Terrain-Adaptive Humanoid Locomotion on Granular Media](https://arxiv.org/abs/2609.10286)** `arXiv 2026.09` `humanoid` `WBC`
  Junnosuke Kamohara et al..
  Combines a 3D resistive-force granular contact model with teacher-student RL so humanoid locomotion policies adapt across sand, basalt, and beach terrain.
  Links: [Project](https://humanoid-gm-locomotion.github.io/HUMANOID-GM/) · [Paper](https://arxiv.org/abs/2609.10286)

- ⏳ 🤖 🧍 **[Learning Reusable Hybrid Motion Priors for Humanoid Locomotion from Motion Imitation](https://arxiv.org/abs/2607.24083)** `arXiv 2026.07` `Unitree G1` `WBC`
  Valerio Belli et al..
  Distills a retargeted motion-imitation expert into a frozen residual-vector-quantized hybrid motion prior reused by downstream locomotion policies.
  Links: [Project](https://hucebot.github.io/hmp-project/) · [Paper](https://arxiv.org/abs/2607.24083)

- ⏳ 🤖 🧍 **[ReactiveBFM: Reactive Closed-Loop Motion Planning Towards Universal Humanoid Whole-Body Control](https://arxiv.org/abs/2606.30362)** `arXiv 2026.06` `Unitree G1` `WBC`
  Xiao Chen et al..
  Combines a humanoid behavior foundation model with asynchronous closed-loop replanning so text-conditioned motions can react to tracking errors and moving targets.
  Links: [Project](https://xiao-chen.tech/reactivebfm/) · [Paper](https://arxiv.org/abs/2606.30362)

- ⏳ 🤖 🧍 **[Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain](https://arxiv.org/abs/2611.34569)** `arXiv 2026.11` `MagicBot Z1` `Perceptive-Locomotion`
  Yinglei Zhu et al..
  Trains proprioceptive humanoid policies with an elastic-membrane terrain model for zero-shot balance and jumping on deformable surfaces.
  Links: [Project](https://fly-pigTH.github.io/wave_rider/) · [Paper](https://arxiv.org/abs/2611.34569)

- ⏳ 🤖 🧍 **[Stubborn: A Streamlined and Unified Reinforcement Learning Framework for Robust Motion Tracking and Fall Recovery for Humanoids](https://arxiv.org/abs/2606.12814)** `arXiv 2026.06` `humanoid` `Motion-Imitation`
  Xiao Ren et al..
  Unified RL framework that keeps failed states in training and learns robust motion tracking plus fall recovery in one policy.
  Links: [Project](https://aislab-sustech.github.io/Stubborn/) · [Paper](https://arxiv.org/abs/2606.12814)

- ⏳ 🤖 🧍 **[Tac4Loco: Learning Spatiotemporal Plantar Pressure Representations for Humanoid Locomotion](https://arxiv.org/abs/2608.15766)** `arXiv 2026.08` `humanoid / Unitree G1-class platforms` `WBC`
  Ziyun Liu et al..
  Uses topology-preserving plantar-pressure features as direct post-contact feedback for humanoid locomotion over uncertain support.
  Links: [Paper](https://arxiv.org/abs/2608.15766)

- ⏳ 🤖 🧍 **[TactileStep: Sole Tactile Learning for Regulating Foot-Terrain Interaction in Humanoid Locomotion](https://arxiv.org/abs/2609.28959)** `CoRL 2026 / arXiv 2026.09` `Unitree G1` `WBC`
  Zizhuo Wang et al..
  Aligns simulated sole-pressure signals with real pressure insoles so humanoid policies can regulate touchdown force and stance contact area.
  Links: [Project](https://tactilestep.github.io/) · [Paper](https://arxiv.org/abs/2609.28959)

- ⏳ 🤖 🧍 **[ViBe: Visual Behavior Adaptation for Perceptive Humanoid Whole-Body Control](https://arxiv.org/abs/2609.09918)** `arXiv 2026.09` `humanoid whole-body trackers` `WBC`
  Lokesh Krishna et al..
  Post-trains humanoid motion trackers for visual tasks by grafting pretrained visual features into the tracker through parameter-efficient adapters.
  Links: [Project](https://lok-i.github.io/vibe-control/) · [Code](https://github.com/lok-i/vibe) · [Paper](https://arxiv.org/abs/2609.09918)

- ⏳ 🧍 🧱 **[CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317)** `arXiv 2026.12` `16 unseen simulated humanoids` `Motion-Imitation`
  Gaoxiang Zhao et al..
  Canonicalizes observations, actions, and body descriptions so a morphology-conditioned tracker can transfer to unseen humanoids.
  Links: [Project](https://canonmimic.github.io/) · [Paper](https://arxiv.org/abs/2612.17317)

- ⏳ 🧍 🧱 **[Learning Context-Aware Motion Priors for Humanoid Control](https://arxiv.org/abs/2608.03234)** `arXiv 2026.08` `humanoid control benchmarks` `WBC`
  Yunyang Mo et al..
  Learns context-motion compatibility from high-advantage rollouts and reweights motion-prior supervision for the current humanoid control task.
  Links: [Paper](https://arxiv.org/abs/2608.03234)

- ⏳ 🧍 🧱 **[MIND: Multi-Scale Intent Diffusion for Text-Driven Physics-Based Humanoid Control](https://arxiv.org/abs/2605.26006)** `arXiv 2026.05` `physics-based humanoid` `Motion-Imitation`
  Bin Li et al..
  Multi-scale intent diffusion bridges text semantics and low-level physics-based humanoid control.
  Links: [Project](https://binlee26.github.io/MIND_page/) · [Paper](https://arxiv.org/abs/2605.26006)

- ⏳ 🧍 🧱 **[MixReact: Physics-Based Reactive Humanoid Control from Multimodal Cues via a Discrete-Continuous Mixture of Transformers](https://arxiv.org/abs/2611.26218)** `arXiv 2026.11` `Motion-Imitation`
  Bin Li et al..
  Combines discrete-continuous state prediction with history-aware action control for reactive humanoid behavior from text, audio, and video.
  Links: [Project](https://binlee26.github.io/MixReact_Page/) · [Paper](https://arxiv.org/abs/2611.26218)

- ❌ 🤖 🧍 **[AMBIT: Anticipatory Multimodal Body Recruitment for Bimanual Tracking on a Humanoid](https://arxiv.org/abs/2609.33484)** `arXiv 2026.09` `Unitree R1 / Unitree G1` `WBC`
  Hanlong Li et al..
  Samples diverse pelvis and waist recruitment strategies before arm saturation, then verifies them inside a receding-horizon whole-body IK loop.
  Links: [Paper](https://arxiv.org/abs/2609.33484)

- ❌ 🤖 🧍 **[Banana Kick: Response-Informed Skill Evolution for Humanoid Soccer](https://arxiv.org/abs/2609.27269)** `arXiv 2026.09` `humanoid soccer robot` `WBC`
  Hao E. Zhang et al..
  Evolves an ordinary humanoid kicking prior into a high-spin curved kick by adapting task objectives only when cached rollout responses show learnable progress.
  Links: [Project](https://haozhang-thu.github.io/bananakick/) · [Paper](https://arxiv.org/abs/2609.27269)

- ❌ 🤖 🧍 **[BARE: Body-Aware Reflexive Evasion for Humanoid Robots](https://arxiv.org/abs/2611.32642)** `arXiv 2026.11` `humanoid robot` `Motion-Imitation`
  Zihao Li et al..
  Selects and time-warps retargeted evasive motions using link-level risk, then stabilizes localized whole-body avoidance responses.
  Links: [Paper](https://arxiv.org/abs/2611.32642)

- ❌ 🤖 🧍 **[BRACE: Adapting Whole-Body References for Force and Terrain Aware Humanoid Motion Tracking](https://arxiv.org/abs/2610.07052)** `arXiv 2026.10` `humanoid motion tracking` `Motion-Imitation`
  Sudarshan Harithas et al..
  Adapts whole-body reference motions online so humanoid trackers account for terrain changes and external forces rather than blindly following nominal clips.
  Links: [Paper](https://arxiv.org/abs/2610.07052)

- ❌ 🤖 🧍 **[BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion](https://arxiv.org/abs/2612.16671)** `arXiv 2026.12` `full-size humanoid robot` `Motion-Imitation`
  Yiwen Wang et al..
  Fuses height-reference-invariant LiDAR maps and proprioception to traverse noisy, occluded terrain with one humanoid policy.
  Links: [Paper](https://arxiv.org/abs/2612.16671)

- ❌ 🤖 🧍 **[CLOT: Closed-Loop Global Motion Tracking for Whole-Body Humanoid Teleoperation](https://arxiv.org/abs/2602.15060)** `arXiv 2026.02` `Unitree G1` `WBC-Tracking`
  arXiv 2026.02.
  Closed-loop high-frequency localization feedback for drift-free long-horizon humanoid teleoperation; transformer trained 1.3K GPU-hr.
  Links: [Project](https://arxiv.org/abs/2602.15060) · [Paper](https://arxiv.org/abs/2602.15060)

- ❌ 🤖 🧍 **[Collision-Aware Humanoid Whole-Body Control under Imperfect Tracking Targets](https://arxiv.org/abs/2609.16405)** `Humanoids 2026 submission / arXiv 2026.09` `Digit V3` `WBC`
  Mohitvishnu S. Gadde et al..
  Wraps blind WBC trackers with RECAL, a robot-environment cross-attention layer that trades target tracking against scene and held-object collision avoidance.
  Links: [Paper](https://arxiv.org/abs/2609.16405)

- ❌ 🤖 🧍 **[DAMP: Humanoid Locomotion via Denoised Belief Learning and Adversarial Motion Priors](https://arxiv.org/abs/2610.11505)** `arXiv 2026.10` `humanoid locomotion` `Motion-Imitation`
  Puying Shen et al..
  Learns robust humanoid locomotion without exteroceptive perception by denoising recurrent belief states and shaping behavior with adversarial motion priors.
  Links: [Paper](https://arxiv.org/abs/2610.11505)

- ❌ 🤖 🧍 **[Deep Whole-Body Parkour](https://arxiv.org/abs/2601.07701)** `arXiv 2026.01` `humanoid` `WBC-Tracking`
  arXiv 2026.01.
  Single policy for vault, dive-roll, and other multi-contact dynamic motions on unstructured terrain.
  Links: [Project](https://arxiv.org/abs/2601.07701) · [Paper](https://arxiv.org/abs/2601.07701)

- ❌ 🤖 🧍 **[Driving the Style: Velocity-Conditioned Whole-Body Control from Motion Demonstrations](https://arxiv.org/abs/2611.20888)** `arXiv 2026.11` `Unitree G1` `Motion-Imitation`
  Murad Dawood et al..
  Encodes demonstrated whole-body style in a velocity-commanded policy without requiring a reference trajectory at runtime.
  Links: [Paper](https://arxiv.org/abs/2611.20888)

- ❌ 🤖 🧍 **[DWMP: Leveraging Dual World Models for Humanoid Obstacle Traversal](https://arxiv.org/abs/2609.12347)** `arXiv 2026.09` `Unitree G1` `WBC`
  Rongjun Jin et al..
  Fuses a Koopman proprioceptive dynamics world model with an RSSM visual world model so a G1 can traverse randomized obstacle fields from onboard observations.
  Links: [Paper](https://arxiv.org/abs/2609.12347)

- ❌ 🤖 🧍 **[DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking](https://arxiv.org/abs/2611.32944)** `arXiv 2026.11` `AgiBot A3` `Motion-Imitation`
  Chaoyue Xing et al..
  Predicts contact wrenches and residual forces inside closed-form forward dynamics for differentiable humanoid motion tracking.
  Links: [Paper](https://arxiv.org/abs/2611.32944)

- ❌ 🤖 🧍 **[ECHO-G: Embodied Co-speech Humanoid mOtion Generation](https://arxiv.org/abs/2609.39575)** `arXiv 2026.09` `physical humanoid robot` `Motion-Imitation`
  Yizhao Li et al..
  Generates robot-space full-body co-speech motion from aligned audio and timed transcripts with a speech-grounded diffusion transformer.
  Links: [Paper](https://arxiv.org/abs/2609.39575) · [Dataset](audio-text-robot co-speech dataset announced in paper)

- ❌ 🤖 🧍 **[EgoPriMo: Egocentric Motion Generation for Interactive Humanoid Control](https://arxiv.org/abs/2606.08495)** `arXiv 2026.06` `Unitree humanoid` `Motion-Imitation`
  Haoyang Ge et al..
  Learns an egocentric motion prior that maps human-view observations and intent into adaptive whole-body humanoid behaviors.
  Links: [Paper](https://arxiv.org/abs/2606.08495)

- ❌ 🤖 🧍 **[EmoPose: Vision-Language Model Guided Emotion-Aware Gesture Generation for Humanoid Robots](https://arxiv.org/abs/2609.23414)** `arXiv 2026.09` `Unitree G1` `WBC`
  Daojie Peng et al..
  Routes language, dialogue context, and visual cues through a structured VLM gesture plan that maps onto validated 14-DoF G1 joint trajectories.
  Links: [Paper](https://arxiv.org/abs/2609.23414)

- ❌ 🤖 🧍 **[FootQuery: Future-Touchdown-Guided Retrieval from Depth History for Perceptive Humanoid Locomotion](https://arxiv.org/abs/2609.21447)** `arXiv 2026.09` `Unitree G1` `WBC`
  Tao Dong et al..
  Queries historical depth frames around predicted future touchdowns so a G1 can use terrain that is currently occluded or outside the latest camera view.
  Links: [Paper](https://arxiv.org/abs/2609.21447)

- ❌ 🤖 🧍 **[FORGE: Feasible Online Reduced-Order Reference Generation and Whole-Body Execution for Agile Humanoid Locomotion](https://arxiv.org/abs/2610.37974)** `Humanoids 2026` `Unitree G1` `Motion-Imitation`
  Adrian B. Ghansah et al..
  Trains a reduced-order reference generator and a full-order tracker to produce agile command-conditioned G1 locomotion.
  Links: [Paper](https://arxiv.org/abs/2610.37974)

- ❌ 🤖 🧍 **[HAIC: Humanoid Agile Object Interaction Control via Dynamics-Aware World Model](https://arxiv.org/abs/2602.11758)** `arXiv 2026.02` `humanoid` `WBC-Tracking`
  arXiv 2026.02.
  Dynamics-aware world model for agile humanoid object interaction with whole-body control.
  Links: [Project](https://arxiv.org/abs/2602.11758) · [Paper](https://arxiv.org/abs/2602.11758)

- ❌ 🤖 🧍 **[HumanoidNDM: Closing the Training-Deployment Gap of Motion Tracking via Humanoid Neural Dynamics Model](https://arxiv.org/abs/2610.34126)** `CoRL 2026` `Unitree G1` `Motion-Imitation`
  Chao Chen et al..
  Fine-tunes a humanoid tracker using gradients through a real-world-trained proprioceptive neural dynamics model.
  Links: [Paper](https://arxiv.org/abs/2610.34126)

- ❌ 🤖 🧍 **[HuMBLE: Human Motion-Driven Behavior Learning for Embodied Locomotion](https://arxiv.org/abs/2610.10489)** `arXiv 2026.10` `humanoid locomotion` `Motion-Imitation`
  Mike Zhang et al..
  Distills human-motion-conditioned locomotion into a steerable prior, then fine-tunes it for broader command coverage and robustness.
  Links: [Paper](https://arxiv.org/abs/2610.10489)

- ❌ 🤖 🧍 **[ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking](https://arxiv.org/abs/2611.14985)** `arXiv 2026.11` `humanoid robot` `Motion-Imitation`
  ZhuoChang Cai et al..
  Adapts a tracker reference from observation history so existing humanoid policies can yield safely to physical guidance without force sensors.
  Links: [Paper](https://arxiv.org/abs/2611.14985)

- ❌ 🤖 🧍 **[Iterative Closed-Loop Motion Synthesis for Scaling the Capabilities of Humanoid Control](https://arxiv.org/abs/2602.21599)** `arXiv 2026.02` `humanoid (sim/real)` `WBC-Tracking`
  arXiv 2026.02.
  Closed-loop synthesis pipeline that grows tracker repertoire across martial-arts/dance/combat/sports/gymnastics.
  Links: [Project](https://arxiv.org/abs/2602.21599) · [Paper](https://arxiv.org/abs/2602.21599)

- ❌ 🤖 🧍 **[KungfuAthleteBot: learning high-dynamic humanoid motion from video with unified robust recovery](https://arxiv.org/abs/2610.03388)** `arXiv 2026.10` `Unitree G1 / humanoid athletic motion` `Motion-Imitation`
  Zhongxiang Lei et al..
  Converts high-dynamic martial-arts video into humanoid-executable references with physics-guided correction, robust recovery learning, and rollout-based self-improvement.
  Links: [Paper](https://arxiv.org/abs/2610.03388) · [Dataset](KungfuAthlete dataset announced in paper)

- ❌ 🤖 🧍 **[Learning Asynchronous Upper-body Task-space Trajectory Tracking Policy for Humanoid Robots](https://arxiv.org/abs/2606.25706)** `arXiv 2026.06` `Unitree G1` `WBC`
  Yumeng Liu et al..
  Tracks sparse low-rate upper-body task-space references with cached future trajectories, MPC-completed guidance, and self-guided post-training.
  Links: [Paper](https://arxiv.org/abs/2606.25706)

- ❌ 🤖 🧍 **[Learning Slope-Adaptive Whole-Body Locomotion for Humanoid Robots in Roofing Construction](https://arxiv.org/abs/2609.20558)** `arXiv 2026.09` `Unitree G1` `WBC`
  Songyang Liu et al..
  Grounds retargeted human roofer motions to metric roof geometry and trains G1 policies that preserve support and work-clearance relations across sloped construction tasks.
  Links: [Paper](https://arxiv.org/abs/2609.20558)

- ❌ 🤖 🧍 **[Learning Whole-Body Humanoid Locomotion via Motion Generation and Motion Tracking](https://arxiv.org/abs/2604.17335)** `arXiv 2026.04` `Unitree G1` `WBC-Tracking`
  arXiv 2026.04.
  Couples a frozen motion generator with a finetuned tracker in a closed loop for real-time deployment.
  Links: [Project](https://arxiv.org/abs/2604.17335) · [Paper](https://arxiv.org/abs/2604.17335)

- ❌ 🤖 🧍 **[Locomotion-Grounded Humanoid Soccer: Task-Gated Reinforcement Learning of a Multi-Directional Kicking Library](https://arxiv.org/abs/2609.38852)** `arXiv 2026.09` `Unitree G1` `WBC`
  Abu Hanif Muhammad Syarubany et al..
  Builds a command-conditioned locomotion substrate first, then gates a multi-directional library of retargeted kicking skills on top.
  Links: [Paper](https://arxiv.org/abs/2609.38852)

- ❌ 🤖 🧍 **[LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze](https://arxiv.org/abs/2612.15247)** `arXiv 2026.12` `humanoid robot` `Motion-Imitation`
  Fan Yang et al..
  Trains locomotion, obstacle navigation, and active gaze jointly in one policy with separate stability and navigation horizons.
  Links: [Paper](https://arxiv.org/abs/2612.15247)

- ❌ 🤖 🧍 **[MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions](https://arxiv.org/abs/2612.05191)** `arXiv 2026.12` `Unitree G1` `Motion-Imitation`
  Yuwei Gui et al..
  Coordinates streaming text- or music-conditioned motion generation with continuous whole-body tracking across segment and command boundaries.
  Links: [Paper](https://arxiv.org/abs/2612.05191)

- ❌ 🤖 🧍 **[PAMoR: Parameterized Affective Motion Generation in Real Time for Humanoid Robots](https://arxiv.org/abs/2608.28213)** `arXiv 2026.08` `Unitree G1` `WBC`
  Yan Pan et al..
  Composes action and affect priors in a shared latent space to generate editable valence-arousal-conditioned whole-body G1 motions in real time.
  Links: [Paper](https://arxiv.org/abs/2608.28213)

- ❌ 🤖 🧍 **[PASSAGE: Scaling Scene-Aligned Motion Learning for Perceptive Humanoid Traversal in Cluttered Environments](https://arxiv.org/abs/2609.18732)** `arXiv 2026.09` `humanoid with onboard Jetson AGX Orin` `WBC`
  Yuxuan Ma et al..
  Scales a planner-tracker stack with 100 hours of scene-aligned human motion so a humanoid can step over, squeeze past, and duck under clutter using onboard 3D perception.
  Links: [Paper](https://arxiv.org/abs/2609.18732)

- ❌ 🤖 🧍 **[Passive-Dynamic-Walking-Inspired Dynamics Guidance for Energy-Efficient Humanoid Locomotion](https://arxiv.org/abs/2609.35935)** `arXiv 2026.09` `Unitree G1` `WBC`
  Hyeonjin Choi et al..
  Temporarily shapes RL training with passive-dynamic-walking-inspired tilted-gravity guidance, then removes the guidance for nominal humanoid walking.
  Links: [Paper](https://arxiv.org/abs/2609.35935)

- ❌ 🤖 🧍 **[Perceptive Humanoid Parkour: Chaining Dynamic Human Skills via Motion Matching](https://arxiv.org/abs/2602.15827)** `arXiv 2026.02` `humanoid` `WBC-Tracking`
  arXiv 2026.02.
  Train RL experts per motion, distill to a depth-image multi-skill student via DAgger+RL for vision-based parkour.
  Links: [Project](https://arxiv.org/abs/2602.15827) · [Paper](https://arxiv.org/abs/2602.15827)

- ❌ 🤖 🧍 **[PhysiFlow: Physics-Aware Humanoid Whole-Body VLA via Multi-Brain Latent Flow Matching and Robust Tracking](https://arxiv.org/abs/2603.05410)** `arXiv 2026.03` `Unitree G1` `WBC-Tracking`
  arXiv 2026.03.
  Physics-aware whole-body VLA combining multi-brain latent flow matching with a robust tracker on G1.
  Links: [Project](https://arxiv.org/abs/2603.05410) · [Paper](https://arxiv.org/abs/2603.05410)

- ❌ 🤖 🧍 **[PLAT: Sparse Timed Keyframe Motion Tracking for Humanoid Control via Privileged Latent Transition Learning](https://arxiv.org/abs/2609.25754)** `arXiv 2026.09` `Unitree G1` `WBC`
  Zepeng Wang et al..
  Learns a sparse timed-keyframe tracker by supervising latent transitions from dense expert motion and refining them with residual RL.
  Links: [Paper](https://arxiv.org/abs/2609.25754)

- ❌ 🤖 🧍 **[Playing Soccer Like Humans Do: Learning Versatile and Agile Humanoid Soccer via Latent Motion Priors](https://arxiv.org/abs/2611.06564)** `arXiv 2026.11` `Unitree G1` `Motion-Imitation`
  Haoyu Shao et al..
  Distills a human soccer motion prior into a unified skill-conditioned policy for dribbling, trapping, and kicking.
  Links: [Paper](https://arxiv.org/abs/2611.06564)

- ❌ 🤖 🧍 **[Predictive Style Matching: Natural and Robust Humanoid Locomotion](https://arxiv.org/abs/2606.07083)** `arXiv 2026.06` `humanoid` `Motion-Imitation`
  Simeon Nedelchev et al..
  Predictive style-matching objective improves natural humanoid gait while preserving disturbance recovery.
  Links: [Paper](https://arxiv.org/abs/2606.07083)

- ❌ 🤖 🧍 **[PTDL: Multi-Terrain Fall Recovery via Phase-Terrain Decoupled Learning](https://arxiv.org/abs/2606.08922)** `arXiv 2026.06` `Unitree G1` `Motion-Imitation`
  Xiaoyu Xu et al..
  Phase-terrain decoupled policy recovers from falls on slopes, gravel, and uneven terrain before resuming walking.
  Links: [Paper](https://arxiv.org/abs/2606.08922)

- ❌ 🤖 🧍 **[QTOP: Scaling Humanoid Motion Tracking with Quantile Critics](https://arxiv.org/abs/2611.20791)** `arXiv 2026.11` `Motion-Imitation`
  Markus Peschl et al..
  Uses a distributional advantage estimate conditioned on state-reference pairs to improve large-scale humanoid tracker training.
  Links: [Paper](https://arxiv.org/abs/2611.20791)

- ❌ 🤖 🧍 **[Reactive Humanoid Multi-Contact Using Learned Stability Models](https://arxiv.org/abs/2610.00823)** `arXiv 2026.10` `humanoid hardware` `WBC`
  Stephen McCrory et al..
  Scores reachable hand-contact regions with a learned post-impact CoP model so the humanoid can brace itself during standing and walking pushes.
  Links: [Paper](https://arxiv.org/abs/2610.00823)

- ❌ 🤖 🧍 **[Reflexshield: force-estimated action blending for compliant humanoid control](https://arxiv.org/abs/2612.16264)** `arXiv 2026.12` `humanoid robot` `Motion-Imitation`
  Cunwang Liu et al..
  Adds a learned proprioceptive force-estimation layer that blends a frozen locomotion policy with compliant joint targets.
  Links: [Paper](https://arxiv.org/abs/2612.16264)

- ❌ 🤖 🧍 **[Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints](https://arxiv.org/abs/2611.18003)** `arXiv 2026.11` `Unitree G1 and two other humanoids` `Motion-Imitation`
  Sol Choi et al..
  Standardizes policy actions and observations in a body-aligned virtual-joint space before mapping to robot-native joints.
  Links: [Paper](https://arxiv.org/abs/2611.18003)

- ❌ 🤖 🧍 **[RoboDreamer: Anticipatory Humanoid Locomotion with Predictive State-Space Models](https://arxiv.org/abs/2609.07096)** `arXiv 2026.09` `Unitree G1` `WBC`
  Zhe Li et al..
  Distills clean-observation locomotion teachers into a temporal state-space student that infers masked observations from history and refines actions at inference time.
  Links: [Paper](https://arxiv.org/abs/2609.07096)

- ❌ 🤖 🧍 **[Robust and Generalized Humanoid Motion Tracking](https://arxiv.org/abs/2601.23080)** `arXiv 2026.01` `humanoid` `WBC-Tracking`
  arXiv 2026.01.
  Dynamics-conditioned command aggregation + fall-recovery curriculum tracking even at 1500% noise; breakdance-class motions.
  Links: [Project](https://arxiv.org/abs/2601.23080) · [Paper](https://arxiv.org/abs/2601.23080)

- ❌ 🤖 🧍 **[S-BFM: A Behavioral Foundation Model for Humanoid Control from Sparse Spatiotemporal Goals](https://arxiv.org/abs/2611.27552)** `arXiv 2026.11` `Unitree G1 and AgiBot A3` `Motion-Imitation`
  Kun Yang et al..
  Generates natural whole-body transitions from target posture, world pose, and arrival time without a dense reference trajectory.
  Links: [Paper](https://arxiv.org/abs/2611.27552)

- ❌ 🤖 🧍 **[Sample, Simulate, Select: Physics-in-the-Loop Text-to-Motion for Humanoids Without Training](https://arxiv.org/abs/2609.26420)** `arXiv 2026.09` `Unitree G1` `WBC`
  Raphael Memmesheimer et al..
  Samples text-to-motion candidates, retargets them to G1, simulates them with a pretrained SONIC tracker, and selects the most executable motion without new training.
  Links: [Paper](https://arxiv.org/abs/2609.26420)

- ❌ 🤖 🧍 **[StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking](https://arxiv.org/abs/2608.02385)** `arXiv 2026.08` `Unitree G1` `WBC`
  Weihao Wu et al..
  Blends tracking and recovery experts with a proprioceptive gate so a humanoid can recover from low-height fall states and resume reference tracking.
  Links: [Paper](https://arxiv.org/abs/2608.02385)

- ❌ 🤖 🧍 **[STEP: Spatiotemporal Training with Explicit Prediction for Perceptive Humanoid Locomotion](https://arxiv.org/abs/2611.08097)** `arXiv 2026.11` `Noetix E1` `Perceptive-Locomotion`
  Youhao Lyu et al..
  Learns a compact depth-proprioceptive control state with masked cross-modal and action-conditioned predictive objectives.
  Links: [Paper](https://arxiv.org/abs/2611.08097)

- ❌ 🤖 🧍 **[Terrain-Indexed Motion Priors and Geometric Support for Extreme Humanoid Parkour](https://arxiv.org/abs/2611.08056)** `arXiv 2026.11` `Noetix E1` `Motion-Imitation`
  Chenghao Sun et al..
  Progressively imitates human traversal, then relaxes its motion prior to adapt hand-knee contacts to terrain geometry.
  Links: [Paper](https://arxiv.org/abs/2611.08056)

- ❌ 🤖 🧍 **[Throwing a Tight Spiral American Football by a Humanoid Robot](https://arxiv.org/abs/2608.16642)** `arXiv 2026.08` `Unitree G1 + Dex3-1 gripper` `WBC`
  Zaid Mahboob et al..
  Coordinates lower-body stabilization, upper-body throw tracking, and MPC follow-through to produce spin-stabilized football throws on a G1.
  Links: [Paper](https://arxiv.org/abs/2608.16642)

- ❌ 🤖 🧍 **[UniPoint: Unified Point-Level Sensor Fusion for Humanoid Locomotion Across Challenging Terrains](https://arxiv.org/abs/2609.23666)** `RA-L submission / arXiv 2026.09` `DR02 humanoid` `WBC`
  Sicen Li et al..
  Early-fuses 360-degree LiDAR and dual depth-camera point tokens with proprioception to drive a single humanoid locomotion policy across heterogeneous terrain.
  Links: [Paper](https://arxiv.org/abs/2609.23666)

- ❌ 🤖 🧍 **[Whole-Body Humanoid Control via Stochastic Motion Tokenization](https://arxiv.org/abs/2610.36452)** `Humanoids 2026` `Unitree G1` `Motion-Imitation`
  Michael Drolet et al..
  Learns stochastic discrete motion tokens that condition a whole-body tracker from behavior labels or text commands.
  Links: [Paper](https://arxiv.org/abs/2610.36452)

- ❌ 🤖 🧍 **[World-Model-Augmented Visual Locomotion for Humanoids on Foothold-Constrained Terrain](https://arxiv.org/abs/2609.02542)** `arXiv 2026.09` `Unitree G1` `WBC`
  Yuxi Liu et al..
  Trains a recurrent world model with a PPO depth-conditioned locomotion policy so a G1 can anticipate gaps, stepping stones, and narrow stairs from onboard perception.
  Links: [Paper](https://arxiv.org/abs/2609.02542)

- ❌ 🧍 🧱 **[ALERT: Extending Humanoid Motion Trackers with a General and Lightweight Human Avoidance Pipeline](https://arxiv.org/abs/2611.22258)** `arXiv 2026.11` `Motion-Imitation`
  Zhaoyang Li et al..
  Adds a lightweight human-aware avoidance layer to whole-body motion trackers without retraining the base tracker.
  Links: [Paper](https://arxiv.org/abs/2611.22258)

- ❌ 🧍 🧱 **[AnyBody: Free-Form Whole-Body Humanoid Control from Arbitrary Keypoint Guidance](https://arxiv.org/abs/2606.29209)** `arXiv 2026.06` `humanoid` `WBC`
  Shuning Li et al..
  Trains a single latent whole-body controller that can follow arbitrary subsets of body keypoints for tracking, teleoperation, locomotion, and reaching.
  Links: [Paper](https://arxiv.org/abs/2606.29209)

- ❌ 🧍 🧱 **[EMoG: Emotion-Modulated Gait Generation for Expressive Humanoid Locomotion](https://arxiv.org/abs/2609.14432)** `arXiv 2026.09` `humanoid` `WBC`
  Yi Lu et al..
  Generates command-consistent humanoid gait trajectories from continuous emotion/style codes and tracks them with a unified RL locomotion policy.
  Links: [Paper](https://arxiv.org/abs/2609.14432)

- ❌ 🧍 🧱 **[Flow-Matched Motion Priors: Online Optimal-Transport Rewards for Imitation Learning](https://arxiv.org/abs/2609.15631)** `arXiv 2026.09` `Unitree G1` `Motion-Imitation`
  Yilin Zou et al..
  Learns scalar imitation rewards from flow-matched optimal-transport paths between current rollouts and expert motion histories, improving G1 walking stability over AMP-style rewards.
  Links: [Paper](https://arxiv.org/abs/2609.15631)

- ❌ 🧍 🧱 **[GenTrack: Physical Alignment for Robot-Native Motion Generation and Zero-Shot Humanoid Tracking](https://arxiv.org/abs/2608.01410)** `arXiv 2026.08` `Unitree G1` `WBC`
  Zeyu Ling et al..
  Alternates text-to-motion generator alignment with tracker training so generated references become more robot-executable for zero-shot humanoid tracking.
  Links: [Paper](https://arxiv.org/abs/2608.01410)

- ❌ **[Heracles - Bridging Precise Tracking and Generative Synthesis for General Humanoid Control](https://arxiv.org/abs/2603.27756)** `arXiv 2026.03` `WBC-Tracking`
  Combines precise motion tracking with generative motion synthesis for general humanoid whole-body control.
  Links: [Paper](https://arxiv.org/abs/2603.27756)

- ❌ 🧍 🧱 **[Humanoid Locomotion with a Fly-Inspired Recurrent Controller](https://arxiv.org/abs/2609.27001)** `arXiv 2026.09` `simulated Unitree G1` `WBC`
  Isabel Guan et al..
  Couples 3,609 recurrent neural states to a simulated G1 and analyzes which state pathways actually support deployed locomotion behavior.
  Links: [Paper](https://arxiv.org/abs/2609.27001)

- ❌ 🧍 🧱 **[Humanoid Mobility via Attention-based Contacts](https://arxiv.org/abs/2610.31608)** `arXiv 2026.10` `humanoid robot` `Motion-Imitation`
  Junzhe He et al..
  Uses a self-supervised attention contact planner and contact-conditioned tracker to combine motion priors with adaptive locomotion.
  Links: [Paper](https://arxiv.org/abs/2610.31608)

- ❌ 🧍 🧱 **[LP-NavOA: Integrated Local Navigation and Obstacle Avoidance for Humanoid Robots under Limited Perception](https://arxiv.org/abs/2606.23249)** `arXiv 2026.06` `Unitree G1` `WBC`
  Yukun Luo et al..
  Distills a recurrent local planner on top of a raycast-conditioned humanoid locomotion policy for obstacle avoidance under short-range sensing.
  Links: [Paper](https://arxiv.org/abs/2606.23249)

- ❌ 🧍 🧱 **[Model-Informed Safe Reinforcement Learning for Bipedal Locomotion via Step-to-Step Prediction](https://arxiv.org/abs/2609.34486)** `arXiv 2026.09` `Digit humanoid in MuJoCo` `WBC`
  Victor Paredes et al..
  Uses an ALIP step-to-step safety certificate as both a training signal and runtime swing-foot action filter for humanoid locomotion.
  Links: [Paper](https://arxiv.org/abs/2609.34486)

- ❌ **[Now You See That - Learning End-to-End Humanoid Locomotion from Raw Pixels](https://arxiv.org/abs/2602.06382)** `arXiv 2026.02` `Locomotion`
  End-to-end humanoid locomotion from raw pixels.
  Links: [Paper](https://arxiv.org/abs/2602.06382)

- ❌ 🧍 🧱 **[PERA: Plug-in Experts for Robotic Actions in Continual Whole-Body Control](https://arxiv.org/abs/2611.16188)** `arXiv 2026.11` `Unitree G1` `Motion-Imitation`
  Shangchao Hu et al..
  Adds small routed experts to a frozen mixture-of-experts tracker to learn new whole-body skills without erasing base motions.
  Links: [Paper](https://arxiv.org/abs/2611.16188)

- ❌ 🧍 🧱 **[PFM-HR: Pose Flow Matching for Humanoid Robots](https://arxiv.org/abs/2608.03227)** `arXiv 2026.08` `humanoid tracking benchmarks` `WBC`
  Yukang Gao et al..
  Trains a reusable flow-matching pose prior from unordered pose data and uses a Pose Geometry Score to reward structured pose transitions during tracking.
  Links: [Paper](https://arxiv.org/abs/2608.03227)

- ❌ 🧍 🧱 **[PressMimic: Pressure-Guided Motion Capture and Control for Humanoid Robot Imitation](https://arxiv.org/abs/2606.26741)** `arXiv 2026.06` `humanoid` `Motion-Imitation`
  Yi Lu et al..
  Uses pressure as a shared physical-grounding signal for RGB-pressure human motion capture and pressure-supervised humanoid imitation policies.
  Links: [Paper](https://arxiv.org/abs/2606.26741)

- ❌ 🧍 🧱 **[Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies](https://arxiv.org/abs/2612.13867)** `arXiv 2026.12` `Unitree G1 in MuJoCo` `Motion-Imitation`
  William Thibault et al..
  Distills reference-free specialist trick policies into a proprioceptive generalist for chained skateboard maneuvers.
  Links: [Paper](https://arxiv.org/abs/2612.13867)

- ❌ 🧍 🧱 **[RAVEN: Reinforcement-Adaptive Visibility-Graph Planning for Robust Humanoid Navigation with Collision-Free MPC](https://arxiv.org/abs/2607.15701)** `arXiv 2026.07` `humanoid` `WBC`
  Ruochen Hou et al..
  Hierarchical planner uses RL to adapt visibility-graph geometry while a constrained MPC tracks collision-free humanoid navigation trajectories.
  Links: [Paper](https://arxiv.org/abs/2607.15701)

- ❌ 🧍 🧱 **[ReLoco: Unified Humanoid Locomotion and Fall Recovery via Behavior-Conditioned Motion Priors](https://arxiv.org/abs/2611.23916)** `arXiv 2026.11` `Motion-Imitation`
  Lequn Fu et al..
  Conditions adversarial motion priors on behavior to combine commanded locomotion and recovery from ground contact in one policy.
  Links: [Paper](https://arxiv.org/abs/2611.23916)

- ❌ 🧍 🧱 **[ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids](https://arxiv.org/abs/2609.15988)** `arXiv 2026.09` `humanoid` `WBC`
  Gechen Qu et al..
  Decouples task performance and safety by training a residual policy that corrects unsafe nominal humanoid-control actions before they cause instability or falls.
  Links: [Paper](https://arxiv.org/abs/2609.15988)

- ❌ 🧍 🧱 **[RGB: RL Guided Whole-Body MPPI for Humanoid Control](https://arxiv.org/abs/2606.25123)** `arXiv 2026.06` `Unitree G1` `WBC`
  Yunsoo Seo et al..
  Uses a pretrained RL policy as a dynamically feasible sampling prior for high-rate MPPI whole-body control on a 29-DoF G1 model.
  Links: [Paper](https://arxiv.org/abs/2606.25123)

- ❌ 🧍 🧱 **[SemPhys: Semantic-Physical Co-Learning for Humanoid Motion Generation via Differentiable World Models](https://arxiv.org/abs/2611.24074)** `arXiv 2026.11` `Motion-Imitation`
  Zejian Kang et al..
  Trains language-conditioned humanoid motion generation from semantic feedback on physically executed simulated trajectories.
  Links: [Paper](https://arxiv.org/abs/2611.24074)

- ❌ 🧍 🧱 **[STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards](https://arxiv.org/abs/2611.08857)** `arXiv 2026.11` `Unitree G1 and Booster T1` `Perceptive-Locomotion`
  Nico Bohlinger et al..
  Replaces unobservable base-velocity rewards with commanded acceleration tracking to learn humanoid walking from onboard IMU signals.
  Links: [Paper](https://arxiv.org/abs/2611.08857)

- ❌ 🧍 🧱 **[Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control](https://arxiv.org/abs/2612.05318)** `arXiv 2026.12` `Unitree G1` `Motion-Imitation`
  Han Yu et al..
  Stabilizes differentiable world-model training with capped long-horizon gradients, derivative-aligned critics, and error-aware rollouts.
  Links: [Paper](https://arxiv.org/abs/2612.05318)

- ❌ 🧍 🧱 **[Test-Time Motion Steering for Perceptive Humanoid Fall Recovery](https://arxiv.org/abs/2610.30061)** `arXiv 2026.10` `humanoid robot` `Motion-Imitation`
  Yifan Xu et al..
  Steers a perceptive recovery motion prior at inference time toward scene- and task-specific stand-up trajectories.
  Links: [Paper](https://arxiv.org/abs/2610.30061)

- ❌ 🧍 🧱 **[TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback](https://arxiv.org/abs/2612.16392)** `arXiv 2026.12` `humanoid robot` `Motion-Imitation`
  Tianyu Xiong et al..
  Refines video-derived joint references by backpropagating closed-loop tracking dynamics while preserving the estimated root trajectory.
  Links: [Paper](https://arxiv.org/abs/2612.16392)

- ❌ 🧍 🧱 **[Trust What Repeats: Capped World-Model Policy Gradients for Humanoid Motion Tracking](https://arxiv.org/abs/2611.27648)** `arXiv 2026.11` `Unitree G1` `Motion-Imitation`
  Xuzhe Dang et al..
  Caps unreliable high-norm imagined gradients and prioritizes verified world-model rollout starts for fast motion-tracker training.
  Links: [Paper](https://arxiv.org/abs/2611.27648)

- ❌ 🧍 🧱 **[VENOM: Versatile Embodied Network for Omni-bodied Motion Tracking](https://arxiv.org/abs/2606.16696)** `arXiv 2026.06` `multiple simulated humanoids` `Motion-Imitation`
  Siddharth Padmanabhan et al..
  Trains a GPT-style full-body motion tracker across multiple humanoid embodiments without splitting upper- and lower-body control.
  Links: [Paper](https://arxiv.org/abs/2606.16696)

- ❌ 🧍 🧱 **[Whole-Body Impedance Model Predictive Control for Safe Physical Human-Robot Interaction on Floating-Base Platforms](https://arxiv.org/abs/2606.14617)** `arXiv 2026.06` `floating-base humanoid / legged platform` `WBC`
  Yongyan Cao.
  Extends impedance MPC to floating-base robots by combining centroidal MPC, priority-driven WBC, and receding-horizon impedance allocation.
  Links: [Paper](https://arxiv.org/abs/2606.14617)

- ❌ 🧍 🧱 **[XMimic and XSoma: Learning Humanoid Motion Tracking and Locomotion in Under a Minute](https://arxiv.org/abs/2611.20452)** `arXiv 2026.11` `Motion-Imitation`
  Nico Bohlinger et al..
  Uses analytic gradients through a learned robot world model to train tracking and terrain locomotion policies in under a minute.
  Links: [Paper](https://arxiv.org/abs/2611.20452)

- ❌ 🤖 🧍 **[Coordinated Humanoid Locomotion with Symmetry Equivariant RL Policy (Symmetry-Aware)](https://arxiv.org/abs/2508.01247)** `arXiv 2025` `Unitree G1` `Locomotion`
  Buqing Nie, Yangqing Fu, Jingtian Ji, Yanjie Ze, Xuxin Cheng, Yue Gao.
  Strict symmetry-equivariant actor and symmetry-invariant critic improve velocity tracking up to 40% on G1.
  Links: [Paper](https://arxiv.org/abs/2508.01247)

- ❌ 🤖 🧍 **[From Experts to a Generalist: Toward General Whole-Body Control for Humanoid Robots](https://arxiv.org/abs/2506.12779)** `arXiv 2025.06` `humanoid` `WBC-Tracking`
  arXiv 2025.06.
  Distills multiple skill-specific experts into a single generalist whole-body controller.
  Links: [Project](https://arxiv.org/abs/2506.12779) · [Paper](https://arxiv.org/abs/2506.12779)

- ❌ 🤖 🧍 **[From Language to Locomotion: Retargeting-free Humanoid Control via Motion Latent Guidance](https://arxiv.org/abs/2510.14952)** `arXiv 2025.10` `humanoid` `WBC-Tracking`
  arXiv 2025.10.
  Skips explicit retargeting by guiding humanoid policy with a learned motion latent from language.
  Links: [Project](https://arxiv.org/abs/2510.14952) · [Paper](https://arxiv.org/abs/2510.14952)

- ❌ 🤖 🧍 **[Learning Sim-to-Real Humanoid Locomotion in 15 Minutes (FastSAC / FastTD3)](https://arxiv.org/abs/2512.01996)** `arXiv 2025.12` `Unitree G1` `WBC-Tracking`
  Younggyo Seo et al..
  FastSAC/FastTD3 train humanoid locomotion and motion-tracking policies in 15 min on a single RTX 4090.
  Links: [Project](https://arxiv.org/abs/2512.01996) · [Paper](https://arxiv.org/abs/2512.01996)

- ❌ 🤖 🧍 **[RL from Physical Feedback: Aligning Large Motion Models with Humanoid Control](https://arxiv.org/abs/2506.12769)** `arXiv 2025.06` `Unitree G1` `Motion-Imitation`
  arXiv 2025.06.
  Uses physics-based reward feedback to align large motion models with humanoid hardware capabilities.
  Links: [Project](https://arxiv.org/abs/2506.12769) · [Paper](https://arxiv.org/abs/2506.12769)

- ❌ 🤖 🧍 **[RobotDancing: Residual-Action RL Enables Robust Long-Horizon Humanoid Motion Tracking](https://arxiv.org/abs/2509.20717)** `arXiv 2025.09` `Unitree G1` `WBC-Tracking`
  Yunshen Chen et al..
  One-stage residual-action RL pipeline tracking multi-minute high-energy dance on G1 zero-shot.
  Links: [Project](https://arxiv.org/html/2509.20717) · [Paper](https://arxiv.org/abs/2509.20717)

- ❌ 🤖 🧍 **[Towards Adaptable Humanoid Control via Adaptive Motion Tracking](https://arxiv.org/abs/2510.14454)** `arXiv 2025.10` `humanoid` `WBC-Tracking`
  arXiv 2025.10.
  Adaptive motion tracking for humanoid control across novel conditions.
  Links: [Project](https://arxiv.org/abs/2510.14454) · [Paper](https://arxiv.org/abs/2510.14454)

- ❌ 🤖 🧍 **[ULC: A Unified and Fine-Grained Controller for Humanoid Loco-Manipulation](https://arxiv.org/abs/2507.06905)** `arXiv 2025.07` `humanoid` `WBC-Tracking`
  arXiv 2025.07.
  Single policy with fine-grained command space for combined locomotion and manipulation.
  Links: [Project](https://arxiv.org/abs/2507.06905) · [Code](❌) · [Paper](https://arxiv.org/abs/2507.06905)

- ❌ 🤖 🧍 **[Unleashing Humanoid Reaching Potential via Real-world-Ready Skill Space](https://arxiv.org/abs/2505.10918)** `arXiv 2025.05` `humanoid` `WBC-Tracking`
  arXiv 2025.05.
  Builds a real-world-ready skill space for humanoid reaching with whole-body coordination.
  Links: [Project](https://arxiv.org/abs/2505.10918) · [Code](❌) · [Paper](https://arxiv.org/abs/2505.10918)

- ❌ 🤖 🧍 **[Visual Imitation Enables Contextual Humanoid Control (VIEW)](https://arxiv.org/abs/2505.03729)** `arXiv 2025.05` `humanoid` `Motion-Imitation`
  arXiv 2025.05.
  Visual imitation framework providing contextual humanoid control from videos.
  Links: [Project](https://arxiv.org/abs/2505.03729) · [Code](https://github.com/HybridRobotics/VideoMimic) · [Paper](https://arxiv.org/abs/2505.03729)

- ❌ **[Booster Gym - An End-to-End RL Framework for Humanoid Robot Locomotion](https://arxiv.org/abs/2506.15132)** `arXiv 2025.06` `Locomotion`
  End-to-end RL framework for humanoid locomotion.
  Links: [Paper](https://arxiv.org/abs/2506.15132)

- ❌ **[DPL - Depth-only Perceptive Humanoid Locomotion via Realistic Depth Synthesis and Cross-Attention Terrain Reconstruction](https://arxiv.org/abs/2510.07152)** `arXiv 2025.10` `Locomotion`
  Depth-only perceptive humanoid locomotion.
  Links: [Paper](https://arxiv.org/abs/2510.07152)

- ❌ **[GBC - Generalized Behavior-Cloning Framework for Whole-Body Humanoid Imitation](https://arxiv.org/abs/2508.09960)** `arXiv 2025.08` `WBC-Tracking`
  Generalized behavior cloning for whole-body humanoid imitation.
  Links: [Paper](https://arxiv.org/abs/2508.09960)

- ❌ **[HiFAR - Multi-Stage Curriculum Learning for High-Dynamics Humanoid Fall Recovery](https://arxiv.org/abs/2502.20061)** `arXiv 2025.02` `WBC-Tracking`
  Multi-stage curriculum for high-dynamic humanoid fall recovery.
  Links: [Paper](https://arxiv.org/abs/2502.20061)

- ❌ **[Humanoid Whole-Body Locomotion on Narrow Terrain via Dynamic Balance and Reinforcement Learning](https://arxiv.org/abs/2502.17219)** `arXiv 2025.02` `Locomotion`
  Whole-body locomotion on narrow terrain via dynamic balance.
  Links: [Paper](https://arxiv.org/abs/2502.17219)

- ❌ **[It Takes Two - Learning Interactive Whole-Body Control Between Humanoid Robots](https://arxiv.org/abs/2510.10206)** `arXiv 2025.10` `WBC-Tracking`
  Interactive whole-body control between two humanoid robots.
  Links: [Paper](https://arxiv.org/abs/2510.10206)

- ❌ **[KungfuBot 2 - Learning Versatile Motion Skills for Humanoid Whole-Body Control](https://arxiv.org/abs/2509.16638)** `arXiv 2025.09` `WBC-Tracking`
  Versatile motion skills for humanoid whole-body control.
  Links: [Paper](https://arxiv.org/abs/2509.16638)

- ❌ **[Learning Perceptive Humanoid Locomotion over Challenging Terrain](https://arxiv.org/abs/2503.00692)** `arXiv 2025.03` `Locomotion`
  Perceptive humanoid locomotion on challenging terrain.
  Links: [Paper](https://arxiv.org/abs/2503.00692)

- ❌ **[Natural Humanoid Robot Locomotion with Generative Motion Prior](https://arxiv.org/abs/2503.09015)** `arXiv 2025.03` `Locomotion`
  Natural humanoid locomotion with generative motion prior.
  Links: [Paper](https://arxiv.org/abs/2503.09015)

- ❌ **[SignBot - Learning Human-to-Humanoid Sign Language Interaction](https://arxiv.org/abs/2505.24266)** `arXiv 2025.05` `WBC-Tracking`
  Sign language interaction from human to humanoid.
  Links: [Paper](https://arxiv.org/abs/2505.24266)

- ❌ **[SoftMimic - Learning Compliant Whole-body Control from Examples](https://arxiv.org/abs/2510.17792)** `arXiv 2025.10` `WBC-Tracking`
  Learns compliant whole-body humanoid control from example motions.
  Links: [Paper](https://arxiv.org/abs/2510.17792)

- ❌ **[StyleLoco - Generative Adversarial Distillation for Natural Humanoid Robot Locomotion](https://arxiv.org/abs/2503.15082)** `arXiv 2025.03` `Locomotion`
  GAN distillation for natural humanoid locomotion.
  Links: [Paper](https://arxiv.org/abs/2503.15082)

- ❌ **[Thor: Towards Human-Inspired Whole-Body Reactions for Intense Contact-Rich Environments](https://arxiv.org/abs/2510.26280)** `arXiv 2025.10` `WBC-Tracking`
  Human-level whole-body reactions for contact-rich environments.
  Links: [Paper](https://arxiv.org/abs/2510.26280)

- ❌ 🤖 🧍 **[VMP: Versatile Motion Priors for Robustly Tracking Motion on Physical Characters](https://la.disneyresearch.com/wp-content/uploads/VMP_paper.pdf)** `SCA 2024 (Computer Graphics Forum)` `simulated character + bipedal robot` `Motion-Imitation`
  Agon Serifi et al. (Disney Research).
  Two-stage VAE+policy framework that produces a versatile motion prior transferable to a real bipedal robot.
  Links: [Project](https://la.disneyresearch.com/publication/vmp-versatile-motion-priors-for-robustly-tracking-motion-on-physical-characters/) · [Paper](https://la.disneyresearch.com/wp-content/uploads/VMP_paper.pdf)

- ❌ **[EMOTION - Expressive Motion Sequence Generation for Humanoid Robots with In-Context Learning](https://arxiv.org/abs/2410.23234)** `arXiv 2024.10` `WBC-Tracking`
  In-context expressive motion generation for humanoids.
  Links: [Paper](https://arxiv.org/abs/2410.23234)

- ❌ **[Human-Humanoid Robots Cross-Embodiment Behavior-Skill Transfer Using Decomposed Adversarial Learning from Demonstration](https://arxiv.org/abs/2412.15166)** `arXiv 2024.12` `WBC-Tracking`
  Cross-embodiment skill transfer via decomposed adversarial imitation.
  Links: [Paper](https://arxiv.org/abs/2412.15166)

- ❌ 🤖 🧍 **[Robust Feedback Motion Policy Design Using Reinforcement Learning on a 3D Digit Bipedal Robot](https://arxiv.org/abs/2103.15309)** `IROS 2021` `Digit (Agility Robotics)` `Locomotion`
  Guillermo A. Castillo, Bowen Weng, Wei Zhang, Ayonga Hereid.
  First learning-based locomotion policy zero-shot transferred to Digit hardware.
  Links: [Paper](https://arxiv.org/abs/2103.15309)

- ❌ 🤖 **[Sim-to-Real Learning of All Common Bipedal Gaits via Periodic Reward Composition (Cassie)](https://arxiv.org/abs/2011.01387)** `ICRA 2021` `Cassie` `Locomotion`
  Jonah Siekmann, Yesh Godse, Alan Fern, Jonathan Hurst.
  Periodic reward composition learns walking, running, hopping and skipping gaits transferred to Cassie.
  Links: [Paper](https://arxiv.org/abs/2011.01387)


## Whole-Body Control and Loco-Manipulation (70)

- ⏳ 🤖 🧍 **[DexWeave: Learning Dexterous Humanoid Loco-Manipulation from Human Demonstrations](https://arxiv.org/abs/2609.34724)** `arXiv 2026.09` `Unitree G1 + Inspire dexterous hands` `Loco-Manipulation`
  Naichuan Sun et al..
  Couples interaction-consistent body/hand retargeting with an anatomy-aware Transformer policy for real G1 dexterous whole-body tasks.
  Links: [Project](https://dexweave.github.io) · [Code](https://github.com/WU-CVGL/DexWeave) · [Paper](https://arxiv.org/abs/2609.34724)

- ⏳ 🤖 🧍 **[EgoAlign: Bridging the Human-Humanoid Gap for Long-Range Loco-Manipulation](https://arxiv.org/abs/2609.38046)** `arXiv 2026.09` `physical humanoid` `Loco-Manipulation`
  Yiming Jiang et al..
  Converts egocentric human demonstrations into robot-compatible state/action supervision through scale alignment and controller-in-the-loop refinement.
  Links: [Project](https://lambdahumanoid.github.io/EgoAlign/) · [Code](https://github.com/LambdaHumanoid/EgoAlign) · [Paper](https://arxiv.org/abs/2609.38046)

- ⏳ 🤖 🧍 **[EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances](https://arxiv.org/abs/2611.32260)** `arXiv 2026.11` `humanoid robot` `Loco-Manipulation`
  Yiming Zeng et al..
  Converts egocentric video into humanoid actions and explicit hand-object affordances for VLA post-training without robot teleoperation data.
  Links: [Project](https://egoloaf.github.io/) · [Code](https://github.com/EgoLoAF/EgoLoAF-Official) · [Paper](https://arxiv.org/abs/2611.32260)

- ⏳ 🤖 🧍 **[Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation](https://arxiv.org/abs/2612.16207)** `arXiv 2026.12` `Unitree G1` `Loco-Manipulation`
  Tongye Xu et al..
  Alternates outcome-checked exploration, closed-loop reference rehearsal, and DAgger distillation to grow an executable humanoid skill library.
  Links: [Project](https://nangongyeee.github.io/Emelia/) · [Code](https://github.com/Nangongyeee/Emelia) · [Paper](https://arxiv.org/abs/2612.16207)

- ⏳ 🤖 🧍 **[FetchMan: Learning Visual Humanoid Loco-Manipulation Policies from Simulated Experiences](https://arxiv.org/abs/2608.17027)** `arXiv 2026.08` `Unitree G1` `Loco-Manipulation`
  Omar Rayyan et al..
  Trains visual humanoid reach-and-pick policies from 150k simulated scenes and sparse-reward RL refinement, then deploys zero-shot on a real G1.
  Links: [Project](https://orayyan.com/fetchman) · [Code](https://github.com/omarrayyann/fetchman) · [Paper](https://arxiv.org/abs/2608.17027) · [Dataset](FetchMan-Bench announced on project page)

- ⏳ 🤖 🧍 **[Humanoid Loco-Manipulation With Discrete VLA Model](https://arxiv.org/abs/2609.35709)** `arXiv 2026.09` `humanoid loco-manipulation` `Loco-Manipulation`
  Wenxin Shao et al..
  Extends a language model vocabulary with body-part-specific humanoid action tokens and decodes them through grouped discrete diffusion.
  Links: [Project](https://horizonrobotics.github.io/gail/Holo-M/) · [Paper](https://arxiv.org/abs/2609.35709)

- ⏳ 🤖 🧍 **[Learning Multi-Humanoid Pickup and Transport via Decentralized Object-Centric Control](https://arxiv.org/abs/2609.17824)** `arXiv 2026.09` `multiple humanoids` `Loco-Manipulation`
  Bikram Pandit et al..
  Assigns each humanoid a local object attachment region so teams can learn pickup, transport, and handover through decentralized gripperless bimanual pinching.
  Links: [Project](https://decmht.github.io/) · [Paper](https://arxiv.org/abs/2609.17824)

- ⏳ 🤖 🧍 **[Towards a General Humanoid Loco-Manipulation Model via Egocentric Whole-Body Human Data Pretraining](https://arxiv.org/abs/2610.00438)** `arXiv 2026.10` `humanoid loco-manipulation` `Loco-Manipulation`
  Chongyang Xu et al..
  Pretrains lambda0, a whole-body humanoid VLA policy, from 500 hours of synchronized egocentric video plus body and hand motion.
  Links: [Paper](https://arxiv.org/abs/2610.00438) · [Dataset](HumanVerse-500 announced in paper)

- ⏳ 🤖 🧍 **[VLK: Learning Humanoid Loco-Manipulation from Synthetic Interactions in Reconstructed Scenes](https://arxiv.org/abs/2606.30645)** `arXiv 2026.06` `Unitree G1` `Loco-Manipulation`
  Yen-Jen Wang et al..
  Generates vision-language-kinematics supervision in reconstructed indoor scenes and trains a G1 policy to predict whole-body trajectories from egocentric observations.
  Links: [Project](https://vision-language-kinematics.github.io/) · [Paper](https://arxiv.org/abs/2606.30645)

- ⏳ 🤖 🧍 **[Whole-Body UMI: Transferring UMI Manipulation Skills to Humanoid Whole-Body Manipulation via Real-Time Motion Generation](https://arxiv.org/abs/2609.22829)** `arXiv 2026.09` `Unitree G1` `Loco-Manipulation`
  Yuxuan Nai et al..
  Transfers native UMI end-effector manipulation policies to whole-body humanoid execution through an asynchronous real-time motion generator and WBC layer.
  Links: [Project](https://wholebody-umi.github.io/) · [Paper](https://arxiv.org/abs/2609.22829)

- ⏳ 🤖 🧍 **[WT-UMI: Tactile-based Whole-Body Manipulation via Force-Supervised Contact-Aware Planning](https://arxiv.org/abs/2606.13232)** `arXiv 2026.06` `humanoid` `Loco-Manipulation`
  Jaehwi Jang et al..
  Wearable tactile interface and force-conditioned target-pose correction for whole-body manipulation of bulky or shared-load objects.
  Links: [Project](https://wt-umi.github.io/WTUMI/) · [Paper](https://arxiv.org/abs/2606.13232)

- ⏳ 🧍 🧱 **[DreamMimic: Learning Visuomotor Whole-Body Loco-Manipulation via World Model](https://arxiv.org/abs/2608.22278)** `IROS 2026 / arXiv 2026.08` `humanoid / Unitree G1-style benchmarks` `Loco-Manipulation`
  Jie Yin et al..
  Distills privileged teachers into vision-based humanoid loco-manipulation controllers using predictive world-model latents and performance-conditioned guidance.
  Links: [Project](https://dreammimic.github.io/) · [Code](https://github.com/DreamMimic/DreamMimic) · [Paper](https://arxiv.org/abs/2608.22278)

- ⏳ 🧍 🧱 **[Latent Jacobian Steer: Eliciting Contact-Rich Out-of-Distribution Behaviors from Pretrained Humanoid Controllers](https://arxiv.org/abs/2611.27338)** `arXiv 2026.11` `Unitree G1 simulator` `Loco-Manipulation`
  S K Swaminathan et al..
  Maps action-space perturbation search through a local policy-Jacobian inverse to steer a frozen humanoid controller in latent space.
  Links: [Project](https://latent-jacobian-steer.github.io/) · [Paper](https://arxiv.org/abs/2611.27338)

- ⏳ 🧍 🧱 **[Unifying Physics-Based Humanoid Interaction with a Context-Conditioned Interaction Prior](https://arxiv.org/abs/2609.06591)** `SIGGRAPH Asia 2026 / arXiv 2026.09` `physics-based humanoid characters` `Loco-Manipulation`
  Jianan Li et al..
  Learns a shared discrete interaction prior from heterogeneous scene and object-interaction motions, then conditions it on task and environment context.
  Links: [Project](https://jiann-li.github.io/chip-project/) · [Paper](https://arxiv.org/abs/2609.06591)

- ❌ 🤖 🧍 **[$omega$-0: A Latent Predictive World Action Model for Concurrent Humanoid Loco-Manipulation](https://arxiv.org/abs/2608.06375)** `arXiv 2026.08` `household humanoid` `Loco-Manipulation`
  Zhe Li et al..
  Predicts controller-compatible whole-body action latents from language, vision, and proprioception for concurrent real-world humanoid household loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2608.06375)

- ❌ 🤖 🧍 **[ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](https://arxiv.org/abs/2612.05833)** `arXiv 2026.12` `humanoid robot` `Loco-Manipulation`
  Wontaek Kim et al..
  Uses a fast visual-language decision model to continually edit a selected motion and invokes language reasoning only when adaptation fails.
  Links: [Paper](https://arxiv.org/abs/2612.05833)

- ❌ 🤖 🧍 **[AffectiveVLA: Safe and Intent-Aware VLA Control for Human-Humanoid Social Interaction](https://arxiv.org/abs/2611.07712)** `arXiv 2026.11` `Unitree G1 with dexterous hands` `Loco-Manipulation`
  Nikita Kuzmin et al..
  Gates a whole-body social-interaction VLA by RGB intent recognition and interaction-specific arm compliance.
  Links: [Paper](https://arxiv.org/abs/2611.07712) · [Dataset](1300 multimodal VR-teleoperation episodes)

- ❌ 🤖 🧍 **[Autonomous Track Racing with a Commercially Available Humanoid: System Design and Real-World Deployment](https://arxiv.org/abs/2611.22445)** `arXiv 2026.11` `Loco-Manipulation`
  Koki Inami et al..
  Details an autonomous running stack that handles lane following, pacing, and hardware limits at a real humanoid race.
  Links: [Paper](https://arxiv.org/abs/2611.22445)

- ❌ 🤖 🧍 **[BifrostUMI — Bridging Robot-Free Demonstrations and Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2605.03452)** `arXiv 2026.05` `humanoid` `Loco-Manipulation`
  Chenhao Yu et al..
  Lightweight VR + wrist-camera demo-collection pipeline that predicts future keypoint trajectories and retargets them to humanoid whole-body control.
  Links: [Paper](https://arxiv.org/abs/2605.03452)

- ❌ 🤖 🧍 **[Brace Yourself: Task-Conditioned Environmental Bracing for Forceful Humanoid Manipulation](https://arxiv.org/abs/2609.25486)** `RA-L submission / arXiv 2026.09` `Unitree G1` `Loco-Manipulation`
  Zongyuan Zhang et al..
  Learns a task-conditioned support-hand bracing strategy that lets a G1 exert much larger manipulation forces while preserving balance.
  Links: [Paper](https://arxiv.org/abs/2609.25486)

- ❌ 🤖 🧍 **[Counterfactual Video Generation Enables Scalable Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.38172)** `CoRL 2026 / arXiv 2026.09` `29-DoF humanoid robot` `Loco-Manipulation`
  Zihan Wang et al..
  Uses video-to-video generation plus contact-anchored real-to-sim retargeting to amplify a few carrying videos into humanoid object-transport policy data.
  Links: [Paper](https://arxiv.org/abs/2609.38172)

- ❌ 🤖 🧍 **[GenHOI: Contact-Aware Humanoid-Object Interaction by Imitating Generated Videos without Task-Specific Training](https://arxiv.org/abs/2606.12995)** `arXiv 2026.06` `humanoid` `Loco-Manipulation`
  Zhihai Bi et al..
  Zero-shot humanoid-object interaction pipeline that imitates generated task videos and extracts contact events without task-specific training.
  Links: [Paper](https://arxiv.org/abs/2606.12995)

- ❌ 🤖 🧍 **[GLoRI: Closed-Loop Whole-Body Tracking with Global-Local Reference Interaction for Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.05994)** `arXiv 2026.09` `Unitree G1 / humanoid loco-manipulation` `Loco-Manipulation`
  Qingyao Xu et al..
  Uses global-local cross attention to correct world-frame placement errors while preserving local motion structure for humanoid loco-manipulation tracking.
  Links: [Paper](https://arxiv.org/abs/2609.05994)

- ❌ 🤖 🧍 **[HAF-VLA: Hierarchical Action Flow Framework for Humanoid Vision-Language-Action Control](https://arxiv.org/abs/2610.26584)** `arXiv 2026.10` `humanoid robot` `Loco-Manipulation`
  Langzhe Gu et al..
  Progressively generates locomotion, head, waist, and full-body manipulation commands from a pretrained flow-matching VLA.
  Links: [Paper](https://arxiv.org/abs/2610.26584)

- ❌ 🤖 🧍 **[HLO-AMP: Hierarchical Loco-Manipulation from Object-Aware Motion Priors](https://arxiv.org/abs/2611.05113)** `arXiv 2026.11` `Unitree G1` `Loco-Manipulation`
  Jean-Pierre Sleiman et al..
  Trains the low-level tracker with the manipulated object physically present, then constrains a high-level policy to its empirical command envelope.
  Links: [Paper](https://arxiv.org/abs/2611.05113)

- ❌ 🤖 🧍 **[HuG: Learning Humanoid Whole-Body Affordance-Aware Grasping with Active Perception](https://arxiv.org/abs/2611.01659)** `arXiv 2026.11` `humanoid robot` `Loco-Manipulation`
  Xuanbin Peng et al..
  Combines belief-driven viewpoint selection, point-cloud affordance proposals, and whole-body alignment for grasping.
  Links: [Paper](https://arxiv.org/abs/2611.01659)

- ❌ 🤖 🧍 **[HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience](https://arxiv.org/abs/2610.34186)** `arXiv 2026.10` `Unitree G1` `Loco-Manipulation`
  Yang Liu et al..
  Pre-trains humanoid VLAs on egocentric human and robot data to produce motion tokens and hand-control signals.
  Links: [Paper](https://arxiv.org/abs/2610.34186)

- ❌ 🤖 🧍 **[HULK: Learning Whole-Body Forceful Loco-Manipulation for Humanoids](https://arxiv.org/abs/2610.08970)** `ICRA 2027 / arXiv 2026.10` `Unitree G1` `Loco-Manipulation`
  An Dang et al..
  Distills MPC-guided arm-force and loaded-locomotion teachers into one G1 policy for whole-body manipulation of large, heavy objects.
  Links: [Paper](https://arxiv.org/abs/2610.08970)

- ❌ 🤖 🧍 **[Humanoid Rickshaw Pulling: Whole-Body Locomotion under Coupled Wheeled Loads](https://arxiv.org/abs/2610.04238)** `arXiv 2026.10` `Unitree G1` `Loco-Manipulation`
  Yangzhi Yang et al..
  Distills privileged load and interaction-force information into a history-conditioned G1 policy for starting, turning, and stopping a loaded wheeled rickshaw.
  Links: [Paper](https://arxiv.org/abs/2610.04238)

- ❌ 🤖 🧍 **[Humanoid SRL: Augmenting Humanoids with Supernumerary Limbs for Coordinated Loco-Manipulation](https://arxiv.org/abs/2610.25628)** `arXiv 2026.10` `augmented humanoid` `Loco-Manipulation`
  Fukang Liu et al..
  Coordinates an added robotic arm with humanoid whole-body control for contact-rich tri-arm loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2610.25628)

- ❌ 🤖 🧍 **[Hybrid Feedback Sampling for Sample-Efficient Model Predictive Control](https://arxiv.org/abs/2608.19443)** `arXiv 2026.08` `humanoid locomotion and manipulation tasks` `Loco-Manipulation`
  Chaoyi Pan et al..
  Improves sampling-based MPC by sampling around optimized feedback policies, with validation on contact-rich humanoid loco-manipulation and dexterous tasks.
  Links: [Paper](https://arxiv.org/abs/2608.19443)

- ❌ 🤖 🧍 **[I-BFM: Reward-Conditioned Robust Humanoid Interaction via Unsupervised Reinforcement Learning](https://arxiv.org/abs/2610.06129)** `arXiv 2026.10` `humanoid-object interaction` `Loco-Manipulation`
  Ziqi Han et al..
  Learns a reward-conditioned behavior foundation model over coupled humanoid, object, and contact dynamics for closed-loop humanoid-object interaction.
  Links: [Paper](https://arxiv.org/abs/2610.06129)

- ❌ 🤖 🧍 **[KINO: A Keyframe Interface for VLM Planning and Whole-Body Control in Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.18869)** `arXiv 2026.09` `Unitree G1` `Loco-Manipulation`
  Sitong Chen et al..
  Uses motion keyframes as the interface between VLM task planning and a keyframe-conditioned whole-body policy for G1 pickup, transport, and placement tasks.
  Links: [Paper](https://arxiv.org/abs/2609.18869)

- ❌ 🤖 🧍 **[Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid](https://arxiv.org/abs/2611.33828)** `arXiv 2026.11` `physical humanoid robot` `Loco-Manipulation`
  Rikuto Hidaka et al..
  Learns a single policy that coordinates stepping, balance, and object manipulation to pivot-walk a heavy box.
  Links: [Paper](https://arxiv.org/abs/2611.33828)

- ❌ 🤖 🧍 **[Learning Distance-Conditioned Object Transport for Humanoid Loco-Manipulation from a Single Motion Clip](https://arxiv.org/abs/2609.21467)** `arXiv 2026.09` `humanoid` `Loco-Manipulation`
  Yuhyeon Hwang et al..
  Recombines a single retargeted transport clip into distance-conditioned references, then distills achieved object placements into a reference-free policy.
  Links: [Paper](https://arxiv.org/abs/2609.21467)

- ❌ 🤖 🧍 **[Learning Holistic Whole-Body Loco-Manipulation with a Bipedal Mobile Manipulator](https://arxiv.org/abs/2609.18930)** `arXiv 2026.09` `bipedal mobile manipulator with arm` `Loco-Manipulation`
  Zhongyu Chen et al..
  Trains a unified low-level controller that maps 6-DoF end-effector targets into coordinated stepping, reaching, and balance actions.
  Links: [Paper](https://arxiv.org/abs/2609.18930)

- ❌ 🤖 🧍 **[LocoManiLab: A Unified Testbed for Data, Policies, Controllers, and Deployment in Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.30876)** `arXiv 2026.10` `humanoid robot` `Loco-Manipulation`
  Dewei Wang et al..
  Benchmarks data generation, policies, controllers, robustness, and sim-to-real transfer across 234 household loco-manipulation tasks.
  Links: [Paper](https://arxiv.org/abs/2610.30876) · [Dataset](LocoManiLab)

- ❌ 🤖 🧍 **[LocoPilot: Single-Operator Bilateral Teleoperation for Loco-Manipulation Policy Learning](https://arxiv.org/abs/2610.27998)** `arXiv 2026.10` `humanoid robot` `Loco-Manipulation`
  Zhenyu Li et al..
  Presents single-operator bilateral teleoperation for collecting humanoid loco-manipulation policy data.
  Links: [Paper](https://arxiv.org/abs/2610.27998)

- ❌ 🤖 🧍 **[MotionDisco: Motion Discovery for Extreme Humanoid Loco-Manipulation](https://arxiv.org/abs/2606.06139)** `arXiv 2026.06` `humanoid` `Loco-Manipulation`
  Ilyass Taouil et al..
  LLM-guided evolutionary search discovers long-horizon contact-rich loco-manipulation motions without teleop or human retargeting.
  Links: [Paper](https://arxiv.org/abs/2606.06139)

- ❌ 🤖 🧍 **[OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation](https://arxiv.org/abs/2612.16075)** `arXiv 2026.12` `physical humanoid robot` `Loco-Manipulation`
  Keqi Zhu et al..
  Reuses a frozen whole-body policy with an independent arm controller by compensating the base policy for commanded arm motion.
  Links: [Paper](https://arxiv.org/abs/2612.16075)

- ❌ 🤖 🧍 **[RoboReact: Agentic Skill Distillation from Generated Egocentric Videos for Generalizable Whole-Body Manipulation](https://arxiv.org/abs/2608.03387)** `arXiv 2026.08` `high-DoF humanoid` `Loco-Manipulation`
  Shuliang He et al..
  Converts generated human manipulation videos into object-grounded keyframes, retargets them to humanoids, and refines execution through VLM-guided closed-loop correction.
  Links: [Paper](https://arxiv.org/abs/2608.03387)

- ❌ 🤖 🧍 **[SplitAdapter: Load-Aware Humanoid Loco-Manipulation via Factorized Adaptation](https://arxiv.org/abs/2606.03297)** `arXiv 2026.06` `humanoid` `Loco-Manipulation`
  Jeonguk Kang et al..
  Factorizes load variation and dynamics mismatch into separate adapters for robust humanoid pickup and placement.
  Links: [Paper](https://arxiv.org/abs/2606.03297)

- ❌ 🤖 🧍 **[STRIDER: Stepping-Enabled Multi-Gait Hierarchical 3D Loco-Manipulation Framework for Humanoid Robots](https://arxiv.org/abs/2609.23483)** `ICRA 2027 submission / arXiv 2026.09` `TianGong Omni humanoid` `Loco-Manipulation`
  Yuanzhuo Li et al..
  Combines terrain-aware 3D stepping, AMP walking, and Cartesian upper-body control with latent-aligned distillation into one hardware-deployed humanoid policy.
  Links: [Paper](https://arxiv.org/abs/2609.23483)

- ❌ 🤖 🧍 **[TAPNAV: Humanoid Navigation through Tactile Active Perception](https://arxiv.org/abs/2610.10748)** `arXiv 2026.10` `humanoid navigation` `Loco-Manipulation`
  Huaze Liu et al..
  Couples belief-space route planning with information-gain tactile probing and whole-body end-effector contact control for vision-denied humanoid navigation.
  Links: [Paper](https://arxiv.org/abs/2610.10748)

- ❌ 🤖 🧍 **[TaskNPoint: How to Teach Your Humanoid to Hit a Backhand in Minutes](https://arxiv.org/abs/2606.26215)** `arXiv 2026.06` `Unitree G1` `Loco-Manipulation`
  Blake Werner et al..
  Teaches dynamic humanoid object-interaction skills from a coach-specified interaction window and a small set of demonstrations.
  Links: [Paper](https://arxiv.org/abs/2606.26215)

- ❌ 🤖 🧍 **[ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation](https://arxiv.org/abs/2610.34370)** `arXiv 2026.10` `legged robots` `Loco-Manipulation`
  Nuo Chen et al..
  Interleaves reasoning, observation, and tool-based locomotion/manipulation execution for long-horizon legged tasks.
  Links: [Paper](https://arxiv.org/abs/2610.34370)

- ❌ 🤖 🧍 **[Uni-VLaT: Whole-Body Tactile Adaptation of VLA Policies for Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.35450)** `arXiv 2026.09` `tactile humanoid platform` `Loco-Manipulation`
  Zihao Wang et al..
  Adapts pretrained VLA policies with whole-body tactile latents trained to predict future tactile, proprioceptive, and visual representations.
  Links: [Paper](https://arxiv.org/abs/2609.35450)

- ❌ 🤖 🧍 **[Workhorse: Learning Robust Whole-Body Humanoid Loco-Manipulation from Human Data](https://arxiv.org/abs/2610.09117)** `arXiv 2026.10` `Unitree G1` `Loco-Manipulation`
  Songbo Hu et al..
  Learns a visual planner and whole-body tracker from the same robot-free human poses so a G1 can sort, catch, topple, and climb objects with recovery.
  Links: [Project](https://hsb0508.github.io/workhorse/) · [Paper](https://arxiv.org/abs/2610.09117)

- ❌ 🧍 🧱 **[Balancing of Humanoid with Object Mass: Trade-off Analyses and Lifting Control](https://arxiv.org/abs/2607.29625)** `arXiv 2026.07` `humanoid` `Loco-Manipulation`
  Hyunjong Song et al..
  Analyzes how object mass changes humanoid balance boundaries and uses those dynamics to design lifting and momentum-regulation controllers.
  Links: [Paper](https://arxiv.org/abs/2607.29625)

- ❌ 🧍 🧱 **[BeyondEgo: Learning to Act Beyond Egocentric Perception via Humanoid Ego-Exo Foresight](https://arxiv.org/abs/2611.27047)** `arXiv 2026.11` `simulated humanoid` `Loco-Manipulation`
  Zhaoshan Yang et al..
  Adds privileged dual-view future-feature supervision to an egocentric humanoid VLA and discards the foresight expert at deployment.
  Links: [Paper](https://arxiv.org/abs/2611.27047) · [Dataset](HELM benchmark)

- ❌ 🧍 🧱 **[Body Schema Policy: Body as the Vision-Action Interface for Efficient Robot Loco-Manipulation](https://arxiv.org/abs/2611.22713)** `arXiv 2026.11` `Loco-Manipulation`
  Lechen Zhang et al..
  Uses a body-schema representation as a compact interface between vision and whole-body humanoid actions.
  Links: [Paper](https://arxiv.org/abs/2611.22713)

- ❌ 🧍 🧱 **[Co${}^{2}$Skill: Whole-Body Control via Skill Composition for Long-Horizon Human-Environment Interaction](https://arxiv.org/abs/2610.09291)** `arXiv 2026.10` `simulated humanoid whole-body interaction` `Loco-Manipulation`
  Jeonghwan Kim et al..
  Composes scene-interaction and dexterous object-manipulation skills under a unified policy with goal-conditioned and cross-task curricula.
  Links: [Paper](https://arxiv.org/abs/2610.09291)

- ❌ 🧍 🧱 **[Critic Architecture Matters: Dual vs. Unified Critics for Humanoid Loco-Manipulation](https://arxiv.org/abs/2606.11891)** `ICRA 2026 Workshop RL4IL` `Unitree G1` `Loco-Manipulation`
  Mehmet Turan Yardımcı.
  Controlled IsaacLab study showing dual critics outperform unified critics for humanoid reaching and loco-manipulation curricula.
  Links: [Paper](https://arxiv.org/abs/2606.11891)

- ❌ 🧍 🧱 **[EquivDP3: A SIM(3)-Invariant Point-Cloud Encoder for Data-Efficient Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.36575)** `arXiv 2026.09` `Unitree G1` `Loco-Manipulation`
  Abu Hanif Muhammad Syarubany et al..
  Adds a SIM(3)-equivariant point-cloud encoder to a hierarchical diffusion policy for low-demo Unitree G1 loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2609.36575)

- ❌ 🧍 🧱 **[Exploiting Hierarchical Controller Structure in Contextual Parameter Learning for Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.04609)** `arXiv 2026.10` `humanoid loco-manipulation controller hierarchy` `Loco-Manipulation`
  Sebastian Hirt et al..
  Uses correlated multi-output contextual Bayesian optimization to tune parameters across hierarchical humanoid loco-manipulation control layers.
  Links: [Paper](https://arxiv.org/abs/2610.04609)

- ❌ 🧍 🧱 **[FRAMES: Failure Recovery And Monitoring of Embodied Skills for Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.22538)** `IROS 2026 Workshop / arXiv 2026.09` `Unitree G1` `Loco-Manipulation`
  Ajay Vikram Periasami et al..
  Supervises parameterized G1 loco-manipulation skills with a planner, VLM monitor, recovery agent, semantic memory, and geometric grounding.
  Links: [Paper](https://arxiv.org/abs/2609.22538)

- ❌ 🧍 🧱 **[Humanoid-DART: Humanoid Loco-Manipulation using Diffusion-guided Augmentation through Relabeling and Tracking](https://arxiv.org/abs/2606.26855)** `arXiv 2026.06` `humanoid` `Loco-Manipulation`
  Pranav Debbad et al..
  Bootstraps humanoid loco-manipulation from sparse demos by expanding goal-conditioned trajectories with diffusion generation and RL tracking.
  Links: [Paper](https://arxiv.org/abs/2606.26855)

- ❌ 🧍 🧱 **[iGPC: Generative Motion Priors for Object-Aware Humanoid Interaction](https://arxiv.org/abs/2610.08120)** `arXiv 2026.10` `humanoid object-interaction` `Loco-Manipulation`
  Anujith Muraleedharan et al..
  Adapts a generative pretrained controller into interaction experts conditioned on scene affordances, then distills object-interaction skills into a perception-driven student.
  Links: [Paper](https://arxiv.org/abs/2610.08120)

- ❌ 🧍 🧱 **[LUCID: Latent-Skill Unified Control via Imagined Dynamics for Long-Horizon Humanoid Loco-Manipulation](https://arxiv.org/abs/2608.07746)** `arXiv 2026.08` `simulated humanoid` `Loco-Manipulation`
  Cheng Guo et al..
  Plans over reusable whole-body skill latents with a learned macro-dynamics world model for long-horizon humanoid object rearrangement.
  Links: [Paper](https://arxiv.org/abs/2608.07746)

- ❌ 🧍 🧱 **[OmniContact: Chaining Meta-Skills via Contact Flow for Generalizable Humanoid Loco-Manipulation](https://arxiv.org/abs/2606.26201)** `arXiv 2026.06` `humanoid` `Loco-Manipulation`
  Runyi Yu et al..
  Represents long-horizon humanoid loco-manipulation with contact-flow trajectories that a low-level tracker and high-level generator can chain.
  Links: [Paper](https://arxiv.org/abs/2606.26201)

- ❌ 🧍 🧱 **[Reference-Free Humanoid Skateboarding via Termination-Shaped Reinforcement Learning](https://arxiv.org/abs/2611.26054)** `arXiv 2026.11` `Loco-Manipulation`
  Ganeshvar Soenessardien et al..
  Learns reference-free humanoid skateboarding by shaping failure termination around coupled body-object dynamics.
  Links: [Paper](https://arxiv.org/abs/2611.26054)

- ❌ 🧍 🧱 **[ReGATE: Recurrent Gated Visual Fusion for Reactive Humanoid-Object Interaction](https://arxiv.org/abs/2611.02871)** `arXiv 2026.11` `humanoid robot` `Loco-Manipulation`
  Hao Zhu et al..
  Fuses egocentric depth, proprioception, and user commands recurrently for reactive object acquisition, transport, and release.
  Links: [Paper](https://arxiv.org/abs/2611.02871)

- ❌ 🧍 🧱 **[SP-HLM: Sparse-Pose-Driven Motion Generation and Whole-Body Control for Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.30044)** `arXiv 2026.10` `humanoid robot` `Loco-Manipulation`
  Zeyu Zhang et al..
  Uses sparse task-critical poses plus a learned motion prior as the interface between VLA intent and whole-body control.
  Links: [Paper](https://arxiv.org/abs/2610.30044)

- ❌ 🧍 🧱 **[Stay Seated: Learning Omnidirectional Humanoid Locomotion on a Passive Mobile Chair with Casters](https://arxiv.org/abs/2608.28090)** `arXiv 2026.08` `Unitree G1 / passive mobile chair` `Loco-Manipulation`
  Kango Yanagida et al..
  Learns proprioceptive omnidirectional seated locomotion by modeling unfixed pelvis-seat contact and intermittent foot-floor propulsion of a humanoid-chair system.
  Links: [Paper](https://arxiv.org/abs/2608.28090)

- ❌ 🤖 🧍 **[Hierarchical Vision-Language Planning for Multi-Step Humanoid Manipulation](https://arxiv.org/abs/2506.22827)** `arXiv 2025` `Humanoid` `Loco-Manip`
  Anonymous.
  Hierarchical VLM planner that orchestrates multi-step humanoid manipulation primitives.
  Links: [Project](❌) · [Code](❌) · [Paper](https://arxiv.org/abs/2506.22827)

- ❌ 🤖 🧍 **[Opening the Sim-to-Real Door for Humanoid Pixel-to-Action Policy Transfer](https://arxiv.org/abs/2512.01061)** `arXiv 2025` `Humanoid (RGB)` `Loco-Manip`
  Anonymous.
  Teacher-student-bootstrap + GRPO yielding RGB-only zero-shot diverse door-opening, beating teleop by 31.7%.
  Links: [Project](❌) · [Code](❌) · [Paper](https://arxiv.org/abs/2512.01061)

- ❌ **[DemoHLM - From One Demonstration to Generalizable Humanoid Loco-Manipulation](https://arxiv.org/abs/2510.11258)** `arXiv 2025.10` `Loco-Manip`
  Single-demo generalizable humanoid loco-manipulation policy.
  Links: [Paper](https://arxiv.org/abs/2510.11258)

- ❌ 🧍 **[Humanoid Locomotion and Manipulation: Current Progress and Challenges](https://arxiv.org/abs/2501.02116)** `arXiv 2025 (Survey)` `WBC`
  Zhaoyuan Gu, Junheng Li, Wenlan Shen, et al..
  Comprehensive 2025 survey of humanoid locomotion and manipulation control, planning, and learning.
  Links: [Project](❌) · [Code](❌) · [Paper](https://arxiv.org/abs/2501.02116)

- ❌ **[Physically Consistent Humanoid Loco-Manipulation using Latent Diffusion Models](https://arxiv.org/abs/2504.16843v1)** `arXiv 2025.04` `Loco-Manip`
  Latent diffusion for physically consistent loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2504.16843v1)

- ❌ 🤖 🧍 **[ARMOR — Egocentric Perception for Humanoid Robot Collision Avoidance and Motion Planning](https://arxiv.org/abs/2412.00396)** `arXiv 2024` `Humanoid` `WBC`
  Daehwa Kim, et al..
  Distributed wearable depth sensors + transformer policy for humanoid collision-aware whole-body motion.
  Links: [Project](https://arxiv.org/abs/2412.00396) · [Code](❌) · [Paper](https://arxiv.org/abs/2412.00396)


## Humanoid Foundation Models and Generalist Policies (31)

- ⏳ 🤖 🧍 **[One Policy, Many Embodiments: Unified Camera-Centric Action Geometry Pre-training for Heterogeneous Embodied Manipulation](https://arxiv.org/abs/2608.26058)** `arXiv 2026.08` `humanoids / robot arms / human hands` `Foundation`
  Xiaomi Embodied Intelligence Team et al..
  Pretrains a single VLA policy over camera-observable anchor motions, then translates shared action geometry into embodiment-specific controls.
  Links: [Project](https://public-bots.github.io/UCAG-P) · [Code](https://github.com/Public-BOTs/UCAG-P) · [Paper](https://arxiv.org/abs/2608.26058)

- ⏳ 🤖 🧍 **[WholeBodyWAM: Learning Whole-Body World Action Models with Scalable Motion Priors](https://arxiv.org/abs/2609.18197)** `arXiv 2026.09` `real-world humanoid manipulation` `Foundation`
  Bowei Zhang et al..
  Pretrains a language-conditioned motion expert on heterogeneous human and humanoid motion, then integrates it with video and action experts for target-robot post-training.
  Links: [Project](https://zbzyjya.github.io/WholeBodyWAM/) · [Paper](https://arxiv.org/abs/2609.18197) · [Dataset](UniMotion-4K announced in paper)

- ❌ 🤖 🧍 **[Being-M0.7: A Latent World-Action Model for Humanoid Robots](https://arxiv.org/abs/2610.11283)** `arXiv 2026.10` `humanoid robots` `Foundation`
  Junpeng Yue et al..
  Transfers visual-motion priors from mixed video-only, motion-only, and paired human data into humanoid control through pretraining, mid-training, and action post-training.
  Links: [Paper](https://arxiv.org/abs/2610.11283)

- ❌ 🤖 🧍 **[CLIFT: Turning Gemini Robotics On-Device into Humanoid Specialists via Non-Invasive Closed-Loop Iterative Fine-Tuning](https://arxiv.org/abs/2607.29172)** `arXiv 2026.07` `humanoid manipulation` `Foundation`
  Yuxin Chen et al..
  Studies closed-loop adaptation of a managed closed-weight robot foundation model for contact-rich humanoid manipulation without access to model weights or gradients.
  Links: [Paper](https://arxiv.org/abs/2607.29172)

- ❌ 🤖 🧍 **[Closing the Lab-to-Store Gap: A Data-Efficient Post-Training and Experience-Driven Learning VLA Framework for Retail Humanoids](https://arxiv.org/abs/2607.20345)** `arXiv 2026.07` `Unitree G1-Edu / GR00T N1.6` `Foundation`
  Roger Sala Siso et al..
  DEED post-trains a GR00T-based humanoid VLA for supermarket chip restocking with data curation, control-frequency alignment, visual highlighting, and experience-driven refinement.
  Links: [Paper](https://arxiv.org/abs/2607.20345)

- ❌ 🤖 🧍 **[Closing the Loop in Humanoid VLA: Persistent 3D Object Tokens for Verifiable Loco-Manipulation](https://arxiv.org/abs/2607.18016)** `arXiv 2026.07` `Unitree G1 / Being-0-aligned humanoid` `Foundation`
  Peng Ren et al..
  POT-VLA maintains role-indexed 3D object records that both condition whole-body action generation and verify geometric task predicates during execution.
  Links: [Paper](https://arxiv.org/abs/2607.18016)

- ❌ 🤖 🧍 **[EATR-Stereo: Embodiment-Aware Token Routing of Paired Stereo Evidence for Humanoid Vision-Language-Action Control](https://arxiv.org/abs/2608.17453)** `arXiv 2026.08` `33-DoF physical humanoid` `Foundation`
  Songwei Wu et al..
  Routes auxiliary stereo-view tokens into a frozen VLA according to primary-view alignment and body-segment proprioception for humanoid manipulation.
  Links: [Paper](https://arxiv.org/abs/2608.17453)

- ❌ 🤖 🧍 **[HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness](https://arxiv.org/abs/2611.08039)** `arXiv 2026.11` `Unitree G1` `Foundation`
  Qingzhou Lu et al..
  Exposes pelvis, torso, hands, walking, and gaze through a measured task-space harness that a fine-tuned VLM can operate.
  Links: [Paper](https://arxiv.org/abs/2611.08039)

- ❌ 🤖 🧍 **[Humanoid World Action Model With Joint State--Action Generation](https://arxiv.org/abs/2610.12026)** `arXiv 2026.10` `humanoid manipulation` `Foundation`
  Yan Yang et al..
  Models future visual observations together with realized humanoid body states and reference actions to reduce the action-execution gap in hierarchical WAM/VLA systems.
  Links: [Paper](https://arxiv.org/abs/2610.12026)

- ❌ 🤖 🧍 **[MotionWAM: Towards Foundation World Action Models for Real-Time Humanoid Loco-Manipulation](https://arxiv.org/abs/2606.09215)** `arXiv 2026.06` `Unitree G1` `Foundation`
  Jia Zheng et al..
  Real-time world-action model for humanoid loco-manipulation that avoids slow video-action denoising loops.
  Links: [Paper](https://arxiv.org/abs/2606.09215)

- ❌ 🤖 🧍 **[Perceptive Behavior Foundation Model: Adapting Human Motion Priors to Robot-Centric Terrain](https://arxiv.org/abs/2606.08059)** `arXiv 2026.06` `humanoid` `Foundation`
  Zifan Wang et al..
  Adapts broad human motion priors to robot-centric terrain constraints for reusable perceptive whole-body behavior.
  Links: [Paper](https://arxiv.org/abs/2606.08059)

- ❌ 🤖 🧍 **[Scaling Behavior Foundation Model for Humanoid Robots](https://arxiv.org/abs/2607.15163)** `arXiv 2026.07` `humanoid` `Foundation`
  Weishuai Zeng et al..
  Studies the scaling recipe for humanoid BFMs by coordinating global-frame motion tracking, reference diversity, rollout volume, and a Humanoid Transformer architecture.
  Links: [Paper](https://arxiv.org/abs/2607.15163)

- ❌ 🤖 🧍 **[V-Link: Recovering Lost Visual Representations in Action DiT for Vision-Language-Action Models](https://arxiv.org/abs/2608.25308)** `arXiv 2026.08` `AGIBOT A3 Ultra / humanoid manipulation tasks` `Foundation`
  Yehao Lu et al..
  Injects spatial and semantic visual query features back into an Action DiT so VLA action heads retain 3D geometry and semantic grounding.
  Links: [Paper](https://arxiv.org/abs/2608.25308)

- ❌ 🤖 🧍 **[VioLA: Learning Generalist Humanoid Control Policies from Human Data](https://arxiv.org/abs/2610.12435)** `arXiv 2026.10` `humanoid robots with hands` `Foundation`
  Mert Albaba et al..
  Predicts shared body and hand motion latents from human data, then executes them through pretrained humanoid body and hand controllers.
  Links: [Paper](https://arxiv.org/abs/2610.12435)

- ❌ 🤖 🧍 **[X-WBC: A Cross-Embodiment Foundation Model for Humanoid Whole-Body Control](https://arxiv.org/abs/2609.15213)** `CoRL 2026 / arXiv 2026.09` `nine simulated embodiments / four real humanoids` `Foundation`
  Juntong Zhang et al..
  Separates shared human motion semantics from robot-specific execution modules so heterogeneous humanoids can jointly train a reusable WBC representation.
  Links: [Paper](https://arxiv.org/abs/2609.15213)

- ❌ 🤖 🧍 **[XPACE: Joint World and Action Modeling from Heterogeneous Experience](https://arxiv.org/abs/2609.17372)** `arXiv 2026.09` `XPENG IRON humanoid` `Foundation`
  Jiacheng Wei et al..
  Jointly models future video and executable robot actions from heterogeneous human and robot experience, then uses its simulator to synthesize recovery supervision.
  Links: [Paper](https://arxiv.org/abs/2609.17372)

- ❌ 🧍 🧱 **[DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models](https://arxiv.org/abs/2611.32665)** `arXiv 2026.11` `HumanoidArena` `Humanoid-Foundation`
  Sichen Wu et al..
  Backpropagates execution losses through an action-conditioned world model, frozen SONIC controller, and GR00T action sampler.
  Links: [Paper](https://arxiv.org/abs/2611.32665)

- ❌ **[Psi0 - An Open Foundation Model Towards Universal Humanoid Loco-Manipulation](https://arxiv.org/abs/2603.12263)** `arXiv 2026.03` `Foundation`
  Open foundation model targeting universal humanoid loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2603.12263)

- ❌ 🧍 🧱 **[Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies](https://arxiv.org/abs/2609.38537)** `arXiv 2026.09` `HumanoidBench / multiple robot domains` `Foundation`
  Galbot Team et al..
  Evaluates GPT-6 Astra across robot domains, including humanoid locomotion and humanoid loco-manipulation with pretrained whole-body controllers.
  Links: [Paper](https://arxiv.org/abs/2609.38537)

- ❌ 🧍 🧱 **[WOLF-VLA: Whole-Body Humanoid Optimal Locomotion Framework for Vision-Language-Action Learning](https://arxiv.org/abs/2606.25591)** `arXiv 2026.06` `humanoid` `Foundation`
  Melya Boukheddimi et al..
  Builds a VLA training framework from whole-body optimal-control trajectories, egocentric observations, and language instructions for humanoid locomotion tasks.
  Links: [Paper](https://arxiv.org/abs/2606.25591)

- ❌ 🤖 🧍 **[Gemini Robotics — Bringing AI into the Physical World (incl. Robotics-ER, 1.5, On-Device)](https://arxiv.org/abs/2503.20020)** `arXiv (Mar 2025)` `Apollo humanoid (Apptronik), bimanual arms` `Foundation`
  Google DeepMind Robotics Team.
  Links: [Project](https://deepmind.google/models/gemini-robotics/) · [Paper](https://arxiv.org/abs/2503.20020)

- ❌ 🤖 🧍 **[Helix — A VLA Model for Generalist Humanoid Control](https://www.figure.ai/news/helix)** `Figure AI Tech Report (Feb 2025)` `Figure 02 humanoid` `Foundation`
  Figure AI Research Team.
  Links: [Project](https://www.figure.ai/helix) · [Paper](https://www.figure.ai/news/helix)

- ❌ 🤖 🧍 **[Humanoid-VLA — Towards Universal Humanoid Control with Visual Integration](https://arxiv.org/abs/2502.14795)** `arXiv (Feb 2025)` `Humanoid (paper-described)` `Foundation`
  Pengxiang Ding, Jianfei Ma, ... (multi-institution).
  Links: [Paper](https://arxiv.org/abs/2502.14795)

- ❌ **[DreamGen - Unlocking Generalization in Robot Learning through Neural Trajectories](https://arxiv.org/abs/2505.12705)** `arXiv 2025.05` `Foundation`
  Unlocking generalization in robot learning via neural trajectories.
  Links: [Paper](https://arxiv.org/abs/2505.12705)

- ❌ **[FLAM - Foundation Model-Based Body Stabilization for Humanoid Locomotion and Manipulation](https://arxiv.org/abs/2503.22249)** `arXiv 2025.03` `Foundation`
  Foundation-model-based stabilization for humanoid locomotion and manipulation.
  Links: [Paper](https://arxiv.org/abs/2503.22249)

- ❌ **[Generative World Modelling for Humanoids - 1X World Model Challenge Technical Report](https://arxiv.org/abs/2510.07092)** `arXiv 2025.10` `Foundation`
  Generative world modelling for humanoids tech report.
  Links: [Paper](https://arxiv.org/abs/2510.07092)

- ❌ **[Humanoid World Models - Open World Foundation Models for Humanoid Robotics](https://arxiv.org/abs/2506.01182)** `arXiv 2025.06` `Foundation`
  Open-world foundation models for humanoid robotics.
  Links: [Paper](https://arxiv.org/abs/2506.01182)

- ❌ **[LangWBC - Language-directed Humanoid Whole-Body Control via End-to-end Learning](https://arxiv.org/abs/2504.21738)** `arXiv 2025.04` `Foundation`
  Language-directed end-to-end whole-body humanoid control.
  Links: [Paper](https://arxiv.org/abs/2504.21738)

- ❌ 🤖 **[RT-H — Action Hierarchies Using Language](https://arxiv.org/abs/2403.01823)** `arXiv (Mar 2024)` `Everyday Robots` `VLA`
  Suneel Belkhale, Ted Xiao, Pierre Sermanet, ... (Google DeepMind).
  Links: [Project](https://rt-hierarchy.github.io/) · [Paper](https://arxiv.org/abs/2403.01823)

- ❌ 🧱 **[MotionGPT-2 — A General-Purpose Motion-Language Model for Motion Generation and Understanding](https://arxiv.org/abs/2410.21747)** `arXiv (Oct 2024)` `Human motion` `Foundation (Motion)`
  Yuan Wang, Di Huang, ... (Fudan).
  Links: [Paper](https://arxiv.org/abs/2410.21747)

- ❌ **[Scaling Large Motion Models with Million-Level Human Motions](https://arxiv.org/abs/2410.03311)** `arXiv 2024.10` `Foundation`
  Scaling large motion models with million-level human motion data.
  Links: [Paper](https://arxiv.org/abs/2410.03311)


## Human-to-Humanoid Retargeting (20)

- ⏳ 🤖 🧍 **[C2Dex: Contact-Consistent Reconstruction and Retargeting for Dexterous Manipulation from Monocular Video](https://arxiv.org/abs/2608.07045)** `arXiv 2026.08 (v2 Sep 2026)` `Inspire dexterous hand / humanoid-relevant dexterous hands` `Retargeting`
  Jie Ren et al..
  Reconstructs contact-consistent human hand-object trajectories from monocular video and retargets stable object-side contacts to dexterous robot hands.
  Links: [Project](https://k-jie.github.io/C2Dex/) · [Code](https://github.com/K-Jie/C2Dex_code) · [Paper](https://arxiv.org/abs/2608.07045)

- ⏳ 🤖 🧍 **[Human2Humanoid: Physics-Aware Cross-Morphology Motion Retargeting for Humanoid Robots](https://arxiv.org/abs/2606.03476)** `arXiv 2026.06` `Unitree G1 / humanoid` `Retargeting`
  Tianchen Huang et al..
  Unsupervised physics-aware retargeting transfers human motions to humanoid behaviors despite topology, proportion, and DoF mismatch.
  Links: [Project](https://huangtc233.github.io/human2humanoid_website/) · [Paper](https://arxiv.org/abs/2606.03476)

- ⏳ 🤖 **[Morphometric Imitation: From Morphology and Contact Aware Hand Retargeting to Sim-to-Real Visuomotor Policy](https://arxiv.org/abs/2609.28660)** `arXiv 2026.09` `dexterous robot hands / humanoid-relevant manipulation` `Retargeting`
  Tara Sadjadpour et al..
  Retargets reconstructed human hand-object interactions across robot hand morphologies, refines them with residual RL, and distills zero-shot visuomotor policies.
  Links: [Project](https://morphometricimitation.github.io/) · [Code](https://github.com/tsadja/morphometric) · [Paper](https://arxiv.org/abs/2609.28660)

- ❌ 🤖 🧍 **[From a Single RGB Image to Robot Execution: Metric Scene Alignment and Contact-Guided Retargeting](https://arxiv.org/abs/2611.14981)** `arXiv 2026.11` `Unitree G1` `Retargeting`
  Zhenxuan Ding et al..
  Reconstructs a metric scene from one RGB image, aligns generated human interaction motion, then corrects robot support errors after retargeting.
  Links: [Paper](https://arxiv.org/abs/2611.14981)

- ❌ 🤖 🧍 **[From Legs to Wheels: Embodiment-Aware Human Motion Retargeting for Mobile-Base Humanoids](https://arxiv.org/abs/2610.08381)** `arXiv 2026.10` `mobile-base humanoids` `Retargeting`
  Jiyeon Koo et al..
  Retargets human legged motion to wheeled/mobile-base humanoids by accounting for the embodiment mismatch between human locomotion and mobile-base support.
  Links: [Paper](https://arxiv.org/abs/2610.08381)

- ❌ 🤖 🧍 **[From Sign Language Generation to Humanoid Execution: Vision-Language Guided Retargeting with Collision Mitigation](https://arxiv.org/abs/2607.17769)** `arXiv 2026.07` `humanoid robot` `Retargeting`
  Nabeela Khan et al..
  Converts generated sign-language body motions into humanoid joint execution through SMPL-X collision mitigation and VLM-guided retargeting corrections.
  Links: [Paper](https://arxiv.org/abs/2607.17769)

- ❌ 🤖 🧍 **[GRASP: Gradient-Guided Sampling for Contact-Rich Physics-Based Motion Retargeting](https://arxiv.org/abs/2611.05754)** `arXiv 2026.11` `dexterous hands and humanoids` `Retargeting`
  Yang Liu et al..
  Combines sampling and archived-rollout gradient recovery to refine contact-rich demonstrations without a differentiable simulator.
  Links: [Paper](https://arxiv.org/abs/2611.05754) · [Dataset](OakInk2 demonstrations)

- ❌ 🤖 **[Hand-centric Human-to-Robot Trajectory Transfer from Video Demonstrations via Object Category-agnostic Temporal Localization](https://arxiv.org/abs/2606.10743)** `arXiv 2026.06` `robot arms / manipulation` `Retargeting`
  Yitian Shi et al..
  HOWTransfer converts noisy human videos into contact-aware, taxonomy-informed robot trajectories for unseen objects.
  Links: [Paper](https://arxiv.org/abs/2606.10743)

- ❌ 🤖 **[Kinematic-Tactile Aligned Dexterous Retargeting with Contact Wrench Space Alignment](https://arxiv.org/abs/2610.39582)** `arXiv 2026.10` `dexterous robot hand` `Retargeting`
  Xinyuan He et al..
  Aligns human and robot hand kinematics and contact-wrench support profiles to generate replayable contact-aware trajectories.
  Links: [Paper](https://arxiv.org/abs/2610.39582)

- ❌ 🤖 🧍 **[ReActor: Reinforcement Learning for Physics-Aware Motion Retargeting](https://arxiv.org/abs/2605.06593)** `SIGGRAPH 2026` `humanoid / quadruped morphologies` `Retargeting`
  David Muller et al..
  Bilevel RL retargeting jointly adapts reference motion and trains a policy to produce physically feasible motions across morphologies.
  Links: [Paper](https://arxiv.org/abs/2605.06593)

- ❌ 🤖 **[ReForce: Learning Force-aware Retargeting for Dexterous Manipulation](https://arxiv.org/abs/2608.15560)** `arXiv 2026.08` `multi-finger dexterous hands / humanoid-relevant manipulation` `Retargeting`
  Yuhang Wu et al..
  Predicts force-tracking residuals on top of kinematic retargeting so human demonstrations transfer with stronger multi-finger contact engagement.
  Links: [Paper](https://arxiv.org/abs/2608.15560)

- ❌ 🤖 **[RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience](https://arxiv.org/abs/2608.18948)** `arXiv 2026.08` `seven robot embodiments / dexterous manipulation` `Retargeting`
  Yaowei Guo et al..
  Edits human manipulation videos into robot-consistent videos with aligned 3D hand states and cross-embodiment retargeted supervision.
  Links: [Paper](https://arxiv.org/abs/2608.18948) · [Dataset](RoboEdit-14M announced in paper)

- ❌ 🤖 **[TouchBridge: Tactile-Conditioned Human-to-Robot Transfer for Dexterous Manipulation](https://arxiv.org/abs/2610.40349)** `arXiv 2026.10` `dexterous robot hands` `Retargeting`
  Haozhe Zhang et al..
  Uses tactile-conditioned retargeting to preserve fingertip contact patches while converting wearable human demonstrations to robot data.
  Links: [Paper](https://arxiv.org/abs/2610.40349)

- ❌ 🤖 🧍 **[Unified Motion Retargeting for Humanoids with Learned Point Cloud Correspondence](https://arxiv.org/abs/2609.02134)** `arXiv 2026.09 (v2 Sep 2026)` `multiple humanoids / SONIC-style trackers` `Retargeting`
  Hanyang Cao et al..
  Learns dense human-to-humanoid point-cloud correspondences so retargeting no longer depends on manually designed sparse keypoint or body-part mappings.
  Links: [Paper](https://arxiv.org/abs/2609.02134)

- ❌ **[A Closed-Form Geometric Retargeting Solver for Upper Body Humanoid Robot Teleoperation](https://arxiv.org/abs/2602.01632)** `arXiv 2026.02` `Retarget`
  Closed-form geometric retargeting solver for upper-body teleoperation.
  Links: [Paper](https://arxiv.org/abs/2602.01632)

- ❌ 🧍 🧱 **[Fast Motion Retargeting Pipeline for Scalable Humanoid Robot Learning](https://arxiv.org/abs/2610.28470)** `arXiv 2026.10` `humanoid robot` `Retargeting`
  Zhe Li et al..
  Proposes a fast retargeting pipeline intended to scale humanoid learning data generation.
  Links: [Paper](https://arxiv.org/abs/2610.28470)

- ❌ 🧍 🧱 **[Morphology-Aware Human Motion Retargeting for Wheeled-Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.11357)** `arXiv 2026.09` `Galaxea R1 Pro wheeled humanoid` `Retargeting`
  Chenbo Xia et al..
  Converts SMPL-X human motion into executable loco-manipulation behaviors for a wheeled humanoid by redistributing lower-body motion across base and torso motion.
  Links: [Paper](https://arxiv.org/abs/2609.11357)

- ❌ 🧍 🧱 **[ReContact: Reconstruct and Retarget Human Contacts from Video for Contact-Rich Humanoid Manipulation](https://arxiv.org/abs/2611.02968)** `arXiv 2026.11` `humanoid robot` `Retargeting`
  Zhongkai Gu et al..
  Reconstructs human contact transitions from video and retargets them to humanoid manipulation trajectories.
  Links: [Paper](https://arxiv.org/abs/2611.02968)

- ❌ 🤖 🧍 **[Implicit Kinodynamic Motion Retargeting for Human-to-Humanoid Imitation Learning (IKMR)](https://arxiv.org/abs/2509.15443)** `arXiv preprint` `full-size humanoid` `Retargeting`
  Haodong Zhang, et al..
  Neural retargeter that jointly considers kinematics and dynamics, refining trajectories to physically feasible ones at scale.
  Links: [Code](not released yet) · [Paper](https://arxiv.org/abs/2509.15443)

- ❌ **[Stability-Aware Retargeting for Humanoid Multi-Contact Teleoperation](https://arxiv.org/abs/2510.04353)** `arXiv 2025.10` `Retarget`
  Stability-aware retargeting for multi-contact teleoperation.
  Links: [Paper](https://arxiv.org/abs/2510.04353)


## Teleoperation and Demonstration Collection (16)

- ⏳ 🤖 🧍 **[MATE: Multi-Agent Virtual Teleoperation Platform for Humanoid Collaboration Data Collection](https://arxiv.org/abs/2609.26520)** `arXiv 2026.09` `multi-humanoid collaboration` `Teleoperation`
  Yichuan Yu et al..
  Lets distributed operators teleoperate multiple whole-body humanoids in one physics environment and collects coordinated interaction demonstrations.
  Links: [Project](https://yerik-yu.github.io/MATE/) · [Paper](https://arxiv.org/abs/2609.26520)

- ❌ 🤖 🧍 **[Beyond Retargeting: Low-Latency and Robust Humanoid Whole-Body Teleoperation with Learned Atomic Motion Primitives](https://arxiv.org/abs/2610.07891)** `arXiv 2026.10` `Unitree G1` `Teleoperation`
  Xiayan Xu et al..
  Maps raw human motion directly to robot joint commands through learned full-body atomic motion primitives, avoiding online kinematic retargeting latency.
  Links: [Paper](https://arxiv.org/abs/2610.07891)

- ❌ 🤖 🧍 **[DexTeleop-0: Force-Aware Bimanual Dexterous Teleoperation with Ego-Centric Perception towards Shared Autonomy](https://arxiv.org/abs/2606.23431)** `arXiv 2026.06` `bimanual dexterous hands / humanoid-relevant manipulation` `Teleoperation`
  Haichao Liu et al..
  Adds tactile-driven force-compliant optimization on top of bimanual teleoperation to close embodiment gaps in contact-rich manipulation.
  Links: [Paper](https://arxiv.org/abs/2606.23431)

- ❌ 🤖 🧍 **[Event-Based Upper-Body Humanoid Teleoperation Under Challenging Illumination](https://arxiv.org/abs/2607.29227)** `arXiv 2026.07` `Booster T1 / 18-DoF humanoid upper body` `Teleoperation`
  Haoyu Fu et al..
  Uses event-camera perception with inertial fusion and causal TWIST retargeting for low-latency upper-body humanoid teleoperation under difficult lighting.
  Links: [Paper](https://arxiv.org/abs/2607.29227)

- ❌ 🤖 🧍 **[HumanoidUMI: Bridging Robot-Free Demonstrations and Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2606.27239)** `arXiv 2026.06` `humanoid` `Teleoperation`
  Hongwu Wang et al..
  Collects robot-free VR/UMI-style demonstrations and retargets sparse human keypoints into humanoid whole-body references for skill learning.
  Links: [Paper](https://arxiv.org/abs/2606.27239)

- ❌ 🤖 🧍 **[SPOT: Spatial Perception-Oriented Long-Horizon Humanoid Teleoperation](https://arxiv.org/abs/2609.07933)** `arXiv 2026.09` `humanoid teleoperation platform` `Teleoperation`
  Lixing Fang et al..
  Uses a wide-field stabilized stereoscopic VR interface with viewpoint-decoupled free-looking to improve long-horizon humanoid demonstration collection.
  Links: [Paper](https://arxiv.org/abs/2609.07933)

- ❌ 🤖 🧍 **[Toward Humanoid Robots in Construction: A Teleoperation Feasibility Study](https://arxiv.org/abs/2610.00718)** `arXiv 2026.10` `Unitree G1` `Teleoperation`
  Parastoo Ali Pour et al..
  Combines XR upper-body teleoperation with pedal-based locomotion so one operator can perform tool transport and surface painting on a G1.
  Links: [Paper](https://arxiv.org/abs/2610.00718)

- ❌ 🤖 🧍 **[Towards Miniature Humanoid Tele-Loco-Manipulation Using Virtual Reality and Reinforcement Learning](https://arxiv.org/abs/2607.20399)** `Humanoids 2025 / arXiv 2026.07` `ROBOTIS OP3` `Teleoperation`
  Nicolas Kosanovic et al..
  Builds a VR upper-body teleoperation and RL lower-body balance stack for miniature humanoid tele-loco-manipulation on ROBOTIS OP3.
  Links: [Paper](https://arxiv.org/abs/2607.20399)

- ❌ 🤖 🧍 **[X-OP: Cross-Morphology Whole-Body Teleoperation via MPC Retargeting](https://arxiv.org/abs/2606.07934)** `arXiv 2026.06` `humanoid / cross-morphology robots` `Teleoperation`
  Jen-Wei Wang et al..
  MPC-based retargeting enables cross-morphology whole-body teleoperation without robot-specific end-to-end retraining.
  Links: [Paper](https://arxiv.org/abs/2606.07934)

- ❌ **[CLOT - Closed-Loop Global Motion Tracking for Whole-Body Humanoid Teleoperation](https://arxiv.org/abs/2602.15060)** `arXiv 2026.02` `Teleop`
  Closed-loop global motion tracking for whole-body teleoperation.
  Links: [Paper](https://arxiv.org/abs/2602.15060)

- ❌ 🧍 🧱 **[Gated Residual Body-Hand Coordination for Whole-Body Humanoid Teleoperation](https://arxiv.org/abs/2609.18763)** `arXiv 2026.09` `Agile One humanoid` `Teleoperation`
  Ruiming Wu et al..
  Keeps the body tracker and hand retargeter frozen, then learns gated residual corrections that reduce wrist and fingertip geometry errors during bimanual teleoperation.
  Links: [Paper](https://arxiv.org/abs/2609.18763)

- ❌ 🤖 **[EgoMI: Learning Active Vision and Whole-Body Manipulation from Egocentric Human Demonstrations](https://arxiv.org/abs/2511.00153)** `arXiv preprint` `humanoid-adjacent` `Teleoperation`
  et al..
  Captures synchronized head and hand trajectories during human demos and retargets to semi-humanoid embodiments.
  Links: [Code](announced) · [Paper](https://arxiv.org/abs/2511.00153)

- ❌ 🤖 🧍 **[Learning Adaptive Neural Teleoperation for Humanoid Robots: From IK to End-to-End Control](https://arxiv.org/abs/2511.12390)** `arXiv preprint` `Unitree G1` `Teleoperation`
  et al..
  Replaces IK+PD teleop with RL-trained policy mapping VR controller inputs directly to joints; 34% lower tracking error.
  Links: [Code](not released) · [Paper](https://arxiv.org/abs/2511.12390)

- ❌ 🤖 **[MotionTrans: Human VR Data Enable Motion-Level Learning for Robotic Manipulation Policies](https://arxiv.org/abs/2509.17759)** `arXiv preprint` `Franka + Inspire Hand` `Teleoperation`
  et al..
  Builds on Open-TeleVision to capture wrist+hand poses and co-trains human-robot policies for motion-level transfer.
  Links: [Code](announced) · [Paper](https://arxiv.org/abs/2509.17759)

- ❌ 🤖 🧍 **[NuExo: A Wearable Exoskeleton Covering all Upper Limb ROM for Outdoor Data Collection and Teleoperation of Humanoid Robots](https://arxiv.org/abs/2503.10554)** `ICRA 2026` `humanoid (full-size)` `Teleoperation`
  et al..
  Backpack 5.2 kg active-joint exoskeleton with sternoclavicular compensation for 100% upper-limb ROM teleop in outdoor settings.
  Links: [Code](not released) · [Paper](https://arxiv.org/abs/2503.10554)

- ❌ **[High-Speed and Impact Resilient Teleoperation of Humanoid Robots](https://arxiv.org/abs/2409.04639v1)** `arXiv 2024.09` `Teleop`
  High-speed impact-resilient humanoid teleoperation.
  Links: [Paper](https://arxiv.org/abs/2409.04639v1)


## Datasets and Benchmarks (15)

- ⏳ 🤖 🧍 **[EgoHTR: Egocentric 4D Demonstrations of Human Terrain Traversal](https://arxiv.org/abs/2607.13472)** `arXiv 2026.07` `Unitree G1` `Dataset`
  Alex Brandes et al..
  Captures 55 scene-aligned egocentric human-terrain sequences and uses them to train perceptive locomotion policies deployed on a Unitree G1.
  Links: [Project](https://egohtr.github.io) · [Paper](https://arxiv.org/abs/2607.13472)

- ⏳ 🤖 🧍 **[Humanoid-OmniOcc: Stereo-Based Full-View Occupancy Dataset for Embodied AI](https://arxiv.org/abs/2606.22971)** `arXiv 2026.06` `humanoid` `Dataset`
  Xianda Guo et al..
  Full-view panoramic stereo occupancy dataset and model for humanoid perception, built around real sensor specs, simulated annotation, and real-world evaluation.
  Links: [Project](https://d-robotics-ai-lab.github.io/humanoid-omniocc) · [Paper](https://arxiv.org/abs/2606.22971)

- ⏳ 🤖 🧍 **[RoboTacDex: A Dexterous Visual-Tactile-Action Dataset for Humanoid Manipulation](https://arxiv.org/abs/2606.31836)** `arXiv 2026.06` `Unitree G1` `Dataset`
  Xinyi Wang et al..
  Collects 6k Unitree G1 dexterous-manipulation trajectories across 19 tasks with multi-view RGB-D, tactile feedback, and semantic annotations.
  Links: [Paper](https://arxiv.org/abs/2606.31836)

- ⏳ 🧍 🧱 **[HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments](https://arxiv.org/abs/2608.12860)** `arXiv 2026.08` `Unitree G1 / Unitree H1 / custom humanoids` `Dataset`
  Quan-Dung Pham et al..
  Builds a physics-grounded VLN benchmark across multiple humanoid embodiments with locomotion-induced egocentric observations and hierarchical control.
  Links: [Project](https://humanoid-vln.github.io/) · [Paper](https://arxiv.org/abs/2608.12860)

- ❌ 🤖 🧍 **[How to Better Train VLAs: Lessons Learned From the REAL-I Challenge at ICRA 2026](https://arxiv.org/abs/2609.13679)** `ICRA 2026 REAL-I Challenge report / arXiv 2026.09` `shared dual-arm humanoid platform` `Dataset`
  Jiaming Wang et al..
  Summarizes the REAL-I Challenge tasks, shared humanoid deployment setup, winning approaches, and lessons for training VLAs from a fixed demonstration budget.
  Links: [Paper](https://arxiv.org/abs/2609.13679)

- ❌ 🤖 🧍 **[The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real](https://arxiv.org/abs/2612.14294)** `arXiv 2026.12` `physical humanoid robot` `Datasets-Benchmarks`
  Sookwan Han et al..
  Captures natural room-scale interaction without wearables and reconstructs people, objects, and viewpoints in a physics twin.
  Links: [Paper](https://arxiv.org/abs/2612.14294)

- ❌ 🤖 🧍 **[Traceable Human-to-Humanoid Sign Language Benchmarking](https://arxiv.org/abs/2609.33354)** `arXiv 2026.09` `humanoid signing` `Dataset`
  Ao Liu et al..
  Builds HumanoidCSL-20K with source, repaired human motion, direct robot reference, and geometry-repaired robot reference for traceable signing evaluation.
  Links: [Paper](https://arxiv.org/abs/2609.33354) · [Dataset](HumanoidCSL-20K announced in paper)

- ❌ 🧍 🧱 **[CoHuB: A Simulation Benchmark for Multi-Humanoid Collaboration](https://arxiv.org/abs/2609.34782)** `arXiv 2026.09` `two- and three-humanoid collaboration` `Dataset`
  Hyunjin Park et al..
  Provides 10 simulated multi-humanoid collaboration tasks with synchronized demonstrations collected by multi-operator VR teleoperation.
  Links: [Paper](https://arxiv.org/abs/2609.34782) · [Dataset](synchronized VR teleoperation demonstrations announced in paper)

- ❌ **[EmbodMocap - In-the-Wild 4D Human-Scene Reconstruction for Embodied Agents](https://arxiv.org/abs/2602.23205)** `arXiv 2026.02` `Dataset`
  In-the-wild 4D human-scene reconstruction for embodied agents.
  Links: [Paper](https://arxiv.org/abs/2602.23205)

- ❌ **[RoboCasa365 - A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots](https://openreview.net/forum?id=tQJYKwc3n4)** `ICLR 2026` `Dataset`
  Large-scale simulation framework for generalist robot benchmarks.
  Links: [Paper](https://openreview.net/forum?id=tQJYKwc3n4)

- ❌ **[Towards Motion Turing Test - Evaluating Human-Likeness in Humanoid Robots](https://arxiv.org/abs/2603.06181)** `arXiv 2026.03` `Dataset`
  Motion-Turing-test evaluation of humanoid human-likeness.
  Links: [Paper](https://arxiv.org/abs/2603.06181)

- ❌ **[Benchmarking Humanoid Imitation Learning with Motion Difficulty](https://arxiv.org/abs/2512.07248)** `arXiv 2025.12` `Dataset`
  Benchmark for humanoid imitation across motion difficulty.
  Links: [Paper](https://arxiv.org/abs/2512.07248)

- ❌ **[DualTHOR - A Dual-Arm Humanoid Simulation Platform for Contingency-Aware Planning](https://arxiv.org/abs/2506.16012)** `arXiv 2025.06` `Dataset`
  Dual-arm humanoid simulation for contingency-aware planning.
  Links: [Paper](https://arxiv.org/abs/2506.16012)

- ❌ **[EgoDex - Learning Dexterous Manipulation from Large-Scale Egocentric Video](https://arxiv.org/abs/2505.11709)** `arXiv 2025.05` `Dataset`
  Large-scale egocentric video dataset for dexterous manipulation.
  Links: [Paper](https://arxiv.org/abs/2505.11709)

- ❌ **[PHUMA - Physically-Grounded Humanoid Locomotion Dataset](https://arxiv.org/abs/2510.26236)** `arXiv 2025.10` `Dataset`
  Physically-grounded humanoid locomotion dataset.
  Links: [Paper](https://arxiv.org/abs/2510.26236)


## Evaluation Metrics and Contact Modeling (7)

- ❌ 🧱 **[EgoPHI: Estimating 3D Hand-Object Contact and Force from Egocentric Vision](https://arxiv.org/abs/2608.13014)** `ECCV 2026 / arXiv 2026.08` `hand-object interaction data` `Contact Metrics`
  Andela Ilic et al..
  Estimates dense hand/object contact maps and 3D force distributions from egocentric RGB plus object geometry, with simulated and physical-object evaluation.
  Links: [Paper](https://arxiv.org/abs/2608.13014)

- ❌ 🧍 🧱 **[Policy-Induced Hand Priors in Humanoid Dual-Arm Manipulation: Diagnosing and Mitigating Initial-Pose Dependence](https://arxiv.org/abs/2608.11769)** `arXiv 2026.08` `humanoid dual-arm manipulation` `Evaluation-Metric`
  Chaeyeon Jung et al..
  Diagnoses pose-conditioned hand-selection bias in humanoid VLA manipulation policies and measures it with HandPriorScore-style robustness tests.
  Links: [Paper](https://arxiv.org/abs/2608.11769)

- ❌ **[Hand-Object Contact Detection using Grasp Quality Metrics](https://arxiv.org/abs/2501.06987)** `arXiv preprint` `Evaluation-Metric`
  Anonymous (arXiv preprint).
  Uses grasp-quality (Q1, Ferrari-Canny) measures as contact-detection signals.
  Links: [Paper](https://arxiv.org/abs/2501.06987)

- ❌ **[Measuring Physical Plausibility via Physics Simulation](https://arxiv.org/abs/2502.04483)** `arXiv preprint` `Evaluation-Metric`
  Authors of the metric paper.
  Proposes CoM-distance and Pose Stability Duration as physics-based plausibility metrics.
  Links: [Paper](https://arxiv.org/abs/2502.04483)

- ❌ 🧍 🧱 **[PhysHMR - Physically Plausible Human Motion Reconstruction via Humanoid Control](https://arxiv.org/abs/2510.02566)** `arXiv preprint` `Evaluation-Metric`
  PhysHMR Authors.
  Learns vision-driven humanoid control policy yielding physically plausible motion reconstruction.
  Links: [Paper](https://arxiv.org/abs/2510.02566)

- ❌ **[PhySIC - Physically Plausible 3D HSI and Contact from a Single Image](https://arxiv.org/abs/2510.11649)** `arXiv preprint` `Evaluation-Metric`
  PhySIC Authors.
  Reconstructs metrically aligned human + scene with vertex-level contact maps.
  Links: [Paper](https://arxiv.org/abs/2510.11649)

- ❌ **[Penetration / Float / Skate Metrics (HMR Plausibility Suite)](https://ipman.is.tue.mpg.de/)** `Cumulative` `Evaluation-Metric`
  Multiple (formalized in IPMAN, GRAB, BEHAVE, OMOMO).
  Standard suite: ground penetration depth, unsupported floating distance, foot-skating percentage.
  Links: [Paper](https://ipman.is.tue.mpg.de/)


## Sim-to-Real and Deployment Systems (18)

- ❌ 🤖 🧍 **[Actuator Reality Shaping for Zero-Shot Sim-to-Real Robot Learning](https://arxiv.org/abs/2607.02205)** `arXiv 2026.07` `single-joint servo / 7-DoF arm / wheeled-legged robot / humanoid` `Sim2Real`
  Satoshi Yamamori et al..
  Shapes real actuator closed-loop dynamics to match idealized simulation reference dynamics, enabling zero-shot policies across arms, wheeled-legged robots, and humanoid walking.
  Links: [Paper](https://arxiv.org/abs/2607.02205)

- ❌ 🤖 🧍 **[Hiking in the Wild - Scalable Perceptive Parkour for Humanoids](https://arxiv.org/abs/2601.07718)** `arXiv preprint` `Sim2Real`
  Hiking Authors.
  Scalable perceptive parkour framework deployed in outdoor wild environments.
  Links: [Paper](https://arxiv.org/abs/2601.07718)

- ❌ **[MOSAIC - Bridging the Sim-to-Real Gap in Generalist Humanoid Motion Tracking and Teleoperation with Rapid Residual Adaptation](https://arxiv.org/abs/2602.08594)** `arXiv 2026.02` `SimToReal`
  Closes sim-to-real gap for generalist humanoid tracking via residual adaptation.
  Links: [Paper](https://arxiv.org/abs/2602.08594)

- ❌ **[RAPT - Model-Predictive Out-of-Distribution Detection and Failure Diagnosis for Sim-to-Real Humanoid Robots](https://arxiv.org/abs/2602.01515)** `arXiv 2026.02` `SimToReal`
  OOD detection and failure diagnosis for sim-to-real humanoids.
  Links: [Paper](https://arxiv.org/abs/2602.01515)

- ❌ **[ZEST - Zero-shot Embodied Skill Transfer for Athletic Robot Control](https://arxiv.org/abs/2602.00401)** `arXiv 2026.02` `SimToReal`
  Zero-shot embodied skill transfer for athletic control.
  Links: [Paper](https://arxiv.org/abs/2602.00401)

- ❌ 🤖 🧍 **[Sim-to-Real RL for Vision-Based Dexterous Manipulation on Humanoids](https://arxiv.org/abs/2502.20396)** `arXiv preprint` `Sim2Real`
  Toru Lin, Kartik Sachdev, Linxi Fan, Jitendra Malik, Yuke Zhu.
  Sim2real recipe for grasp-and-reach, lift, bimanual handover on a real humanoid.
  Links: [Paper](https://arxiv.org/abs/2502.20396)

- ❌ 🤖 **[VR-Robo - Real-to-Sim-to-Real for Visual Navigation](https://arxiv.org/abs/2502.01536)** `arXiv preprint` `Sim2Real`
  VR-Robo Authors.
  Builds photoreal interactive digital twins for visual navigation/locomotion sim2real.
  Links: [Paper](https://arxiv.org/abs/2502.01536)

- ❌ **[Bridging the Sim-to-Real Gap for Athletic Loco-Manipulation](https://arxiv.org/abs/2502.10894)** `arXiv 2025.02` `SimToReal`
  Closes sim-to-real gap for athletic loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2502.10894)

- ❌ **[GaussGym - An open-source real-to-sim framework for learning locomotion from pixels](https://arxiv.org/abs/2510.15352)** `arXiv 2025.10` `SimToReal`
  Real-to-sim framework for learning locomotion from pixels.
  Links: [Paper](https://arxiv.org/abs/2510.15352)

- ❌ 🧍 🧱 **[PolySim - Multi-Simulator Dynamics Randomization for Humanoid Sim2Real](https://arxiv.org/abs/2510.01708)** `arXiv preprint` `Sim2Real`
  PolySim Authors.
  Trains across multiple simulators to randomize dynamics and shrink sim-to-real gap.
  Links: [Paper](https://arxiv.org/abs/2510.01708)

- ❌ **[Robot Trains Robot - Automatic Real-World Policy Adaptation and Learning for Humanoids](https://arxiv.org/abs/2508.12252)** `arXiv 2025.08` `SimToReal`
  Automatic real-world policy adaptation for humanoids.
  Links: [Paper](https://arxiv.org/abs/2508.12252)

- ❌ **[Sim-to-Real of Humanoid Locomotion Policies via Joint Torque Space Perturbation Injection](https://arxiv.org/abs/2504.06585)** `arXiv 2025.04` `SimToReal`
  Sim-to-real via joint-torque-space perturbations.
  Links: [Paper](https://arxiv.org/abs/2504.06585)

- ❌ 🤖 🧍 **[Denoising World Model Learning for Humanoid Locomotion](https://arxiv.org/abs/2408.14472)** `arXiv preprint` `Sim2Real`
  Xinyang Gu, et al..
  Denoising world-model RL pushes humanoid locomotion onto challenging terrains.
  Links: [Paper](https://arxiv.org/abs/2408.14472)

- ❌ **[Sim-to-Real Learning for Humanoid Box Loco-Manipulation](https://arxiv.org/abs/2310.03191)** `arXiv 2023.10` `SimToReal`
  Sim-to-real learning for humanoid box loco-manipulation.
  Links: [Paper](https://arxiv.org/abs/2310.03191)

- ❌ 🧱 **[Multi-AMP - Advanced Skills with Multiple Motion Priors](https://arxiv.org/abs/2203.14912)** `ICRA 2023` `Sim2Real`
  Eric Vollenweider, Marko Bjelonic, Victor Klemm, et al..
  Multiple motion priors in AMP for richer skill repertoire on legged robots.
  Links: [Paper](https://arxiv.org/abs/2203.14912)

- ❌ **[Robot Learning from Randomized Simulations - Survey](https://arxiv.org/abs/2111.00956)** `Frontiers in Robotics and AI` `Sim2Real`
  Fabio Muratore, Fabio Ramos, Greg Turk, Wenhao Yu, Michael Gienger, Jan Peters.
  Comprehensive survey of randomized-simulation methods for sim2real transfer.
  Links: [Paper](https://arxiv.org/abs/2111.00956)

- ❌ 🤖 **[Dynamics Randomization Revisited - Quadrupedal Locomotion Case Study](https://arxiv.org/abs/2011.02404)** `ICRA 2021` `Sim2Real`
  Ananye Agarwal, et al..
  Argues for selective, principled DR rather than blanket randomization.
  Links: [Paper](https://arxiv.org/abs/2011.02404)

- ❌ **[Learning Agile and Dynamic Motor Skills for Legged Robots](https://arxiv.org/abs/1901.08652)** `arXiv 2019.01` `SimToReal`
  Foundational sim-to-real for agile legged motor skills.
  Links: [Paper](https://arxiv.org/abs/1901.08652)


## Related Character Animation and Physics-Based Motion Generation (11)

- ⏳ 🧍 🧱 **[From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel](https://arxiv.org/abs/2612.14151)** `arXiv 2026.12` `simulated humanoid on a self-balancing wheel` `Physics-Anim`
  Aliasghar Arab et al..
  Uses manual-derived safety predicates and staged residual authority to learn humanoid riding while retaining earlier certified skills.
  Links: [Project](https://aliarb.github.io/humanoid-ride/) · [Paper](https://arxiv.org/abs/2612.14151)

- ⏳ 🧍 🧱 **[SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking](https://arxiv.org/abs/2612.14127)** `AAAI 2027 / arXiv 2026.12` `simulated humanoid character` `Physics-Anim`
  Yuhao Chen et al..
  Uses one relative lookahead target to steer a frozen latent motion prior through commanded paths and speeds.
  Links: [Project](https://yhc-1.github.io/SoLO/) · [Paper](https://arxiv.org/abs/2612.14127)

- ❌ 🤖 🧍 **[BFMTrack: Latent Sequence Optimization for Physics-Based Motion Tracking with Behavioral Foundation Models](https://arxiv.org/abs/2606.25056)** `arXiv 2026.06` `humanoid / physics character` `Physics-Anim`
  Thomas Rupf et al..
  Optimizes temporally correlated latent sequences so behavioral foundation models can track dense or sparse motion sequences and deploy on a real humanoid.
  Links: [Paper](https://arxiv.org/abs/2606.25056)

- ❌ 🧍 🧱 **[GPC: Large-Scale Generative Pretraining for Transferable Motor Control](https://arxiv.org/abs/2606.29148)** `arXiv 2026.06` `physics character / humanoid-like controller` `Physics-Anim`
  Yi Shi et al..
  Learns a tokenized motor-control vocabulary and autoregressive generative controller for reusable physics-based character control across motion clips and downstream tasks.
  Links: [Paper](https://arxiv.org/abs/2606.29148)

- ❌ 🧍 🧱 **[In-Context Model Predictive Generation: Open-Vocabulary Motion Synthesis from Language Models to Physics](https://arxiv.org/abs/2606.26981)** `arXiv 2026.06` `simulated humanoid / physics character` `Physics-Anim`
  Xiaomeng Fu et al..
  Uses an LLM planner and model-predictive physical feedback loop to generate open-vocabulary human motion that balances semantic fidelity and physical realism.
  Links: [Paper](https://arxiv.org/abs/2606.26981)

- ❌ **[Iterative Closed-Loop Motion Synthesis for Scaling the Capabilities of Humanoid Control](https://arxiv.org/abs/2602.21599)** `arXiv 2026.02` `Animation`
  Iterative closed-loop motion synthesis for humanoid control.
  Links: [Paper](https://arxiv.org/abs/2602.21599)

- ❌ 🧍 🧱 **[AMOR: Adaptive Character Control through Multi-Objective Reinforcement Learning](https://arxiv.org/abs/2505.23708)** `SIGGRAPH 2025` `sim-only humanoid` `Physics-Anim`
  Lucas Stadler, et al..
  Multi-objective RL adapts character behaviors across reward trade-offs at deployment time.
  Links: [Paper](https://arxiv.org/abs/2505.23708)

- ❌ **[Learning to Ball - Composing Policies for Long-Horizon Basketball Moves](https://arxiv.org/abs/2509.22442)** `arXiv 2025.09` `Animation`
  Composing policies for long-horizon basketball motions.
  Links: [Paper](https://arxiv.org/abs/2509.22442)

- ❌ **[MaskedManipulator - Versatile Whole-Body Control for Loco-Manipulation](https://arxiv.org/abs/2505.19086)** `arXiv 2025.05` `Animation`
  Versatile whole-body control with masked manipulator framework.
  Links: [Paper](https://arxiv.org/abs/2505.19086)

- ❌ **[PRIMAL - Physically Reactive and Interactive Motor Model for Avatar Learning](https://arxiv.org/abs/2503.17544)** `arXiv 2025.03` `Animation`
  Physically reactive interactive motor model for avatars.
  Links: [Paper](https://arxiv.org/abs/2503.17544)

- ❌ **[AdaptNet - Policy Adaptation for Physics-Based Character Control](https://dl.acm.org/doi/abs/10.1145/3618375)** `TOG 2023` `Animation`
  Policy adaptation for physics-based character control.
  Links: [Paper](https://dl.acm.org/doi/abs/10.1145/3618375)

