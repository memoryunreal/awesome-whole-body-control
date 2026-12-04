# Humanoid Foundation Models & Generalist Policies

Curated list of papers on humanoid foundation models, generalist robot policies, and Vision-Language-Action (VLA) systems applicable to humanoid whole-body control and HOI tasks. 2023-2026 with priority on 2024-2026.

Code-status legend:
- ⭐ Code (full repo committed)
- 🧩 Partial Code (subset / inference-only)
- 📦 Dataset released
- 🌐 Project Page only
- ⏳ Code Coming Soon
- 🔁 Unofficial / community re-implementation
- ❌ No Code Found

---

## Weekly additions — 2026-11-27

- title: DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models
  authors: Sichen Wu; Qian Sun; Mengfan Liu; Weikai Qin; Bike Zhu; Hesheng Wang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.32665
  paper_url: https://arxiv.org/abs/2611.32665
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Humanoid-Foundation
  task_tags: [VLA, differentiable-world-model, execution-aware-training, GR00T, SONIC]
  robot_platform: HumanoidArena
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Backpropagates execution losses through an action-conditioned world model, frozen SONIC controller, and GR00T action sampler.
  why_it_matters: Makes physical execution directly optimize a whole-body VLA generator rather than training generation and tracking independently.

- title: ζ₀: A Framework for World Action Models with Joint Scene and Body Foresight in Humanoid Control
  authors: Yizhi Chen; Zhanxiang Cao; Yitong Wang; Junyu Liu; Hongchu Zeng; Xinyi Peng; Chuxuan Huang; Yicheng Su; Zihao Zhou; Shengcheng Fu; Haoyang Li; Liyun Yan; Tianyue Zhan; Jianming Ma; Yang Zhang; Keqi Zhu; Xiaxi Si; Jinming Yao; Qiao Sun; Shizeng Zhang; Jiangwei Zhong; Yue Gao
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.29277
  paper_url: https://arxiv.org/abs/2611.29277
  project_url: https://chenyizhi123.github.io/zeta0-project/
  code_url: https://github.com/chenyizhi123/Zeta0
  dataset_url: https://huggingface.co/datasets/SII-yizhi/zeta0-real-dataset
  category: Humanoid-Foundation
  task_tags: [world-action-model, body-foresight, VLA, Unitree-G1, Revo2]
  robot_platform: Unitree G1 with BrainCo Revo2 hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Trains a world-action model to jointly forecast scene features and measured whole-body joint trajectories for humanoid VLAs.
  why_it_matters: The official Apache-2.0 release includes training, deployment, SDK, real-G1 data, and printable wrist-mount assets.

- title: Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control
  authors: Yue Huang; Tianshan Zhang; Zeyu Zhang; Jayeon Kang; Akide Liu; Sungjoon Choi; Dacheng Tao; Hao Tang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.29897
  paper_url: https://arxiv.org/abs/2611.29897
  project_url: https://aigeeksgroup.github.io/MotionMamba2.0/
  code_url: https://github.com/AIGeeksGroup/MotionMamba2.0
  dataset_url: https://huggingface.co/datasets/AIGeeksGroup/MotionMamba2.0
  category: Humanoid-Foundation
  task_tags: [diffusion, Mamba, long-horizon, text-conditioned-motion, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Combines root/body diffusion, recurrent Mamba state, and persistent content memory for streaming long-horizon humanoid motion control.
  why_it_matters: Official release provides model/data links and an optimized real-G1 interactive-control implementation.

- title: GR00T N1 / N1.5 — An Open Foundation Model for Generalist Humanoid Robots
  authors: Johan Bjorck, Fernando Castaneda, Nikita Cherniadev, ... NVIDIA GEAR Team
  year: 2025
  venue: arXiv (Mar 2025); NVIDIA Tech Report
  arxiv_id: 2503.14734
  paper_url: https://arxiv.org/abs/2503.14734
  project_url: https://research.nvidia.com/labs/gear/gr00t-n1_5/
  code_url: https://github.com/NVIDIA/Isaac-GR00T
  category: Foundation
  task_tags: [VLA, humanoid, dual-system, flow-matching, large-scale-pretrain, manipulation]
  robot_platform: Fourier GR-1 (humanoid), bimanual arms, single-arm
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Pretrained weights (HF) — N1, N1.5, N1.7 released
  one_line: NVIDIA's open dual-system (VLM + diffusion transformer) VLA pre-trained on real robot, human video, and synthetic data; the reference open humanoid foundation model.
  why_it_matters: First open humanoid foundation model with full code/weights; baseline that virtually every subsequent humanoid VLA paper compares to.

- title: π0 — A Vision-Language-Action Flow Model for General Robot Control
  authors: Kevin Black, Noah Brown, Danny Driess, ... Sergey Levine (Physical Intelligence)
  year: 2024
  venue: arXiv (Oct 2024)
  arxiv_id: 2410.24164
  paper_url: https://arxiv.org/abs/2410.24164
  project_url: https://www.physicalintelligence.company/blog/pi0
  code_url: https://github.com/Physical-Intelligence/openpi
  category: Foundation / VLA
  task_tags: [VLA, flow-matching, generalist, dexterous, mobile-manipulation, 50Hz-control]
  robot_platform: Single-arm, dual-arm, mobile manipulators (multi-embodiment)
  uses_real_robot: yes
  uses_humanoid: no (upper-body humanoid-style bimanual)
  uses_simulation: yes
  code_status: ⭐ Code (openpi) + 📦 Weights (pi0, pi0-FAST, pi0.5)
  why_it_matters: Established the flow-matching action-expert paradigm now adopted by GR00T, X-VLA, π0.5; backbone of many humanoid policies.

- title: π0.5 — A VLA with Open-World Generalization
  authors: Physical Intelligence Team
  year: 2025
  venue: arXiv (Apr 2025)
  arxiv_id: 2504.16054
  paper_url: https://arxiv.org/abs/2504.16054
  project_url: https://www.pi.website/blog/pi05
  code_url: https://github.com/Physical-Intelligence/openpi
  category: Foundation / VLA
  task_tags: [VLA, open-world, mobile-manipulation, knowledge-insulation, co-training]
  robot_platform: Mobile manipulators in unseen real homes (kitchens, bedrooms)
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: no (real-home eval)
  code_status: ⭐ Code (in openpi) + 📦 Weights
  why_it_matters: Demonstrates that heterogeneous co-training enables real open-world deployment, a target for humanoid generalists.

- title: OpenVLA — An Open-Source Vision-Language-Action Model
  authors: Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, ... Chelsea Finn, Sergey Levine
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.09246
  paper_url: https://arxiv.org/abs/2406.09246
  project_url: https://openvla.github.io/
  code_url: https://github.com/openvla/openvla
  category: VLA / Generalist-Policy
  task_tags: [VLA, 7B-LLaMA2, open-source, OXE-pretrain, manipulation]
  robot_platform: WidowX, Franka, multi-arm (29 OXE tasks)
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights (MIT)
  why_it_matters: Reference open-source VLA; near-universal baseline; backbone of many follow-ups (OFT, ECoT, NORA).

- title: OpenVLA-OFT / OFT+ — Fine-Tuning VLAs: Optimizing Speed and Success
  authors: Moo Jin Kim, Chelsea Finn, Percy Liang
  year: 2025
  venue: arXiv (Feb 2025)
  arxiv_id: 2502.19645
  paper_url: https://arxiv.org/abs/2502.19645
  project_url: https://openvla-oft.github.io/
  code_url: https://github.com/moojink/openvla-oft
  category: VLA
  task_tags: [parallel-decoding, action-chunking, L1-regression, FiLM, bimanual-ALOHA, LIBERO]
  robot_platform: ALOHA bimanual, LIBERO sim
  uses_real_robot: yes
  uses_humanoid: yes (bimanual humanoid-style)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Beats π0 / RDT-1B / ACT / Diffusion Policy on bimanual ALOHA; the recipe-of-choice for fine-tuning VLAs to humanoid arms.

- title: RT-1 — Robotics Transformer for Real-World Control at Scale
  authors: Anthony Brohan, Noah Brown, Justice Carbajal, ... (Google)
  year: 2022
  venue: RSS 2023
  arxiv_id: 2212.06817
  paper_url: https://arxiv.org/abs/2212.06817
  project_url: https://robotics-transformer1.github.io/
  code_url: https://github.com/google-research/robotics_transformer
  category: Generalist-Policy
  task_tags: [transformer, EfficientNet+TokenLearner, multi-task, 130k-episodes]
  robot_platform: Everyday Robots mobile manipulators
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: 🧩 Partial Code (training infra released)
  why_it_matters: First large-scale transformer manipulation policy; foundational ancestor of all VLAs.

- title: RT-2 — Vision-Language-Action Models Transfer Web Knowledge to Robotic Control
  authors: Brohan et al. (Google DeepMind)
  year: 2023
  venue: CoRL 2023
  arxiv_id: 2307.15818
  paper_url: https://arxiv.org/abs/2307.15818
  project_url: https://robotics-transformer2.github.io/
  code_url: ""
  category: VLA
  task_tags: [VLA, web-knowledge, co-fine-tuning, PaLI-X, PaLM-E]
  robot_platform: Everyday Robots
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ❌ No Code Found (closed; 🔁 community re-implementations exist)
  why_it_matters: Coined the "VLA" term; canonical reference even though closed-source.

- title: RT-X / Open X-Embodiment — Robotic Learning Datasets and RT-X Models
  authors: Open X-Embodiment Collaboration (21 institutions)
  year: 2023
  venue: ICRA 2024
  arxiv_id: 2310.08864
  paper_url: https://arxiv.org/abs/2310.08864
  project_url: https://robotics-transformer-x.github.io/
  code_url: https://github.com/google-deepmind/open_x_embodiment
  category: Generalist-Policy / Dataset
  task_tags: [cross-embodiment, OXE, 22-robots, 527-skills, dataset]
  robot_platform: 22 different robot embodiments
  uses_real_robot: yes
  uses_humanoid: no (mostly arms)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Dataset (OXE)
  why_it_matters: The de-facto pre-training dataset for nearly every VLA / humanoid foundation model.

- title: RT-H — Action Hierarchies Using Language
  authors: Suneel Belkhale, Ted Xiao, Pierre Sermanet, ... (Google DeepMind)
  year: 2024
  venue: arXiv (Mar 2024)
  arxiv_id: 2403.01823
  paper_url: https://arxiv.org/abs/2403.01823
  project_url: https://rt-hierarchy.github.io/
  code_url: ""
  category: VLA
  task_tags: [language-motions, hierarchy, intervention, RT-2-based]
  robot_platform: Everyday Robots
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: no
  code_status: ❌ No Code Found
  why_it_matters: Introduces "language motions" hierarchy — influential pattern for humanoid skill libraries.

- title: Octo — An Open-Source Generalist Robot Policy
  authors: Octo Model Team — Dibya Ghosh, Homer Walke, Karl Pertsch, ... Sergey Levine
  year: 2024
  venue: RSS 2024
  arxiv_id: 2405.12213
  paper_url: https://arxiv.org/abs/2405.12213
  project_url: https://octo-models.github.io/
  code_url: https://github.com/octo-models/octo
  category: Generalist-Policy
  task_tags: [transformer, diffusion-head, OXE-pretrain, language+goal-image]
  robot_platform: 9 robotic platforms (single+dual arm)
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights (Octo-Small 27M, Octo-Base 93M)
  why_it_matters: Open generalist policy that fine-tunes in hours; a workhorse baseline.

- title: RoboFlamingo — Vision-Language Foundation Models as Effective Robot Imitators
  authors: Xinghang Li, Minghuan Liu, Hanbo Zhang, ... Tao Kong
  year: 2023
  venue: ICLR 2024
  arxiv_id: 2311.01378
  paper_url: https://arxiv.org/abs/2311.01378
  project_url: https://roboflamingo.github.io/
  code_url: https://github.com/RoboFlamingo/RoboFlamingo
  category: VLA
  task_tags: [OpenFlamingo-backbone, imitation, CALVIN, single-GPU]
  robot_platform: CALVIN sim, Franka
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Early influential demonstration that frozen open VLMs can drive manipulation.

- title: GR-1 — Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation
  authors: Hongtao Wu, Ya Jing, Chilam Cheang, ... Tao Kong (ByteDance)
  year: 2023
  venue: ICLR 2024
  arxiv_id: 2312.13139
  paper_url: https://arxiv.org/abs/2312.13139
  project_url: https://gr1-manipulation.github.io/
  code_url: https://github.com/bytedance/GR-1
  category: Foundation
  task_tags: [video-pretrain, GPT-style, visual-prediction, CALVIN]
  robot_platform: Franka, CALVIN sim
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Established video pre-training as a route to manipulation generalization.

- title: GR-2 — A Generative Video-Language-Action Model with Web-Scale Knowledge for Robot Manipulation
  authors: Chilam Cheang, Sijin Chen, Zhongren Cui, ... (ByteDance Research)
  year: 2024
  venue: arXiv (Oct 2024)
  arxiv_id: 2410.06158
  paper_url: https://arxiv.org/abs/2410.06158
  project_url: https://gr2-manipulation.github.io/
  code_url: ""
  category: Foundation
  task_tags: [38M-videos, generative-VLA, multi-task, dual-arm]
  robot_platform: Dual-arm setups
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: 🌐 Project Page only
  why_it_matters: Scales GR-1's video pre-training 50× to 38M clips; 97.7% avg over 100+ tasks.

- title: GR-3 Technical Report
  authors: ByteDance Seed Team
  year: 2025
  venue: arXiv (Jul 2025)
  arxiv_id: 2507.15493
  paper_url: https://arxiv.org/abs/2507.15493
  project_url: https://seed.bytedance.com/GR3
  code_url: ""
  category: Foundation
  task_tags: [VLA, VR-human-data, mobile-bimanual, ByteMini, long-horizon]
  robot_platform: ByteMini bimanual mobile robot
  uses_real_robot: yes
  uses_humanoid: yes (mobile humanoid-style)
  uses_simulation: no
  code_status: 🌐 Project Page only
  why_it_matters: Outperforms π0 on dexterous long-horizon tasks; integrates web VLM, VR-collected human data, and robot data.

- title: RDT-1B — A Diffusion Foundation Model for Bimanual Manipulation
  authors: Songming Liu, Lingxuan Wu, Bangguo Yu, ... Jun Zhu (Tsinghua)
  year: 2024
  venue: ICLR 2025
  arxiv_id: 2410.07864
  paper_url: https://arxiv.org/abs/2410.07864
  project_url: https://rdt-robotics.github.io/
  code_url: https://github.com/thu-ml/RoboticsDiffusionTransformer
  category: Foundation
  task_tags: [diffusion-transformer, 1.2B-params, bimanual, 46-datasets-pretrain]
  robot_platform: ALOHA bimanual + others (46 datasets)
  uses_real_robot: yes
  uses_humanoid: yes (bimanual)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights (HF)
  why_it_matters: Largest open diffusion-based VLA; standard bimanual humanoid baseline.

- title: HPT — Scaling Proprioceptive-Visual Learning with Heterogeneous Pre-trained Transformers
  authors: Lirui Wang, Xinlei Chen, Jialiang Zhao, Kaiming He
  year: 2024
  venue: NeurIPS 2024 (Spotlight)
  arxiv_id: 2409.20537
  paper_url: https://arxiv.org/abs/2409.20537
  project_url: https://liruiw.github.io/hpt/
  code_url: https://github.com/liruiw/HPT
  category: Foundation
  task_tags: [stem-trunk-head, 50-datasets, cross-embodiment, scaling-laws]
  robot_platform: 50+ datasets / many embodiments
  uses_real_robot: yes
  uses_humanoid: yes (in mixture)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Demonstrates clean scaling laws for cross-embodiment policy backbones.

- title: SpatialVLA — Exploring Spatial Representations for Visual-Language-Action Model
  authors: Delin Qu, Haoming Song, Qizhi Chen, ... (Shanghai AI Lab)
  year: 2025
  venue: RSS 2025
  arxiv_id: 2501.15830
  paper_url: https://arxiv.org/abs/2501.15830
  project_url: https://spatialvla.github.io/
  code_url: https://github.com/SpatialVLA/SpatialVLA
  category: VLA
  task_tags: [Ego3D-PE, adaptive-action-grids, 1.1M-episodes, spatial]
  robot_platform: WidowX, Franka, multi-platform
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Inject 3D priors into VLA; strong out-of-distribution spatial generalization.

- title: NORA — A Small Open-Sourced Generalist Vision Language Action Model
  authors: Chia-Yu Hung, Qi Sun, Pengfei Hong, ... Soujanya Poria (DeCLaRe Lab)
  year: 2025
  venue: arXiv (Apr 2025)
  arxiv_id: 2504.19854
  paper_url: https://arxiv.org/abs/2504.19854
  project_url: https://declare-lab.github.io/nora
  code_url: https://github.com/declare-lab/nora
  category: VLA
  task_tags: [3B-Qwen2.5VL, FAST+-tokenizer, edge-friendly]
  robot_platform: WidowX, real-world tasks
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights (MIT)
  why_it_matters: Compact 3B VLA — practical for low-power on-board humanoid deployment.

- title: AgiBot World Colosseo + GO-1 — Large-scale Manipulation Platform
  authors: AgiBot Team / OpenDriveLab
  year: 2025
  venue: IROS 2025 / IEEE T-RO 2026
  arxiv_id: 2503.06669
  paper_url: https://arxiv.org/abs/2503.06669
  project_url: https://agibot-world.com/
  code_url: https://github.com/OpenDriveLab/AgiBot-World
  category: Foundation / Dataset
  task_tags: [1M-trajectories, 217-tasks, ViLLA, latent-action, humanoid]
  robot_platform: AgiBot mobile humanoid (whole-body, dexterous hands, tactile)
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Dataset (CC BY-NC-SA) + GO-1 weights
  why_it_matters: Largest open humanoid manipulation dataset; GO-1 ViLLA framework beats RDT by 32%.

- title: X-VLA — Soft-Prompted Transformer as Scalable Cross-Embodiment VLA Model
  authors: Jinliang Zheng, Jianxiong Li, ... (2toinf)
  year: 2025
  venue: ICLR 2026
  arxiv_id: 2510.10274
  paper_url: https://arxiv.org/abs/2510.10274
  project_url: https://2toinf.github.io/X-VLA/
  code_url: https://github.com/2toinf/X-VLA
  category: VLA
  task_tags: [flow-matching, soft-prompts, cross-embodiment, 290K-episodes]
  robot_platform: 7 platforms incl. Droid, Robomind, AgiBot
  uses_real_robot: yes
  uses_humanoid: yes (AgiBot)
  uses_simulation: yes
  code_status: ⭐ Code (ICLR 2026)
  why_it_matters: Won AgiBot World Challenge @ IROS 2025; minimal-parameter cross-embodiment recipe.

- title: WholeBodyVLA — Towards Unified Latent VLA for Whole-Body Loco-Manipulation Control
  authors: OpenDriveLab Team
  year: 2025
  venue: ICLR 2026
  arxiv_id: 2512.11047
  paper_url: https://arxiv.org/abs/2512.11047
  project_url: https://opendrivelab.com/WholeBodyVLA/
  code_url: https://github.com/OpenDriveLab/WholebodyVLA
  category: Foundation
  task_tags: [whole-body, loco-manipulation, latent-action, RL-low-level, action-free-video]
  robot_platform: AgiBot X2 humanoid
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ⭐ Code (ICLR 2026)
  why_it_matters: Among the first unified VLA frameworks for humanoid loco-manipulation (push 50kg cart, squat-grasp).

- title: Humanoid-VLA — Towards Universal Humanoid Control with Visual Integration
  authors: Pengxiang Ding, Jianfei Ma, ... (multi-institution)
  year: 2025
  venue: arXiv (Feb 2025)
  arxiv_id: 2502.14795
  paper_url: https://arxiv.org/abs/2502.14795
  project_url: ""
  code_url: ""
  category: Foundation
  task_tags: [language-motion-pretrain, egocentric-video, humanoid, motion-control]
  robot_platform: Humanoid (paper-described)
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ❌ No Code Found
  why_it_matters: Multi-stage humanoid VLA recipe: language-motion pre-align → egocentric vision tuning.

- title: LeVERB — Humanoid Whole-Body Control with Latent Vision-Language Instruction
  authors: Haoru Xue, Xiaoyu Huang, ... S. Shankar Sastry, Koushil Sreenath (UC Berkeley)
  year: 2025
  venue: arXiv (Jun 2025) — CoRL 2025
  arxiv_id: 2506.13751
  paper_url: https://arxiv.org/abs/2506.13751
  project_url: https://ember-lab-berkeley.github.io/LeVERB-Webpage/
  code_url: https://github.com/EmberLab/LeVERB
  category: Foundation
  task_tags: [hierarchical, latent-verbs, sim-to-real, RL-WBC, benchmark]
  robot_platform: Humanoid (Unitree H1-style sim-to-real ready)
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: 🧩 Partial Code + 🌐 Project Page (benchmark released)
  why_it_matters: First sim-to-real-ready closed-loop vision-language WBC benchmark for humanoids.

- title: Humanoid Policy ~ Human Policy (HAT / PH2D)
  authors: Ri-Zhao Qiu, Shiqi Yang, Xuxin Cheng, ... Xiaolong Wang
  year: 2025
  venue: arXiv (Mar 2025)
  arxiv_id: 2503.13441
  paper_url: https://arxiv.org/abs/2503.13441
  project_url: https://human-as-robot.github.io/
  code_url: https://github.com/RogerQi/human-policy
  category: Generalist-Policy
  task_tags: [VR-egocentric, human-data, HAT-transformer, cross-embodiment]
  robot_platform: Unitree H1 humanoid + dexterous hands; human VR data
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: no
  code_status: ⭐ Code + 📦 Dataset (PH2D)
  why_it_matters: Human and humanoid trained as a single embodiment via shared state-action space.

- title: EgoVLA — Learning VLA Models from Egocentric Human Videos
  authors: Ruihan Yang, Qinxi Yu, Yecheng Jason Ma, Xiaolong Wang
  year: 2025
  venue: arXiv (Jul 2025)
  arxiv_id: 2507.12440
  paper_url: https://arxiv.org/abs/2507.12440
  project_url: https://rchalyang.github.io/EgoVLA/
  code_url: ""
  category: VLA
  task_tags: [egocentric, IK-retargeting, Ego-Humanoid-Manipulation-Benchmark]
  robot_platform: Unitree H1 + Inspire dexterous hands
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: 🌐 Project Page (benchmark + dataset planned)
  why_it_matters: Builds humanoid VLA directly from internet-scale egocentric human video.

- title: EgoZero — Robot Learning from Smart Glasses
  authors: Vincent Liu, Ademi Adeniji, Haotian Fu, Lerrel Pinto
  year: 2025
  venue: arXiv (May 2025)
  arxiv_id: 2505.20290
  paper_url: https://arxiv.org/abs/2505.20290
  project_url: https://egozero-robot.github.io/
  code_url: https://github.com/vliu15/egozero
  category: Generalist-Policy
  task_tags: [Project-Aria, zero-robot-data, 3D-points, morphology-agnostic]
  robot_platform: Franka Panda gripper
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: no
  code_status: ⭐ Code
  why_it_matters: Learns deployable policies from smart-glasses human demos with zero robot data.

- title: Robotic Control via Embodied Chain-of-Thought Reasoning (ECoT)
  authors: Michał Zawalski, William Chen, Karl Pertsch, ... Sergey Levine
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2407.08693
  paper_url: https://arxiv.org/abs/2407.08693
  project_url: https://embodied-cot.github.io/
  code_url: https://github.com/MichalZawalski/embodied-CoT
  category: VLA
  task_tags: [chain-of-thought, OpenVLA, plans+bbox+motion-primitives]
  robot_platform: WidowX (BridgeData V2)
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Dataset (HF)
  why_it_matters: +28% absolute success on OpenVLA via interleaved embodied reasoning.

- title: RoboBrain — A Unified Brain Model for Robotic Manipulation
  authors: Yuheng Ji, Huajie Tan, ... (BAAI / FlagOpen)
  year: 2025
  venue: CVPR 2025
  arxiv_id: 2502.21257
  paper_url: https://arxiv.org/abs/2502.21257
  project_url: https://superrobobrain.github.io/
  code_url: https://github.com/FlagOpen/RoboBrain
  category: Foundation
  task_tags: [planning, affordance, trajectory, ShareRobot-dataset]
  robot_platform: Multi-platform manipulation
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights + 📦 Dataset
  why_it_matters: Unified MLLM-based "robotic brain" for high-level planning, affordance and trajectory prediction.

- title: NaVILA — Legged Robot VLA Model for Navigation
  authors: An-Chieh Cheng, Yandong Ji, ... Xiaolong Wang (NVIDIA + UCSD)
  year: 2024
  venue: RSS 2025
  arxiv_id: 2412.04453
  paper_url: https://arxiv.org/abs/2412.04453
  project_url: https://navila-bot.github.io/
  code_url: https://github.com/AnjieCheng/NaVILA
  category: VLA
  task_tags: [VLN, mid-level-action, locomotion-RL, humanoid+quadruped]
  robot_platform: Unitree humanoid + quadruped
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ⭐ Code (NaVILA)
  why_it_matters: Foundational navigation VLA for both humanoids and quadrupeds.

- title: Helix — A VLA Model for Generalist Humanoid Control
  authors: Figure AI Research Team
  year: 2025
  venue: Figure AI Tech Report (Feb 2025)
  arxiv_id: ""
  paper_url: https://www.figure.ai/news/helix
  project_url: https://www.figure.ai/helix
  code_url: ""
  category: Foundation
  task_tags: [System1+System2, 35-DoF, 200Hz, on-device, dual-robot]
  robot_platform: Figure 02 humanoid
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: no
  code_status: ❌ No Code Found (proprietary)
  why_it_matters: First commercial humanoid upper-body VLA running fully on-board low-power GPUs.

- title: 1X World Model — Evaluating Bits, Not Atoms
  authors: 1X Technologies World Model Team
  year: 2024
  venue: 1X Tech Report; 2024–2026 release cycle
  arxiv_id: ""
  paper_url: https://www.1x.tech/1x-world-model.pdf
  project_url: https://www.1x.tech/discover/1x-world-model
  code_url: https://github.com/1x-technologies/1xgpt
  category: Foundation (World Model)
  task_tags: [world-model, video-prediction, EVE, NEO, evaluation-platform]
  robot_platform: 1X EVE / NEO humanoid
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: 🧩 Partial Code (1xgpt challenge code) + 📦 Dataset
  why_it_matters: First contact-rich whole-body humanoid world model with public evaluation challenge.

- title: Cosmos World Foundation Model Platform for Physical AI
  authors: NVIDIA Cosmos Team
  year: 2025
  venue: arXiv (Jan 2025)
  arxiv_id: 2501.03575
  paper_url: https://arxiv.org/abs/2501.03575
  project_url: https://www.nvidia.com/en-us/ai/cosmos/
  code_url: https://github.com/nvidia-cosmos/cosmos-predict2.5
  category: Foundation (World Model)
  task_tags: [world-foundation-model, video-diffusion, autoregressive, tokenizers]
  robot_platform: Multi-domain physical AI (robots, AVs)
  uses_real_robot: yes
  uses_humanoid: yes (humanoid use cases)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights (NVIDIA Open Model License)
  why_it_matters: Backbone world model for synthetic data and policy evaluation in humanoid pipelines.

- title: Cosmos-Reason1 — From Physical Common Sense to Embodied Reasoning
  authors: NVIDIA Cosmos Team
  year: 2025
  venue: arXiv (Mar 2025)
  arxiv_id: 2503.15558
  paper_url: https://arxiv.org/abs/2503.15558
  project_url: https://research.nvidia.com/labs/dir/cosmos-reason1/
  code_url: https://github.com/nvidia-cosmos/cosmos-reason1
  category: Foundation
  task_tags: [physical-common-sense, embodied-reasoning, 7B+56B, CoT, RL]
  robot_platform: General physical AI agents
  uses_real_robot: no (reasoning model)
  uses_humanoid: yes (downstream)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Pluggable physical-AI System-2 reasoning model used inside Cosmos-Predict2.5 and many humanoid stacks.

- title: Cosmos-Predict2 / 2.5 — World Simulation with Video Foundation Models for Physical AI
  authors: NVIDIA Cosmos Team
  year: 2025
  venue: arXiv (Nov 2025)
  arxiv_id: 2511.00062
  paper_url: https://arxiv.org/abs/2511.00062
  project_url: https://research.nvidia.com/labs/cosmos-lab/cosmos-predict1/
  code_url: https://github.com/nvidia-cosmos/cosmos-predict2.5
  category: Foundation (World Model)
  task_tags: [text2world, image2world, video2world, flow-matching, 2B+14B]
  robot_platform: Generic physical AI
  uses_real_robot: yes (eval)
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Latest unified video world-model used as humanoid policy evaluator and synthetic-data engine.

- title: Cosmos Policy — Fine-Tuning Video Models for Visuomotor Control and Planning
  authors: NVIDIA Research
  year: 2026
  venue: arXiv (Jan 2026)
  arxiv_id: 2601.16163
  paper_url: https://arxiv.org/abs/2601.16163
  project_url: ""
  code_url: https://github.com/nv-tlabs/cosmos-policy
  category: Generalist-Policy
  task_tags: [video-foundation-model, LIBERO, RoboCasa, visuomotor]
  robot_platform: LIBERO, RoboCasa simulators
  uses_real_robot: no
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Demonstrates Cosmos video models fine-tuned directly into actionable robot policies.

- title: ALOHA Unleashed — A Simple Recipe for Robot Dexterity
  authors: Tony Z. Zhao, Jonathan Tompson, Danny Driess, ... Pierre Sermanet
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2410.13126
  paper_url: https://arxiv.org/abs/2410.13126
  project_url: https://aloha-unleashed.github.io/
  code_url: https://github.com/google-deepmind/aloha_unleashed
  category: Generalist-Policy
  task_tags: [diffusion, transformer, ALOHA-2, 26k-demos, deformables]
  robot_platform: ALOHA 2 bimanual
  uses_real_robot: yes
  uses_humanoid: yes (bimanual)
  uses_simulation: yes
  code_status: 🧩 Partial (sim envs released)
  why_it_matters: Strong dexterous bimanual baseline (shoe-tying, shirt-hanging) for humanoid arm benchmarks.

- title: ACT — Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ALOHA)
  authors: Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn
  year: 2023
  venue: RSS 2023
  arxiv_id: 2304.13705
  paper_url: https://arxiv.org/abs/2304.13705
  project_url: https://tonyzhaozh.github.io/aloha/
  code_url: https://github.com/tonyzhaozh/act
  category: Generalist-Policy
  task_tags: [action-chunking, CVAE, bimanual, low-cost]
  robot_platform: ALOHA bimanual
  uses_real_robot: yes
  uses_humanoid: yes (bimanual)
  uses_simulation: no
  code_status: ⭐ Code
  why_it_matters: Foundational action-chunking architecture used in nearly every bimanual humanoid VLA.

- title: Diffusion Policy — Visuomotor Policy Learning via Action Diffusion
  authors: Cheng Chi, Siyuan Feng, Yilun Du, ... Shuran Song
  year: 2023
  venue: RSS 2023; IJRR 2024
  arxiv_id: 2303.04137
  paper_url: https://arxiv.org/abs/2303.04137
  project_url: https://diffusion-policy.cs.columbia.edu/
  code_url: https://github.com/real-stanford/diffusion_policy
  category: Generalist-Policy
  task_tags: [diffusion, multimodal, visuomotor, foundation-baseline]
  robot_platform: Multiple manipulation platforms
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: The diffusion-policy foundation that underpins π0, RDT, ALOHA-Unleashed, OFT.

- title: TinyVLA — Towards Fast, Data-Efficient Vision-Language-Action Models
  authors: Junjie Wen, Yichen Zhu, ... (Midea Group / SJTU)
  year: 2024
  venue: RA-L 2025
  arxiv_id: 2409.12514
  paper_url: https://arxiv.org/abs/2409.12514
  project_url: https://tiny-vla.github.io/
  code_url: https://github.com/lesjie-wen/tinyvla
  category: VLA
  task_tags: [<1B-VLM, diffusion-head, edge, fast]
  robot_platform: Franka, real-world tasks
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Compact VLA (>5× smaller than OpenVLA) with higher success — practical humanoid edge deployment.

- title: DexVLA — Vision-Language Model with Plug-In Diffusion Expert
  authors: Junjie Wen, Yichen Zhu, ... (Midea Group)
  year: 2025
  venue: arXiv (Feb 2025)
  arxiv_id: 2502.05855
  paper_url: https://arxiv.org/abs/2502.05855
  project_url: https://dex-vla.github.io/
  code_url: https://github.com/juruobenruo/DexVLA
  category: VLA
  task_tags: [diffusion-expert, 1B-action, cross-embodiment, dexterous]
  robot_platform: Multiple bimanual / dexterous platforms
  uses_real_robot: yes
  uses_humanoid: yes (bimanual)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Plug-in 1B diffusion expert into VLM — directly relevant for humanoid bimanual dexterity.

- title: DexGraspVLA — A VLA Framework Towards General Dexterous Grasping
  authors: Yifan Zhong, Xuchuan Huang, Ruochong Li, ... (Psi-Robot)
  year: 2025
  venue: AAAI 2026 Oral
  arxiv_id: 2502.20900
  paper_url: https://arxiv.org/abs/2502.20900
  project_url: https://dexgraspvla.github.io/
  code_url: https://github.com/Psi-Robot/DexGraspVLA
  category: VLA
  task_tags: [hierarchical, dexterous-hand, zero-shot, cluttered-scenes]
  robot_platform: Dexterous hands (relevant to humanoid)
  uses_real_robot: yes
  uses_humanoid: yes (hands)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: 90+% zero-shot dexterous grasping on thousands of unseen cluttered scenes.

- title: GraspVLA — A Grasping Foundation Model Pre-trained on Billion-Scale Synthetic Action Data
  authors: GalaxeaAI
  year: 2025
  venue: arXiv (May 2025)
  arxiv_id: 2505.03233
  paper_url: https://arxiv.org/abs/2505.03233
  project_url: https://pku-epic.github.io/GraspVLA-web/
  code_url: https://github.com/PKU-EPIC/GraspVLA
  category: Foundation
  task_tags: [SynGrasp-1B, flow-matching, progressive-action-generation]
  robot_platform: Multi-arm, multi-gripper
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights + 📦 Dataset (synthetic)
  why_it_matters: Demonstrates billion-scale synthetic-action pretraining is sufficient for grasping foundation models.

- title: WorldVLA — Towards Autoregressive Action World Model
  authors: Jun Cen, Chaohui Yu, Hangjie Yuan, ...
  year: 2025
  venue: arXiv (Jun 2025)
  arxiv_id: 2506.21539
  paper_url: https://arxiv.org/abs/2506.21539
  project_url: https://github.com/alibaba-damo-academy/WorldVLA
  code_url: https://github.com/alibaba-damo-academy/WorldVLA
  category: Foundation
  task_tags: [autoregressive, world-model+VLA, image+action-tokens]
  robot_platform: LIBERO + real
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code
  why_it_matters: Unifies action prediction and world prediction in one autoregressive transformer.

- title: Dita — Scaling Diffusion Transformer for Generalist VLA Policy
  authors: Zhi Hou, Tianyi Zhang, ... (Shanghai AI Lab)
  year: 2025
  venue: ICCV 2025
  arxiv_id: 2503.19757
  paper_url: https://arxiv.org/abs/2503.19757
  project_url: https://robodita.github.io/
  code_url: https://github.com/RoboDita/Dita
  category: Generalist-Policy
  task_tags: [diffusion-transformer, in-context-conditioning, 334M, OXE-pretrain]
  robot_platform: Multiple OXE platforms
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Lightweight (334M) but scalable DiT-style generalist VLA — strong long-horizon performance.

- title: InternVLA-M1 — A Spatially Guided VLA Framework for Generalist Robot Policy
  authors: InternRobotics Team (Shanghai AI Lab)
  year: 2025
  venue: arXiv (Oct 2025)
  arxiv_id: 2510.13778
  paper_url: https://arxiv.org/abs/2510.13778
  project_url: https://internrobotics.github.io/internvla-m1.github.io/
  code_url: https://github.com/InternRobotics/InternVLA-M1
  category: VLA
  task_tags: [spatial-grounding, 2.3M-spatial-data, language+action-heads]
  robot_platform: SimplerEnv, WidowX, LIBERO Franka, real
  uses_real_robot: yes
  uses_humanoid: no
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Spatial grounding as the bridge between instructions and embodiment-aware actions.

- title: MoManipVLA — Transferring VLA Models for General Mobile Manipulation
  authors: Zhenyu Wu, Yuheng Zhou, ... (BUPT / NTU / Tsinghua)
  year: 2025
  venue: CVPR 2025
  arxiv_id: 2503.13446
  paper_url: https://arxiv.org/abs/2503.13446
  project_url: https://gary3410.github.io/momanipVLA/
  code_url: ""
  category: VLA
  task_tags: [mobile-manipulation, bilevel-optimization, OVMM]
  robot_platform: Mobile manipulators (humanoid-relevant)
  uses_real_robot: yes
  uses_humanoid: yes (mobile)
  uses_simulation: yes
  code_status: 🌐 Project Page
  why_it_matters: Adapts fixed-base VLAs to mobile humanoid loco-manipulation via bilevel waypoint optimization.

- title: MotionGPT — Human Motion as a Foreign Language
  authors: Biao Jiang, Xin Chen, Wen Liu, ... (Fudan / Tencent)
  year: 2023
  venue: NeurIPS 2023
  arxiv_id: 2306.14795
  paper_url: https://arxiv.org/abs/2306.14795
  project_url: https://motion-gpt.github.io/
  code_url: https://github.com/OpenMotionLab/MotionGPT
  category: Foundation (Motion)
  task_tags: [VQ-VAE, motion-tokens, T5, generation+understanding]
  robot_platform: Human motion (retargettable to humanoid)
  uses_real_robot: no
  uses_humanoid: yes (motion)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights
  why_it_matters: Foundational motion-language model used by retargeting pipelines feeding humanoid VLAs.

- title: MotionGPT-2 — A General-Purpose Motion-Language Model for Motion Generation and Understanding
  authors: Yuan Wang, Di Huang, ... (Fudan)
  year: 2024
  venue: arXiv (Oct 2024)
  arxiv_id: 2410.21747
  paper_url: https://arxiv.org/abs/2410.21747
  project_url: ""
  code_url: ""
  category: Foundation (Motion)
  task_tags: [Part-Aware-VQVAE, holistic-3D-motion, multimodal]
  robot_platform: Human motion
  uses_real_robot: no
  uses_humanoid: yes (motion)
  uses_simulation: yes
  code_status: ❌ No Code Found
  why_it_matters: Holistic body+hand motion-language model — input modality for humanoid skill libraries.

- title: FAST — Efficient Action Tokenization for Vision-Language-Action Models
  authors: Karl Pertsch, Kyle Stachowicz, Brian Ichter, ... Sergey Levine (Physical Intelligence)
  year: 2025
  venue: arXiv (Jan 2025)
  arxiv_id: 2501.09747
  paper_url: https://arxiv.org/abs/2501.09747
  project_url: https://www.pi.website/research/fast
  code_url: https://github.com/Physical-Intelligence/openpi
  category: VLA (component)
  task_tags: [DCT, BPE, action-tokenizer, autoregressive]
  robot_platform: Multi-platform (used as universal tokenizer)
  uses_real_robot: yes
  uses_humanoid: yes (downstream)
  uses_simulation: yes
  code_status: ⭐ Code + 📦 Weights (FAST+ universal tokenizer on HF)
  why_it_matters: Drop-in tokenizer used by NORA, π0-FAST, GR00T, and many subsequent VLAs.

- title: Gemini Robotics — Bringing AI into the Physical World (incl. Robotics-ER, 1.5, On-Device)
  authors: Google DeepMind Robotics Team
  year: 2025
  venue: arXiv (Mar 2025)
  arxiv_id: 2503.20020
  paper_url: https://arxiv.org/abs/2503.20020
  project_url: https://deepmind.google/models/gemini-robotics/
  code_url: ""
  category: Foundation
  task_tags: [Gemini-2.0-VLA, ER-reasoning, multi-embodiment, Apptronik-Apollo]
  robot_platform: Apollo humanoid (Apptronik), bimanual arms
  uses_real_robot: yes
  uses_humanoid: yes
  uses_simulation: yes
  code_status: ❌ No Code Found (closed)
  why_it_matters: Frontier closed humanoid VLA from DeepMind — partner for Apptronik Apollo.

- title: MolmoAct 2 — Action Reasoning Models for Real-world Deployment
  authors: Haoquan Fang; Jiafei Duan; Donovan Clay; Sam Wang; Shuo Liu; Weikai Huang; Xiang Fan; Wei-Chuan Tsai; Shirui Chen; Yi Ru Wang; Shanli Xing; Jaemin Cho; Jae Sung Park; Ainaz Eftekhar; Peter Sushko; Karen Farley; Angad Wadhwa; Cole Harrison; Winson Han; Ying-Chun Lee; Eli VanderBilt; Rose Hendrix; Suveen Ellawela; Lucas Ngoo; Joyce Chai; Zhongzheng Ren; Ali Farhadi; Dieter Fox; Ranjay Krishna
  year: 2026
  venue: arXiv 2026.05
  arxiv_id: 2605.02881
  paper_url: https://arxiv.org/abs/2605.02881
  project_url: https://allenai.org/blog/molmoact2
  code_url: https://github.com/allenai/molmoact2
  category: Foundation
  task_tags: [action-reasoning, VLA, MolmoER, OpenFAST, MolmoThink, bimanual, LIBERO, DROID]
  robot_platform: Franka, SO100/SO101, bimanual YAM
  uses_real_robot: true
  uses_humanoid: false
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Open VLA stack with MolmoER backbone, OpenFAST action tokenizer, MolmoThink adaptive-reasoning variant, and 720h bimanual dataset.
  why_it_matters: AI2/UW fully-open follow-up to MolmoAct competing with Pi-05 and Gemini Robotics ER-1.5; weights and datasets released, training code staged.

- title: OMG: Omni-Modal Motion Generation for Generalist Humanoid Control
  authors: Siqiao Huang; Kun-Ying Lee; Dongming Qiao; Guanqi He; Zhenyu Wang; Yitang Li; Shaoting Zhu; Hang Zhao
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.10340
  paper_url: https://arxiv.org/abs/2606.10340
  project_url: https://tsinghua-mars-lab.github.io/OMG/
  code_url: https://github.com/Tsinghua-MARS-Lab/OMG
  category: Foundation
  task_tags: [omni-modal, motion-generation, generalist-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Generalist humanoid control stack that places an omni-modal motion-generation brain above a reactive tracking controller.
  why_it_matters: Open Tsinghua MARS attempt to unify diverse conditioning modalities for humanoid skills.

- title: MotionWAM: Towards Foundation World Action Models for Real-Time Humanoid Loco-Manipulation
  authors: Jia Zheng; Teli Ma; Yudong Fan; Zifan Wang; Shuo Yang; Junwei Liang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.09215
  paper_url: https://arxiv.org/abs/2606.09215
  project_url: ""
  code_url: ""
  category: Foundation
  task_tags: [world-action-model, real-time, loco-manipulation, humanoid]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Real-time world-action model for humanoid loco-manipulation that avoids slow video-action denoising loops.
  why_it_matters: Brings WAM-style foundation policies into the whole-body humanoid setting.

- title: Ego-Pi: VLA Fine-Tuning for Ego-Centric Human and Robot Data
  authors: Ji Woong Kim; Ke Wang; Zipeng Fu; Sirui Chen; Cong Zhao; Jeff Lai; Chelsea Finn
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.08107
  paper_url: https://arxiv.org/abs/2606.08107
  project_url: https://egopipaper.github.io/
  code_url: ""
  category: Foundation
  task_tags: [VLA, ego-centric-data, human-data, dexterous-humanoid]
  robot_platform: humanoid hands / dexterous embodiments
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Studies pi0.5 fine-tuning across egocentric human data and humanoid embodiments with dexterous five-finger hands.
  why_it_matters: Tests whether internet-scale egocentric human data can relieve humanoid manipulation data scarcity.

- title: Perceptive Behavior Foundation Model: Adapting Human Motion Priors to Robot-Centric Terrain
  authors: Zifan Wang; Yizhao Li; Teli Ma; Qiang Zhang; Yudong Fan; Hao Xu; Shuo Yang; Junwei Liang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.08059
  paper_url: https://arxiv.org/abs/2606.08059
  project_url: ""
  code_url: ""
  category: Foundation
  task_tags: [behavior-foundation-model, terrain, human-motion-prior, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adapts broad human motion priors to robot-centric terrain constraints for reusable perceptive whole-body behavior.
  why_it_matters: Addresses the mismatch between human motion demonstrations and robot deployment environments.

- title: Humanoid-GPT: Scaling Data and Structure for Zero-Shot Motion Tracking
  authors: Zekun Qi; Xuchuan Chen; Dairu Liu; Chenghuai Lin; Yunrui Lian; Sikai Liang; Zhikai Zhang; Yu Guan; Jilong Wang; Wenyao Zhang; Xinqiang Yu; He Wang
  year: 2026
  venue: CVPR 2026
  arxiv_id: 2606.03985
  paper_url: https://arxiv.org/abs/2606.03985
  project_url: https://github.com/GalaxyGeneralRobotics/Humanoid-GPT
  code_url: https://github.com/GalaxyGeneralRobotics/Humanoid-GPT
  category: Foundation
  task_tags: [GPT-style-transformer, zero-shot-tracking, billion-frame-corpus, Unitree-G1]
  robot_platform: Unitree G1 / humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: GPT-style causal Transformer trained on a two-billion-frame retargeted motion corpus for zero-shot whole-body tracking.
  why_it_matters: A clear scaling-law-style entry in humanoid motion-tracking foundation models.

- title: MotionVLA: Vision-Language-Action Model for Humanoid Motion
  authors: Nonghai Zhang; Siyu Zhai; Yanjun Li; Zeyu Zhang; Zhihan Yin; Yandong Guo; Boxin Shi; Hao Tang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.15142
  paper_url: https://arxiv.org/abs/2606.15142
  project_url: https://aigeeksgroup.github.io/MotionVLA
  code_url: https://github.com/AIGeeksGroup/MotionVLA
  category: Foundation
  task_tags: [VLA, humanoid-motion, dual-stream-tokenization, text-scene-conditioning]
  robot_platform: humanoid motion / HumanML3D / MBench
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Adapts VLA-style autoregressive modeling to humanoid motion with separate low-frequency pose and high-frequency velocity streams.
  why_it_matters: Bridges language-conditioned motion generation and humanoid-control foundation models with a released implementation.

- title: WOLF-VLA: Whole-Body Humanoid Optimal Locomotion Framework for Vision-Language-Action Learning
  authors: Melya Boukheddimi; Omar Adjali; Daniel Sontag; Frank Kirchner
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.25591
  paper_url: https://arxiv.org/abs/2606.25591
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [VLA, optimal-control, humanoid-locomotion, language-conditioned-control]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Builds a VLA training framework from whole-body optimal-control trajectories, egocentric observations, and language instructions for humanoid locomotion tasks.
  why_it_matters: Pushes VLA-style policies into dynamically consistent, contact-rich humanoid locomotion rather than tabletop manipulation only.

- title: Human-as-Humanoid: Enabling Zero-Shot Humanoid Learning from Ego-Exo Human Videos with Human-Aligned Embodiments
  authors: Xiaopeng Lin; Ruoqi Yang; Shijie Lian; Zhaolong Shen; Bin Yu; Changti Wu; Haibao Liu; Yuxiang Zhang; Hong Li; Qiyuan Su; Haochen Liu; Xuguo He; Yukun Shi; Cong Huang; Zhirui Zhang; Bojun Cheng; Kai Chen
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.32009
  paper_url: https://arxiv.org/abs/2606.32009
  project_url: https://zgc-embodyai.github.io/Human-as-Humanoid
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-VLA, ego-exo-video, human-to-humanoid, PrimeU]
  robot_platform: PrimeU 60-DoF upper-body humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Converts synchronized ego-exo human videos into controller-aligned humanoid action chunks for VLA post-training on a human-aligned 60-DoF upper-body robot.
  why_it_matters: Gives humanoid VLAs a path to scale from human video demonstrations instead of relying only on expensive target-robot teleoperation.

- title: Scaling Behavior Foundation Model for Humanoid Robots
  authors: Weishuai Zeng; Kangning Yin; Xiaojie Niu; Shunlin Lu; Weixiang Zhong; Jiahe Chen; Feiyu Jia; Xiao Chen; Zirui Wang; Furui Xu; Ming Zhou; Kailin Li; Weinan Zhang; He Wang; Li Yi; Dahua Lin; Jiangmiao Pang; Jingbo Wang
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.15163
  paper_url: https://arxiv.org/abs/2607.15163
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [behavior-foundation-model, humanoid-transformer, motion-tracking, scaling]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Studies the scaling recipe for humanoid BFMs by coordinating global-frame motion tracking, reference diversity, rollout volume, and a Humanoid Transformer architecture.
  why_it_matters: Gives a structured scaling analysis for general-purpose humanoid control rather than treating data size, architecture, and learning paradigm independently.

- title: Closing the Loop in Humanoid VLA: Persistent 3D Object Tokens for Verifiable Loco-Manipulation
  authors: Peng Ren; Haoyang Ge; Jiang Zhao; Cong Huang; Yukun Shi; Pei Chi; Kai Chen
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.18016
  paper_url: https://arxiv.org/abs/2607.18016
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-VLA, persistent-object-tokens, closed-loop-execution, Unitree-G1]
  robot_platform: Unitree G1 / Being-0-aligned humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: POT-VLA maintains role-indexed 3D object records that both condition whole-body action generation and verify geometric task predicates during execution.
  why_it_matters: Makes object state persistent across occlusion, contact, and recovery, closing a key loop for long-horizon humanoid VLA loco-manipulation.

- title: RynnBrain 1.1: Towards More Capable and Generalizable Embodied Foundation Model
  authors: Kehan Li; Bohan Hou; Minghao Zhu; Tianyi Zhang; Zesen Cheng; Zhikai Wang; Sicong Leng; Xin Li; Xiao Lin; Biying Yao; Minghua Zeng; Jiangpin Liu; Ronghao Dang; Jiayan Guo; Siteng Huang; Haoyu Zhao; Heng Ping; Yaxi Zhao; Kexiang Wang; Tong Lu; Shengke Xue; Jiahao Tang; Yulei Wang; Zejing Wang; Jianwei Gao; Shijian Lu; Chengju Liu; Jianfei Yang; Mingxiu Chen; Deli Zhao
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.17977
  paper_url: https://arxiv.org/abs/2607.17977
  project_url: https://alibaba-damo-academy.github.io/RynnBrain/
  code_url: https://github.com/alibaba-damo-academy/RynnBrain
  dataset_url: https://huggingface.co/collections/Alibaba-DAMO-Academy/rynnbrain-11
  category: Foundation
  task_tags: [embodied-foundation-model, humanoid-VLA, multi-embodiment, contact-point-prediction, Unitree-G1]
  robot_platform: Unitree G1 / Astribot-S1 / Tianji-Wuji
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Releases RynnBrain 1.1 embodied foundation models and cookbooks, including a RynnBrain-VLA evaluated on G1 and other embodiments.
  why_it_matters: Adds a released model family and official tooling to the humanoid VLA stack, with explicit contact and 3D grounding outputs for robot manipulation.

- title: Closing the Lab-to-Store Gap: A Data-Efficient Post-Training and Experience-Driven Learning VLA Framework for Retail Humanoids
  authors: Roger Sala Siso; Tiago Silverio; Jakob Sand; Tran Nguyen Le
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.20345
  paper_url: https://arxiv.org/abs/2607.20345
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-VLA, post-training, retail-robotics, experience-driven-learning, GR00T]
  robot_platform: Unitree G1-Edu / GR00T N1.6
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: DEED post-trains a GR00T-based humanoid VLA for supermarket chip restocking with data curation, control-frequency alignment, visual highlighting, and experience-driven refinement.
  why_it_matters: Documents the systems work needed to move humanoid VLAs from lab demos to store-floor deployment with limited data and compute.

- title: CLIFT: Turning Gemini Robotics On-Device into Humanoid Specialists via Non-Invasive Closed-Loop Iterative Fine-Tuning
  authors: Yuxin Chen; Hari Srikanth; Nathan Jew; Menglin Wu; Pengcheng Wang; Junli Ren; Masayoshi Tomizuka; Peng Xu; Jinyu Xie; Thomas Tian
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.29172
  paper_url: https://arxiv.org/abs/2607.29172
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-specialization, Gemini-Robotics, closed-loop-finetuning, managed-SFT]
  robot_platform: humanoid manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Studies closed-loop adaptation of a managed closed-weight robot foundation model for contact-rich humanoid manipulation without access to model weights or gradients.
  why_it_matters: Clarifies what can and cannot be improved when humanoid teams depend on proprietary VLA fine-tuning APIs rather than open policy internals.

- title: HAF: Adapting Generalist VLAs to Humanoid Whole-Body Loco-manipulation via Hierarchical Action Flow and Spectral Latent RL
  authors: Langzhe Gu; Chengkai Hou; Meng Li; Xinhua Wang; Jiaming Liu; Xinyuan Lv; Bowei Zhang; Shuanghao Bai; Guangrun Li; Jingyang He; Gaole Dai; Ziluo Ding; Zhiyuan Xu; Kuan Cheng; Jian Tang; Zhengping Che; Shanghang Zhang
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.16837
  paper_url: https://arxiv.org/abs/2608.16837
  project_url: https://grange007.github.io/HAF/
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-VLA, hierarchical-action-flow, spectral-latent-RL, whole-body-loco-manipulation]
  robot_platform: real-world humanoid loco-manipulation tasks
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Wraps a frozen flow-matching VLA with staged whole-body action generation and compact latent RL steering for humanoid loco-manipulation.
  why_it_matters: Shows a path to adapt generalist VLA backbones to high-dimensional humanoid control without directly fine-tuning the full model online.

- title: EATR-Stereo: Embodiment-Aware Token Routing of Paired Stereo Evidence for Humanoid Vision-Language-Action Control
  authors: Songwei Wu; Rui Zhao; Fan Yang; Zhongqiang Nie; Zhiduo Jiang; Wandong Sun; Yuwei Li; Jian Hu; Yang Liu; Hong Liu
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.17453
  paper_url: https://arxiv.org/abs/2608.17453
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-VLA, stereo-vision, token-routing, proprioception-conditioned, long-horizon-control]
  robot_platform: 33-DoF physical humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: ❌ No Code Found
  one_line: Routes auxiliary stereo-view tokens into a frozen VLA according to primary-view alignment and body-segment proprioception for humanoid manipulation.
  why_it_matters: Targets a practical humanoid VLA bottleneck: exploiting head-mounted stereo without breaking the pretrained primary-view vision-language pathway.

- title: One Policy, Many Embodiments: Unified Camera-Centric Action Geometry Pre-training for Heterogeneous Embodied Manipulation
  authors: Xiaomi Embodied Intelligence Team; University of Macau; Shaoqing Xu; Fang Li; Guozhi Zhan; Zhixiang Duan; Yuhan Wang; Yuechen Luo; Shengyin Jiang; Hanbing Li; Zhiying Du; Longlong Wang; Longmei Jiang; Weixiang Liang; Ying Gong; Yong Pan; Ziping Zhao; Zhiyuan Chen; Yangwei You; Kun Ma; Qinyuan Liu; Hangjun Ye; Zhi-xin Yang
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.26058
  paper_url: https://arxiv.org/abs/2608.26058
  project_url: https://public-bots.github.io/UCAG-P
  code_url: https://github.com/Public-BOTs/UCAG-P
  dataset_url: ""
  category: Foundation
  task_tags: [heterogeneous-embodiments, camera-centric-actions, VLA, humanoid-manipulation, human-demonstrations]
  robot_platform: humanoids / robot arms / human hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Pretrains a single VLA policy over camera-observable anchor motions, then translates shared action geometry into embodiment-specific controls.
  why_it_matters: Offers a cross-embodiment action representation that explicitly includes humanoid manipulation alongside robot arms and human demonstrations, but the repo currently contains project media only.

- title: V-Link: Recovering Lost Visual Representations in Action DiT for Vision-Language-Action Models
  authors: Yehao Lu; Jiarui Yang; Yuning Su; Yufeng Xie; Yu Zhong; Yazhou Zhang; Haiyu Lan; Kaixiang Lu; Peiwen Lin; Chuang Wang; Zequn Qin; Enyu Li; Xi Li
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.25308
  paper_url: https://arxiv.org/abs/2608.25308
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [VLA, action-DiT, visual-representation-recovery, GR00T-N1.6, humanoid-manipulation]
  robot_platform: AGIBOT A3 Ultra / humanoid manipulation tasks
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Injects spatial and semantic visual query features back into an Action DiT so VLA action heads retain 3D geometry and semantic grounding.
  why_it_matters: Reports large gains on real humanoid manipulation tasks using a GR00T-family base, making the VL-to-action information bottleneck directly relevant to humanoid VLA adaptation.

- title: AnyWorld: Factorized Egocentric World Models for Cross-Embodiment Generalization
  authors: Cheng Chen; Jerry Bai; Jiacheng Wei; Boyu Chen; Xiaoji Zheng; Fan Wu; Minghao Yang; Tianrun Chen; Ruibo Li; Xiaoyu Yue; Xiaoyang Guo; Yixiao Ge; Guosheng Lin; Fayao Liu
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.29242
  paper_url: https://arxiv.org/abs/2608.29242
  project_url: https://xpeng-robotics.github.io/anyworld/
  code_url: https://github.com/xpeng-robotics/AnyWorld
  dataset_url: ""
  category: Foundation
  task_tags: [egocentric-world-models, cross-embodiment, human-video-to-robot, robot-native-rollouts, humanoid-manipulation]
  robot_platform: RoboCasa GR1 / IRON humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Factorizes egocentric interaction data into action, camera, and embodiment controls to generate robot-native video-action rollouts and improve real IRON humanoid manipulation.
  why_it_matters: Provides a verified open world-model pipeline for recomposing unpaired human interaction videos into humanoid-relevant manipulation experience.

- title: X-WBC: A Cross-Embodiment Foundation Model for Humanoid Whole-Body Control
  authors: Juntong Zhang; Chun Gu; Li Zhang
  year: 2026
  venue: CoRL 2026 / arXiv 2026.09
  arxiv_id: 2609.15213
  paper_url: https://arxiv.org/abs/2609.15213
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [cross-embodiment, whole-body-control, causal-transformer, multi-humanoid, VR-commands]
  robot_platform: nine simulated embodiments / four real humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Separates shared human motion semantics from robot-specific execution modules so heterogeneous humanoids can jointly train a reusable WBC representation.
  why_it_matters: Treats humanoid embodiments as shared data sources for foundation-scale whole-body control instead of isolated one-policy-per-robot projects.

- title: WholeBodyWAM: Generalizing Pre-trained World-Action Priors to Humanoid Loco-Manipulation via WBC-Grounded Coordination
  authors: Zhuo Li; Yiming Yao; Jim Tan; Mengjie Jing; Zhipeng Dong; Fei Chen
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.16644
  paper_url: https://arxiv.org/abs/2609.16644
  project_url: https://wholebodywam.github.io/
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [world-action-model, WBC-grounding, humanoid-loco-manipulation, visual-dynamics, coordination]
  robot_platform: humanoid loco-manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Extends pretrained world-action priors with WBC-grounded coordination signals so humanoid policies predict visual dynamics, manipulation actions, and whole-body intents together.
  why_it_matters: Reuses broad WAM pretraining while respecting the heterogeneous controller interfaces that make humanoid loco-manipulation different from tabletop manipulation.

- title: XPACE: Joint World and Action Modeling from Heterogeneous Experience
  authors: Jiacheng Wei; Jerry Bai; Xiaoyu Yue; Zidong Wang; Xiaoyang Guo; Cheng Chen; Fanqi Pu; Fan Wu; Zhixu Yue; Yizhuo Li; Feng Qiu; Bo Liu; Yuying Ge; Hui Zhou; Chenyi Chen; Yixiao Ge
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.17372
  paper_url: https://arxiv.org/abs/2609.17372
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [world-action-model, heterogeneous-experience, video-prediction, recovery-data, IRON-humanoid]
  robot_platform: XPENG IRON humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Jointly models future video and executable robot actions from heterogeneous human and robot experience, then uses its simulator to synthesize recovery supervision.
  why_it_matters: Shows how a humanoid world-action model can transfer human-observed skills and improve closed-loop recovery without collecting every failure mode on hardware.

- title: WholeBodyWAM: Learning Whole-Body World Action Models with Scalable Motion Priors
  authors: Bowei Zhang; Qiyao Zhang; Shuanghao Bai; Xinhua Wang; Meng Li; Yilei Wang; Leiwang Zhang; Jian Tang; Lu Zhou; Lei Sun; Zhengping Che
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.18197
  paper_url: https://arxiv.org/abs/2609.18197
  project_url: https://zbzyjya.github.io/WholeBodyWAM/
  code_url: ""
  dataset_url: UniMotion-4K announced in paper
  category: Foundation
  task_tags: [world-action-model, motion-prior, UniMotion-4K, mixture-of-transformers, humanoid-manipulation]
  robot_platform: real-world humanoid manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Pretrains a language-conditioned motion expert on heterogeneous human and humanoid motion, then integrates it with video and action experts for target-robot post-training.
  why_it_matters: Makes large-scale motion pretraining a reusable predictive prior for humanoid world-action modeling when target-robot trajectories are scarce.

- title: CrossBFM: Distilling a Shared Latent Behavior Space Across Humanoid Embodiments
  authors: Tan-Dzung Do; Tuan Dat Phuong; Nico Bohlinger; Cuc T. Trinh; Siwei Ju; Vien Anh Ngo; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.38087
  paper_url: https://arxiv.org/abs/2609.38087
  project_url: https://dotandung.github.io/crossbfm/
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [behavior-foundation-model, cross-embodiment, latent-distillation, motion-tracking, humanoid]
  robot_platform: multiple real humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Distills a shared latent behavior space across humanoid embodiments using retargeting correspondences, then trains latent-conditioned trackers per robot.
  why_it_matters: Treats the BFM latent space itself as the transferable asset, lowering the cost of building promptable behavior models for new humanoids.

- title: Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies
  authors: Galbot Team; Xuchuan Chen; Xiaoqian Cheng; Yu Deng; Lihe Ding; Shaocong Dong; Xiangjun Gao; Haozhe Jia; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.38537
  paper_url: https://arxiv.org/abs/2609.38537
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [embodied-policy, generalist-model-evaluation, humanoid-bench, VLA, locomotion]
  robot_platform: HumanoidBench / multiple robot domains
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Evaluates GPT-6 Astra across robot domains, including humanoid locomotion and humanoid loco-manipulation with pretrained whole-body controllers.
  why_it_matters: Provides a broad negative/positive capability map for using frontier generalist models as action generators or high-level embodied policy components.

- title: Being-M0.7: A Latent World-Action Model for Humanoid Robots
  authors: Junpeng Yue; Boyuan Li; Yuxuan Wang; Zepeng Wang; Yuhui Fu; Feiyang Xie; Yu Zhang; Jing Zhang; Xianqi Zhang; Weibo Li; Xiaofei Zheng; Yuming Fang; Jiangxing Wang; Zongqing Lu
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.11283
  paper_url: https://arxiv.org/abs/2610.11283
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [latent-world-action-model, humanoid-loco-manipulation, mixed-modality-human-data, whole-body-motion]
  robot_platform: humanoid robots
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Transfers visual-motion priors from mixed video-only, motion-only, and paired human data into humanoid control through pretraining, mid-training, and action post-training.
  why_it_matters: Uses large unpaired human-centric corpora to address scarce paired video-motion-action supervision for humanoid loco-manipulation.

- title: Humanoid World Action Model With Joint State--Action Generation
  authors: Yan Yang; Jikun Rong; Minzhao Zhu; Zheyi Zhao; Qirui Hu; Zihan Lan; Weixin Mao; Yinhao Li; Zhen Fu; Hua Chen
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.12026
  paper_url: https://arxiv.org/abs/2610.12026
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [humanoid-WAM, joint-state-action-generation, VLA, whole-body-control]
  robot_platform: humanoid manipulation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Models future visual observations together with realized humanoid body states and reference actions to reduce the action-execution gap in hierarchical WAM/VLA systems.
  why_it_matters: Explicitly accounts for the difference between commanded actions and what whole-body control actually executes on a balancing humanoid.

- title: VioLA: Learning Generalist Humanoid Control Policies from Human Data
  authors: Mert Albaba; Jens Beißwenger; Anna Manasyan; Daniel Marta; Michael J. Black; Wieland Brendel; Andreas Krause; Georg Martius; Martin Riedmiller
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.12435
  paper_url: https://arxiv.org/abs/2610.12435
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Foundation
  task_tags: [generalist-humanoid-policy, human-data, motion-latents, body-hand-control]
  robot_platform: humanoid robots with hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Predicts shared body and hand motion latents from human data, then executes them through pretrained humanoid body and hand controllers.
  why_it_matters: Reframes generalist humanoid policy learning around transferable motion latents instead of sparse robot joint-command demonstrations.

- title: HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness
  authors: Qingzhou Lu et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.08039
  paper_url: https://arxiv.org/abs/2611.08039
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Foundation
  task_tags: [VLM, task-space-harness, whole-body-control, generalization, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Exposes pelvis, torso, hands, walking, and gaze through a measured task-space harness that a fine-tuned VLM can operate.
  why_it_matters: Shows task transfer from five base skills to SIMPLE and HumanoidArena, with a real G1 box-carrying demonstration.

- title: Perceptive Humanoid Motion from Simulation
  authors: Siyuan Hu et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.06908
  paper_url: https://arxiv.org/abs/2611.06908
  project_url: https://apple-aiml-research.github.io/ml-halo/
  code_url: https://github.com/apple-aiml-research/ml-halo
  dataset_url: null
  category: Foundation
  task_tags: [vision-language-motion, procedural-homes, sim-to-real, long-horizon, HALO]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Scales vision-language-motion supervision through a thousand procedural homes and orchestrates resulting physical skills.
  why_it_matters: Official code accompanies a sim-trained system reporting 91% zero-shot real-world success across six unmapped environments.

- title: Movens-Zero: Scaling Humanoid Motion Foundation Models with Large-Scale Human Videos
  authors: Wendong Bu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.41877
  paper_url: https://arxiv.org/abs/2610.41877
  project_url: https://movens-zero.github.io/
  code_url: https://github.com/wendell0218/Movens-Zero
  dataset_url: https://huggingface.co/datasets/wendell0218/OmniHM-5M
  category: Foundation
  task_tags: [motion-foundation-model, human-video, multimodal, flow-matching, closed-loop]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Builds Movens-5M from Internet video and trains a multimodal motion model for real-time closed-loop execution.
  why_it_matters: Releases the model and large execution-verified human/humanoid motion data needed to study scale effects in motion foundation models.

---

## Weekly additions — 2026-12-04

- title: RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model
  authors: Chenhui Dong; Zhipeng Wang; Haozhe Xu; Wenhao Feng; Yifei Zhao; Yanmin Zhou; Bin He
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.06159
  paper_url: https://arxiv.org/abs/2612.06159
  project_url: https://Robo-Mo.github.io
  code_url: ""
  dataset_url: ""
  category: Humanoid-Foundation
  task_tags: [motion-foundation-model, diffusion, differentiable-world-model, text-to-motion, music-to-motion]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses a tracker-guided differentiable world model to steer text- and music-conditioned humanoid motion diffusion toward executable trajectories.
  why_it_matters: Integrates long-horizon generative motion with physical tracking feedback and reports real-robot validation.

## Quick stats
## Weekly additions — 2026-11-20

- title: Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience
  authors: EngineAI
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.26420
  paper_url: https://arxiv.org/abs/2611.26420
  project_url: https://engineai-robotics.github.io/Awaken-HI
  code_url: ""
  dataset_url: https://huggingface.co/datasets/EngineAI-Embodied/Awaken-Human
  category: Humanoid-Foundation
  task_tags: [whole-body-human-data, VLA, loco-manipulation, scaling]
  robot_platform: EngineAI T800
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: false
  code_status: 📦 Dataset
  one_line: Pretrains a humanoid VLA on synchronized egocentric stereo video and whole-body human motion before robot adaptation.
  why_it_matters: Releases Awaken-Human at roughly 50,000 hours and reports strong eight-task real-robot transfer.

- title: ECHO: In-Context Behavior Foundation Model for Humanoid Whole-Body Control
  authors: Xingyi Wang; Bin Li; Jiyuan Shi; Chenyun Zhang; Weiji Xie; Xiangyu Miao; Junsong Wu; Wei Song; Shiqiang Zhu; Chenjia Bai
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.25778
  paper_url: https://arxiv.org/abs/2611.25778
  project_url: https://mwondering.github.io/echo-bfm/
  code_url: ""
  dataset_url: null
  category: Humanoid-Foundation
  task_tags: [in-context-learning, behavior-foundation-model, whole-body-control]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses in-context conditioning to make a humanoid behavior foundation model adapt execution to physical conditions.
  why_it_matters: Separates broad motion capability from dynamics-aware precise behavior at inference time.

## Quick stats
- 43 papers covered.
- 28 papers with ⭐ full code; 5 partial; 4 project-page only; 1 coming-soon; 5 closed.
- Years: 2022 (1), 2023 (4), 2024 (10), 2025 (24), 2026 (2 — Cosmos Policy, ICLR/AAAI 2026 entries).
- Humanoid-specific (whole-body / bimanual): GR00T, Helix, AgiBot World+GO-1, WholeBodyVLA, Humanoid-VLA, LeVERB, EgoVLA, Humanoid Policy~Human Policy, NaVILA, Gemini Robotics, ALOHA Unleashed, ACT, RDT-1B, DexVLA, DexGraspVLA, MoManipVLA, OFT+, MotionGPT(-2), 1X World Model, GR-3.
