# Whole-Body Control & Loco-Manipulation (Humanoid) — 2022-2026

Curated list of ~50 papers on humanoid whole-body control (WBC) and loco-manipulation, with priority on 2024-2026.

Code-status legend: ⭐ Code | 🧩 Partial Code | 📦 Dataset | 🌐 Project Page | ⏳ Code Coming Soon | 🔁 Unofficial Code | ❌ No Code Found

---

## Weekly additions — 2026-11-27

- title: Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid
  authors: Rikuto Hidaka; Tsung-Yuan Chen; Kento Kawaharazuka
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.33828
  paper_url: https://arxiv.org/abs/2611.33828
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [heavy-object-transport, pivot-walking, reinforcement-learning, whole-body]
  robot_platform: physical humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns a single policy that coordinates stepping, balance, and object manipulation to pivot-walk a heavy box.
  why_it_matters: Demonstrates sustained hardware transport without direct object-state sensing rather than staged manipulation and walking.

- title: EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances
  authors: Yiming Zeng; Jiangyuxuan Dai; Yuheng Na; Tan Zhu Xuan; Zihan Lin; Xinfang Qi; Shijian Zhang; Chengqi Shi; Yihan Kuang; Zhide Zhong; Junjie He; Junfeng Li; Zimu Han; Naipeng Li; Haoang Li
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.32260
  paper_url: https://arxiv.org/abs/2611.32260
  project_url: https://egoloaf.github.io/
  code_url: https://github.com/EgoLoAF/EgoLoAF-Official
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [egocentric-demonstrations, hand-object-affordance, VLA, humanoid-data]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Converts egocentric video into humanoid actions and explicit hand-object affordances for VLA post-training without robot teleoperation data.
  why_it_matters: Releases a large converted demonstration corpus and reports near-teleoperation performance from human-video data alone.

- title: Ada-BFM: Adapting Behavior Foundation Models for Humanoid Scene Interaction
  authors: Furui Xu; Weishuai Zeng; Zirui Wang; Kangning Yin; Jiacheng Bao; Huayi Wang; Yingying Qin; Yufei Xue; Yang Tang; Zenghao Tang; Kailin Li; Jingbo Wang; Weinan Zhang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.31863
  paper_url: https://arxiv.org/abs/2611.31863
  project_url: https://ada-bfm.github.io/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [behavior-foundation-model, scene-interaction, adapter, whole-body-control]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adds a lightweight adapter to a behavior foundation model for shared terrain and object-interaction domains.
  why_it_matters: Preserves broad pretrained whole-body capability while specializing scene-dependent contacts in simulation and hardware.

- title: CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors
  authors: Lijun Han; Muyuan Ma; Zichen Wang; Siyuan Liu; Yuxi Liu; Yutong Wang; Bohao Zhang; Heng Zhou; Wei Sui
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.30449
  paper_url: https://arxiv.org/abs/2611.30449
  project_url: https://han-li-jun.github.io/CHAMP/index.html
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [whole-body-motion-prior, VLA, dexterous-manipulation, Unitree-G1]
  robot_platform: Unitree G1 with Dex3 hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Grounds a multi-source body-and-hand motion predictor with a coordination-oriented action expert for unified humanoid loco-manipulation.
  why_it_matters: Reports strong seven-task G1 hardware results, including a long-horizon popcorn-serving task.

- title: PushMimic: Learning Adaptive Humanoid Box Pushing via Dynamic Motion Augmentation and Reference Distillation
  authors: Yulun Zhuang; Hanyu Zhang; Jingyu Liu; Yanran Ding
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.30077
  paper_url: https://arxiv.org/abs/2611.30077
  project_url: https://silvery107.github.io/pushmimic/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [box-pushing, dynamic-motion-augmentation, reference-distillation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Augments one human reference with feasible mass-and-slope variants, then distills them into an adaptive G1 box-pushing controller.
  why_it_matters: Demonstrates continuous hardware pushing under substantial unobserved mass and incline shifts.

- title: CarlHOI: Counterfactual Predictive Imagination for Generalizable Multi-Humanoid Object Interaction under Constrained Environments
  authors: Wenjie Lin; Jin Wei-Kocsis
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.29749
  paper_url: https://arxiv.org/abs/2611.29749
  project_url: https://carlhoi.github.io/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [multi-humanoid, object-transport, world-model, counterfactual-planning]
  robot_platform: simulated humanoid teams
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses a relational world model to choose shared waypoint commands for obstacle-constrained cooperative humanoid transport.
  why_it_matters: Generalizes a four-humanoid controller to team sizes from two to ten without retraining.

- title: Latent Jacobian Steer: Eliciting Contact-Rich Out-of-Distribution Behaviors from Pretrained Humanoid Controllers
  authors: S K Swaminathan; Shivam Sood; Shreyansh Kansal; Chengyang He; Guillaume Adrien Sartoretti
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.27338
  paper_url: https://arxiv.org/abs/2611.27338
  project_url: https://latent-jacobian-steer.github.io/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [latent-steering, contact-rich-behavior, out-of-distribution, behavior-foundation-model]
  robot_platform: Unitree G1 simulator
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Maps action-space perturbation search through a local policy-Jacobian inverse to steer a frozen humanoid controller in latent space.
  why_it_matters: Produces contact-rich tasks such as doors, hurdles, and articulated-object interaction without retraining the base controller.

- title: BeyondEgo: Learning to Act Beyond Egocentric Perception via Humanoid Ego-Exo Foresight
  authors: Zhaoshan Yang; Chenglei Li; Haoyu Lei; Yutao Zhang; Yuyu Yang; Zhuo Chen; Ling Ding; Zhongxing Ren; Yi Gu; Heyang Zhang; Peng Su; Jin Pan
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.27047
  paper_url: https://arxiv.org/abs/2611.27047
  project_url: ""
  code_url: ""
  dataset_url: HELM benchmark
  category: Loco-Manipulation
  task_tags: [ego-exo, foresight, VLA, humanoid-benchmark, whole-body]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adds privileged dual-view future-feature supervision to an egocentric humanoid VLA and discards the foresight expert at deployment.
  why_it_matters: Introduces the HELM closed-loop benchmark and substantially improves robustness to held-out scene shifts.

- title: HumanPlus: Humanoid Shadowing and Imitation from Humans
  authors: Zipeng Fu, Qingqing Zhao, Qi Wu, Gordon Wetzstein, Chelsea Finn
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.10454
  paper_url: https://arxiv.org/abs/2406.10454
  project_url: https://humanoid-ai.github.io/
  code_url: https://github.com/MarkFzp/humanplus
  category: WBC
  task_tags: [shadowing, imitation, whole-body, manipulation]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Full-stack humanoid system that learns whole-body shadowing in sim from MoCap and trains autonomous skills via teleop demos.
  why_it_matters: Foundational open-source baseline for humanoid whole-body imitation; defines low-level shadowing + high-level skill (HIT) split widely reused since.

- title: H2O — Learning Human-to-Humanoid Real-Time Whole-Body Teleoperation
  authors: Tairan He, Zhengyi Luo, Wenli Xiao, et al.
  year: 2024
  venue: IROS 2024
  arxiv_id: 2403.04436
  paper_url: https://arxiv.org/abs/2403.04436
  project_url: https://human2humanoid.com/
  code_url: https://github.com/LeCAR-Lab/human2humanoid
  category: WBC
  task_tags: [teleoperation, motion-tracking, whole-body]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Real-time whole-body teleop using a single RGB camera with sim-to-real RL motion tracking.
  why_it_matters: First scalable RGB-only human-to-humanoid teleop pipeline; backbone for OmniH2O and HOVER lineage.

- title: OmniH2O — Universal and Dexterous Human-to-Humanoid Whole-Body Teleoperation and Learning
  authors: Tairan He, Zhengyi Luo, Xialin He, et al.
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.08858
  paper_url: https://arxiv.org/abs/2406.08858
  project_url: https://omni.human2humanoid.com/
  code_url: https://github.com/LeCAR-Lab/human2humanoid
  category: WBC
  task_tags: [teleop, dexterous, whole-body, autonomy]
  robot_platform: Unitree H1 + dexterous hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Universal kinematic-pose interface enabling VR, language, and RGB-driven full-body humanoid control plus autonomy.
  why_it_matters: Establishes pose-based universal command space adopted by HOVER/HumanPlus successors.

- title: HOVER — Versatile Neural Whole-Body Controller for Humanoid Robots
  authors: Tairan He, Wenli Xiao, Toru Lin, et al.
  year: 2024
  venue: ICRA 2025
  arxiv_id: 2410.21229
  paper_url: https://arxiv.org/abs/2410.21229
  project_url: https://hover-versatile-humanoid.github.io/
  code_url: https://github.com/NVlabs/HOVER
  category: WBC
  task_tags: [multi-mode, whole-body, motion-tracking]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Distills a motion-imitation teacher with command/proprio masking into a unified multi-mode whole-body controller.
  why_it_matters: Unifies joint, root, keypoint and SE(3) tracking modes in one policy; foundation of NVIDIA GR00T WBC stack.

- title: ExBody — Expressive Whole-Body Control for Humanoid Robots
  authors: Xuxin Cheng, Yandong Ji, Junming Chen, Ruihan Yang, Ge Yang, Xiaolong Wang
  year: 2024
  venue: RSS 2024
  arxiv_id: 2402.16796
  paper_url: https://arxiv.org/abs/2402.16796
  project_url: https://expressive-humanoid.github.io/
  code_url: https://github.com/chengxuxin/expressive-humanoid
  category: WBC
  task_tags: [expressive, motion-tracking, dance]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Decouples upper-body imitation from lower-body locomotion to produce expressive yet stable real-world humanoid behavior.
  why_it_matters: Earliest open RL recipe for expressive whole-body humanoid control; widely used baseline.

- title: ExBody2 — Advanced Expressive Humanoid Whole-Body Control
  authors: Mazeyu Ji, Xuanbin Peng, Fangchen Liu, Jialong Li, Ge Yang, Xuxin Cheng, Xiaolong Wang
  year: 2024
  venue: arXiv 2024
  arxiv_id: 2412.13196
  paper_url: https://arxiv.org/abs/2412.13196
  project_url: https://exbody2.github.io/
  code_url: ❌
  category: WBC
  task_tags: [motion-tracking, expressive, teacher-student]
  robot_platform: Unitree H1, Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Decouples velocity from keypoint tracking and uses a privileged teacher to produce high-fidelity dynamic whole-body motions.
  why_it_matters: Dramatically improves dynamic motion fidelity (running, crouching, dancing) over ExBody on multiple platforms.

- title: ASAP — Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills
  authors: Tairan He, Jiawei Gao, Wenli Xiao, et al.
  year: 2025
  venue: RSS 2025
  arxiv_id: 2502.01143
  paper_url: https://arxiv.org/abs/2502.01143
  project_url: https://agile.human2humanoid.com/
  code_url: https://github.com/LeCAR-Lab/ASAP
  category: WBC
  task_tags: [sim-to-real, agile, residual-dynamics]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Two-stage delta-action residual model that aligns sim and real physics for agile humanoid whole-body skills.
  why_it_matters: Sets sim-to-real SOTA for agile motions; influential residual-dynamics paradigm.

- title: HoST — Learning Humanoid Standing-up Control across Diverse Postures
  authors: Tao Huang, Junli Ren, Huayi Wang, et al.
  year: 2025
  venue: RSS 2025 (Best Systems Paper Finalist)
  arxiv_id: 2502.08378
  paper_url: https://arxiv.org/abs/2502.08378
  project_url: https://taohuang13.github.io/humanoid-standingup.github.io/
  code_url: https://github.com/InternRobotics/HoST
  category: WBC
  task_tags: [standing-up, recovery, contact-rich]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Multi-critic RL with motion regularization that learns posture-adaptive standing-up from arbitrary fallen postures.
  why_it_matters: Solves a critical robustness gap (getting up) overlooked by motion-tracking work.

- title: HOMIE — Humanoid Loco-Manipulation with Isomorphic Exoskeleton Cockpit
  authors: Qingwei Ben, et al. (InternRobotics / Shanghai AI Lab)
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2502.13013
  paper_url: https://arxiv.org/abs/2502.13013
  project_url: https://homietele.github.io/
  code_url: https://github.com/OpenRobotLab/OpenHomie
  category: Loco-Manip
  task_tags: [teleop, exoskeleton, loco-manipulation, height-tracking]
  robot_platform: Unitree H1, G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: $500 isomorphic exoskeleton cockpit + RL height-tracking lower-body policy enabling efficient humanoid loco-manipulation.
  why_it_matters: Open hardware+software combo that drastically lowers teleop barrier; data-flywheel pipeline.

- title: FALCON — Learning Force-Adaptive Humanoid Loco-Manipulation
  authors: Yuanhang Zhang, Yifu Yuan, Prajwal Gurunath, Tairan He, Shayegan Omidshafiei, Ali-akbar Agha-mohammadi, Marco Pavone, Yue Wang, Wenhao Yu, Guanya Shi
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2505.06776
  paper_url: https://arxiv.org/abs/2505.06776
  project_url: https://lecar-lab.github.io/falcon-humanoid/
  code_url: https://github.com/LeCAR-Lab/FALCON
  category: Loco-Manip
  task_tags: [force-adaptive, dual-agent, pushing, pulling]
  robot_platform: Unitree G1, Booster T1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Dual-agent RL with 3D force curriculum that decouples lower- and upper-body for force-robust humanoid loco-manipulation.
  why_it_matters: Best-in-class force-adaptive policy; cross-platform generalization (G1 + T1).

- title: AMO — Adaptive Motion Optimization for Hyper-Dexterous Humanoid Whole-Body Control
  authors: Jialong Li, Xuxin Cheng, Tianshu Huang, Shiqi Yang, Ri-Zhao Qiu, Xiaolong Wang
  year: 2025
  venue: RSS 2025
  arxiv_id: 2505.03738
  paper_url: https://arxiv.org/abs/2505.03738
  project_url: https://amo-humanoid.github.io/
  code_url: https://github.com/OpenTeleVision/AMO
  category: WBC
  task_tags: [whole-body, trajectory-optimization, dexterous]
  robot_platform: Unitree H1-2
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Hybrid sim-to-real RL + trajectory optimization for adaptive whole-body humanoid control with extreme reach.
  why_it_matters: Pushes WBC workspace beyond previous limits; integrates classical TO with learned policies.

- title: TWIST — Teleoperated Whole-Body Imitation System
  authors: Yanjie Ze, Zixuan Chen, João Pedro Araújo, Zi-ang Cao, Xue Bin Peng, Jiajun Wu, C. Karen Liu
  year: 2025
  venue: CoRL 2025
  arxiv_id: 2505.02833
  paper_url: https://arxiv.org/abs/2505.02833
  project_url: https://yanjieze.com/TWIST/
  code_url: https://github.com/YanjieZe/TWIST
  category: WBC
  task_tags: [teleoperation, whole-body, imitation, RL+BC]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Single neural controller combining RL+BC with privileged future frames for full-spectrum teleop on G1.
  why_it_matters: Fully open WBC + manipulation system; unifies expressive, locomotion, and manipulation skills.

- title: ALMI — Adversarial Locomotion and Motion Imitation for Humanoid Policy Learning
  authors: Hong Zhang, et al.
  year: 2025
  venue: NeurIPS 2025
  arxiv_id: 2504.14305
  paper_url: https://arxiv.org/abs/2504.14305
  project_url: https://almi-humanoid.github.io/
  code_url: https://github.com/TeleHuman/ALMI-Open
  category: WBC
  task_tags: [adversarial, upper-lower decoupling, dataset]
  robot_platform: Unitree H1-2
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Adversarial training between upper and lower body policies plus the ALMI-X language-trajectory dataset.
  why_it_matters: First language-trajectory aligned WBC dataset; introduces adversarial upper/lower decomposition.

- title: KungfuBot — Physics-Based Humanoid Whole-Body Control for Learning Highly-Dynamic Skills
  authors: Weiji Xie, Jinrui Han, Jiakun Zheng, et al.
  year: 2025
  venue: NeurIPS 2025
  arxiv_id: 2506.12851
  paper_url: https://arxiv.org/abs/2506.12851
  project_url: https://kungfu-bot.github.io/
  code_url: https://github.com/TeleHuman/PBHC
  category: WBC
  task_tags: [highly-dynamic, kungfu, dance, motion-tracking]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Physics-aware motion processing + adaptive curriculum for kungfu/dance-level dynamic humanoid skills.
  why_it_matters: Enables kicks/spins/tai-chi previously infeasible; bi-level optimization for adaptive tracking tolerance.

- title: SkillBlender — Towards Versatile Humanoid Whole-Body Loco-Manipulation via Skill Blending
  authors: Yuxuan Kuang, Haoran Geng, Amine Elhafsi, Tan-Dzung Do, Pieter Abbeel, Jitendra Malik, Marco Pavone, Yue Wang
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2506.09366
  paper_url: https://arxiv.org/abs/2506.09366
  project_url: https://usc-gvl.github.io/SkillBlender/
  code_url: https://github.com/Humanoid-SkillBlender/SkillBlender
  category: Loco-Manip
  task_tags: [hierarchical, skill-blending, benchmark]
  robot_platform: Unitree H1, G1, Fourier GR1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Hierarchical RL pretraining of primitive skills, dynamically blended for diverse loco-manip tasks plus SkillBench benchmark.
  why_it_matters: Cross-embodiment WBC benchmark + reusable primitive skill library.

- title: VisualMimic — Visual Humanoid Loco-Manipulation via Motion Tracking and Generation
  authors: Shaofeng Yin, Yanjie Ze, Hong-Xing Yu, C. Karen Liu, Jiajun Wu
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2509.20322
  paper_url: https://arxiv.org/abs/2509.20322
  project_url: https://visualmimic.github.io/
  code_url: https://github.com/visualmimic/VisualMimic
  category: Loco-Manip
  task_tags: [vision, hierarchical, kicking, dribbling, box-lifting]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Egocentric vision + low-level keypoint tracker + high-level keypoint generator for visual humanoid loco-manipulation.
  why_it_matters: Demonstrates outdoor box-lifting, dribbling, and kicking with zero-shot sim-to-real.

- title: VIRAL — Visual Sim-to-Real at Scale for Humanoid Loco-Manipulation
  authors: Anonymous (NVIDIA / collaborators)
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2511.15200
  paper_url: https://arxiv.org/abs/2511.15200
  project_url: https://viral-humanoid.github.io/
  code_url: ⏳
  category: Loco-Manip
  task_tags: [vision, sim-to-real, large-scale, RGB]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Teacher-student delta-action framework that distills RGB visuomotor policies from massive simulation tiles.
  why_it_matters: 54-cycle continuous loco-manipulation; near-teleoperator level pure-vision performance.

- title: WholeBodyVLA — Towards Unified Latent VLA for Whole-Body Loco-Manipulation Control
  authors: OpenDriveLab team
  year: 2025
  venue: ICLR 2026
  arxiv_id: 2512.11047
  paper_url: https://arxiv.org/abs/2512.11047
  project_url: https://opendrivelab.com/WholeBodyVLA/
  code_url: https://github.com/OpenDriveLab/WholebodyVLA
  category: Loco-Manip
  task_tags: [VLA, latent-action, large-space, egocentric-video]
  robot_platform: AgiBot X2
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Unified latent VLA framework learning loco-manipulation from action-free egocentric videos for large-space mobility.
  why_it_matters: One of the first large-space humanoid loco-manip VLAs; +21-24% over prior baselines.

- title: OmniRetarget — Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation and Scene Interaction
  authors: Lujie Yang, Xiaoyu Huang, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2509.26633
  paper_url: https://arxiv.org/abs/2509.26633
  project_url: https://omniretarget.github.io/
  code_url: https://github.com/OmniRetarget/OmniRetarget
  category: Loco-Manip
  task_tags: [retargeting, dataset, scene-interaction, parkour]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code & 📦 Dataset
  one_line: Interaction-mesh based retargeting that preserves contact relationships, enabling 30-second parkour and loco-manip on G1.
  why_it_matters: Dataset+method combo unlocking long-horizon humanoid skills with simple rewards; HF dataset release.

- title: BeyondMimic — From Motion Tracking to Versatile Humanoid Control via Guided Diffusion
  authors: Takara Truong, Michael Liu, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2508.08241
  paper_url: https://arxiv.org/abs/2508.08241
  project_url: https://beyondmimic.github.io/
  code_url: https://github.com/HybridRobotics/whole_body_tracking
  category: WBC
  task_tags: [diffusion-policy, agile, cartwheel, sprinting]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Guided-diffusion policy that goes beyond motion mimicry to zero-shot task-conditioned humanoid control.
  why_it_matters: Single setup masters cartwheels, flip-kicks, sprints; SOTA agile motion quality.

- title: DreamControl — Human-Inspired Whole-Body Humanoid Control for Scene Interaction via Guided Diffusion
  authors: Wenshuai Zhao, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2509.14353
  paper_url: https://arxiv.org/abs/2509.14353
  project_url: https://dreamcontrol-humanoid.github.io/
  code_url: ⏳
  category: Loco-Manip
  task_tags: [diffusion-prior, scene-interaction, drawer, button]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Diffusion prior on human motion guides RL to discover whole-body scene-interaction skills (drawer, button, kick, jump, sit).
  why_it_matters: 11-task scene-interaction suite combining lower+upper body manipulation.

- title: ULC — A Unified and Fine-Grained Controller for Humanoid Loco-Manipulation
  authors: Wandong Sun, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2507.06905
  paper_url: https://arxiv.org/abs/2507.06905
  project_url: https://ulc-humanoid.github.io/
  code_url: ❌
  category: Loco-Manip
  task_tags: [unified-controller, fine-grained, end-effector]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Single unified controller jointly tracking root velocity, height, base orientation, and 6D end-effector pose.
  why_it_matters: Replaces multi-policy decomposition with one fine-grained controller for loco-manipulation.

- title: R2S2 — Unleashing Humanoid Reaching Potential via Real-world-Ready Skill Space
  authors: Zhikai Zhang, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2505.10918
  paper_url: https://arxiv.org/abs/2505.10918
  project_url: https://zzk273.github.io/R2S2/
  code_url: ❌
  category: Loco-Manip
  task_tags: [skill-space, VLM-planner, reaching]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Real-world-ready skill space with VLM-driven modular planner sequencing locomotion and manipulation primitives.
  why_it_matters: Greatly expanded humanoid reaching workspace through learned skill space.

- title: GR00T N1 — An Open Foundation Model for Generalist Humanoid Robots
  authors: NVIDIA GEAR Lab
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2503.14734
  paper_url: https://arxiv.org/abs/2503.14734
  project_url: https://research.nvidia.com/labs/gear/gr00t-n1/
  code_url: https://github.com/NVIDIA/Isaac-GR00T
  category: Loco-Manip
  task_tags: [VLA, foundation-model, cross-embodiment]
  robot_platform: Fourier GR1, multiple humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Open VLA foundation model for humanoids trained on egocentric videos + sim/real trajectories + synthetic data.
  why_it_matters: First open humanoid foundation model; basis of N1.5/N1.6/N1.7 lineage.

- title: GR00T-WBC — NVIDIA GR00T Whole-Body Control
  authors: NVIDIA Robotics Research
  year: 2025
  venue: NVIDIA technical release
  arxiv_id: N/A
  paper_url: https://github.com/NVlabs/GR00T-WholeBodyControl
  project_url: https://github.com/NVlabs/GR00T-WholeBodyControl
  code_url: https://github.com/NVlabs/GR00T-WholeBodyControl
  category: WBC
  task_tags: [decoupled-WBC, VLA-integration, cross-embodiment]
  robot_platform: Multiple humanoids (Unitree, Fourier, etc.)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Unified open WBC platform combining decoupled controllers used by GR00T N1.5/N1.6 and GEAR-SONIC.
  why_it_matters: Production-ready open WBC stack consolidating recent humanoid control research.

- title: WoCoCo — Learning Whole-Body Humanoid Control with Sequential Contacts
  authors: Chong Zhang, Wenli Xiao, Tairan He, Guanya Shi
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.06005
  paper_url: https://arxiv.org/abs/2406.06005
  project_url: https://lecar-lab.github.io/wococo/
  code_url: ❌
  category: Loco-Manip
  task_tags: [contact-rich, parkour, box-manipulation, climbing]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Decomposes contact-rich tasks into sequential contact stages, unlocking jumping, box loco-manip, dancing, climbing.
  why_it_matters: General contact-stage framework spanning humanoid + 22-DoF dinosaur robot; pioneering loco-manip recipe.

- title: BiGym — A Demo-Driven Mobile Bi-Manual Manipulation Benchmark
  authors: Nikita Chernyadev, Nicholas Backshall, Xiao Ma, Yunfan Lu, Younggyo Seo, Stephen James
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2407.07788
  paper_url: https://arxiv.org/abs/2407.07788
  project_url: https://chernyadev.github.io/bigym/
  code_url: https://github.com/chernyadev/bigym
  category: Loco-Manip
  task_tags: [benchmark, bimanual, mobile-manip]
  robot_platform: Unitree H1 (sim)
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: 40-task humanoid bimanual mobile manipulation benchmark with sparse rewards + 50 VR-collected demos per task.
  why_it_matters: Fills a key humanoid IL/RL benchmark gap covering whole-body & bimanual modes.

- title: HumanoidBench — Simulated Humanoid Benchmark for Whole-Body Locomotion and Manipulation
  authors: Carmelo Sferrazza, Dun-Ming Huang, Xingyu Lin, Youngwoon Lee, Pieter Abbeel
  year: 2024
  venue: RSS 2024
  arxiv_id: 2403.10506
  paper_url: https://arxiv.org/abs/2403.10506
  project_url: https://humanoid-bench.github.io/
  code_url: https://github.com/carlosferrazza/humanoid-bench
  category: WBC
  task_tags: [benchmark, simulation, whole-body, dexterous]
  robot_platform: Unitree H1, Digit (sim)
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: First simulated humanoid benchmark with 27 whole-body tasks (15 manipulation + 12 locomotion) and tactile sensing.
  why_it_matters: Standard humanoid WBC benchmark adopted by many follow-up works.

- title: Mobile ALOHA — Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation
  authors: Zipeng Fu, Tony Z. Zhao, Chelsea Finn
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2401.02117
  paper_url: https://arxiv.org/abs/2401.02117
  project_url: https://mobile-aloha.github.io/
  code_url: https://github.com/MarkFzp/mobile-aloha
  category: Loco-Manip
  task_tags: [bimanual, mobile-manip, teleop]
  robot_platform: Custom mobile ALOHA
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: false
  code_status: ⭐ Code
  one_line: $32k whole-body teleop platform enabling bimanual mobile manipulation with co-trained imitation policies.
  why_it_matters: Reference design for low-cost mobile bimanual data collection; spawned an entire research line.

- title: ALOHA Unleashed — A Simple Recipe for Robot Dexterity
  authors: Tony Z. Zhao, Jonathan Tompson, Danny Driess, et al.
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2410.13126
  paper_url: https://arxiv.org/abs/2410.13126
  project_url: https://aloha-unleashed.github.io/
  code_url: ❌
  category: Loco-Manip
  task_tags: [bimanual, dexterous, diffusion-policy, large-data]
  robot_platform: ALOHA 2
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: false
  code_status: 🌐 Project Page
  one_line: 26k+ demos + diffusion policies enable challenging bimanual deformable-object and contact-rich manipulation.
  why_it_matters: Shows scaling demos + expressive policy class is sufficient for hard bimanual dexterity.

- title: UMI on Legs — Making Manipulation Policies Mobile with Manipulation-Centric Whole-body Controllers
  authors: Huy Ha, Yihuai Gao, Zipeng Fu, Jie Tan, Shuran Song
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2407.10353
  paper_url: https://arxiv.org/abs/2407.10353
  project_url: https://umi-on-legs.github.io/
  code_url: https://github.com/real-stanford/umi-on-legs
  category: Loco-Manip
  task_tags: [quadruped, mobile-manip, sim-to-real, end-effector-tracking]
  robot_platform: Unitree B1 + arm
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Plug fixed-base UMI manipulation policies onto a quadruped via a manipulation-centric whole-body controller.
  why_it_matters: Cleanly decouples task data from embodiment; cross-embodiment zero-shot transfer.

- title: Visual Whole-Body Control for Legged Loco-Manipulation
  authors: Minghuan Liu, Zixuan Chen, Xuxin Cheng, Yandong Ji, Ri-Zhao Qiu, Ruihan Yang, Xiaolong Wang
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2403.16967
  paper_url: https://arxiv.org/abs/2403.16967
  project_url: https://wholebody-b1.github.io/
  code_url: https://github.com/Ericonaldo/visual_wholebody
  category: Loco-Manip
  task_tags: [quadruped, vision, whole-body, end-effector]
  robot_platform: Unitree B1 + Z1
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Hierarchical vision-driven whole-body control achieving >70% success on prehensile and dynamic loco-manipulation.
  why_it_matters: Reference architecture (low-level WBC + high-level visual policy) for legged loco-manipulation.

- title: Helpful DoggyBot — Open-World Object Fetching using Legged Robots and Vision-Language Models
  authors: Qi Wu, Zipeng Fu, Xuxin Cheng, Xiaolong Wang, Chelsea Finn
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2410.00231
  paper_url: https://arxiv.org/abs/2410.00231
  project_url: https://helpful-doggybot.github.io/
  code_url: ❌
  category: Loco-Manip
  task_tags: [quadruped, VLM, open-world, fetching]
  robot_platform: Unitree Go2 + 1-DoF gripper
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: 1-DoF "biting" gripper + RL whole-body controller + VLM planner for zero-shot open-world fetching.
  why_it_matters: Minimal hardware + foundation models suffice for indoor mobile manipulation.

- title: Pedipulate — Enabling Manipulation Skills using a Quadruped Robot's Leg
  authors: Philip Arm, Mayank Mittal, Hendrik Kolvenbach, Marco Hutter
  year: 2024
  venue: ICRA 2024
  arxiv_id: 2402.10837
  paper_url: https://arxiv.org/abs/2402.10837
  project_url: https://sites.google.com/leggedrobotics.com/pedipulate
  code_url: ❌
  category: Loco-Manip
  task_tags: [quadruped, pedipulation, door-opening]
  robot_platform: ANYmal D
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: One-foot RL position-tracking policy enabling whole-body pedipulation (doors, sample collection, pushing) on ANYmal.
  why_it_matters: Pioneers the "leg-as-arm" pedipulation paradigm with emergent gait.

- title: Humanoid Parkour Learning
  authors: Ziwen Zhuang, Shenzhe Yao, Hang Zhao
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.10759
  paper_url: https://arxiv.org/abs/2406.10759
  project_url: https://humanoid4parkour.github.io/
  code_url: https://github.com/ZiwenZhuang/parkour
  category: WBC
  task_tags: [parkour, vision, jumping]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: End-to-end vision-based whole-body parkour policy: jumping platforms, hurdles, 0.8m gaps, 1.8 m/s running.
  why_it_matters: First end-to-end perceptive humanoid parkour without motion priors.

- title: Learning Humanoid Locomotion with Perceptive Internal Model
  authors: Junfeng Long, Junli Ren, Moji Shi, Zirui Wang, Tao Huang, Ping Luo, Jiangmiao Pang
  year: 2024
  venue: ICRA 2025
  arxiv_id: 2411.14386
  paper_url: https://arxiv.org/abs/2411.14386
  project_url: https://junfeng-long.github.io/PIM/
  code_url: https://github.com/OpenRobotLab/HIMLoco
  category: WBC
  task_tags: [locomotion, perception, elevation-map]
  robot_platform: Unitree H1, G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Perceptive Internal Model on elevation maps generalizes single-stage perceptive locomotion across humanoid platforms.
  why_it_matters: Single recipe transfers across humanoids; production-ready perceptive locomotion.

- title: Catch It! — Learning to Catch in Flight with Mobile Dexterous Hands
  authors: Yuanhang Zhang, Tianhai Liang, Zhenyang Chen, Yanjie Ze, Huazhe Xu
  year: 2024
  venue: ICRA 2025
  arxiv_id: 2409.10319
  paper_url: https://arxiv.org/abs/2409.10319
  project_url: https://mobile-dex-catch.github.io/
  code_url: https://github.com/hang0610/Catch_It
  category: Loco-Manip
  task_tags: [catching, dynamic, mobile-base, dexterous]
  robot_platform: Mobile base + arm + 12-DoF hand
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Two-stage RL whole-body-control catching policy that achieves ~80% sim catch success on diverse trajectories.
  why_it_matters: Dynamic in-flight catch with mobile + dexterous hand; rare WBC dynamic-manip benchmark.

- title: Whole-Body Dynamic Throwing with Legged Manipulators
  authors: Humphrey Munn, et al.
  year: 2024
  venue: arXiv 2024
  arxiv_id: 2410.05681
  paper_url: https://arxiv.org/abs/2410.05681
  project_url: https://www.humphreymunn.com/whole-body-dynamic-throwing
  code_url: ❌
  category: Loco-Manip
  task_tags: [throwing, dynamic, curriculum, quadruped-arm]
  robot_platform: ANYmal + arm
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Unified RL controller for base+arm leveraging curriculum to fuse locomotion and manipulation advantages for throwing.
  why_it_matters: Demonstrates whole-body throwing with extended workspace via locomotion assist.

- title: Open-TeleVision — Teleoperation with Immersive Active Visual Feedback
  authors: Xuxin Cheng, Jialong Li, Shiqi Yang, Ge Yang, Xiaolong Wang
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2407.01512
  paper_url: https://arxiv.org/abs/2407.01512
  project_url: https://robot-tv.github.io/
  code_url: https://github.com/OpenTeleVision/TeleVision
  category: WBC
  task_tags: [teleop, VR, stereoscopic, bimanual]
  robot_platform: Unitree H1, Fourier GR1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ⭐ Code
  one_line: VR-based stereoscopic teleop with active head tracking, validated on H1 + GR1 with imitation learning.
  why_it_matters: Open-source VR teleop foundation enabling humanoid manipulation data collection at scale.

- title: ACE — A Cross-Platform Visual-Exoskeletons System for Low-Cost Dexterous Teleoperation
  authors: Shiqi Yang, Minghuan Liu, Yuzhe Qin, Runyu Ding, Jialong Li, Xuxin Cheng, Ruihan Yang, Sha Yi, Xiaolong Wang
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2408.11805
  paper_url: https://arxiv.org/abs/2408.11805
  project_url: https://ace-teleop.github.io/
  code_url: https://github.com/ACETeleop/ACETeleop
  category: WBC
  task_tags: [teleop, exoskeleton, cross-embodiment]
  robot_platform: H1 + Inspire, Xarm + Ability, GR-1, Franka, B1+Z1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ⭐ Code
  one_line: Cross-platform visual-exoskeleton teleop generalizing to humanoid hands, arms, grippers, and quadruped-grippers.
  why_it_matters: Defines the low-cost cross-embodiment teleop standard.

- title: OKAMI — Teaching Humanoid Robots Manipulation Skills through Single Video Imitation
  authors: Jinhan Li, Yifeng Zhu, Yuqi Xie, Zhenyu Jiang, Mingyo Seo, Georgios Pavlakos, Yuke Zhu
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2410.11792
  paper_url: https://arxiv.org/abs/2410.11792
  project_url: https://ut-austin-rpl.github.io/OKAMI/
  code_url: ❌
  category: WBC
  task_tags: [video-imitation, object-aware, retargeting]
  robot_platform: Fourier GR1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: 🌐 Project Page
  one_line: Two-stage single-video imitation: open-world plan + object-aware retargeting + closed-loop visuomotor policy (~79%).
  why_it_matters: Low-data humanoid manipulation pipeline avoiding teleop demos.

- title: Generalizable Humanoid Manipulation with 3D Diffusion Policies (iDP3)
  authors: Yanjie Ze, Zixuan Chen, Wenhao Yu, Tony Z. Zhao, Jiajun Wu, C. Karen Liu, Jia Deng, Jiajun Wu
  year: 2024
  venue: IROS 2025
  arxiv_id: 2410.10803
  paper_url: https://arxiv.org/abs/2410.10803
  project_url: https://humanoid-manipulation.github.io/
  code_url: https://github.com/YanjieZe/Improved-3D-Diffusion-Policy
  category: Loco-Manip
  task_tags: [3D-diffusion, manipulation, humanoid]
  robot_platform: Fourier GR1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ⭐ Code
  one_line: Improved 3D Diffusion Policy enabling generalizable humanoid manipulation from a small set of demonstrations.
  why_it_matters: Strong open baseline for humanoid manipulation policies; widely adopted.

- title: π0.5 — A Vision-Language-Action Model with Open-World Generalization
  authors: Physical Intelligence team
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2504.16054
  paper_url: https://arxiv.org/abs/2504.16054
  project_url: https://www.pi.website/blog/pi05
  code_url: https://github.com/Physical-Intelligence/openpi
  category: Loco-Manip
  task_tags: [VLA, mobile-manip, open-world, generalization]
  robot_platform: Mobile bimanual platforms
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: false
  code_status: 🧩 Partial Code
  one_line: VLA with broad cross-task co-training enabling 10-15-min mobile manipulation in unseen homes.
  why_it_matters: Sets the bar for open-world generalist manipulation; available openpi weights/runtime.

- title: Pi0 — A Vision-Language-Action Flow Model for General Robot Control
  authors: Kevin Black, Noah Brown, Danny Driess, et al. (Physical Intelligence)
  year: 2024
  venue: arXiv 2024
  arxiv_id: 2410.24164
  paper_url: https://arxiv.org/abs/2410.24164
  project_url: https://www.pi.website/blog/pi0
  code_url: https://github.com/Physical-Intelligence/openpi
  category: Loco-Manip
  task_tags: [VLA, flow-matching, generalist]
  robot_platform: 7 platforms / 68 tasks
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: false
  code_status: ⭐ Code
  one_line: VLA flow-matching policy delivering generalist dexterous robot control across 7 robots / 68 tasks.
  why_it_matters: Most influential general robot policy of 2024-25; open weights via openpi.

- title: COLA — Learning Human-Humanoid Coordination for Collaborative Object Carrying
  authors: Yanwen Zou, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2510.14293
  paper_url: https://arxiv.org/abs/2510.14293
  project_url: https://collaborative-cola.github.io/
  code_url: ❌
  category: Loco-Manip
  task_tags: [collaboration, carrying, human-robot]
  robot_platform: Unitree H1-2
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Coordination policy for human-humanoid collaborative object carrying along straight/curved trajectories.
  why_it_matters: Real user study (23 participants) showing humanoids as physical partners.

- title: Kinematics-Aware Multi-Policy RL for Force-Capable Humanoid Loco-Manipulation
  authors: Anonymous
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2511.21169
  paper_url: https://arxiv.org/abs/2511.21169
  project_url: https://hugging-physics.github.io/KAMP/
  code_url: ❌
  category: Loco-Manip
  task_tags: [force, cart-pushing, multi-policy]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Three-stage decoupled training (upper / lower / delta-command) enabling 4 kg carry and 112.8 kg cart-push on G1.
  why_it_matters: Achieves heavy-payload loco-manipulation by explicitly modeling kinematic feedback.

- title: StageACT — Stage-Conditioned Imitation for Robust Humanoid Door Opening
  authors: Anonymous
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2509.13200
  paper_url: https://arxiv.org/abs/2509.13200
  project_url: https://stageact.github.io/
  code_url: ❌
  category: Loco-Manip
  task_tags: [door-opening, IL, stage-conditioned]
  robot_platform: Humanoid (office)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: 🌐 Project Page
  one_line: Stage-conditioned imitation learning that more than doubles door-opening success on unseen doors (55%).
  why_it_matters: Tackles partial observability in real office humanoid loco-manipulation.

- title: Opening the Sim-to-Real Door for Humanoid Pixel-to-Action Policy Transfer
  authors: Anonymous
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2512.01061
  paper_url: https://arxiv.org/abs/2512.01061
  project_url: ❌
  code_url: ❌
  category: Loco-Manip
  task_tags: [door-opening, RGB, GRPO, articulated]
  robot_platform: Humanoid (RGB)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌
  one_line: Teacher-student-bootstrap + GRPO yielding RGB-only zero-shot diverse door-opening, beating teleop by 31.7%.
  why_it_matters: First humanoid sim-to-real RGB policy for diverse articulated loco-manipulation.

- title: Human2LocoMan — Learning Versatile Quadrupedal Manipulation with Human Pretraining
  authors: Yaru Niu, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2506.16475
  paper_url: https://arxiv.org/abs/2506.16475
  project_url: https://human2bots.github.io/
  code_url: https://github.com/Hi-DAVID/Human2LocoMan
  category: Loco-Manip
  task_tags: [quadruped, human-pretraining, cross-embodiment]
  robot_platform: LocoMan (Unitree Go1 + arm)
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Cross-embodiment data collection + learning that pretrains on humans before transferring to a quadruped manipulator.
  why_it_matters: Demonstrates human data scaling for quadruped loco-manipulation.

- title: LocoMan — Advancing Versatile Quadrupedal Dexterity with Lightweight Loco-Manipulators
  authors: Changyi Lin, et al.
  year: 2024
  venue: IROS 2024
  arxiv_id: 2403.18197
  paper_url: https://arxiv.org/abs/2403.18197
  project_url: https://linchangyi1.github.io/LocoMan/
  code_url: https://github.com/linchangyi1/LocoMan
  category: Loco-Manip
  task_tags: [quadruped, manipulator, loco-manip]
  robot_platform: Unitree Go1 + light arms
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Open quadruped + lightweight arms platform with multi-mode loco-manipulation skills.
  why_it_matters: De facto open hardware for quadruped manipulation research.

- title: MoMa-LLM — Language-Grounded Dynamic Scene Graphs for Interactive Object Search with Mobile Manipulation
  authors: Daniel Honerkamp, Martin Büchner, Fabien Despinoy, Tim Welschehold, Abhinav Valada
  year: 2024
  venue: RA-L 2024
  arxiv_id: 2403.08605
  paper_url: https://arxiv.org/abs/2403.08605
  project_url: https://moma-llm.cs.uni-freiburg.de/
  code_url: https://github.com/robot-learning-freiburg/MoMa-LLM
  category: Loco-Manip
  task_tags: [LLM, mobile-manip, scene-graph, search]
  robot_platform: Mobile manipulator (sim/real)
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: ⭐ Code
  one_line: LLM-grounded dynamic scene graphs for open-vocabulary interactive object search with mobile manipulation.
  why_it_matters: Practical LLM-driven mobile manipulation baseline; open code.

- title: HumanoidExo — Scalable Whole-Body Humanoid Manipulation via Wearable Exoskeleton
  authors: Anonymous
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2510.03022
  paper_url: https://arxiv.org/abs/2510.03022
  project_url: https://humanoidexo.github.io/
  code_url: ❌
  category: WBC
  task_tags: [exoskeleton, data-collection, whole-body]
  robot_platform: Humanoid (general)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: 🌐 Project Page
  one_line: Wearable exoskeleton enabling scalable humanoid whole-body manipulation data collection.
  why_it_matters: Lower-cost path to large-scale whole-body humanoid demos.

- title: BumbleBee (BB) — Expert-Generalist Whole-Body Humanoid Control
  authors: BeingBeyond team
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2510.25241
  paper_url: https://arxiv.org/abs/2510.25241
  project_url: https://beingbeyond.github.io/BumbleBee/
  code_url: ❌
  category: WBC
  task_tags: [generalist, expert-distillation, sim-to-real]
  robot_platform: Humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Motion-cluster experts distilled into a unified generalist whole-body controller with delta-action sim-to-real.
  why_it_matters: Combines clustering, residual sim-to-real, and expert-generalist distillation in one stack.

- title: Hierarchical Vision-Language Planning for Multi-Step Humanoid Manipulation
  authors: Anonymous
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2506.22827
  paper_url: https://arxiv.org/abs/2506.22827
  project_url: ❌
  code_url: ❌
  category: Loco-Manip
  task_tags: [VLM, planning, multi-step, humanoid]
  robot_platform: Humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌
  one_line: Hierarchical VLM planner that orchestrates multi-step humanoid manipulation primitives.
  why_it_matters: Pairs VLM-level planning with low-level WBC for long-horizon tasks.

- title: Humanoid Locomotion and Manipulation: Current Progress and Challenges
  authors: Zhaoyuan Gu, Junheng Li, Wenlan Shen, et al.
  year: 2025
  venue: arXiv 2025 (Survey)
  arxiv_id: 2501.02116
  paper_url: https://arxiv.org/abs/2501.02116
  project_url: ❌
  code_url: ❌
  category: WBC
  task_tags: [survey, locomotion, manipulation]
  robot_platform: N/A
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌
  one_line: Comprehensive 2025 survey of humanoid locomotion and manipulation control, planning, and learning.
  why_it_matters: Authoritative reference and roadmap for the loco-manip field.

- title: ARMOR — Egocentric Perception for Humanoid Robot Collision Avoidance and Motion Planning
  authors: Daehwa Kim, et al.
  year: 2024
  venue: arXiv 2024
  arxiv_id: 2412.00396
  paper_url: https://arxiv.org/abs/2412.00396
  project_url: https://arxiv.org/abs/2412.00396
  code_url: ❌
  category: WBC
  task_tags: [egocentric-perception, motion-planning, collision]
  robot_platform: Humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌
  one_line: Distributed wearable depth sensors + transformer policy for humanoid collision-aware whole-body motion.
  why_it_matters: Tackles dense-environment safe whole-body motion planning.

- title: PARC — Physics-based Augmentation with RL for Character Controllers
  authors: Michael Xu, Yi Shi, KangKang Yin, Xue Bin Peng
  year: 2025
  venue: SIGGRAPH 2025
  arxiv_id: 2505.04002
  paper_url: https://arxiv.org/abs/2505.04002
  project_url: https://michaelx.io/parc/
  code_url: https://github.com/michaelx-research/parc
  category: WBC
  task_tags: [character-control, terrain, augmentation]
  robot_platform: Simulated character / humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Iterative ML+physics augmentation expanding terrain traversal repertoire of physics-based humanoid characters.
  why_it_matters: Bridge between graphics character control and humanoid robot terrain skills.

- title: Visual Imitation Enables Contextual Humanoid Control (VideoMimic)
  authors: Arthur Allshire, Hongsuk Choi, Junyi Zhang, et al.
  year: 2025
  venue: arXiv 2025
  arxiv_id: 2505.03729
  paper_url: https://arxiv.org/abs/2505.03729
  project_url: https://www.videomimic.net/
  code_url: https://github.com/HybridRobotics/VideoMimic
  category: WBC
  task_tags: [video-imitation, terrain, contextual]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Reconstructs human motion + terrain from video to train context-aware humanoid policies (stair-climb, sit, terrain).
  why_it_matters: Couples vision-based environment reconstruction with whole-body policy learning.

- title: Learning Getting-Up Policies for Real-World Humanoid Robots
  authors: Xialin He, Runpei Dong, Zixuan Chen, Saurabh Gupta
  year: 2025
  venue: RSS 2025
  arxiv_id: 2502.12152
  paper_url: https://arxiv.org/abs/2502.12152
  project_url: https://humanoid-getup.github.io/
  code_url: ❌
  category: WBC
  task_tags: [getting-up, contact-rich, two-stage RL]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Two-stage curriculum + posture-conditioned RL learning robust real-world humanoid getting-up.
  why_it_matters: Complementary view to HoST; rigorous outdoor + indoor evaluation.

- title: SigLoMa — Learning Open-World Quadrupedal Loco-Manipulation from Ego-Centric Vision
  authors: Shiyi Chen; Haiyi Liu; Mingye Yang; Jiaqi Zhang; Debing Zhang
  year: 2026
  venue: arXiv 2026.05
  arxiv_id: 2605.03846
  paper_url: https://arxiv.org/abs/2605.03846
  project_url: https://11chens.github.io/SigLoMa/
  code_url: ""
  category: Loco-Manipulation
  task_tags: [quadruped, ego-centric, sigma-points, kalman-filter, active-sampling, open-vocabulary]
  robot_platform: quadruped
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Sigma-Points geometric representation + ego-centric Kalman filter and active-sampling curriculum for open-world pick-and-place from 5Hz detector.
  why_it_matters: Tsinghua quadrupedal loco-manipulation that approaches expert teleop performance using only ego-centric vision; methodology likely transfers to humanoid arms.

- title: BifrostUMI — Bridging Robot-Free Demonstrations and Humanoid Whole-Body Manipulation
  authors: Chenhao Yu; Hongwu Wang; Youhao Hu; Jiachen Zhang; Yuanyuan Li; Shaqi Luo
  year: 2026
  venue: arXiv 2026.05
  arxiv_id: 2605.03452
  paper_url: https://arxiv.org/abs/2605.03452
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [robot-free-data, VR, keypoint-trajectories, wrist-camera, whole-body-manipulation, retargeting]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: Lightweight VR + wrist-camera demo-collection pipeline that predicts future keypoint trajectories and retargets them to humanoid whole-body control.
  why_it_matters: Pushes humanoid manipulation data scaling beyond teleoperation by using portable VR-only capture; complements UMI / Humanoid Manipulation Interface line.

- title: WT-UMI: Tactile-based Whole-Body Manipulation via Force-Supervised Contact-Aware Planning
  authors: Jaehwi Jang; Zhaoyuan Gu; Alfred Cueva; Zimeng Chai; Junjie Sheng; Thong Nguyen; Himank Galundia; Yifan Wu; Huishu Xue; Isaac Legene; Ojas Mediratta; Davin Doan
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.13232
  paper_url: https://arxiv.org/abs/2606.13232
  project_url: https://wt-umi.github.io/WTUMI/
  code_url: ""
  category: Loco-Manipulation
  task_tags: [tactile, force-supervised, contact-aware, teleoperation, whole-body-manipulation]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Wearable tactile interface and force-conditioned target-pose correction for whole-body manipulation of bulky or shared-load objects.
  why_it_matters: Makes contact force a first-class signal for humanoid whole-body imitation instead of an implicit side effect.

- title: GenHOI: Contact-Aware Humanoid-Object Interaction by Imitating Generated Videos without Task-Specific Training
  authors: Zhihai Bi; Qiang Zhang; Guoyang Zhao; Jiahang Cao; Xueyin Luo; Yushan Zhang; Jinglan Xu; Ruoyu Geng; Yulin Li; Andrew F. Luo; Jun Ma
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.12995
  paper_url: https://arxiv.org/abs/2606.12995
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [humanoid-object-interaction, generated-video, contact-aware, zero-shot]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Zero-shot humanoid-object interaction pipeline that imitates generated task videos and extracts contact events without task-specific training.
  why_it_matters: Directly connects generative video priors to deployable humanoid HOI.

- title: Critic Architecture Matters: Dual vs. Unified Critics for Humanoid Loco-Manipulation
  authors: Mehmet Turan Yardımcı
  year: 2026
  venue: ICRA 2026 Workshop RL4IL
  arxiv_id: 2606.11891
  paper_url: https://arxiv.org/abs/2606.11891
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [dual-critic, reinforcement-learning, reaching, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Controlled IsaacLab study showing dual critics outperform unified critics for humanoid reaching and loco-manipulation curricula.
  why_it_matters: Small but actionable architecture result for multi-objective humanoid RL.

- title: VAIC: Vision-Guided Humanoid Agile Object Interaction Control via Decoupled Commands
  authors: Dongting Li; Qianyang Wu; Xingyu Chen; Liang Li; Yuhang Lin; Sikai Wu; Guoyao Zhang; Mingliang Zhou; Diyun Xiang; Qiang Zhang; Renjing Xu; Jianzhu Ma
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.09286
  paper_url: https://arxiv.org/abs/2606.09286
  project_url: https://vaic-humanoid.github.io/
  code_url: ""
  category: Loco-Manipulation
  task_tags: [vision-guided, agile-object-interaction, decoupled-commands, whole-body]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Decoupled command framework for vision-guided agile humanoid object interaction under imperfect observability.
  why_it_matters: Moves loco-manipulation beyond privileged object state and dense reference trajectories.

- title: OASIS: From Simulation Data Collection to Real-World Humanoid Loco-Manipulation
  authors: Zehao Yu; Jiakun Zheng; Weiji Xie; Jiyuan Shi; Chenyun Zhang; Chenjia Bai; Xuelong Li
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.08548
  paper_url: https://arxiv.org/abs/2606.08548
  project_url: https://oasis-humanoid.github.io/
  code_url: https://github.com/TeleHuman/OASIS
  category: Loco-Manipulation
  task_tags: [simulation-data, teleoperation, data-collection, loco-manipulation]
  robot_platform: Unitree G1 / humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Open simulation-to-real data pipeline for humanoid loco-manipulation with embodiment-aligned demonstrations.
  why_it_matters: Provides a reproducible route around slow real-world teleop collection.

- title: SIMPLE: Simulation-Based Policy Learning and Evaluation for Humanoid Loco-manipulation
  authors: Songlin Wei; Zhenhao Ni; Jie Liu; Zhenyu Zhao; Junjie Ye; Hongyi Jing; Junkai Xia; Xiawei Liu; Michael Leong; Liang Heng; Di Huang; Yue Wang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.08278
  paper_url: https://arxiv.org/abs/2606.08278
  project_url: https://github.com/physical-superintelligence-lab/SIMPLE
  code_url: https://github.com/physical-superintelligence-lab/SIMPLE
  category: Loco-Manipulation
  task_tags: [benchmark, MuJoCo, simulation, humanoid-foundation-models]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Full-stack simulation environment and benchmark for policy learning and evaluation in humanoid loco-manipulation.
  why_it_matters: Gives the field a reproducible alternative to expensive real-world evaluation.

- title: MotionDisco: Motion Discovery for Extreme Humanoid Loco-Manipulation
  authors: Ilyass Taouil; Michal Ciebelski; Shafeef Omar; Haizhou Zhao; Angela Dai; Aaron M. Johnson; Majid Khadiv
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.06139
  paper_url: https://arxiv.org/abs/2606.06139
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [motion-discovery, LLM-search, contact-rich, long-horizon]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: LLM-guided evolutionary search discovers long-horizon contact-rich loco-manipulation motions without teleop or human retargeting.
  why_it_matters: Explores a third path between demonstration collection and hand-designed rewards.

- title: HANDOFF: Humanoid Agentic Task-Space Whole-Body Control via Distilled Complementary Teachers
  authors: Lizhi Yang; Junheng Li; Nehar Poddar; Yiling Hou; Gio Huh; Robert Griffin; Georgia Gkioxari; Aaron Ames
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.06493
  paper_url: https://arxiv.org/abs/2606.06493
  project_url: https://lzyang2000.github.io/HANDOFF/
  code_url: https://github.com/lzyang2000/HANDOFF
  category: Loco-Manipulation
  task_tags: [task-space-control, distilled-teachers, agentic-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Distills complementary teachers into a task-space whole-body command interface for diverse humanoid loco-manipulation skills.
  why_it_matters: Offers a compact control interface that planners can actually synthesize.

- title: Accelerating and Scaling MPC-Guided Reinforcement Learning for Humanoid Locomotion and Manipulation
  authors: Junheng Li; Liang Wu; Sergio A. Esteban; Lizhi Yang; Jan Drgona; Aaron D. Ames
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.05687
  paper_url: https://arxiv.org/abs/2606.05687
  project_url: https://github.com/junhengl/mpc-rl
  code_url: https://github.com/junhengl/mpc-rl
  category: Loco-Manipulation
  task_tags: [MPC-guided-RL, centroidal-MPC, locomotion, manipulation]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Efficient training-time MPC guidance for humanoid locomotion and manipulation policies.
  why_it_matters: Makes model-based structure practical inside large-scale RL training loops.

- title: GRAIL: Generating Humanoid Loco-Manipulation from 3D Assets and Video Priors
  authors: Tianyi Xie; Haotian Zhang; Jinhyung Park; Zi Wang; Bowen Wen; Jiefeng Li; Xueting Li; Qingwei Ben; Haoyang Weng; Yufei Ye; David Minor; Tingwu Wang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.05160
  paper_url: https://arxiv.org/abs/2606.05160
  project_url: https://research.nvidia.com/labs/dair/grail/
  code_url: https://github.com/NVlabs/GRAIL
  dataset_url: https://huggingface.co/datasets/nvidia/PhysicalAI-Robotics-Locomanipulation-GRAIL
  category: Loco-Manipulation
  task_tags: [data-generation, 3D-assets, video-priors, sim-to-real]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Fully virtual generation pipeline composing 3D assets, simulator scenes, and video priors into robot-compatible loco-manipulation data.
  why_it_matters: Strong NVIDIA data engine for scaling humanoid manipulation without physical teleop bottlenecks.

- title: SplitAdapter: Load-Aware Humanoid Loco-Manipulation via Factorized Adaptation
  authors: Jeonguk Kang; Hanbyel Cho; Sanghyun Kang; Donghan Koo
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.03297
  paper_url: https://arxiv.org/abs/2606.03297
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [load-aware, factorized-adaptation, sim-to-real, object-mass]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Factorizes load variation and dynamics mismatch into separate adapters for robust humanoid pickup and placement.
  why_it_matters: Attacks a core sim-to-real pain point in payload-changing loco-manipulation.

- title: ROVE: Unlocking Human Interventions for Humanoid Manipulation via Reinforcement Learning
  authors: Wei Xiao; Weiliang Tang; Yuying Ge; Hui Zhou; Yao Mu; Li Zhang; Yixiao Ge
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.17011
  paper_url: https://arxiv.org/abs/2606.17011
  project_url: https://xpeng-robotics.github.io/rove
  code_url: ""
  category: Loco-Manipulation
  task_tags: [humanoid-manipulation, human-interventions, VLA-post-training, RL]
  robot_platform: XPENG humanoid / dexterous humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses optimistic value estimation to learn from imperfect human interventions and improve real-world humanoid VLA manipulation rollouts.
  why_it_matters: Shows how to turn messy intervention data into policy improvement instead of blindly behavior-cloning failed corrections.

- title: OpenHLM: An Empirical Recipe for Whole-Body Humanoid Loco-Manipulation
  authors: Yingdong Hu; Haodong Zhu; Boyuan Zheng; Yihang Hu; Tong Zhang; Zunhao Chen; Junming Zhao; Ruiqian Nai; Yang Gao
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.22174
  paper_url: https://arxiv.org/abs/2606.22174
  project_url: https://openhlm-project.github.io/
  code_url: ""
  dataset_url: https://huggingface.co/datasets/OpenHLM/OpenHLM-data
  category: Loco-Manipulation
  task_tags: [whole-body-VLA, teleoperation, co-training, humanoid-manipulation]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 📦 Dataset
  one_line: Empirical recipe for mapping language and pixels directly to the full humanoid action space through whole-body teleop, VLA design, and heterogeneous co-training.
  why_it_matters: Gives a concrete ablation roadmap for whole-body-native humanoid VLAs; dataset and checkpoints are public, while the project code link remained a placeholder.

- title: CoorDex: Coordinating Body and Hand Priors for Continuous Dexterous Humanoid Loco-Manipulation
  authors: Sikai Li; Shuning Li; Zhenyu Wei; Yunchao Yao; Chenran Li; Mingyu Ding
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.23680
  paper_url: https://arxiv.org/abs/2606.23680
  project_url: https://skevinci.github.io/coordex/
  code_url: https://github.com/Skevinci/CoorDex
  category: Loco-Manipulation
  task_tags: [dexterous-humanoid, latent-priors, residual-control, Unitree-G1, WUJI-hand]
  robot_platform: Unitree G1 + WUJI hand
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Coordinates body and dexterous-hand latent priors with residual RL so a G1 can manipulate objects continuously while walking.
  why_it_matters: Moves loco-manipulation beyond stop-and-go, low-DoF gripper behaviors toward high-DoF hand-object control during locomotion.

- title: OmniContact: Chaining Meta-Skills via Contact Flow for Generalizable Humanoid Loco-Manipulation
  authors: Runyi Yu; Xiaoyi Lin; Ji Ma; Yinhuai Wang; Koukou Luo; Jiahao Ji; Huayi Wang; Wenjia Wang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.26201
  paper_url: https://arxiv.org/abs/2606.26201
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [contact-flow, meta-skills, skill-chaining, recovery, HOI-corpus]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Represents long-horizon humanoid loco-manipulation with contact-flow trajectories that a low-level tracker and high-level generator can chain.
  why_it_matters: Makes contact sequence composition explicit, improving long-horizon skill chaining and recovery over opaque skill embeddings.

- title: TaskNPoint: How to Teach Your Humanoid to Hit a Backhand in Minutes
  authors: Blake Werner; Ilona Demler; Pietro Perona; Aaron D. Ames
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.26215
  paper_url: https://arxiv.org/abs/2606.26215
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [dynamic-skills, sparse-demonstrations, sports-skills, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Teaches dynamic humanoid object-interaction skills from a coach-specified interaction window and a small set of demonstrations.
  why_it_matters: Shows fast training of contact-timed skills such as tennis hits, soccer kicks, and box pick-place without per-task reward tuning.

- title: Humanoid-DART: Humanoid Loco-Manipulation using Diffusion-guided Augmentation through Relabeling and Tracking
  authors: Pranav Debbad; Kanish Thiagarajan; Victor Dhedin; Shafeef Omar; Majid Khadiv
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.26855
  paper_url: https://arxiv.org/abs/2606.26855
  project_url: ""
  code_url: ""
  category: Loco-Manipulation
  task_tags: [diffusion-augmentation, relabeling, trajectory-tracking, sparse-demonstrations]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Bootstraps humanoid loco-manipulation from sparse demos by expanding goal-conditioned trajectories with diffusion generation and RL tracking.
  why_it_matters: Reduces repeated human intervention in demo-heavy humanoid manipulation pipelines by using self-supervised trajectory augmentation.

- title: A System for Fast, Resilient, and Adaptable Loco-Manipulation Behaviors on Humanoid Robots
  authors: Duncan Calvert; Luigi Penco; Dexton Anderson; Tomasz Bialek; Arghya Chatterjee; Beomyeong Park; Robert Griffin
  year: 2026
  venue: arXiv 2026.09 / PhD dissertation lineage
  arxiv_id: 2609.01518
  paper_url: https://arxiv.org/abs/2609.01518
  project_url: https://www.youtube.com/playlist?list=PLJK5CTyotYqsfgfnXb-09YNFeBose6uEY
  code_url: https://github.com/ihmcrobotics
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [behavior-authoring, affordance-templates, runtime-editing, whole-body-controller, Unitree-H1-2]
  robot_platform: Atlas, Valkyrie, Nadia, Unitree H1-2, Alex
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines object-centric affordance templates, behavior trees, runtime-editable perception, and WBC primitives into a robot-local system for fast humanoid task authoring.
  why_it_matters: Documents a deployed multi-platform loco-manipulation stack where operators can author, repair, and combine real humanoid behaviors in minutes or hours; the newer arXiv record links IHMC's broad GitHub organization, but no paper-specific repo was verified.

- title: Human2Any: Human-to-Robot Transfer via Constraint-Aware Compositional Planning
  authors: Shuo Cheng; Chuye Zhang; Alfred Cueva; Caelan Garrett; Ajay Mandlekar; Danfei Xu
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.28813
  paper_url: https://arxiv.org/abs/2606.28813
  project_url: https://human2any.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [human-video-transfer, object-centric-interactions, planning, RBY-1]
  robot_platform: Franka / RBY-1 humanoid mobile robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: 🌐 Project Page
  one_line: Learns object-centric interaction priors from human videos and composes them with robot-side feasibility reasoning for Franka and RBY-1 humanoid mobile manipulation.
  why_it_matters: Connects human video supervision to robot-feasible object interaction without target-task teleoperation data.

- title: VLK: Learning Humanoid Loco-Manipulation from Synthetic Interactions in Reconstructed Scenes
  authors: Yen-Jen Wang; Jiaman Li; Sirui Chen; Takara E. Truong; Pei Xu; Pieter Abbeel; Rocky Duan; Koushil Sreenath; Angjoo Kanazawa; Carmelo Sferrazza; Guanya Shi; Karen Liu
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.30645
  paper_url: https://arxiv.org/abs/2606.30645
  project_url: https://vision-language-kinematics.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [vision-language-kinematics, synthetic-data, egocentric-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Generates vision-language-kinematics supervision in reconstructed indoor scenes and trains a G1 policy to predict whole-body trajectories from egocentric observations.
  why_it_matters: Supplies a scalable synthetic-data route for perception-based humanoid loco-manipulation with real G1 validation.

- title: Handroid: Bridging Dexterous Hand and Humanoid
  authors: Ruogu Li; Chenyang Ma; Sikai Li; Zhenyu Wei; Yunchao Yao; Haochen Shi; C. Karen Liu; Shuran Song; Mingyu Ding
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.16187
  paper_url: https://arxiv.org/abs/2607.16187
  project_url: https://handroid.org/
  code_url: ""
  dataset_url: CAD/BOM links on project page
  category: Loco-Manipulation
  task_tags: [dexterous-hand, reconfigurable-humanoid, teleoperation, locomotion]
  robot_platform: Handroid desktop humanoid / dexterous hand
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Reconfigurable 27-DoF desktop robot switches between anthropomorphic hand and humanoid embodiments for manipulation, locomotion, and motion authoring.
  why_it_matters: Offers a compact hardware bridge between dexterous-hand manipulation research and whole-body humanoid loco-manipulation experiments.

- title: FARO: Feasibility-Aware Robot Motion Optimization
  authors: Michal Ciebielski; Shafeef Omar; Aaron Johnson; Majid Khadiv
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.18362
  paper_url: https://arxiv.org/abs/2607.18362
  project_url: https://github.com/Atarilab/faro.io
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [feasibility-checking, contact-planning, LLM-planning, RL-tracking]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Nested kinodynamic optimizer checks candidate contact sequences, guides LLM-sampled contact plans, and generates humanoid loco-manipulation trajectories trackable by RL controllers.
  why_it_matters: Targets the planning bottleneck for novel humanoid contact-rich behaviors before committing to expensive low-level policy execution.

- title: PRISM: Polynomial Representations for Interaction-Structured Motor Control
  authors: Seung Hyun Lee; Stella X. Yu
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.23473
  paper_url: https://arxiv.org/abs/2607.23473
  project_url: https://lsh3163.github.io/prism/
  code_url: https://github.com/lsh3163/prism
  dataset_url: ""
  category: WBC
  task_tags: [policy-architecture, polynomial-features, humanoid-locomotion, contact-rich-manipulation]
  robot_platform: Humanoid-Gym / contact-rich manipulation benchmarks
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Adds compact factorized polynomial interaction features to MLP and diffusion-policy backbones for humanoid locomotion and contact-rich manipulation.
  why_it_matters: Shows that explicitly modeling products among proprioceptive variables can improve motor-control policies beyond simply scaling MLP capacity.

- title: P3: Probabilistic Policy Propagation for Stable VAE-Based Robot Learning
  authors: Liyun Yan; Jianming Ma; Yang Zhang; Shengcheng Fu; Zhanxiang Cao; Keqi Zhu; Yizhi Chen; Yue Gao
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.25541
  paper_url: https://arxiv.org/abs/2607.25541
  project_url: https://github.com/ylyem9x/P3_Open
  code_url: https://github.com/ylyem9x/P3_Open
  dataset_url: ""
  category: WBC
  task_tags: [VAE-policy, PPO, humanoid-parkour, Unitree-G1]
  robot_platform: Unitree G1 / humanoid parkour tasks
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Propagates latent uncertainty through PPO-style policy optimization to stabilize VAE-based humanoid locomotion and parkour learning.
  why_it_matters: Provides an open G1 locomotion stack for studying stochastic-latent policy training without the bias of single-sample VAE approximations.

- title: PAC-MAN: Perception-Aware CBF-RL for Whole-Body Safety in Humanoid Dodgeball
  authors: Lizhi Yang; Junheng Li; Aaron D. Ames
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.28623
  paper_url: https://arxiv.org/abs/2607.28623
  project_url: https://lzyang2000.github.io/perceptive_cbf_rl/
  code_url: https://github.com/lzyang2000/perceptive_cbf_rl
  dataset_url: ""
  category: WBC
  task_tags: [CBF-RL, whole-body-safety, perception-aware-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Couples control-barrier-function RL with onboard masked-depth perception so a G1 can dodge balls while maintaining whole-body link clearance.
  why_it_matters: Makes safety constraints deployment-aware by training against what the head-mounted perception stack can actually observe at runtime.

- title: $omega$-0: A Latent Predictive World Action Model for Concurrent Humanoid Loco-Manipulation
  authors: Zhe Li; Zhenzhe Zhang; Yangyang Wei; Wenjie Zhang; Xichen Yuan; Peiyuan Zhi; Gen Li; Xinying Guo; Fengjie Gao; Jianfei Yang; Shanghang Zhang
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.06375
  paper_url: https://arxiv.org/abs/2608.06375
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [world-action-model, concurrent-loco-manipulation, whole-body-action-latents, humanoid-household]
  robot_platform: household humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Predicts controller-compatible whole-body action latents from language, vision, and proprioception for concurrent real-world humanoid household loco-manipulation.
  why_it_matters: Pushes world-action modeling past arm-centric policies toward manipulate-while-moving humanoid behaviors and introduces a 40+ hour household humanoid dataset.

- title: Developing Combined Manipulation and Locomotion Skills with Interaction Representation and Skill Composition
  authors: Fanxing Meng; Jing Xiao
  year: 2026
  venue: Humanoids 2026 submission / arXiv 2026.08
  arxiv_id: 2608.00208
  paper_url: https://arxiv.org/abs/2608.00208
  project_url: https://youtu.be/x-7x89fSJWY
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [skill-composition, grasping, standing-up, walking, humanoid]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns whole-body reaching and grasping, then composes it with standing-up and walking policies through hand-object interaction scores.
  why_it_matters: Studies how separately learned humanoid manipulation and locomotion skills can be composed into longer grasp-stand-walk behaviors.

- title: Light-Loco-Parkour: Versatile Perceptive Whole-Body Locomotion via Multi-Skill Distillation
  authors: Hongming Chen; Zhuoran Li; Hongxi Wang; Jiangpeng Hu; Ziliang Li; Peize Liu; QingRui Zhao; Xuhao Liu; Liang Pan; Ximin Lyu; Yuntao Ma; Tingxiang Fan
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.02653
  paper_url: https://arxiv.org/abs/2608.02653
  project_url: https://light-loco-parkour.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [perceptive-locomotion, parkour, multi-skill-distillation, depth, whole-body]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Distills terrain-conditioned whole-body traversal skills into a single depth-conditioned humanoid locomotion policy for walking, balancing, climbing, stepping down, and vaulting.
  why_it_matters: Moves perceptive humanoid locomotion from lower-body obstacle response toward autonomous whole-body use of arms, torso, and knees on real hardware.

- title: RoboReact: Agentic Skill Distillation from Generated Egocentric Videos for Generalizable Whole-Body Manipulation
  authors: Shuliang He; Shuai Wang; Bo Yue; Junchi Teng; Changyu Wang; Guiliang Liu
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.03387
  paper_url: https://arxiv.org/abs/2608.03387
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [generated-egocentric-video, skill-distillation, whole-body-manipulation, humanoid-retargeting]
  robot_platform: high-DoF humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Converts generated human manipulation videos into object-grounded keyframes, retargets them to humanoids, and refines execution through VLM-guided closed-loop correction.
  why_it_matters: Shows a path from generative video priors to executable humanoid whole-body manipulation without collecting target-task teleoperation demonstrations.

- title: Balancing of Humanoid with Object Mass: Trade-off Analyses and Lifting Control
  authors: Hyunjong Song; William Z. Peng; Joo H. Kim
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.29625
  paper_url: https://arxiv.org/abs/2607.29625
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [object-mass, balance-stability, lifting-control, whole-body-dynamics]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Analyzes how object mass changes humanoid balance boundaries and uses those dynamics to design lifting and momentum-regulation controllers.
  why_it_matters: Gives a model-based account of the stability tradeoffs that appear when humanoids lift and carry objects during loco-manipulation.

- title: LUCID: Latent-Skill Unified Control via Imagined Dynamics for Long-Horizon Humanoid Loco-Manipulation
  authors: Cheng Guo; Mingzhe Ni; Angelo Cangelosi; Arash Ajoudani
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.07746
  paper_url: https://arxiv.org/abs/2608.07746
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [latent-skills, model-based-RL, imagined-rollouts, long-horizon-loco-manipulation]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Plans over reusable whole-body skill latents with a learned macro-dynamics world model for long-horizon humanoid object rearrangement.
  why_it_matters: Replaces scripted skill sequencing with model-based high-level control over reusable humanoid loco-manipulation primitives.

- title: Whole-Body Planning for Humanoids Navigating Confined Spaces via Self-Collision Avoidance References
  authors: Carlos Gonzalez; Luis Sentis
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.10220
  paper_url: https://arxiv.org/abs/2608.10220
  project_url: https://carlosiglezb.github.io/confined-space-wbp-humanoid/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [whole-body-planning, confined-spaces, self-collision-avoidance, residual-RL, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Generates collision-aware whole-body plans for G1 confined-space traversal and uses those plans as references for residual-RL execution.
  why_it_matters: Targets full-body feasibility in narrow spaces where humanoids need coordinated foot, hand, torso, and self-collision reasoning.

- title: Learning Loco-Manipulation From SMPC Demonstrations With Sparse Offline-to-Online RL
  authors: Martin Schuck; Maks Sorokin; Simone Manni; Duy Ta; Angela P. Schoellig; Marco Hutter; Simon Le Cleac'H; Jan Brüdigam
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.12063
  paper_url: https://arxiv.org/abs/2608.12063
  project_url: https://pages.rai-inst.com/smpc2rl/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [SMPC-demonstrations, offline-to-online-RL, sparse-rewards, sim2real, Unitree-G1]
  robot_platform: Unitree G1 / arm-equipped Spot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses sample-based MPC demonstrations to bootstrap sparse-reward offline-to-online RL for loco-manipulation skills deployed on Spot and G1.
  why_it_matters: Reduces dense reward engineering for real humanoid loco-manipulation by turning tunable optimal-control rollouts into exploration data.

- title: FetchMan: Learning Visual Humanoid Loco-Manipulation Policies from Simulated Experiences
  authors: Omar Rayyan; Zhi Li; Max Argus; Yuxin Jiang; Chang Yu; Chenfanfu Jiang; Yuchen Cui
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.17027
  paper_url: https://arxiv.org/abs/2608.17027
  project_url: https://orayyan.com/fetchman
  code_url: https://github.com/omarrayyann/fetchman
  dataset_url: FetchMan-Bench announced on project page
  category: Loco-Manipulation
  task_tags: [visual-loco-manipulation, simulated-experience, Flow-GRPO, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Trains visual humanoid reach-and-pick policies from 150k simulated scenes and sparse-reward RL refinement, then deploys zero-shot on a real G1.
  why_it_matters: Directly tests whether large-scale simulated experiences can replace expensive humanoid loco-manipulation demonstrations for visual policies; the official GitHub repo now resolves but is still README-only.

- title: Hybrid Feedback Sampling for Sample-Efficient Model Predictive Control
  authors: Chaoyi Pan; Zeji Yi; John Zhang; Zachary Manchester; Guannan Qu; Guanya Shi
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.19443
  paper_url: https://arxiv.org/abs/2608.19443
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [sampling-based-MPC, feedback-policy, contact-rich-control, humanoid-loco-manipulation, dexterous-manipulation]
  robot_platform: humanoid locomotion and manipulation tasks
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Improves sampling-based MPC by sampling around optimized feedback policies, with validation on contact-rich humanoid loco-manipulation and dexterous tasks.
  why_it_matters: Gives high-dimensional humanoid MPC a more sample-efficient proposal mechanism for unstable contact-rich skills where open-loop shooting struggles.

- title: LAC: Linear and Angular Compliance for Humanoid Whole-body Control
  authors: Yang Liu; Zhongkai Gu; Wei Zhu; Mitsuhiro Hayashibe
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.25405
  paper_url: https://arxiv.org/abs/2608.25405
  project_url: https://lac-humanoid.github.io/
  code_url: https://github.com/lac-humanoid/lac-code
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [whole-body-compliance, wrench-response, teleoperation, loco-manipulation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Trains a single policy to realize commanded linear and angular compliance for upper-body wrenches while preserving whole-body humanoid stability.
  why_it_matters: Gives teleoperated loco-manipulation an explicit whole-body compliance interface instead of treating external force as a disturbance to reject.

- title: DreamMimic: Learning Visuomotor Whole-Body Loco-Manipulation via World Model
  authors: Jie Yin; Xingyu Lai
  year: 2026
  venue: IROS 2026 / arXiv 2026.08
  arxiv_id: 2608.22278
  paper_url: https://arxiv.org/abs/2608.22278
  project_url: https://dreammimic.github.io/
  code_url: https://github.com/DreamMimic/DreamMimic
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [visuomotor-control, world-model-distillation, contact-rich-loco-manipulation, performance-conditioned-guidance]
  robot_platform: humanoid / Unitree G1-style benchmarks
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Distills privileged teachers into vision-based humanoid loco-manipulation controllers using predictive world-model latents and performance-conditioned guidance.
  why_it_matters: Keeps contact, object state, and reward prediction inside the visual policy representation, reducing long-horizon drift in partially observed loco-manipulation.

- title: GOLEM: Modular Humanoid Autonomy Towards Electric Vehicle Battery Disassembly
  authors: Max Conway; William Xie; Allen Devaraj; Yutong Zhang; Niraj Pudasaini; Mateo Feit; Adam Abid; Zachary Allen; Chen Liu; Xuan Tan; Jensen Lavering; Jason Chen; Lyle Antieau; Anthony Von Pischke; Alessandro Roncone; Zachary Sunberg; Nikolaus Correll
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.21550
  paper_url: https://arxiv.org/abs/2608.21550
  project_url: https://golem-humanoid.github.io
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [modular-autonomy, battery-disassembly, ROS2, digital-twin, Unitree-H1-2]
  robot_platform: Unitree H1-2
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Organizes navigation, manipulation, standing control, digital twins, and spatial memory as interchangeable modules for humanoid EV battery disassembly.
  why_it_matters: Provides a concrete industrial loco-manipulation workflow where whole-body stability, navigation error, and free-standing manipulation degrade together.

- title: Blind Dexterity: Whole-Body Humanoid Manipulation via Pure Proprioception
  authors: Aditya Bhatt; Oleg Kaidanov; Puze Liu; Jan Peters
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.29487
  paper_url: https://arxiv.org/abs/2608.29487
  project_url: https://rclab.kookmin.ac.kr/project1/humanoid-robot-rok-3
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [proprioceptive-manipulation, whole-body-tactile, contact-rich-skills, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains G1 whole-body manipulation policies that infer object state from proprioceptive contact histories alone across walking, ball trapping, suitcase lifting, and skateboard mounting.
  why_it_matters: Reframes joint encoders as a whole-body tactile signal for blind contact-rich humanoid manipulation when vision and force sensors are absent.

- title: Stay Seated: Learning Omnidirectional Humanoid Locomotion on a Passive Mobile Chair with Casters
  authors: Kango Yanagida; Kazuki Miyazawa; Takato Horii
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.28090
  paper_url: https://arxiv.org/abs/2608.28090
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [seated-locomotion, passive-chair, contact-rich-locomotion, caster-dynamics, Unitree-G1]
  robot_platform: Unitree G1 / passive mobile chair
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns proprioceptive omnidirectional seated locomotion by modeling unfixed pelvis-seat contact and intermittent foot-floor propulsion of a humanoid-chair system.
  why_it_matters: Opens a seated loco-manipulation regime where the humanoid must coordinate chair support, caster dynamics, and foot contact instead of standing balance alone.

- title: GLoRI: Closed-Loop Whole-Body Tracking with Global-Local Reference Interaction for Humanoid Loco-Manipulation
  authors: Qingyao Xu; Sheng Yin; Zibo Zhou; Ya Zhang; Siheng Chen; Yue Hu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.05994
  paper_url: https://arxiv.org/abs/2609.05994
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [global-local-tracking, cross-attention, world-frame-correction, HuMoTo, Unitree-G1]
  robot_platform: Unitree G1 / humanoid loco-manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses global-local cross attention to correct world-frame placement errors while preserving local motion structure for humanoid loco-manipulation tracking.
  why_it_matters: Targets object-interaction failures where local pose imitation is not enough because the body must arrive at precise world-frame contact locations.

- title: SkillX: Unified Multi-Skill Policy Learning for Humanoid Soccer
  authors: Zhangchen Ye; Enxuan Ruan; Yifei Bao; Runhan Huang; Jiankun Yang; Jiakang Jin; Yixiao Huo; Pengyuan Wang; Yinan Han; Huaxing Huang; Wenhao Cui; Yiming Li; Xiaoyu Tian
  year: 2026
  venue: CoRL 2026 / arXiv 2026.09
  arxiv_id: 2609.06718
  paper_url: https://arxiv.org/abs/2609.06718
  project_url: https://yzc0731.github.io/SkillX/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [humanoid-soccer, multi-skill-policy, adversarial-motion-priors, object-aware-encoder, sim2real]
  robot_platform: Noetix E1 humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns a single command-conditioned humanoid soccer policy that composes dribbling, trapping, shooting, and transitions through skill-specific priors and critics.
  why_it_matters: Treats dynamic humanoid object interaction as a multi-skill composition problem rather than a set of isolated sports controllers.

- title: Unifying Physics-Based Humanoid Interaction with a Context-Conditioned Interaction Prior
  authors: Jianan Li; Xiao Chen; Tien-Tsin Wong
  year: 2026
  venue: SIGGRAPH Asia 2026 / arXiv 2026.09
  arxiv_id: 2609.06591
  paper_url: https://arxiv.org/abs/2609.06591
  project_url: https://jiann-li.github.io/chip-project/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [context-conditioned-prior, physics-based-humanoid, scene-interaction, VQ-VAE, transformer]
  robot_platform: physics-based humanoid characters
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Learns a shared discrete interaction prior from heterogeneous scene and object-interaction motions, then conditions it on task and environment context.
  why_it_matters: Unifies locomotion and object-centric humanoid interaction under one reusable physics-grounded prior instead of per-task reward engineering.

- title: Weave: Learning Whole-Body Dexterous Loco-Manipulation from Human-Object Interactions
  authors: Liu Cao; Xingze Wu; Jingzhi Cui; Botian Xu; Mingzhi Pei; Ruoqu Chen; Mengdi Xu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.16683
  paper_url: https://arxiv.org/abs/2609.16683
  project_url: https://xiaohu-art.github.io/Weave/
  code_url: https://github.com/xiaohu-art/Weave
  dataset_url: https://huggingface.co/datasets/appolyn/Weave/tree/main
  category: Loco-Manipulation
  task_tags: [human-object-interaction, dexterous-loco-manipulation, contact-aware-retargeting, Unitree-G1, dataset]
  robot_platform: humanoid with 29 body joints and 12 actuated finger joints
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Converts captured human-object interactions into robot-object references, then trains a contact- and geometry-aware policy for whole-body dexterous humanoid manipulation.
  why_it_matters: Connects HOI demonstrations directly to executable humanoid loco-manipulation and releases both implementation code and physically executed robot-object rollouts.

- title: Learning Multi-Humanoid Pickup and Transport via Decentralized Object-Centric Control
  authors: Bikram Pandit; Mohitvishnu S. Gadde; Aayam Kumar Shrestha; Alan Fern
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.17824
  paper_url: https://arxiv.org/abs/2609.17824
  project_url: https://decmht.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [multi-humanoid, cooperative-manipulation, decentralized-control, object-centric-control, sim2real]
  robot_platform: multiple humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Assigns each humanoid a local object attachment region so teams can learn pickup, transport, and handover through decentralized gripperless bimanual pinching.
  why_it_matters: Extends humanoid loco-manipulation from single-robot object handling to shared-object coordination across different team sizes and geometries.

- title: KINO: A Keyframe Interface for VLM Planning and Whole-Body Control in Humanoid Loco-Manipulation
  authors: Sitong Chen; Fatemeh Zargarbashi; Jin Cheng; Tianxu An; Stelian Coros
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.18869
  paper_url: https://arxiv.org/abs/2609.18869
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [VLM-planning, keyframe-interface, whole-body-control, object-pickup, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses motion keyframes as the interface between VLM task planning and a keyframe-conditioned whole-body policy for G1 pickup, transport, and placement tasks.
  why_it_matters: Gives high-level VLM planners a body-pose and object-pose command language that a low-level humanoid policy can actually execute.

- title: Learning Holistic Whole-Body Loco-Manipulation with a Bipedal Mobile Manipulator
  authors: Zhongyu Chen; Yuxuan Nai; Qian Chen; Yidong Zhu; Chen Jing; Qihan Wang; Xudong Li; Zhizhan Li; Leixin Chang; Liangjing Yang; Hua Chen
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.18930
  paper_url: https://arxiv.org/abs/2609.18930
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [bipedal-loco-manipulation, end-effector-interface, reward-gating, VR-teleoperation, diffusion-policy]
  robot_platform: bipedal mobile manipulator with arm
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains a unified low-level controller that maps 6-DoF end-effector targets into coordinated stepping, reaching, and balance actions.
  why_it_matters: Provides a common end-effector command interface for teleoperation, learned policies, and scripted tasks without explicit base-velocity or footstep commands.

- title: ViLoMan: Learning Visual-Proprioceptive Whole-Body Loco-Manipulation Skills for Humanoid Robots
  authors: Zejie Tian; Ruibing Hou; Bingpeng Ma; Börje F. Karlsson; Shiguang Shan
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.19340
  paper_url: https://arxiv.org/abs/2609.19340
  project_url: https://viloman-anonymous.pages.dev/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [visual-proprioceptive-control, door-closing, teacher-student-distillation, human-object-interaction, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Turns partial human-object kinematic demonstrations into complete robot trajectories, then distills them into a G1 depth-plus-proprioception policy for autonomous door closing.
  why_it_matters: Removes reference motions and intermediate commands at deployment, making real humanoid loco-manipulation more directly sensorimotor.

- title: Learning Distance-Conditioned Object Transport for Humanoid Loco-Manipulation from a Single Motion Clip
  authors: Yuhyeon Hwang; Daniel Sungho Jung; YongHyeok Seo; Mingi Jung; Chang Nho Cho; Jung-Hoon Hwang; Dongin Shin
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.21467
  paper_url: https://arxiv.org/abs/2609.21467
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [object-transport, single-motion-clip, distance-conditioned-control, DCRR, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Recombines a single retargeted transport clip into distance-conditioned references, then distills achieved object placements into a reference-free policy.
  why_it_matters: Converts one fixed humanoid interaction demonstration into commandable carry, kick-push, crouch-push, and drag behavior with distance modulation on hardware.

- title: FRAMES: Failure Recovery And Monitoring of Embodied Skills for Humanoid Loco-Manipulation
  authors: Ajay Vikram Periasami; Xinyuan Luo; Haoyu Li; Xianyi Cheng
  year: 2026
  venue: IROS 2026 Workshop / arXiv 2026.09
  arxiv_id: 2609.22538
  paper_url: https://arxiv.org/abs/2609.22538
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [failure-monitoring, recovery-agent, VLM-monitor, skill-supervision, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Supervises parameterized G1 loco-manipulation skills with a planner, VLM monitor, recovery agent, semantic memory, and geometric grounding.
  why_it_matters: Adds execution monitoring and recovery to whole-body skill libraries, where a correct high-level plan can still fail physically.

- title: Whole-Body UMI: Transferring UMI Manipulation Skills to Humanoid Whole-Body Manipulation via Real-Time Motion Generation
  authors: Yuxuan Nai; Leixin Chang; Liangjing Yang; Shuo Yang; Zhongyu Li
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.22829
  paper_url: https://arxiv.org/abs/2609.22829
  project_url: https://wholebody-umi.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [UMI, real-time-motion-generation, end-effector-conditioned-control, humanoid-manipulation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Transfers native UMI end-effector manipulation policies to whole-body humanoid execution through an asynchronous real-time motion generator and WBC layer.
  why_it_matters: Decouples scalable UMI task demonstrations from expensive humanoid body teleoperation while preserving closed-loop G1 manipulation.

- title: STRIDER: Stepping-Enabled Multi-Gait Hierarchical 3D Loco-Manipulation Framework for Humanoid Robots
  authors: Yuanzhuo Li; Wen Zhao; Zhe Yong; Xiang Meng; Gang Han; Hengle Ren; Xiaoyang Zheng; Zhen Wang; Yijie Guo
  year: 2026
  venue: ICRA 2027 submission / arXiv 2026.09
  arxiv_id: 2609.23483
  paper_url: https://arxiv.org/abs/2609.23483
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [stepping-control, multi-gait, hierarchical-control, latent-distillation, TianGong-Omni]
  robot_platform: TianGong Omni humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Combines terrain-aware 3D stepping, AMP walking, and Cartesian upper-body control with latent-aligned distillation into one hardware-deployed humanoid policy.
  why_it_matters: Bridges footstep-accurate locomotion and whole-body manipulation instead of relying only on continuous velocity commands.

- title: Opt2VLA: Force-Aware Vision-Language-Action for Contact-Rich Humanoid Whole-Body Manipulation
  authors: Fukang Liu; Yipu Chen; Jaehwi Jang; Danfei Xu; Zsolt Kira; Ye Zhao
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.23968
  paper_url: https://arxiv.org/abs/2609.23968
  project_url: https://opt2vla.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [force-aware-VLA, contact-rich-manipulation, whole-body-trajectory-optimization, humanoid-hardware]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adds explicit force commands to the VLA-to-WBC interface and trains them from force-consistent whole-body trajectory optimization data.
  why_it_matters: Gives language-conditioned humanoid manipulation a way to modulate contact force, not just geometric hand or body goals.

- title: HOTICE: Whole-Body Humanoid Object Transportation in Cluttered Environments
  authors: Toan Nguyen; Weiduo Yuan; Siheng Zhao; Yue Wang; Daniel Seita
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.25363
  paper_url: https://arxiv.org/abs/2609.25363
  project_url: https://hotice2027.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [object-transport, cluttered-environments, dual-agent-RL, obstacle-avoidance, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Coordinates robot-body and carried-object collision avoidance through decoupled potential fields and dual-agent upper/lower-body RL.
  why_it_matters: Handles payload-aware cluttered object transport on real G1 hardware instead of treating the carried object as an afterthought.

- title: Brace Yourself: Task-Conditioned Environmental Bracing for Forceful Humanoid Manipulation
  authors: Zongyuan Zhang; Christopher Lehnert; Will N. Browne; Jonathan M. Roberts
  year: 2026
  venue: RA-L submission / arXiv 2026.09
  arxiv_id: 2609.25486
  paper_url: https://arxiv.org/abs/2609.25486
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [forceful-manipulation, environmental-bracing, support-hand, reinforcement-learning, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns a task-conditioned support-hand bracing strategy that lets a G1 exert much larger manipulation forces while preserving balance.
  why_it_matters: Turns the environment into an intentional stabilizing contact for humanoid manipulation rather than an obstacle to avoid.

- title: Towards a General Humanoid Loco-Manipulation Model via Egocentric Whole-Body Human Data Pretraining
  authors: Chongyang Xu; Zhao Wu; Jin Chen; Yiming Jiang; Jinhui Ye; Yuming Jiang; Shifeng Zhang; Ziliang Feng; et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.00438
  paper_url: https://arxiv.org/abs/2610.00438
  project_url: ""
  code_url: ""
  dataset_url: HumanVerse-500 announced in paper
  category: Loco-Manipulation
  task_tags: [egocentric-human-data, whole-body-VLA, HumanVerse-500, body-hand-coordination, SIMPLE]
  robot_platform: humanoid loco-manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Pretrains lambda0, a whole-body humanoid VLA policy, from 500 hours of synchronized egocentric video plus body and hand motion.
  why_it_matters: Treats egocentric human experience as scalable supervision for coordinated humanoid locomotion, posture, bimanual interaction, and dexterous hand actions.

- title: DexWeave: Learning Dexterous Humanoid Loco-Manipulation from Human Demonstrations
  authors: Naichuan Sun; Haotian Shen; Yizhang Zhang; Luying Feng; Haoze Wang; Yuanbo Xiangli; Yaochu Jin; Peidong Liu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.34724
  paper_url: https://arxiv.org/abs/2609.34724
  project_url: https://dexweave.github.io
  code_url: https://github.com/WU-CVGL/DexWeave
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [dexterous-loco-manipulation, anatomy-aware-transformer, interaction-retargeting, Unitree-G1, Inspire-hands]
  robot_platform: Unitree G1 + Inspire dexterous hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Couples interaction-consistent body/hand retargeting with an anatomy-aware Transformer policy for real G1 dexterous whole-body tasks.
  why_it_matters: Preserves the coupled structure among gait, wrist placement, finger articulation, and object contact instead of tracking body and hands independently.

- title: WB-WAM: Heterogeneous Body-Hand Pre-training for Humanoid Loco-Manipulation
  authors: Chuan Qin; Shaoting Zhu; Siyuan Luo; Siqiao Huang; Hongyu Zhao; Shanaka Baduge; Hang Zhao
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.34199
  paper_url: https://arxiv.org/abs/2609.34199
  project_url: https://wb-wam.github.io/
  code_url: ""
  dataset_url: WB-Datasets announced in paper
  category: Loco-Manipulation
  task_tags: [world-action-model, body-hand-pretraining, heterogeneous-data, HumanoidArena, SONIC]
  robot_platform: humanoid loco-manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adds explicit body, root, and dexterous-hand action supervision to video-action pretraining from 1,880.2 hours of heterogeneous data.
  why_it_matters: Shows how partially annotated human, motion, and robot data can be fused into a whole-body action prior for humanoid manipulation.

- title: Counterfactual Video Generation Enables Scalable Humanoid Loco-Manipulation
  authors: Zihan Wang; Zhen Wu; Pieter Abbeel; Rocky Duan; Jitendra Malik; Carmelo Sferrazza; C. Karen Liu; Guanya Shi; Angjoo Kanazawa
  year: 2026
  venue: CoRL 2026 / arXiv 2026.09
  arxiv_id: 2609.38172
  paper_url: https://arxiv.org/abs/2609.38172
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [counterfactual-video, real-to-sim-to-real, visual-imitation, object-transport, humanoid]
  robot_platform: 29-DoF humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses video-to-video generation plus contact-anchored real-to-sim retargeting to amplify a few carrying videos into humanoid object-transport policy data.
  why_it_matters: Demonstrates a data-scaling route for pick-carry-drop humanoid tasks without collecting many clean full-body interaction videos.

- title: Uni-VLaT: Whole-Body Tactile Adaptation of VLA Policies for Humanoid Loco-Manipulation
  authors: Zihao Wang; Shutong Liu; Siqi Zheng; Liu Cao; Ruoqu Chen; Rundong Liu; Yanchao Yang; Mengdi Xu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.35450
  paper_url: https://arxiv.org/abs/2609.35450
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [whole-body-tactile, VLA-adaptation, contact-rich-control, tactile-prediction, humanoid]
  robot_platform: tactile humanoid platform
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adapts pretrained VLA policies with whole-body tactile latents trained to predict future tactile, proprioceptive, and visual representations.
  why_it_matters: Makes distributed touch a first-class input for humanoid loco-manipulation where vision cannot observe the contact region.

- title: EgoAlign: Bridging the Human-Humanoid Gap for Long-Range Loco-Manipulation
  authors: Yiming Jiang; Jin Chen; Chongyang Xu; Yilun Chen; Aimin Hao; Yisheng He
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.38046
  paper_url: https://arxiv.org/abs/2609.38046
  project_url: https://lambdahumanoid.github.io/EgoAlign/
  code_url: https://github.com/LambdaHumanoid/EgoAlign
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [egocentric-human-demonstrations, data-construction, long-range-loco-manipulation, VLA, zero-shot-transfer]
  robot_platform: physical humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Converts egocentric human demonstrations into robot-compatible state/action supervision through scale alignment and controller-in-the-loop refinement.
  why_it_matters: Reduces humanoid teleoperation collection needs by turning ordinary human demos into deployable long-range loco-manipulation training data.

- title: EgoHumanoid-V2: Human-to-Humanoid Transfer of Coordinated Whole-Body Skills for Loco-Manipulation
  authors: Jin Chen; Yiming Jiang; Chongyang Xu; Modi Shi; Shijia Peng; Li Chen; Tianyu Li; Mu Xu; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.37181
  paper_url: https://arxiv.org/abs/2609.37181
  project_url: https://opendrivelab.com/EgoHumanoid-V2/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [human-to-humanoid, egocentric-transfer, action-alignment, VLA, coordinated-skills]
  robot_platform: physical humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Aligns egocentric human demonstrations through coarse-to-fine kinematic correction, dynamics-aware refinement, and robot-arm rendering.
  why_it_matters: Directly transfers coordinated whole-body loco-manipulation skills from human data without target-task robot demonstrations.

- title: DexRoam: Learning Mobile Bimanual Dexterous Manipulation from Egocentric Whole-Body Human Demonstrations
  authors: Rui Zhou; Yibo Yuan; Junkai Zhao; Fangyuan Zhao; Xiaoguang Zhao; Shanghang Zhang; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.35761
  paper_url: https://arxiv.org/abs/2609.35761
  project_url: https://dexroam.github.io/
  code_url: https://github.com/zhourui9813/DexRoam
  dataset_url: https://huggingface.co/datasets/zhourui9813/DexRoam_Realworld_Data
  category: Loco-Manipulation
  task_tags: [egocentric-demonstrations, mobile-bimanual-manipulation, GR00T, pi0.5, dexterous-hands]
  robot_platform: humanoid mobile bimanual dexterous manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Captures tracker-free egocentric whole-body demonstrations and aligns them into robot action space for GR00T N1.7 and pi0.5 policy training.
  why_it_matters: Releases both alignment/data code and policy-training code for using human whole-body demonstrations in mobile dexterous humanoid tasks.

- title: Praxis: Distilling Physical Interaction Priors from Egocentric Videos for Generalizable Whole-Body Manipulation
  authors: Shuliang He; Ruiyan Xu; Bo Yue; Hengming Zhang; Huayi Zhou; Shuai Wang; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.30735
  paper_url: https://arxiv.org/abs/2609.30735
  project_url: https://edem-ai.github.io/Praxis/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [egocentric-video, physical-interaction-priors, one-shot-demonstration, tactile-feedback, whole-body-manipulation]
  robot_platform: mobile humanoid manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines one-shot egocentric interaction priors, closed-loop posture calibration, online perception, and tactile adaptation for long-horizon manipulation.
  why_it_matters: Connects human-video priors to deployment-time workspace alignment and contact recovery instead of treating video as static imitation data.

- title: IronMind: Scaling Humanoid Dexterous Manipulation via Camera-Space Ego-Centric Pretraining
  authors: Huimin Pan; Yufan Ren; Kunpeng Song; Siyang Wang; Xiwen Zhang; Xiaoyun Hu; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.39403
  paper_url: https://arxiv.org/abs/2609.39403
  project_url: https://xpeng-robotics.github.io/ironmind/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [egocentric-pretraining, camera-space-actions, VLA, dexterous-manipulation, humanoid]
  robot_platform: humanoid dexterous manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Scales egocentric human-video pretraining for humanoid dexterous manipulation using a camera-space action representation instead of explicit torso retargeting.
  why_it_matters: Shows large-scale egocentric pretraining can improve out-of-distribution real humanoid manipulation when action representation matches the video frame.

- title: EquivDP3: A SIM(3)-Invariant Point-Cloud Encoder for Data-Efficient Humanoid Loco-Manipulation
  authors: Abu Hanif Muhammad Syarubany; Chang D. Yoo
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.36575
  paper_url: https://arxiv.org/abs/2609.36575
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [point-cloud-policy, SIM3-equivariance, diffusion-policy, low-data-imitation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adds a SIM(3)-equivariant point-cloud encoder to a hierarchical diffusion policy for low-demo Unitree G1 loco-manipulation.
  why_it_matters: Shows geometric equivariance matters most when humanoid loco-manipulation demos are scarce.

- title: MASkillBlender: Decentralized Whole-Body Coordination for Multi-Humanoid Loco-Manipulation via Skill Blending
  authors: Yifan Hu; Luhang Hong; Mingkang Long; Danning Wang; Chengfeng Jia; Rong Su; et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.01102
  paper_url: https://arxiv.org/abs/2610.01102
  project_url: https://maskillblender.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [multi-humanoid, skill-blending, decentralized-MARL, coordination, whole-body-control]
  robot_platform: multiple humanoid embodiments
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns decentralized high-level policies over reusable single-humanoid skills for coordinated multi-humanoid loco-manipulation.
  why_it_matters: Extends skill-blending style WBC from one robot to homogeneous multi-humanoid coordination without task-specific motion references.

- title: CEER2: Directional and Tunable End-Effector and Root Compliance for Humanoid Loco-Manipulation
  authors: Xinyuan Luo; Chunyuan Yang; Boyuan Chen; Xianyi Cheng
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.38709
  paper_url: https://arxiv.org/abs/2609.38709
  project_url: https://ee-root-compliance.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [directional-compliance, root-compliance, force-following, collaborative-carrying, humanoid]
  robot_platform: physical humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Modulates a fixed whole-body tracker with high-level directional end-effector and root compliance commands estimated from proprioceptive force history.
  why_it_matters: Lets a humanoid choose when to preserve motion accuracy, yield to contact, or follow external force during collaborative manipulation.

- title: Humanoid Loco-Manipulation With Discrete VLA Model
  authors: Wenxin Shao; Siqi Chai; Kun Li; Kerou Zhang; Xinzhou Jiang; Wei Xu; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.35709
  paper_url: https://arxiv.org/abs/2609.35709
  project_url: https://horizonrobotics.github.io/gail/Holo-M/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [discrete-VLA, action-tokenization, grouped-diffusion-decoding, SIMPLE, Holo-M]
  robot_platform: humanoid loco-manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Extends a language model vocabulary with body-part-specific humanoid action tokens and decodes them through grouped discrete diffusion.
  why_it_matters: Makes discrete VLA action modeling viable for heterogeneous whole-body humanoid action spaces instead of only tabletop arms.

- title: KPI: A Promptable Kernel for Physical Interaction on Humanoids
  authors: Yikai Wang; Honghao Zhu; Xiao Hu; Hao Zhang; Zelin Wang; Yip Fun Yeung; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.36151
  paper_url: https://arxiv.org/abs/2609.36151
  project_url: https://kpi-robot.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [promptable-interaction, compliance-contract, physical-interaction, humanoid-agent, whole-body-tracking]
  robot_platform: physical humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Lets a trajectory source provide per-direction interaction contracts so a kernel can adapt stiffness, damping, references, and feedforward at contact rate.
  why_it_matters: Gives agentic humanoid task plans a compact interface for specifying how contact should feel, not just where the body should move.

- title: Humanoid Rickshaw Pulling: Whole-Body Locomotion under Coupled Wheeled Loads
  authors: Yangzhi Yang; Xiansheng Lin; Zhaoming Xie; Xiaobin Xiong
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.04238
  paper_url: https://arxiv.org/abs/2610.04238
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [payload-transport, coupled-loads, rickshaw-pulling, teacher-student, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills privileged load and interaction-force information into a history-conditioned G1 policy for starting, turning, and stopping a loaded wheeled rickshaw.
  why_it_matters: Demonstrates persistent upper-body contact and heavy-load locomotion on hardware, including human-passenger payloads up to 115 kg.

- title: Exploiting Hierarchical Controller Structure in Contextual Parameter Learning for Humanoid Loco-Manipulation
  authors: Sebastian Hirt; Lukas Theiner; Jan Peters; Rolf Findeisen
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.04609
  paper_url: https://arxiv.org/abs/2610.04609
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [hierarchical-control, contextual-parameter-learning, Bayesian-optimization, performance-decomposition]
  robot_platform: humanoid loco-manipulation controller hierarchy
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses correlated multi-output contextual Bayesian optimization to tune parameters across hierarchical humanoid loco-manipulation control layers.
  why_it_matters: Addresses the cross-layer tuning problem that appears when task planning, whole-body motion, and low-level control are optimized independently.

- title: CoDance: Learning Reactive and Compliant Human-Humanoid Interaction from Video
  authors: Zhuoqun Chen; Shucheng Jia; Boyuan Chen
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.05324
  paper_url: https://arxiv.org/abs/2610.05324
  project_url: https://generalroboticslab.com/CoDance
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [human-humanoid-interaction, partnered-dance, compliance-augmentation, video-to-policy]
  robot_platform: humanoid partnered interaction
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Retargets partnered human dance video into humanoid references and augments them with multi-link compliance so policies coordinate footsteps and two-hand contact with a moving partner.
  why_it_matters: Adds physically compliant human-humanoid interaction from video, where locomotion and sustained hand contact must be solved together.

- title: Dataset-Free Compliant Humanoid Loco-Manipulation with Dynamic Online Posture
  authors: Seungho Yeom; Zhenyu Wu; Jaeyoung Huh; Diego Williams; Yuheng Zhi; Soofiyan Atar; Michael Yip
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.05678
  paper_url: https://arxiv.org/abs/2610.05678
  project_url: https://oclo-humanoid.github.io/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [dataset-free, compliant-control, online-posture, end-effector-targets, humanoid]
  robot_platform: humanoid loco-manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains OCLO without human motion data, generating pelvis and torso posture online from reachability priors while learning whole-body compliance from measured forces.
  why_it_matters: Reduces dependence on curated human-motion corpora for end-effector-commanded humanoid loco-manipulation.

- title: I-BFM: Reward-Conditioned Robust Humanoid Interaction via Unsupervised Reinforcement Learning
  authors: Ziqi Han; Yitang Li; Junhan Sun; Fanrong Dong; Yaojie Shen; Lei Ye; Zetong Jing; Yongqi Zhang; Yiming Zhang; Xue Wang; Hao Zhao
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.06129
  paper_url: https://arxiv.org/abs/2610.06129
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [behavior-foundation-model, humanoid-object-interaction, unsupervised-RL, forward-backward-representations]
  robot_platform: humanoid-object interaction
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns a reward-conditioned behavior foundation model over coupled humanoid, object, and contact dynamics for closed-loop humanoid-object interaction.
  why_it_matters: Moves promptable humanoid BFMs from motion tracking toward physical interaction where object state and contact dynamics are part of the policy state.

- title: InterMimicGen: Scaling Humanoid Loco-Manipulation through Self-Evolving Motion Imitation
  authors: Yucheng Zhang; Sirui Xu; Jinhong Li; Liuyu Bian; Anatulya Nandi; Derek Zhang; Xiangchen Liu; Xueting Li; Umar Iqbal; Yu-Xiong Wang; Liang-Yan Gui
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.06850
  paper_url: https://arxiv.org/abs/2610.06850
  project_url: https://sirui-xu.github.io/InterMimicGen/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [self-evolving-imitation, HOI-retargeting, dexterous-loco-manipulation, humanoid-motion-resource]
  robot_platform: humanoid with dexterous hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Retargets heterogeneous human-object interaction datasets into humanoid references, trains a generalist tracker, then iteratively keeps executable task-preserving motion variants.
  why_it_matters: Builds a data flywheel for expanding sparse HOI demonstrations into a broader executable humanoid loco-manipulation motion resource.

- title: iGPC: Generative Motion Priors for Object-Aware Humanoid Interaction
  authors: Anujith Muraleedharan; Abdul Ahad Butt; Nolan Fey; Yash Prabhu; Anamika J H; Sandor Felber; Maurice Rahme; Ivan Laptev
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.08120
  paper_url: https://arxiv.org/abs/2610.08120
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [generative-motion-prior, object-aware-interaction, affordance-cues, perception-driven-student]
  robot_platform: humanoid object-interaction
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adapts a generative pretrained controller into interaction experts conditioned on scene affordances, then distills object-interaction skills into a perception-driven student.
  why_it_matters: Tests whether large human-motion priors can transfer to contact-rich humanoid environment interaction rather than only free-space tracking.

- title: Humanoid Horizon: Extending Task Horizon in Whole-Body Loco-Manipulation via Parallel Training, Dynamic Starting, and Reward Gating
  authors: Haozhuo Zhang; Qiang Zhang; Jian Tang; Mingzhe Ni; Michele Caprio; Angelo Cangelosi; Wei Pan
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.08320
  paper_url: https://arxiv.org/abs/2610.08320
  project_url: https://haozhuo-zhang.github.io/Humanoid-Horizon-project-page/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [long-horizon, reward-gating, dynamic-starting, parallel-training, object-transport]
  robot_platform: LHM-Humanoid benchmark
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses parallel stage streams, dynamic starts, and reward gating to train a shared humanoid policy for multi-object sequential transport without forgetting earlier stages.
  why_it_matters: Focuses on the task-horizon bottleneck in indoor humanoid loco-manipulation, where preserving already-placed objects matters as much as moving the next one.

- title: HULK: Learning Whole-Body Forceful Loco-Manipulation for Humanoids
  authors: An Dang; Arturo Flores Alvarez; Yu-Ming Chen; Conor Mc Gartoll; Helen Sun; Aaron Ames; Nima Fazeli; Manikantan Nambi
  year: 2026
  venue: ICRA 2027 / arXiv 2026.10
  arxiv_id: 2610.08970
  paper_url: https://arxiv.org/abs/2610.08970
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [forceful-loco-manipulation, MPC-guided-RL, CBF, large-payloads, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills MPC-guided arm-force and loaded-locomotion teachers into one G1 policy for whole-body manipulation of large, heavy objects.
  why_it_matters: Extends humanoid loco-manipulation to sustained forceful contact where payload mass shifts balance and command tracking.

- title: Workhorse: Learning Robust Whole-Body Humanoid Loco-Manipulation from Human Data
  authors: Songbo Hu; Qiayuan Liao; Yufeng Chi; Kevin Zakka; Yakun Sophia Shao; Pieter Abbeel; Koushil Sreenath
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.09117
  paper_url: https://arxiv.org/abs/2610.09117
  project_url: https://hsb0508.github.io/workhorse/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [human-demonstrations, visual-planning, whole-body-tracking, robot-free-data, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns a visual planner and whole-body tracker from the same robot-free human poses so a G1 can sort, catch, topple, and climb objects with recovery.
  why_it_matters: Demonstrates human-data-driven loco-manipulation where feet, hands, and torso targets are planned jointly instead of collecting teleop demos per task.

- title: Precise SE(3) End-Effector Tracking in Whole-Body Humanoid Control
  authors: Joohwan Seo; Xiaofeng Guo; Jinkun Cao; Roberto Horowitz; Rocky Duan; Guanya Shi; Koushil Sreenath
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.09479
  paper_url: https://arxiv.org/abs/2610.09479
  project_url: https://resgac.github.io/ResGAC-website/
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [end-effector-tracking, geometric-admittance-control, residual-RL, SE3, whole-body-control]
  robot_platform: humanoid whole-body manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines geometric admittance control with residual RL so humanoids track precise SE(3) end-effector poses while locomotion and balance share the action space.
  why_it_matters: Gives whole-body controllers a more accurate task-space manipulation interface without abandoning learned locomotion coordination.

- title: TAPNAV: Humanoid Navigation through Tactile Active Perception
  authors: Huaze Liu; Zhenyu Wu; Jaehwi Jang; Junjie Sheng; Andrew Collins; Aaron Xie; Zhaoyuan Gu; Kaijie Zhu; Ding Jiang; Kevin Cai; Ye Zhao
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.10748
  paper_url: https://arxiv.org/abs/2610.10748
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [tactile-active-perception, vision-denied-navigation, whole-body-contact, humanoid]
  robot_platform: humanoid navigation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Couples belief-space route planning with information-gain tactile probing and whole-body end-effector contact control for vision-denied humanoid navigation.
  why_it_matters: Treats walls and surrounding structures as active perception resources, expanding humanoid WBC beyond visual navigation.

- title: Co${}^{2}$Skill: Whole-Body Control via Skill Composition for Long-Horizon Human-Environment Interaction
  authors: Jeonghwan Kim; Hyeonwoo Kim; Hanbyul Joo
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.09291
  paper_url: https://arxiv.org/abs/2610.09291
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [skill-composition, human-environment-interaction, motion-prior, long-horizon, dexterous-manipulation]
  robot_platform: simulated humanoid whole-body interaction
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Composes scene-interaction and dexterous object-manipulation skills under a unified policy with goal-conditioned and cross-task curricula.
  why_it_matters: Connects physics-based human-environment interaction with longer-horizon object tasks, a useful bridge between character control and humanoid WBC.

## Weekly additions — 2026-10-30

- title: Learning Force-Reactive Humanoid Loco-Manipulation
  authors: Sihang Li et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.35862
  paper_url: https://arxiv.org/abs/2610.35862
  project_url: https://louis-leee.github.io/FLoRe/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [force-control, diffusion-policy, compliance, whole-body-control, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns vision-and-wrench-conditioned loco-manipulation actions and hand force commands, executed by a compliant whole-body controller.
  why_it_matters: Treats contact force as a first-class command alongside motion for hardware humanoid interaction.

- title: Zero-HLM: Generalizable Humanoid Loco-Manipulation without Real Robot Data
  authors: Dianyi Yang et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.35075
  paper_url: https://arxiv.org/abs/2610.35075
  project_url: https://young-bit.github.io/zero-hlm/
  code_url: https://github.com/YOUNG-bit/zero-hlm
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [real-to-sim-to-real, Gaussian-splatting, simulation-data, VLA, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Builds physics-ready scenes and validated whole-body demonstrations from smartphone captures and simulated source motions.
  why_it_matters: Demonstrates zero-shot G1 loco-manipulation with no task-specific real-robot demonstration collection.

- title: ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation
  authors: Nuo Chen et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.34370
  paper_url: https://arxiv.org/abs/2610.34370
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [agentic-control, long-horizon, skill-orchestration, legged, real-robot]
  robot_platform: legged robots
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Interleaves reasoning, observation, and tool-based locomotion/manipulation execution for long-horizon legged tasks.
  why_it_matters: Makes locomotion an explicit skill domain in an agentic robot-control harness.

- title: HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience
  authors: Yang Liu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.34186
  paper_url: https://arxiv.org/abs/2610.34186
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [VLA, egocentric-data, human-data, motion-tokens, whole-body, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Pre-trains humanoid VLAs on egocentric human and robot data to produce motion tokens and hand-control signals.
  why_it_matters: Scales whole-body VLA training with human experience while addressing visual and proprioceptive embodiment gaps.

## Weekly additions — 2026-10-23

- title: DiPLO: Self-distilled Diffusion Planning for Loco-manipulation
  authors: Shafeef Omar et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.24847
  paper_url: https://arxiv.org/abs/2610.24847
  project_url: https://atarilab.github.io/diplo-website/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [diffusion-planning, self-distillation, RL, G1, sim-to-real]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Self-distills and RL-finetunes a diffusion planner against a frozen whole-body tracker for goal-conditioned loco-manipulation.
  why_it_matters: Demonstrates repeated G1 pick-carry-place execution without real-world fine-tuning.

- title: Action-Aligned Latent Planning for Versatile Humanoid Loco-Manipulation
  authors: Yutang Lin et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.24675
  paper_url: https://arxiv.org/abs/2610.24675
  project_url: https://fiberaa.github.io/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [latent-planning, behavior-foundation-model, flow, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Projects skill policies into a frozen behavioral-foundation-model latent space and trains a unified perceptive flow planner.
  why_it_matters: Offers a shared executable planning representation for heterogeneous contact and manipulation skills.

- title: Humanoid SRL: Augmenting Humanoids with Supernumerary Limbs for Coordinated Loco-Manipulation
  authors: Fukang Liu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.25628
  paper_url: https://arxiv.org/abs/2610.25628
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [supernumerary-limb, contact-rich, trajectory-optimization, RL, hardware]
  robot_platform: augmented humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Coordinates an added robotic arm with humanoid whole-body control for contact-rich tri-arm loco-manipulation.
  why_it_matters: Tests how extending humanoid morphology expands feasible manipulation and support behaviors.

- title: HAF-VLA: Hierarchical Action Flow Framework for Humanoid Vision-Language-Action Control
  authors: Langzhe Gu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.26584
  paper_url: https://arxiv.org/abs/2610.26584
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [VLA, hierarchical-actions, flow-matching, real-robot, whole-body]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: Progressively generates locomotion, head, waist, and full-body manipulation commands from a pretrained flow-matching VLA.
  why_it_matters: Explicitly stages whole-body action generation to adapt mobile-manipulation VLAs to humanoids.

- title: Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience
  authors: Tianqi Liu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.26855
  paper_url: https://arxiv.org/abs/2610.26855
  project_url: https://ropedia.github.io/ropedia-w0/
  code_url: https://github.com/Ropedia/ropedia-w0
  dataset_url: Xp-Data and Xp-Teleop
  category: Loco-Manipulation
  task_tags: [world-model, cross-embodiment, human-data, teleoperation, code]
  robot_platform: multiple humanoid and robot embodiments
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Scales an egocentric loco-manipulation world model across human and robot data with unified kinematic representations.
  why_it_matters: Ships code and a large cross-embodiment data/benchmark suite for human-experience pretraining.

- title: LocoPilot: Single-Operator Bilateral Teleoperation for Loco-Manipulation Policy Learning
  authors: Zhenyu Li et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.27998
  paper_url: https://arxiv.org/abs/2610.27998
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [teleoperation, bilateral, data-collection, policy-learning]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: Presents single-operator bilateral teleoperation for collecting humanoid loco-manipulation policy data.
  why_it_matters: Targets a practical data-collection bottleneck for whole-body mobile manipulation.

- title: SP-HLM: Sparse-Pose-Driven Motion Generation and Whole-Body Control for Humanoid Loco-Manipulation
  authors: Zeyu Zhang et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.30044
  paper_url: https://arxiv.org/abs/2610.30044
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [sparse-pose, motion-prior, VLA, whole-body-control]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses sparse task-critical poses plus a learned motion prior as the interface between VLA intent and whole-body control.
  why_it_matters: Separates spatial task specification from coordinated motion realization in a compact control interface.

- title: LocoManiLab: A Unified Testbed for Data, Policies, Controllers, and Deployment in Humanoid Loco-Manipulation
  authors: Dewei Wang et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.30876
  paper_url: https://arxiv.org/abs/2610.30876
  project_url: ""
  code_url: ""
  dataset_url: LocoManiLab
  category: Loco-Manipulation
  task_tags: [benchmark, teleoperation, deployment, policies, controllers]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Benchmarks data generation, policies, controllers, robustness, and sim-to-real transfer across 234 household loco-manipulation tasks.
  why_it_matters: Supplies a unified evaluation surface for comparing otherwise incompatible humanoid loco-manipulation systems.

- title: Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation
  authors: Chenyuan Chen et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.31166
  paper_url: https://arxiv.org/abs/2610.31166
  project_url: https://memory-before-goal.github.io
  code_url: ""
  dataset_url: HuMeGo
  category: Loco-Manipulation
  task_tags: [VLA, memory, object-events, G1, benchmark]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Maintains an object-guided history of salient events for a whole-body VLA and introduces the HuMeGo benchmark.
  why_it_matters: Shows that preserving the right visual history materially improves long-horizon real G1 task success.

- title: Social Humanoid: Socially Responsive Human-Humanoid Interaction
  authors: Vongani H. Maluleke et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.08407
  paper_url: https://arxiv.org/abs/2611.08407
  project_url: https://von31.github.io/social-humanoid/
  code_url: ""
  dataset_url: Human-Humanoid Interaction benchmark (260 hours)
  category: Loco-Manipulation
  task_tags: [human-humanoid-interaction, social-motion, adaptive-retargeting, whole-body, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Generates and tracks socially responsive whole-body motion conditioned on a partner's motion, including occluded-partner anticipation.
  why_it_matters: Introduces a large human-humanoid interaction benchmark and real-robot partnered behaviors with contact-aware retargeting.

- title: AffectiveVLA: Safe and Intent-Aware VLA Control for Human-Humanoid Social Interaction
  authors: Nikita Kuzmin et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.07712
  paper_url: https://arxiv.org/abs/2611.07712
  project_url: ""
  code_url: ""
  dataset_url: 1300 multimodal VR-teleoperation episodes
  category: Loco-Manipulation
  task_tags: [social-interaction, VLA, intent-gating, compliance, safety, Unitree-G1]
  robot_platform: Unitree G1 with dexterous hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: Gates a whole-body social-interaction VLA by RGB intent recognition and interaction-specific arm compliance.
  why_it_matters: Couples low-latency intent uncertainty and a latched safe-stop mechanism with hardware-tested physical social contact.

- title: HLO-AMP: Hierarchical Loco-Manipulation from Object-Aware Motion Priors
  authors: Jean-Pierre Sleiman et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.05113
  paper_url: https://arxiv.org/abs/2611.05113
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [hierarchical-control, object-aware-motion-prior, bimanual, payload, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains the low-level tracker with the manipulated object physically present, then constrains a high-level policy to its empirical command envelope.
  why_it_matters: Addresses payload-induced whole-body contacts directly instead of approximating them as end-effector disturbances.

- title: Coordinating Humanoid Loco-Manipulation through Action-Conditioned Latent Foresight
  authors: Ju Dong et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.04839
  paper_url: https://arxiv.org/abs/2611.04839
  project_url: https://ju6276.github.io/Action-Grounded-Foresight/
  code_url: ""
  dataset_url: https://huggingface.co/datasets/ju6276/Action-Conditioned-Latent-Foresight
  category: Loco-Manipulation
  task_tags: [latent-foresight, world-model, action-conditioned, whole-body, humanoid]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 📦 Dataset
  one_line: Learns action-conditioned latent foresight to coordinate high-level decisions with whole-body execution.
  why_it_matters: Makes a released foresight dataset available for evaluating predictive interfaces in long-horizon loco-manipulation.

- title: ReGATE: Recurrent Gated Visual Fusion for Reactive Humanoid-Object Interaction
  authors: Hao Zhu; Jorge Peña-Queralta
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.02871
  paper_url: https://arxiv.org/abs/2611.02871
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [egocentric-depth, recurrent-fusion, reactive-control, humanoid-object-interaction]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Fuses egocentric depth, proprioception, and user commands recurrently for reactive object acquisition, transport, and release.
  why_it_matters: Targets the perception-to-whole-body gap in partially observed humanoid-object interaction.

- title: HuG: Learning Humanoid Whole-Body Affordance-Aware Grasping with Active Perception
  authors: Xuanbin Peng et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.01659
  paper_url: https://arxiv.org/abs/2611.01659
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [active-perception, affordance, whole-body-grasping, point-cloud, simulation-to-real]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Combines belief-driven viewpoint selection, point-cloud affordance proposals, and whole-body alignment for grasping.
  why_it_matters: Filters kinematically plausible but dynamically unstable grasps with controller-in-the-loop simulation before real-hardware deployment.

## Weekly additions — 2026-11-13

- title: FORGE: Force-Aware Multi-Granularity Control for Efficient Humanoid Loco-Manipulation
  authors: Liangjun Xing; Ke Fan; Kailin Li; Bin Wang; Xiaojie Niu; Qingwei Ben; Jiafei Cao; Wei Yao; Yebin Liu; Jingbo Wang; Weinan Zhang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.17142
  paper_url: https://arxiv.org/abs/2611.17142
  project_url: https://bb0928.github.io/forge/
  code_url: https://github.com/bb0928/FORGE
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [force-aware-control, teleoperation, contact-estimation, locomotion-prior, humanoid]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Combines a locomotion prior with coarse-to-fine wrist and foot commands plus proprioceptive force estimation for contact-rich loco-manipulation.
  why_it_matters: The official repository includes policy, simulator, training, and deployment-support files for a practical sparse-command interface.

- title: LHNav: Long-Horizon Humanoid Navigation via Multirate Coordination and Physics-Grounded Action Data
  authors: Xueyang Wang; Zehong Shen; Dingkun Wei; Huaijin Pi; Changpeng Wang; Xing Zhu; Hujun Bao; Yujun Shen; Xiaowei Zhou
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.12136
  paper_url: https://arxiv.org/abs/2611.12136
  project_url: https://robbyant-research.github.io/LHNav/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [long-horizon-navigation, VLA, whole-body-execution, physics-grounded-data, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Coordinates language planning, visual motion-token prediction, and whole-body execution at separate rates for multi-destination humanoid navigation.
  why_it_matters: Demonstrates long-horizon real G1 navigation while grounding natural motion generation in collision-aware physical rollouts.

- title: Kimodo-Policy: Learning Kinematic Action Models for Humanoid Loco-Manipulation
  authors: Yunheng Wang; Jiaxi Zhang; Wei Lu; Yuetong Fang; Taowen Wang; Yixiao Feng; Shuning Zhang; Junzhe Xu; Yichi Wang; Zizhao Yuan; Kailun Huang; Lusong Li; Mingqian Zhou; Zecui Zeng; Renjing Xu
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.11554
  paper_url: https://arxiv.org/abs/2611.11554
  project_url: https://kimodo-policy.github.io/
  code_url: https://github.com/kimodo-policy/kimodo-policy
  dataset_url: https://huggingface.co/datasets/YunhengWang/kimodo-policy
  category: Loco-Manipulation
  task_tags: [kinematic-action-model, motion-prior, ControlNet, VLA, humanoid-loco-manipulation]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Uses a pretrained motion generator with visual conditioning and root-body-hand coordination as the action backbone for humanoid loco-manipulation.
  why_it_matters: The MIT-licensed official release provides training, evaluation, model, data, real-world, and benchmark assets for reproducible action-model research.

## Weekly additions — 2026-11-20

- title: PGX: Physically Grounded Execution for Long-Horizon Humanoid Loco-Manipulation
  authors: Kai Lu; Chenyang Ma; Ioannis Havoutis
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.26596
  paper_url: https://arxiv.org/abs/2611.26596
  project_url: https://kl-research.github.io/pgx
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [long-horizon, VLA, humanoid, physical-execution]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Decomposes long-horizon humanoid tasks into physically grounded execution primitives for VLA control.
  why_it_matters: Addresses temporal and precision coupling that makes monolithic humanoid VLA policies brittle.

- title: Reference-Free Humanoid Skateboarding via Termination-Shaped Reinforcement Learning
  authors: Ganeshvar Soenessardien; Michael Przystupa; Kevin Sebastian Luck
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.26054
  paper_url: https://arxiv.org/abs/2611.26054
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [skateboarding, object-mediated-locomotion, reinforcement-learning]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns reference-free humanoid skateboarding by shaping failure termination around coupled body-object dynamics.
  why_it_matters: Expands whole-body locomotion beyond foot-ground contact to a passive externally coupled object.

- title: WEVO: World Model-Enabled VLA Optimization for Whole-Body Loco-Manipulation
  authors: Qianzhong Chen; Muyuan Lin; Yuyin Sun; Mac Schwager; Cheng-Hao Kuo; Roberto Martín-Martín
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.25251
  paper_url: https://arxiv.org/abs/2611.25251
  project_url: https://qianzhong-chen.github.io/wevo.github.io/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [world-model, VLA, reinforcement-learning, loco-manipulation]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Post-trains whole-body humanoid VLA policies using an action-conditioned video world model.
  why_it_matters: Uses predicted physical outcomes to improve VLA behavior without unsafe real-robot exploration.

- title: Body Schema Policy: Body as the Vision-Action Interface for Efficient Robot Loco-Manipulation
  authors: Lechen Zhang; Chenyuan Chen; Muxin Zhou; Zewen He; Yoshihiko Nakamura
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.22713
  paper_url: https://arxiv.org/abs/2611.22713
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [body-schema, vision-action, efficient-policy, humanoid]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses a body-schema representation as a compact interface between vision and whole-body humanoid actions.
  why_it_matters: Seeks efficient loco-manipulation without scaling parameters or task-specific fine-tuning.

- title: Autonomous Track Racing with a Commercially Available Humanoid: System Design and Real-World Deployment
  authors: Koki Inami; Takashi Sato; Hiroyuki Oka; Shota Takizawa; Yuya Takahashi; Amon Suzuki; Hayato Ono; Kohtaro Ihara; Yuki Noka; Shohei Matsugu
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.22445
  paper_url: https://arxiv.org/abs/2611.22445
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [running, autonomous-deployment, humanoid, real-world]
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Details an autonomous running stack that handles lane following, pacing, and hardware limits at a real humanoid race.
  why_it_matters: Provides an end-to-end deployment case beyond controlled laboratory locomotion.

- title: Ego2Sim2Humanoid: Agentic Real-to-Sim for Learning Loco-Manipulation VLAs without Robot Demonstrations
  authors: Chen Liu; Nikolaus Correll
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.19196
  paper_url: https://arxiv.org/abs/2611.19196
  project_url: https://robonana.github.io/ego2sim2humanoid/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [egocentric-data, real-to-sim, VLA, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Converts egocentric RGB-D human recordings into physically verified robot demonstrations for humanoid VLA fine-tuning.
  why_it_matters: Produces robot-view observations and executable labels without collecting teleoperated robot demonstrations.

- title: Leaning Over to Reach Far-Away Objects
  authors: Allen Devaraj; William Xie; Nikolaus Correll
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.19100
  paper_url: https://arxiv.org/abs/2611.19100
  project_url: https://h12leaner.github.io/
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [whole-body-mpc, supported-reaching, contact-rich, Unitree-H1-2]
  robot_platform: Unitree H1-2
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses real-time sampling MPC for braced whole-body reaching and recovery beyond a humanoid's normal standing workspace.
  why_it_matters: Shows repeatable contact-required manipulation on hardware with a roughly 50-cm reach extension.

- title: TMA: Sim-to-Real Forceful Humanoid Manipulation via Tactile-Driven Motor Adaptation
  authors: Yiting Chen; Kelin Yu; Sarthak Kaingade; Bryan Trinh; Kaiyu Hang; Roberto Martin-martin; Nima Fazeli; X. Alice Wu
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.18976
  paper_url: https://arxiv.org/abs/2611.18976
  project_url: http://humanoid-tma.github.io
  code_url: ""
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [tactile-feedback, sim-to-real, forceful-manipulation, Unitree-G1, Revo2]
  robot_platform: Unitree G1 with BrainCo Revo2 hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adapts motor behavior online from tactile history for forceful multi-finger humanoid manipulation.
  why_it_matters: Transfers a tactile-aware door-opening system zero-shot from simulation to a G1 with Revo2 hands.

- title: When Will You Hand It Over? A Hidden Start Delay Makes Self-Play Handover Robust to Unfamiliar Partners
  authors: Mohammad Khoshnazar; Mike Degany; Deyuan Qu; Qing Yang; Matyas Szanto
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.18491
  paper_url: https://arxiv.org/abs/2611.18491
  project_url: ""
  code_url: https://github.com/mkhoshnam/Selfplay-PPO-handover
  dataset_url: null
  category: Loco-Manipulation
  task_tags: [handover, self-play, domain-randomization, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Improves self-played humanoid parcel handover by randomizing an unobserved partner start delay.
  why_it_matters: The official repository includes training, evaluation, checkpoints, and task assets for studying robustness to unseen partners.

## Weekly additions — 2026-12-04

- title: ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors
  authors: Wontaek Kim; Daesol Cho; Jeongeun Park; Minjung Kim; Chan Lee; Jennifer G. Kim; Sehoon Ha
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.05833
  paper_url: https://arxiv.org/abs/2612.05833
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [agentic-control, motion-adaptation, visual-language-model, RGB-D, humanoid]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses a fast visual-language decision model to continually edit a selected motion and invokes language reasoning only when adaptation fails.
  why_it_matters: Couples low-latency reactive motion editing with sparse high-level replanning for dynamic humanoid loco-manipulation.

## Weekly additions — 2026-12-11

- title: Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation
  authors: Tongye Xu; Yumeng Liu; Yijun Fan; Jian Deng; Haojian Lu; Yiyi Liao; Rong Xiong; Yue Wang
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.16207
  paper_url: https://arxiv.org/abs/2612.16207
  project_url: https://nangongyeee.github.io/Emelia/
  code_url: https://github.com/Nangongyeee/Emelia
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [self-improvement, reference-library, diffusion-world-action, DAgger, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Alternates outcome-checked exploration, closed-loop reference rehearsal, and DAgger distillation to grow an executable humanoid skill library.
  why_it_matters: Reports 122/128 real-G1 task trials from a policy distilled from 651 self-collected demonstrations; the official repository currently contains only release material.

- title: OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation
  authors: Keqi Zhu; Zhengyao Wang; Zixuan Li; Chenhan Xiong; Haoyang Li; Liyun Yan; Yizhi Chen; Zhanxiang Cao; Yue Gao
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.16075
  paper_url: https://arxiv.org/abs/2612.16075
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Loco-Manipulation
  task_tags: [policy-reuse, precision-manipulation, arm-controller, stability-screen, humanoid]
  robot_platform: physical humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Reuses a frozen whole-body policy with an independent arm controller by compensating the base policy for commanded arm motion.
  why_it_matters: Enables precision manipulation without lower-body retraining while retaining physical balance feedback.
