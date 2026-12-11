# Whole-Body Motion Tracking and Imitation (Humanoid Robots & Physics-Based Characters)

Curated 2022-2026 with priority on 2024-2026.
Code-status legend: ⭐ Code | 🧩 Partial Code | 📦 Dataset | 🌐 Project Page | ⏳ Code Coming Soon | 🔁 Unofficial Code | ❌ No Code Found.

---

## Foundational Physics-Based Character Animation (2018-2023)

- title: DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills
  authors: Xue Bin Peng, Pieter Abbeel, Sergey Levine, Michiel van de Panne
  year: 2018
  venue: SIGGRAPH 2018 (TOG)
  arxiv_id: 1804.02717
  paper_url: https://arxiv.org/abs/1804.02717
  project_url: https://xbpeng.github.io/projects/DeepMimic/index.html
  code_url: https://github.com/xbpeng/DeepMimic
  category: Motion-Imitation
  task_tags: [RL, motion-imitation, character-anim, PPO, reference-state-init]
  robot_platform: SMPL/Mujoco humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Foundational RL framework for imitating mocap clips on simulated characters with reference state initialization and early termination.
  why_it_matters: Established the dominant motion-tracking RL recipe used by virtually all later humanoid-tracking papers.

- title: AMP: Adversarial Motion Priors for Stylized Physics-Based Character Control
  authors: Xue Bin Peng, Ze Ma, Pieter Abbeel, Sergey Levine, Angjoo Kanazawa
  year: 2021
  venue: SIGGRAPH 2021 (TOG)
  arxiv_id: 2104.02180
  paper_url: https://arxiv.org/abs/2104.02180
  project_url: https://xbpeng.github.io/projects/AMP/index.html
  code_url: https://github.com/xbpeng/MimicKit
  category: Motion-Imitation
  task_tags: [adversarial-imitation, GAN-style, character-anim, motion-prior]
  robot_platform: simulated character
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Replaces hand-crafted imitation rewards with an adversarial discriminator that scores motion realism vs. an unstructured mocap dataset.
  why_it_matters: Foundational style/motion prior used as a building block in countless humanoid RL pipelines (incl. legged locomotion).

- title: ASE: Large-Scale Reusable Adversarial Skill Embeddings for Physically Simulated Characters
  authors: Xue Bin Peng, Yunrong Guo, Lina Halper, Sergey Levine, Sanja Fidler
  year: 2022
  venue: SIGGRAPH 2022 (TOG)
  arxiv_id: 2205.01906
  paper_url: https://arxiv.org/abs/2205.01906
  project_url: https://research.nvidia.com/labs/toronto-ai/ASE/
  code_url: https://github.com/nv-tlabs/ASE
  category: Motion-Imitation
  task_tags: [skill-embedding, adversarial, character-anim, hierarchical-RL]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Learns a reusable latent skill embedding from large unstructured mocap that downstream tasks can sample for diverse behaviors.
  why_it_matters: Cornerstone of the "skill latent" paradigm; directly inspired CALM, NCP, PULSE, MaskedMimic.

- title: CALM: Conditional Adversarial Latent Models for Directable Virtual Characters
  authors: Chen Tessler, Yoni Kasten, Yunrong Guo, Shie Mannor, Gal Chechik, Xue Bin Peng
  year: 2023
  venue: SIGGRAPH 2023
  arxiv_id: 2305.02195
  paper_url: https://arxiv.org/abs/2305.02195
  project_url: https://research.nvidia.com/labs/par/calm/
  code_url: https://github.com/NVlabs/CALM
  category: Motion-Imitation
  task_tags: [skill-latent, character-anim, directable, adversarial]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Learns a conditional latent that lets a user direct character style and motion while preserving diversity.
  why_it_matters: Bridge between ASE-style skill embeddings and modern controllable generative motion controllers.

- title: PHC: Perpetual Humanoid Control for Real-time Simulated Avatars
  authors: Zhengyi Luo, Jinkun Cao, Alexander Winkler, Kris Kitani, Weipeng Xu
  year: 2023
  venue: ICCV 2023
  arxiv_id: 2305.06456
  paper_url: https://arxiv.org/abs/2305.06456
  project_url: https://www.zhengyiluo.com/PHC-Site/
  code_url: https://github.com/ZhengyiLuo/PHC
  category: Motion-Imitation
  task_tags: [motion-imitation, AMASS, fail-recovery, progressive-policy, character-anim]
  robot_platform: SMPL humanoid (Isaac Gym)
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: A single physics-based controller that imitates ~10K AMASS motions and recovers from arbitrary fail states without external forces.
  why_it_matters: Pre-trained PHC checkpoints became a de-facto teacher for almost every humanoid sim2real tracking paper (H2O, OmniH2O, HOVER, ASAP, ExBody2).

- title: PULSE: Universal Humanoid Motion Representations for Physics-Based Control
  authors: Zhengyi Luo, Jinkun Cao, Josh Merel, Alexander Winkler, Jing Huang, Kris Kitani, Weipeng Xu
  year: 2024
  venue: ICLR 2024 (Spotlight)
  arxiv_id: 2310.04582
  paper_url: https://arxiv.org/abs/2310.04582
  project_url: http://www.zhengyiluo.com/PULSE/
  code_url: https://github.com/ZhengyiLuo/PULSE
  category: Motion-Imitation
  task_tags: [motion-latent, VAE, hierarchical-RL, character-anim]
  robot_platform: SMPL humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Distills PHC into a 32-D variational motion latent that covers 99.8% of AMASS and serves as a foundation prior for downstream hierarchical RL.
  why_it_matters: The "GPT for motor control" baseline; widely reused as a frozen prior for downstream humanoid tasks.

- title: Universal Humanoid Controller (UHC) — Kinpoly / EmbodiedPose
  authors: Zhengyi Luo, Ryo Hachiuma, Ye Yuan, Kris Kitani
  year: 2021/2022
  venue: NeurIPS 2021 / NeurIPS 2022
  arxiv_id: 2106.05969
  paper_url: https://arxiv.org/abs/2106.05969
  project_url: https://zhengyiluo.github.io/projects/kin_poly/
  code_url: https://github.com/ZhengyiLuo/UHC
  category: Motion-Imitation
  task_tags: [motion-imitation, mujoco, ego-pose, character-anim]
  robot_platform: Mujoco humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Task-agnostic motion imitator that takes only reference frames as input; precursor to PHC.
  why_it_matters: Set the template for "single network tracks any AMASS clip" before PHC scaled it.

- title: NCP: Neural Categorical Priors for Physics-Based Character Control
  authors: Qingxu Zhu, He Zhang, Mengting Lan, Lei Han
  year: 2023
  venue: SIGGRAPH Asia 2023
  arxiv_id: 2308.07200
  paper_url: https://arxiv.org/abs/2308.07200
  project_url: https://tencent-roboticsx.github.io/NCP/
  code_url: https://github.com/Tencent-RoboticsX/NCP
  category: Motion-Imitation
  task_tags: [skill-latent, VQ-VAE, discrete-prior, character-anim]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Compresses motion clips into a discrete VQ codebook with a learned categorical prior for generation and downstream RL.
  why_it_matters: Strong alternative to ASE/CALM continuous latents; influential on later VQ-based humanoid controllers.

- title: MoCapAct: A Multi-Task Dataset for Simulated Humanoid Control
  authors: Nolan Wagener, Andrey Kolobov, Felipe Vieira Frujeri, Ricky Loynd, Ching-An Cheng, Matthew Hausknecht
  year: 2022
  venue: NeurIPS 2022 (Datasets)
  arxiv_id: 2208.07363
  paper_url: https://arxiv.org/abs/2208.07363
  project_url: https://microsoft.github.io/MoCapAct/
  code_url: https://github.com/microsoft/MoCapAct
  category: Motion-Imitation
  task_tags: [dataset, dm_control, multi-task, character-anim]
  robot_platform: dm_control humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: 3+ hours of expert tracking rollouts for 2,000+ MoCap clips on the dm_control humanoid.
  why_it_matters: Enables downstream policy/VAE work without retraining low-level trackers.

- title: H-GAP: Humanoid Control with a Generalist Planner
  authors: Zhengyi Jiang, Yueh-Hua Wu, Yi Wu, Pieter Abbeel
  year: 2024
  venue: ICLR 2024
  arxiv_id: 2312.02682
  paper_url: https://arxiv.org/abs/2312.02682
  project_url: https://ycxia.github.io/H-GAP/
  code_url: https://github.com/facebookresearch/hgap
  category: Motion-Imitation
  task_tags: [generative-planner, MPC, dm_control, transformer]
  robot_platform: 56-DoF dm_control humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trajectory-level autoencoding planner trained on MoCapAct, used with MPC at test time to solve novel tasks zero-shot.
  why_it_matters: Demonstrates planning over learned motion priors as an alternative to hierarchical RL.

- title: VMP: Versatile Motion Priors for Robustly Tracking Motion on Physical Characters
  authors: Agon Serifi et al. (Disney Research)
  year: 2024
  venue: SCA 2024 (Computer Graphics Forum)
  arxiv_id: ""
  paper_url: https://la.disneyresearch.com/wp-content/uploads/VMP_paper.pdf
  project_url: https://la.disneyresearch.com/publication/vmp-versatile-motion-priors-for-robustly-tracking-motion-on-physical-characters/
  code_url: ""
  category: Motion-Imitation
  task_tags: [VAE, motion-prior, sim2real, bipedal]
  robot_platform: simulated character + bipedal robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Two-stage VAE+policy framework that produces a versatile motion prior transferable to a real bipedal robot.
  why_it_matters: One of the first physics-based-character priors validated on hardware (Disney bipedal).

- title: MaskedMimic: Unified Physics-Based Character Control Through Masked Motion Inpainting
  authors: Chen Tessler, Yunrong Guo, Ofir Nabati, Gal Chechik, Xue Bin Peng
  year: 2024
  venue: SIGGRAPH Asia 2024
  arxiv_id: 2409.14393
  paper_url: https://arxiv.org/abs/2409.14393
  project_url: https://research.nvidia.com/labs/par/maskedmimic/
  code_url: https://github.com/NVlabs/ProtoMotions
  category: Motion-Imitation
  task_tags: [unified-control, masked-motion, inpainting, multi-modal, character-anim]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Single transformer controller that solves tracking, joystick, keyframe, text, and object-interaction control via masked motion inpainting.
  why_it_matters: State-of-the-art unified character controller; ships inside ProtoMotions and used as humanoid-robot teacher.

- title: ProtoMotions
  authors: NVIDIA Spatial Intelligence Lab (NVlabs)
  year: 2024-2026
  venue: Open-source framework
  arxiv_id: ""
  paper_url: https://nvlabs.github.io/ProtoMotions/
  project_url: https://github.com/NVlabs/ProtoMotions
  code_url: https://github.com/NVlabs/ProtoMotions
  category: Motion-Imitation
  task_tags: [framework, IsaacGym, IsaacLab, Genesis, Newton, AMP, ASE, MaskedMimic]
  robot_platform: SMPL / G1 / multi-robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: GPU-accelerated framework unifying physics-based character animation, digital humans, and humanoid robotics with shared infra.
  why_it_matters: Reference codebase for AMP/ASE/MaskedMimic + zero-shot transfer of MaskedMimic policy to Unitree G1.

- title: SkillMimic: Learning Reusable Basketball Skills from Demonstrations
  authors: Yinhuai Wang, Qihan Zhao, Runyi Yu, Hok Wai Tsui, Ying Shan, Jianbo Liu
  year: 2024
  venue: arXiv 2024.08
  arxiv_id: 2408.15270
  paper_url: https://arxiv.org/abs/2408.15270
  project_url: https://ingrid789.github.io/SkillMimic/
  code_url: https://github.com/wyhuai/SkillMimic
  category: Motion-Imitation
  task_tags: [object-interaction, sports, character-anim, skill-reuse]
  robot_platform: simulated humanoid + ball
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Unified config to learn dribbling/layups/shooting from demonstrations; high-level controller composes acquired skills.
  why_it_matters: Motion-imitation extended to physical object interaction; precursor to MaskedManipulator and SkillMimic-V2.

- title: SkillMimic-V2: Learning Robust and Generalizable Interaction Skills from Sparse and Noisy Demonstrations
  authors: Runyi Yu, Yinhuai Wang, Qihan Zhao, Hok Wai Tsui, Jingbo Wang, Ping Tan, Qifeng Chen
  year: 2025
  venue: SIGGRAPH 2025
  arxiv_id: 2505.02094
  paper_url: https://arxiv.org/abs/2505.02094
  project_url: https://ingrid789.github.io/SkillMimicV2/
  code_url: https://github.com/wyhuai/SkillMimic-V2
  category: Motion-Imitation
  task_tags: [interaction, robustness, sparse-demos, character-anim]
  robot_platform: simulated humanoid + ball
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Robust interaction-skill learning from few/noisy demonstrations through stitched trajectory expansion.
  why_it_matters: Pushes motion-imitation toward usable demos rather than perfect mocap.

- title: SuperPADL: Scaling Language-Directed Physics-Based Control with Progressive Supervised Distillation
  authors: Jordan Juravsky, Yunrong Guo, Sanja Fidler, Xue Bin Peng
  year: 2024
  venue: SIGGRAPH 2024
  arxiv_id: 2407.10481
  paper_url: https://arxiv.org/abs/2407.10481
  project_url: https://xbpeng.github.io/projects/SuperPADL/index.html
  code_url: ""
  category: Motion-Imitation
  task_tags: [text-to-motion, distillation, character-anim]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Scales language-directed physics control to 5K+ skills via progressive RL→supervised distillation.
  why_it_matters: Largest text-to-motion physics controller; reference for scaling.

- title: MoConVQ: Unified Physics-Based Motion Control via Scalable Discrete Representations
  authors: Heyuan Yao, Zhenhua Song, Yuyang Zhou, Tenglong Ao, Baoquan Chen, Libin Liu
  year: 2024
  venue: SIGGRAPH 2024 (TOG)
  arxiv_id: 2310.10198
  paper_url: https://arxiv.org/abs/2310.10198
  project_url: https://moconvq.github.io/
  code_url: https://github.com/heyuanYao-PKU/MoConVQ
  category: Motion-Imitation
  task_tags: [VQ-VAE, model-based-RL, character-anim, language]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: VQ-VAE + model-based RL motion controller scalable to tens of hours of data; integrates with LLMs.
  why_it_matters: Strong VQ baseline for unified character control with language interfaces.

- title: FB-CPR / Meta Motivo: Zero-Shot Whole-Body Humanoid Control via Behavioral Foundation Models
  authors: Andrea Tirinzoni, Ahmed Touati, Jesse Farebrother, et al. (Meta FAIR)
  year: 2024
  venue: NeurIPS 2024 (workshop) / Meta AI release
  arxiv_id: 2412.09858
  paper_url: https://arxiv.org/abs/2412.09858
  project_url: https://metamotivo.metademolab.com/
  code_url: https://github.com/facebookresearch/metamotivo
  category: Motion-Imitation
  task_tags: [behavioral-foundation-model, forward-backward, unsupervised-RL, character-anim]
  robot_platform: SMPL humanoid (Mujoco)
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: First behavioral foundation model that prompts a single humanoid policy to track motions, reach goals, or optimize rewards zero-shot.
  why_it_matters: Forward-Backward representations + policy regularization on mocap; new paradigm for promptable control.

- title: BFM-Zero: A Promptable Behavioral Foundation Model for Humanoid Control Using Unsupervised RL
  authors: Tairan He, Yi Chen, Wenli Xiao, et al. (CMU LeCAR Lab)
  year: 2025
  venue: ICLR 2026
  arxiv_id: 2511.04131
  paper_url: https://arxiv.org/abs/2511.04131
  project_url: https://lecar-lab.github.io/BFM-Zero/
  code_url: https://github.com/LeCAR-Lab/BFM-Zero
  category: Motion-Imitation / WBC-Tracking
  task_tags: [behavioral-foundation-model, unsupervised-RL, sim2real, Unitree-G1, FB-representation]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Brings the FB-CPR behavioral foundation paradigm to a real Unitree G1 with reward-shaping, DR, and asymmetric history-conditioned learning.
  why_it_matters: First real-world deployment of a promptable behavioral foundation model on a humanoid robot.

---

## Humanoid Whole-Body Tracking on Real Robots (2024-2026)

- title: Expressive Whole-Body Control for Humanoid Robots (ExBody)
  authors: Xuxin Cheng, Yandong Ji, Junming Chen, Ruihan Yang, Ge Yang, Xiaolong Wang
  year: 2024
  venue: RSS 2024
  arxiv_id: 2402.16796
  paper_url: https://arxiv.org/abs/2402.16796
  project_url: https://expressive-humanoid.github.io/
  code_url: https://github.com/chengxuxin/expressive-humanoid
  category: WBC-Tracking
  task_tags: [RL, sim2real, humanoid, expressive, decoupled-upper-lower]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Decouples upper-body imitation from lower-body velocity tracking to imitate AMASS on a real H1.
  why_it_matters: Seminal work showing real humanoids can imitate large-scale mocap; baseline for nearly every later WBC paper.

- title: H2O: Learning Human-to-Humanoid Real-Time Whole-Body Teleoperation
  authors: Tairan He, Zhengyi Luo, Wenli Xiao, Chong Zhang, Kris Kitani, Changliu Liu, Guanya Shi
  year: 2024
  venue: IROS 2024
  arxiv_id: 2403.04436
  paper_url: https://arxiv.org/abs/2403.04436
  project_url: https://human2humanoid.com/
  code_url: https://github.com/LeCAR-Lab/human2humanoid
  category: WBC-Tracking
  task_tags: [RL, teleoperation, sim2real, RGB, sim-to-data, Unitree-H1]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Learns a robust whole-body tracker via PHC-filtered AMASS, enabling RGB-camera teleop on a real H1 zero-shot.
  why_it_matters: First learning-based real-time WB humanoid teleop; established the "sim-to-data" pipeline.

- title: OmniH2O: Universal and Dexterous Human-to-Humanoid Whole-Body Teleoperation and Learning
  authors: Tairan He, Zhengyi Luo, Xialin He, Wenli Xiao, Chong Zhang, Weinan Zhang, Kris Kitani, Changliu Liu, Guanya Shi
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.08858
  paper_url: https://arxiv.org/abs/2406.08858
  project_url: https://omni.human2humanoid.com/
  code_url: https://github.com/LeCAR-Lab/human2humanoid
  category: WBC-Tracking
  task_tags: [teleoperation, dexterous, VR, autonomy, GPT-4, Unitree-H1]
  robot_platform: Unitree H1 + dexterous hands
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Universal pose-as-interface humanoid control supporting VR teleop, language, RGB, and learned autonomy from demos.
  why_it_matters: Defines the "kinematic pose as universal interface" paradigm now standard in humanoid research.

- title: HumanPlus: Humanoid Shadowing and Imitation from Humans
  authors: Zipeng Fu, Qingqing Zhao, Qi Wu, Gordon Wetzstein, Chelsea Finn
  year: 2024
  venue: CoRL 2024
  arxiv_id: 2406.10454
  paper_url: https://arxiv.org/abs/2406.10454
  project_url: https://humanoid-ai.github.io/
  code_url: https://github.com/MarkFzp/humanplus
  category: WBC-Tracking
  task_tags: [RL, transformer, imitation, RGB, sim2real, 33-DoF-humanoid]
  robot_platform: Custom 33-DoF humanoid (Unitree H1 base)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: HST shadowing policy + HIT imitation transformer let a humanoid mimic humans from RGB and learn whole-body manipulation tasks.
  why_it_matters: Full-stack open-source humanoid imitation system from Stanford; widely reproduced.

- title: HOVER: Versatile Neural Whole-Body Controller for Humanoid Robots
  authors: Tairan He, Wenli Xiao, Toru Lin, Zhengyi Luo, Zhenjia Xu, Zhenyu Jiang, Jan Kautz, Changliu Liu, Guanya Shi, Xiaolong Wang, Yuke Zhu, Linxi Fan
  year: 2024
  venue: ICRA 2025
  arxiv_id: 2410.21229
  paper_url: https://arxiv.org/abs/2410.21229
  project_url: https://hover-versatile-humanoid.github.io/
  code_url: https://github.com/NVlabs/HOVER
  category: WBC-Tracking
  task_tags: [policy-distillation, multi-mode, command-masking, sim2real, Unitree-H1, NVIDIA]
  robot_platform: Unitree H1 (19-DoF)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Distills a kinematic-tracking oracle into a 1.5M-param student via proprioception+command masking, unifying 15+ control modes.
  why_it_matters: Established multi-mode policy distillation as the recipe for versatile humanoid controllers; integrated in NVIDIA GR00T.

- title: ExBody2: Advanced Expressive Humanoid Whole-Body Control
  authors: Mazeyu Ji, Xuanbin Peng, Fangchen Liu, Jialong Li, Ge Yang, Xuxin Cheng, Xiaolong Wang
  year: 2024
  venue: arXiv 2024.12 (RSS 2025 sub.)
  arxiv_id: 2412.13196
  paper_url: https://arxiv.org/abs/2412.13196
  project_url: https://exbody2.github.io/
  code_url: ""
  category: WBC-Tracking
  task_tags: [decoupled-velocity, teacher-student, dataset-curation, Unitree-H1, Unitree-G1]
  robot_platform: Unitree H1, Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Generalized whole-body tracker with automatic motion-feasibility curation and decoupled velocity/landmark tracking on H1 and G1.
  why_it_matters: Sets pretraining-then-finetuning recipe and reveals diversity-vs-feasibility principle for WBC datasets.

- title: ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills
  authors: Tairan He, Jiawei Gao, Wenli Xiao, Yuanhang Zhang, Zi Wang, Jiashun Wang, Zhengyi Luo, Guanzhi Wang, Jan Kautz, Changliu Liu, Guanya Shi, Xiaolong Wang, Linxi Fan, Yuke Zhu
  year: 2025
  venue: RSS 2025
  arxiv_id: 2502.01143
  paper_url: https://arxiv.org/abs/2502.01143
  project_url: https://agile.human2humanoid.com/
  code_url: https://github.com/LeCAR-Lab/ASAP
  category: WBC-Tracking
  task_tags: [delta-action, sim2real, residual, agile, Unitree-G1, two-stage]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Learns a delta-action residual that compensates sim2real dynamics gap, enabling extreme agile skills (jumps, spins, kicks) on G1.
  why_it_matters: Most cited 2025 paper for closing the agile humanoid sim2real gap; reference baseline for residual-action methods.

- title: TWIST: Teleoperated Whole-Body Imitation System
  authors: Yanjie Ze, Zixuan Chen, João Pedro Araújo, Zi-ang Cao, Xue Bin Peng, Jiajun Wu, C. Karen Liu
  year: 2025
  venue: CoRL 2025
  arxiv_id: 2505.02833
  paper_url: https://arxiv.org/abs/2505.02833
  project_url: https://yanjieze.com/TWIST/
  code_url: https://github.com/YanjieZe/TWIST
  category: WBC-Tracking
  task_tags: [teleoperation, mocap, teacher-student, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: End-to-end teleop pipeline (mocap → retargeting → tracker) achieving high-quality whole-body imitation on real G1.
  why_it_matters: Open-source teleop reference frequently combined with GMR retargeting.

- title: TWIST2: Scalable, Portable, and Holistic Humanoid Data Collection System
  authors: Yanjie Ze et al. (Amazon FAR)
  year: 2025
  venue: arXiv 2025.11
  arxiv_id: 2511.02832
  paper_url: https://arxiv.org/abs/2511.02832
  project_url: https://yanjieze.com/TWIST2/
  code_url: https://github.com/amazon-far/TWIST2
  category: WBC-Tracking
  task_tags: [teleoperation, mocap-free, VR, data-collection, Unitree-G1]
  robot_platform: Unitree G1 + 2-DoF neck
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Mocap-free, PICO4U-VR-based portable WBC teleop collecting 100 demos in 15 min at near-100% success.
  why_it_matters: Solves the data-collection bottleneck for whole-body humanoid imitation learning.

- title: GMT: General Motion Tracking for Humanoid Whole-Body Control
  authors: Zixuan Chen, Mazeyu Ji, Xuxin Cheng, Xuanbin Peng, Xue Bin Peng, Xiaolong Wang
  year: 2025
  venue: arXiv 2025.06
  arxiv_id: 2506.14770
  paper_url: https://arxiv.org/abs/2506.14770
  project_url: https://gmt-humanoid.github.io/
  code_url: https://github.com/zixuan417/humanoid-general-motion-tracking
  category: WBC-Tracking
  task_tags: [mixture-of-experts, adaptive-sampling, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Single tracker with motion-MoE + adaptive sampling that handles diverse motions on a real G1.
  why_it_matters: Strong open baseline for general (non-specialized) humanoid trackers.

- title: GMR: General Motion Retargeting (Retargeter for TWIST)
  authors: Yanjie Ze et al.
  year: 2026 (arXiv 2025)
  venue: ICRA 2026
  arxiv_id: ""
  paper_url: https://github.com/YanjieZe/GMR
  project_url: https://github.com/YanjieZe/GMR
  code_url: https://github.com/YanjieZe/GMR
  category: WBC-Tracking
  task_tags: [retargeting, real-time, CPU, multi-robot]
  robot_platform: Unitree H1, H1-2, G1, multi-robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Real-time CPU motion retargeting library handling SMPL→multi-humanoid mapping with foot-sliding/penetration fixes.
  why_it_matters: De-facto open-source retargeting standard now used by TWIST, BeyondMimic, and others.

- title: Retargeting Matters: General Motion Retargeting for Humanoid Motion Tracking
  authors: João Pedro Araújo et al.
  year: 2025
  venue: arXiv 2025.10
  arxiv_id: 2510.02252
  paper_url: https://arxiv.org/abs/2510.02252
  project_url: https://jaraujo98.github.io/retargeting_matters/
  code_url: ""
  category: WBC-Tracking
  task_tags: [retargeting, evaluation, ablation, humanoid]
  robot_platform: multi-humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Systematic study showing retargeting quality dominates downstream tracking performance.
  why_it_matters: Establishes retargeting as a first-class research topic, not preprocessing.

- title: OmniRetarget: Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation and Scene Interaction
  authors: Anonymous (project page authors); arXiv 2025.09
  year: 2025
  venue: arXiv 2025.09
  arxiv_id: 2509.26633
  paper_url: https://arxiv.org/abs/2509.26633
  project_url: https://omniretarget.github.io/
  code_url: ""
  category: WBC-Tracking
  task_tags: [retargeting, interaction-mesh, parkour, loco-manipulation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Interaction-mesh-based retargeter that preserves agent-terrain-object contact, enabling 30s parkour on G1 with 5 reward terms.
  why_it_matters: Shows retargeting for scene interaction, not just free-space motion.

- title: KungfuBot: Physics-Based Humanoid Whole-Body Control for Learning Highly-Dynamic Skills
  authors: Tencent ARC / TeleHuman Group
  year: 2025
  venue: arXiv 2025.06 (NeurIPS 2025 sub.)
  arxiv_id: 2506.12851
  paper_url: https://arxiv.org/abs/2506.12851
  project_url: https://kungfu-bot.github.io/
  code_url: https://github.com/TeleHuman/PBHC
  category: WBC-Tracking
  task_tags: [highly-dynamic, kungfu, dance, adaptive-tolerance, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Bi-level adaptive tolerance curriculum that lets a humanoid learn kungfu and dance from a single mocap clip.
  why_it_matters: Reference for highly-dynamic humanoid skills with adaptive curriculum.

- title: BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion
  authors: Takara Truong, Qiayuan Liao, Xiaoyu Huang, Guy Tevet, Koushil Sreenath, C. Karen Liu
  year: 2025
  venue: arXiv 2025.08
  arxiv_id: 2508.08241
  paper_url: https://arxiv.org/abs/2508.08241
  project_url: https://beyondmimic.github.io/
  code_url: https://github.com/HybridRobotics/whole_body_tracking
  category: WBC-Tracking
  task_tags: [guided-diffusion, agile, cartwheel, sprint, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Guided diffusion at inference time turns a tracker into a versatile controller doing aerial cartwheels, spin-kicks, and sprinting.
  why_it_matters: Top-tier 2025 open-source agile humanoid; new baseline for human-likeness on hardware.

- title: UniTracker: Learning Universal Whole-Body Motion Tracker for Humanoid Robots
  authors: Kangning Yin et al.
  year: 2025
  venue: CoRL 2025
  arxiv_id: 2507.07356
  paper_url: https://arxiv.org/abs/2507.07356
  project_url: https://yinkangning0124.github.io/Humanoid-UniTracker/
  code_url: https://github.com/yinkangning0124/Humanoid-UniTracker
  category: WBC-Tracking
  task_tags: [CVAE, three-stage, partial-observation, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: CVAE-based universal policy with privileged-teacher → CVAE-student → adaptation pipeline; tracks under partial observations.
  why_it_matters: Strong reference for partial-observation generalist humanoid tracking.

- title: SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control
  authors: NVIDIA GEAR
  year: 2025
  venue: arXiv 2025.11
  arxiv_id: 2511.07820
  paper_url: https://arxiv.org/abs/2511.07820
  project_url: https://nvlabs.github.io/SONIC/
  code_url: https://github.com/NVlabs/GR00T-WholeBodyControl
  category: WBC-Tracking
  task_tags: [foundation-model, scaling, kinematic-planner, GR00T, multi-robot]
  robot_platform: Multi-humanoid (GR00T)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Scales motion tracking to 42M params, 700h data, 9k GPU-hr; ships universal kinematic planner unifying VR / video / VLA inputs.
  why_it_matters: Largest WBC foundation model to date; backbone of NVIDIA GR00T N1.5 / N1.6 controllers.

- title: MOSAIC: Bridging the Sim-to-Real Gap in Generalist Humanoid Motion Tracking and Teleoperation with Rapid Residual Adaptation
  authors: BAAI Humanoid Team
  year: 2026
  venue: arXiv 2026.02
  arxiv_id: 2602.08594
  paper_url: https://arxiv.org/abs/2602.08594
  project_url: https://github.com/BAAI-Humanoid/MOSAIC
  code_url: https://github.com/BAAI-Humanoid/MOSAIC
  category: WBC-Tracking
  task_tags: [residual-adaptation, teleoperation, multi-source-data, sim2real]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Trains a generalist tracker then rapidly adapts to specific teleop interfaces via additive residuals.
  why_it_matters: Open-source full-stack sim2real teleop with multi-source motion bank.

- title: ResMimic: From General Motion Tracking to Humanoid Whole-body Loco-Manipulation via Residual Learning
  authors: Siheng Zhao, Yanjie Ze, Yue Wang, C. Karen Liu, Pieter Abbeel, Guanya Shi, Rocky Duan
  year: 2025
  venue: arXiv 2025.10
  arxiv_id: 2510.05070
  paper_url: https://arxiv.org/abs/2510.05070
  project_url: https://resmimic.github.io/
  code_url: ""
  category: WBC-Tracking
  task_tags: [residual, GMT-base, object-interaction, point-cloud-reward, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Two-stage residual on top of a frozen GMT base policy adds object interaction with contact and point-cloud rewards.
  why_it_matters: Bridges WBC tracking with whole-body manipulation via residual learning.

- title: VisualMimic: Visual Humanoid Loco-Manipulation via Motion Tracking and Generation
  authors: Shaofeng Yin, Yanjie Ze, Hong-Xing Yu, C. Karen Liu, Jiajun Wu
  year: 2025
  venue: arXiv 2025.09
  arxiv_id: 2509.20322
  paper_url: https://arxiv.org/abs/2509.20322
  project_url: https://visualmimic.github.io/
  code_url: https://github.com/visualmimic/VisualMimic
  category: WBC-Tracking
  task_tags: [hierarchical, visual, sim2real, loco-manipulation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Low-level keypoint tracker + high-level vision policy delivering box lifting, pushing, soccer dribble/kick on real G1 zero-shot.
  why_it_matters: Demonstrates that motion-tracking primitives compose into vision-driven manipulation.

- title: JAEGER: Dual-Level Humanoid Whole-Body Controller
  authors: Ziluo Ding, Haobin Jiang, Yuxuan Wang, Zhenguo Sun, Yu Zhang, Xiaojie Niu, Ming Yang, Weishuai Zeng, Xinrun Xu, Zongqing Lu
  year: 2025
  venue: arXiv 2025.05
  arxiv_id: 2505.06584
  paper_url: https://arxiv.org/abs/2505.06584
  project_url: https://beingbeyond.github.io/Jaeger/
  code_url: https://github.com/BeingBeyond/Jaeger
  category: WBC-Tracking
  task_tags: [dual-controller, upper-lower-decoupled, AMASS, sim2real]
  robot_platform: Two humanoid platforms (incl. Unitree)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Decouples upper- and lower-body controllers and supports both root-velocity and joint-angle commands.
  why_it_matters: Clean dual-controller baseline for fault-tolerant whole-body command spaces.

- title: HugWBC: A Unified and General Humanoid Whole-Body Controller for Versatile Locomotion
  authors: Yufei Xue, Wentao Dong, Minghuan Liu, Weinan Zhang, Jiangmiao Pang
  year: 2025
  venue: RSS 2025
  arxiv_id: 2502.03206
  paper_url: https://arxiv.org/abs/2502.03206
  project_url: https://hugwbc.github.io/
  code_url: ""
  category: WBC-Tracking
  task_tags: [unified-command, gait-control, intervention, sim2real, Unitree-H1]
  robot_platform: Unitree H1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Single policy producing customizable gaits (frequency, swing, height, pitch) plus real-time upper-body teleop intervention.
  why_it_matters: Strong fine-grained command-space baseline; unifies WBC with loco-manipulation interventions.

- title: I-CTRL: Imitation to Control Humanoid Robots Through Bounded Residual RL
  authors: Yashuai Yan, Esteve Valls Mascaro, Tobias Egle, Dongheui Lee
  year: 2024
  venue: IEEE RAM 2024 (Special Issue on Humanoids)
  arxiv_id: 2405.08726
  paper_url: https://arxiv.org/abs/2405.08726
  project_url: https://evm7.github.io/I-CTRL/
  code_url: https://github.com/Evm7/I-CTRL
  category: WBC-Tracking
  task_tags: [bounded-residual, constrained-RL, four-robots, retargeting]
  robot_platform: 4 humanoids (sim)
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Constrained residual RL on top of kinematic retargeting; one agent imitates large-scale data across 4 robots.
  why_it_matters: Lightweight reproducible baseline for cross-embodiment imitation.

- title: FALCON: Learning Force-Adaptive Humanoid Loco-Manipulation
  authors: Yuanhang Zhang, Yifu Yuan, Wenli Xiao, Tairan He, Guanqi He, Mingxi Lin, Changliu Liu, Guanya Shi
  year: 2025
  venue: L4DC 2026
  arxiv_id: 2505.06776
  paper_url: https://arxiv.org/abs/2505.06776
  project_url: https://lecar-lab.github.io/falcon-humanoid/
  code_url: https://github.com/LeCAR-Lab/FALCON
  category: WBC-Tracking
  task_tags: [force-adaptive, dual-agent, loco-manipulation, multi-humanoid]
  robot_platform: Multiple humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Dual-agent RL achieving 2× more accurate upper-body tracking under heavy external forces (cart-pull 100N, payload 20N, door 40N).
  why_it_matters: WBC under contact/force disturbances on real hardware.

- title: Any2Track / OpenTrack: Track Any Motions under Any Disturbances
  authors: Galaxy General Robotics team
  year: 2025
  venue: arXiv 2025.09
  arxiv_id: 2509.13833
  paper_url: https://arxiv.org/abs/2509.13833
  project_url: https://zzk273.github.io/Any2Track/
  code_url: https://github.com/GalaxyGeneralRobotics/OpenTrack
  category: WBC-Tracking
  task_tags: [foundation-tracker, history-adapter, disturbance, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: AnyTracker (general policy) + AnyAdapter (online history-conditioned dynamics adaptation) for robust tracking under disturbances.
  why_it_matters: Open-source foundation tracker emphasizing real-world robustness.

- title: RobotDancing: Residual-Action RL Enables Robust Long-Horizon Humanoid Motion Tracking
  authors: Yunshen Chen et al.
  year: 2025
  venue: arXiv 2025.09
  arxiv_id: 2509.20717
  paper_url: https://arxiv.org/abs/2509.20717
  project_url: https://arxiv.org/html/2509.20717
  code_url: ""
  category: WBC-Tracking
  task_tags: [residual-action, single-stage-RL, long-horizon, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: One-stage residual-action RL pipeline tracking multi-minute high-energy dance on G1 zero-shot.
  why_it_matters: Demonstrates simplified single-stage training competitive with two-stage ASAP-style pipelines.

- title: Mimicking-Bench: A Benchmark for Generalizable Humanoid-Scene Interaction Learning via Human Mimicking
  authors: Yun Liu et al.
  year: 2024
  venue: arXiv 2024.12
  arxiv_id: 2412.17730
  paper_url: https://arxiv.org/abs/2412.17730
  project_url: https://mimicking-bench.github.io/
  code_url: ""
  category: WBC-Tracking
  task_tags: [benchmark, humanoid-scene, retargeting, IsaacGym, dataset]
  robot_platform: UniH1 (sim)
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 📦 Dataset
  one_line: First benchmark for retargeting + tracking + imitation across 6 household scene-interaction tasks (11K objects, 23K motions).
  why_it_matters: Standard benchmark for WBC + scene interaction.

- title: HumanoidVerse: Multi-Simulator Framework for Humanoid Sim-to-Real Learning
  authors: CMU LeCAR Lab
  year: 2025
  venue: open-source release
  arxiv_id: ""
  paper_url: https://github.com/LeCAR-Lab/HumanoidVerse
  project_url: https://github.com/LeCAR-Lab/HumanoidVerse
  code_url: https://github.com/LeCAR-Lab/HumanoidVerse
  category: WBC-Tracking
  task_tags: [framework, IsaacGym, IsaacSim, Genesis, MuJoCo, Unitree-H1, Unitree-G1]
  robot_platform: Unitree H1, G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Unified multi-simulator (IsaacGym/IsaacSim/Genesis/MuJoCo) humanoid RL training framework underpinning ASAP, FALCON, BFM-Zero.
  why_it_matters: Reference infra used in many flagship humanoid WBC papers.

- title: GentleHumanoid: Whole-Body Motion Tracking with Compliance
  authors: Anonymous (project page)
  year: 2025
  venue: arXiv 2025
  arxiv_id: ""
  paper_url: https://github.com/Axellwppr/gentle-humanoid
  project_url: https://github.com/Axellwppr/gentle-humanoid
  code_url: https://github.com/Axellwppr/gentle-humanoid
  category: WBC-Tracking
  task_tags: [compliance, deployment, sim2real]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Inference + deploy code for compliant whole-body motion tracking.
  why_it_matters: Open compliance-aware tracker for safe interaction.

- title: PhysiFlow: Physics-Aware Humanoid Whole-Body VLA via Multi-Brain Latent Flow Matching and Robust Tracking
  authors: arXiv 2026.03
  year: 2026
  venue: arXiv 2026.03
  arxiv_id: 2603.05410
  paper_url: https://arxiv.org/abs/2603.05410
  project_url: https://arxiv.org/abs/2603.05410
  code_url: ""
  category: WBC-Tracking
  task_tags: [VLA, flow-matching, multi-brain, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Physics-aware whole-body VLA combining multi-brain latent flow matching with a robust tracker on G1.
  why_it_matters: Recent VLA-tracking integration target.

- title: CLOT: Closed-Loop Global Motion Tracking for Whole-Body Humanoid Teleoperation
  authors: arXiv 2026.02
  year: 2026
  venue: arXiv 2026.02
  arxiv_id: 2602.15060
  paper_url: https://arxiv.org/abs/2602.15060
  project_url: https://arxiv.org/abs/2602.15060
  code_url: ""
  category: WBC-Tracking
  task_tags: [closed-loop, transformer, teleoperation, drift-free, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Closed-loop high-frequency localization feedback for drift-free long-horizon humanoid teleoperation; transformer trained 1.3K GPU-hr.
  why_it_matters: Tackles long-horizon drift, the main failure mode of open-loop trackers.

- title: Robust and Generalized Humanoid Motion Tracking
  authors: arXiv 2026.01
  year: 2026
  venue: arXiv 2026.01
  arxiv_id: 2601.23080
  paper_url: https://arxiv.org/abs/2601.23080
  project_url: https://arxiv.org/abs/2601.23080
  code_url: ""
  category: WBC-Tracking
  task_tags: [robustness, dynamics-conditioned, fall-recovery, breakdance]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Dynamics-conditioned command aggregation + fall-recovery curriculum tracking even at 1500% noise; breakdance-class motions.
  why_it_matters: Pushes tracker robustness to extreme contact/recovery regimes.

- title: Towards Adaptable Humanoid Control via Adaptive Motion Tracking
  authors: arXiv 2025.10
  year: 2025
  venue: arXiv 2025.10
  arxiv_id: 2510.14454
  paper_url: https://arxiv.org/abs/2510.14454
  project_url: https://arxiv.org/abs/2510.14454
  code_url: ""
  category: WBC-Tracking
  task_tags: [adaptive, online-adaptation, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adaptive motion tracking for humanoid control across novel conditions.
  why_it_matters: Online-adaptation angle complements ASAP-style pre-deployment fixes.

- title: Iterative Closed-Loop Motion Synthesis for Scaling the Capabilities of Humanoid Control
  authors: arXiv 2026.02
  year: 2026
  venue: arXiv 2026.02
  arxiv_id: 2602.21599
  paper_url: https://arxiv.org/abs/2602.21599
  project_url: https://arxiv.org/abs/2602.21599
  code_url: ""
  category: WBC-Tracking
  task_tags: [synthetic-data, prompt-refinement, multi-domain, RL-scaling]
  robot_platform: humanoid (sim/real)
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Closed-loop synthesis pipeline that grows tracker repertoire across martial-arts/dance/combat/sports/gymnastics.
  why_it_matters: Suggests data-synthesis-as-curriculum for unbounded skill scaling.

- title: Learning Whole-Body Humanoid Locomotion via Motion Generation and Motion Tracking
  authors: arXiv 2026.04
  year: 2026
  venue: arXiv 2026.04
  arxiv_id: 2604.17335
  paper_url: https://arxiv.org/abs/2604.17335
  project_url: https://arxiv.org/abs/2604.17335
  code_url: ""
  category: WBC-Tracking
  task_tags: [motion-generation, closed-loop-finetuning, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Couples a frozen motion generator with a finetuned tracker in a closed loop for real-time deployment.
  why_it_matters: Tightens generator-tracker coupling for online robustness.

- title: Perceptive Humanoid Parkour: Chaining Dynamic Human Skills via Motion Matching
  authors: arXiv 2026.02
  year: 2026
  venue: arXiv 2026.02
  arxiv_id: 2602.15827
  paper_url: https://arxiv.org/abs/2602.15827
  project_url: https://arxiv.org/abs/2602.15827
  code_url: ""
  category: WBC-Tracking
  task_tags: [parkour, perception, motion-matching, DAgger, distillation]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Train RL experts per motion, distill to a depth-image multi-skill student via DAgger+RL for vision-based parkour.
  why_it_matters: Brings exteroceptive parkour to motion-tracking pipelines.

- title: Deep Whole-Body Parkour
  authors: arXiv 2026.01
  year: 2026
  venue: arXiv 2026.01
  arxiv_id: 2601.07701
  paper_url: https://arxiv.org/abs/2601.07701
  project_url: https://arxiv.org/abs/2601.07701
  code_url: ""
  category: WBC-Tracking
  task_tags: [parkour, exteroception, multi-contact, dynamic-motion]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Single policy for vault, dive-roll, and other multi-contact dynamic motions on unstructured terrain.
  why_it_matters: Pushes WBC tracking beyond flat-ground locomotion.

- title: Learning Sim-to-Real Humanoid Locomotion in 15 Minutes (FastSAC / FastTD3)
  authors: Younggyo Seo et al.
  year: 2025
  venue: arXiv 2025.12
  arxiv_id: 2512.01996
  paper_url: https://arxiv.org/abs/2512.01996
  project_url: https://arxiv.org/abs/2512.01996
  code_url: ""
  category: WBC-Tracking
  task_tags: [fast-RL, off-policy, sim2real, single-GPU, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: FastSAC/FastTD3 train humanoid locomotion and motion-tracking policies in 15 min on a single RTX 4090.
  why_it_matters: Drastically lowers compute barrier for humanoid WBC research.

- title: From Experts to a Generalist: Toward General Whole-Body Control for Humanoid Robots
  authors: arXiv 2025.06
  year: 2025
  venue: arXiv 2025.06
  arxiv_id: 2506.12779
  paper_url: https://arxiv.org/abs/2506.12779
  project_url: https://arxiv.org/abs/2506.12779
  code_url: ""
  category: WBC-Tracking
  task_tags: [generalist, expert-distillation, multi-skill]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills multiple skill-specific experts into a single generalist whole-body controller.
  why_it_matters: Useful complement to HOVER's command-masking distillation.

- title: RL from Physical Feedback: Aligning Large Motion Models with Humanoid Control
  authors: arXiv 2025.06
  year: 2025
  venue: arXiv 2025.06
  arxiv_id: 2506.12769
  paper_url: https://arxiv.org/abs/2506.12769
  project_url: https://arxiv.org/abs/2506.12769
  code_url: ""
  category: Motion-Imitation
  task_tags: [RLPF, motion-model-alignment, sim2real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses physics-based reward feedback to align large motion models with humanoid hardware capabilities.
  why_it_matters: Bridges generative motion models and tracker training via RL alignment.

- title: From Language to Locomotion: Retargeting-free Humanoid Control via Motion Latent Guidance
  authors: arXiv 2025.10
  year: 2025
  venue: arXiv 2025.10
  arxiv_id: 2510.14952
  paper_url: https://arxiv.org/abs/2510.14952
  project_url: https://arxiv.org/abs/2510.14952
  code_url: ""
  category: WBC-Tracking
  task_tags: [language, motion-latent, retargeting-free, Unitree]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Skips explicit retargeting by guiding humanoid policy with a learned motion latent from language.
  why_it_matters: Alternative to retargeting-heavy pipelines (GMR/OmniRetarget).

- title: ULC: A Unified and Fine-Grained Controller for Humanoid Loco-Manipulation
  authors: arXiv 2025.07
  year: 2025
  venue: arXiv 2025.07
  arxiv_id: 2507.06905
  paper_url: https://arxiv.org/abs/2507.06905
  project_url: https://arxiv.org/abs/2507.06905
  code_url: ""
  category: WBC-Tracking
  task_tags: [unified-controller, fine-grained, loco-manipulation]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Single policy with fine-grained command space for combined locomotion and manipulation.
  why_it_matters: Continues HugWBC-style unified controller agenda toward manipulation.

- title: Visual Imitation Enables Contextual Humanoid Control (VIEW)
  authors: arXiv 2025.05
  year: 2025
  venue: arXiv 2025.05
  arxiv_id: 2505.03729
  paper_url: https://arxiv.org/abs/2505.03729
  project_url: https://arxiv.org/abs/2505.03729
  code_url: ""
  category: Motion-Imitation
  task_tags: [visual-imitation, contextual, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Visual imitation framework providing contextual humanoid control from videos.
  why_it_matters: Connects WBC tracking with video-conditioned policies.

- title: Unleashing Humanoid Reaching Potential via Real-world-Ready Skill Space
  authors: arXiv 2025.05
  year: 2025
  venue: arXiv 2025.05
  arxiv_id: 2505.10918
  paper_url: https://arxiv.org/abs/2505.10918
  project_url: https://arxiv.org/abs/2505.10918
  code_url: ""
  category: WBC-Tracking
  task_tags: [skill-space, reaching, real-world-ready]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Builds a real-world-ready skill space for humanoid reaching with whole-body coordination.
  why_it_matters: Skill-space approach to constrained whole-body tasks.

- title: HAIC: Humanoid Agile Object Interaction Control via Dynamics-Aware World Model
  authors: arXiv 2026.02
  year: 2026
  venue: arXiv 2026.02
  arxiv_id: 2602.11758
  paper_url: https://arxiv.org/abs/2602.11758
  project_url: https://arxiv.org/abs/2602.11758
  code_url: ""
  category: WBC-Tracking
  task_tags: [world-model, agile-interaction, dynamics-aware]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Dynamics-aware world model for agile humanoid object interaction with whole-body control.
  why_it_matters: Combines model-based RL with WBC tracking for contact-rich tasks.

- title: WholebodyVLA: Towards Unified Latent VLA for Whole-body Loco-manipulation Control
  authors: OpenDriveLab
  year: 2026
  venue: ICLR 2026
  arxiv_id: ""
  paper_url: https://github.com/OpenDriveLab/WholebodyVLA
  project_url: https://github.com/OpenDriveLab/WholebodyVLA
  code_url: https://github.com/OpenDriveLab/WholebodyVLA
  category: WBC-Tracking
  task_tags: [VLA, whole-body, loco-manipulation, latent]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Unified latent VLA architecture for whole-body humanoid loco-manipulation with tracking primitives.
  why_it_matters: Open-source VLA wrapper around motion-tracking primitives.

- title: DreamControl: Human-Inspired Whole-Body Humanoid Control for Scene Interaction via Guided Diffusion
  authors: arXiv 2025.09
  year: 2025
  venue: arXiv 2025.09
  arxiv_id: 2509.14353
  paper_url: https://arxiv.org/abs/2509.14353
  project_url: https://genrobo.github.io/DreamControl/
  code_url: ""
  category: WBC-Tracking
  task_tags: [guided-diffusion, scene-interaction, RL-prior, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Diffusion prior trained on human motion provides reward signal that guides RL to discover scene-interaction skills on G1.
  why_it_matters: Diffusion-as-reward complements diffusion-as-policy approaches like BeyondMimic.

- title: MimicKit
  authors: Xue Bin Peng
  year: 2024-2025
  venue: open-source toolkit
  arxiv_id: ""
  paper_url: https://github.com/xbpeng/MimicKit
  project_url: https://github.com/xbpeng/MimicKit
  code_url: https://github.com/xbpeng/MimicKit
  category: Motion-Imitation
  task_tags: [framework, AMP, DeepMimic, character-anim]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Lightweight unified suite implementing DeepMimic, AMP, and friends for motion imitation training.
  why_it_matters: Maintained reference implementation of classic motion-imitation algorithms.

- title: NCP / Tencent RoboticsX motion control suite
  authors: Tencent RoboticsX
  year: 2023-2024
  venue: open-source
  arxiv_id: ""
  paper_url: https://github.com/Tencent-RoboticsX/NCP
  project_url: https://tencent-roboticsx.github.io/NCP/
  code_url: https://github.com/Tencent-RoboticsX/NCP
  category: Motion-Imitation
  task_tags: [skill-latent, VQ, character-anim]
  robot_platform: simulated humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Reference implementation of Neural Categorical Priors for character control.
  why_it_matters: Open VQ-latent baseline for skill reuse.

- title: Stubborn: A Streamlined and Unified Reinforcement Learning Framework for Robust Motion Tracking and Fall Recovery for Humanoids
  authors: Xiao Ren; Yuhui Yang; Zongbiao Weng; Zhijie Liu; He Kong
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.12814
  paper_url: https://arxiv.org/abs/2606.12814
  project_url: https://aislab-sustech.github.io/Stubborn/
  code_url: ""
  category: Motion-Imitation
  task_tags: [motion-tracking, fall-recovery, asymmetric-actor-critic, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Unified RL framework that keeps failed states in training and learns robust motion tracking plus fall recovery in one policy.
  why_it_matters: Connects tracking and recovery instead of treating falls as terminal failures.

- title: RoboNaldo: Accurate, Stable and Powerful Humanoid Soccer Shooting via Motion-Guided Curriculum Reinforcement Learning
  authors: Yichao Zhong; Yidan Lu; Yuhang Lu; Tianyang Tang; Haoguang Mai; Yixuan Pan; Tianyu Li; Li Chen; Jingbo Wang; Zhongyu Li; Peng Lu; Hongyang Li
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.11092
  paper_url: https://arxiv.org/abs/2606.11092
  project_url: https://opendrivelab.com/RoboNaldo
  code_url: ""
  category: Motion-Imitation
  task_tags: [soccer, shooting, curriculum-rl, whole-body, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Three-stage motion-guided curriculum RL for stable, accurate high-impulse humanoid soccer shooting.
  why_it_matters: Stress-tests whole-body balance and timing under ballistic object interaction.

- title: PTDL: Multi-Terrain Fall Recovery via Phase-Terrain Decoupled Learning
  authors: Xiaoyu Xu; Zhiming Chen; Yuenan Zhao; Ran Song; Wei Zhang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.08922
  paper_url: https://arxiv.org/abs/2606.08922
  project_url: ""
  code_url: ""
  category: Motion-Imitation
  task_tags: [fall-recovery, terrain, proprioception, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Phase-terrain decoupled policy recovers from falls on slopes, gravel, and uneven terrain before resuming walking.
  why_it_matters: Extends getting-up controllers beyond flat-ground quasi-static recovery.

- title: EgoPriMo: Egocentric Motion Generation for Interactive Humanoid Control
  authors: Haoyang Ge; Peng Ren; Yukun Shi; Cong Huang; Kun Li; Kai Chen
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.08495
  paper_url: https://arxiv.org/abs/2606.08495
  project_url: ""
  code_url: ""
  category: Motion-Imitation
  task_tags: [egocentric, motion-prior, interactive-control, whole-body]
  robot_platform: Unitree humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns an egocentric motion prior that maps human-view observations and intent into adaptive whole-body humanoid behaviors.
  why_it_matters: Bridges motion tracking and VLA-style semantic interfaces for interactive humanoid control.

- title: Mind Your Steps: A General Learning Framework for Accurate Humanoid Foothold Tracking
  authors: Alessandro Montenegro; Shihao Li; Puze Liu; Alberto Maria Metelli; Jan Peters
  year: 2026
  venue: RSS 2026
  arxiv_id: 2606.08253
  paper_url: https://arxiv.org/abs/2606.08253
  project_url: https://github.com/MontenegroAlessandro/mind-your-steps
  code_url: ""
  category: Motion-Imitation
  task_tags: [foothold-tracking, locomotion, navigation, humanoid]
  robot_platform: Booster T1 / humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learning framework for accurate foothold placement on humanoids, improving safe navigation before manipulation.
  why_it_matters: Precise stepping is a missing primitive for cluttered loco-manipulation.

- title: Predictive Style Matching: Natural and Robust Humanoid Locomotion
  authors: Simeon Nedelchev; Ekaterina Chaikovskaia; Egor Davydenko; Eduard Zaliaev; Roman Gorbachev
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.07083
  paper_url: https://arxiv.org/abs/2606.07083
  project_url: ""
  code_url: ""
  category: Motion-Imitation
  task_tags: [locomotion, style-matching, robustness, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Predictive style-matching objective improves natural humanoid gait while preserving disturbance recovery.
  why_it_matters: Targets the common tradeoff between imitation aesthetics and robust locomotion.

- title: LIMMT: Less is More for Motion Tracking
  authors: Yu Guan; Zekun Qi; Chenghuai Lin; Xuchuan Chen; Dairu Liu; Wenyao Zhang; Jilong Wang; Xinqiang Yu; He Wang; Li Yi
  year: 2026
  venue: ICML 2026
  arxiv_id: 2606.06953
  paper_url: https://arxiv.org/abs/2606.06953
  project_url: https://github.com/GalaxyGeneralRobotics/Humanoid-GPT
  code_url: https://github.com/GalaxyGeneralRobotics/Humanoid-GPT
  category: Motion-Imitation
  task_tags: [data-centric, motion-quality, motion-tracking, humanoid]
  robot_platform: Unitree G1 / humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Data-centric motion-tracking study showing that carefully filtered high-quality motions can outperform much larger noisy corpora.
  why_it_matters: Gives a practical recipe for curating tracking datasets before expensive RL training.

- title: LadderMan: Learning Humanoid Perceptive Ladder Climbing
  authors: Siheng Zhao; Yuanhang Zhang; Ziqi Lu; Pieter Abbeel; Rocky Duan; Koushil Sreenath; Yue Wang; C. Karen Liu; Guanya Shi
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.05873
  paper_url: https://arxiv.org/abs/2606.05873
  project_url: https://ladderman-robot.github.io
  code_url: ""
  category: Motion-Imitation
  task_tags: [ladder-climbing, perceptive-control, sim-to-real, whole-body]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Two-stage perceptive policy lets humanoids climb diverse ladders and manipulate in constrained vertical terrain.
  why_it_matters: Expands agile humanoid control from floor locomotion to sparse hand-foot contact structures.

- title: M3imic: Learning a Versatile Whole-Body Controller for Multimodal Motion Mimicking
  authors: Zuxing Lu; Ziang Zheng; Yao Lyu; Jingyu Liu; Feihong Zhang; Song Lu; Xin Yuan; Changyin Sun; Xingxing Zuo; Shengbo Eben Li
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.04829
  paper_url: https://arxiv.org/abs/2606.04829
  project_url: https://github.com/Renforce-Dynamics/MultiModalWBC
  code_url: https://github.com/Renforce-Dynamics/MultiModalWBC
  category: Motion-Imitation
  task_tags: [multimodal-tracking, joint-trajectory, end-effector, whole-body]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Open IsaacLab-based WBC framework unifying joint, root, and end-effector reference modalities for humanoid motion mimicking.
  why_it_matters: Practical open baseline for downstream locomotion and loco-manipulation controllers.

- title: Bionic Human-Motion Style Transfer for Physically Executable Whole-Body Control of Humanoid Robots
  authors: Tianchen Huang; Mingkuan Zhao; Yang Gao; Feiyang Yuan; Junchi Gu; Xiaohu Zhang; Dongdong Zhao; Shi Yan; Yu Wang; Wei Gao; Shiwu Zhang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.03536
  paper_url: https://arxiv.org/abs/2606.03536
  project_url: https://huangtc233.github.io/bionic-style-transfer/
  code_url: ""
  category: Motion-Imitation
  task_tags: [style-transfer, diffusion, whole-body, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Physics-aware diffusion transfers exemplar human motion style onto executable humanoid whole-body references.
  why_it_matters: Adds controllable expressive style to otherwise task-focused WBC pipelines.

- title: MIND: Multi-Scale Intent Diffusion for Text-Driven Physics-Based Humanoid Control
  authors: Bin Li; Ruichi Zhang; Han Liang; Jingyan Zhang; Juze Zhang; Xin Chen; Jingya Wang
  year: 2026
  venue: arXiv 2026.05
  arxiv_id: 2605.26006
  paper_url: https://arxiv.org/abs/2605.26006
  project_url: https://binlee26.github.io/MIND_page/
  code_url: ""
  category: Motion-Imitation
  task_tags: [text-driven-control, intent-diffusion, physics-based, humanoid]
  robot_platform: physics-based humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Multi-scale intent diffusion bridges text semantics and low-level physics-based humanoid control.
  why_it_matters: Strengthens the text-to-control path without relying on a separate kinematic generator.

- title: SCRIPT: Scalable Diffusion Policy with Multi-stage Training for Language-driven Physics-based Humanoid Control
  authors: Jingyan Zhang; Han Liang; Ruichi Zhang; Bin Li; Juze Zhang; Xin Chen; Jingya Wang; Lan Xu; Jingyi Yu
  year: 2026
  venue: arXiv 2026.05 (v3 Sep 2026)
  arxiv_id: 2605.22894
  paper_url: https://arxiv.org/abs/2605.22894
  project_url: https://zhanglele12138.github.io/SCRIPT/
  code_url: ""
  category: Motion-Imitation
  task_tags: [language-driven-control, diffusion-policy, physics-based, humanoid]
  robot_platform: physics-based humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Joint action-state-text diffusion transformer for long-horizon language-driven physics-based humanoid control.
  why_it_matters: A scalable alternative to two-stage text-to-motion plus tracking stacks.

- title: ADAPT: Analytical Disturbance-Aware Policy Training for Humanoid Locomotion
  authors: Bofan Lyu; Jindou Jia; Kuangji Zuo; Yanshuo Lu; Shijia Han; Gen Li; Boyu Ma; Jingliang Li; Geng Li; Jianfei Yang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.16542
  paper_url: https://arxiv.org/abs/2606.16542
  project_url: https://blyu413.github.io/adapt-locomotion/
  code_url: ""
  category: Motion-Imitation
  task_tags: [humanoid-locomotion, disturbance-observer, Unitree-G1, robustness]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adds an analytical whole-body disturbance observer to humanoid locomotion policies so policies can respond to external pushes and asymmetric payloads.
  why_it_matters: Directly targets robustness under upper-body contacts without treating all disturbances as generic domain randomization.

- title: VENOM: Versatile Embodied Network for Omni-bodied Motion Tracking
  authors: Siddharth Padmanabhan; Kazuki Miyazawa; Takato Horii
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.16696
  paper_url: https://arxiv.org/abs/2606.16696
  project_url: ""
  code_url: ""
  category: Motion-Imitation
  task_tags: [cross-embodiment, GPT-motion-tracker, multi-humanoid, full-body]
  robot_platform: multiple simulated humanoids
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains a GPT-style full-body motion tracker across multiple humanoid embodiments without splitting upper- and lower-body control.
  why_it_matters: Tests whether foundation-model style supervised tracking can replace per-embodiment RL experts for motion imitation.

- title: Whole-Body Impedance Model Predictive Control for Safe Physical Human-Robot Interaction on Floating-Base Platforms
  authors: Yongyan Cao
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.14617
  paper_url: https://arxiv.org/abs/2606.14617
  project_url: ""
  code_url: ""
  category: WBC
  task_tags: [impedance-MPC, pHRI, floating-base, null-space-control]
  robot_platform: floating-base humanoid / legged platform
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Extends impedance MPC to floating-base robots by combining centroidal MPC, priority-driven WBC, and receding-horizon impedance allocation.
  why_it_matters: Gives a model-based reference for safe human contact while preserving balance and locomotion authority.

- title: TEXEDO: Test Time Scaling for Controller-aware Language-conditioned Humanoid Motion Generation
  authors: Jianuo Cao; Yuxin Chen; Yuzhen Song; Masayoshi Tomizuka; Chenran Li; Thomas Tian
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.22998
  paper_url: https://arxiv.org/abs/2606.22998
  project_url: https://jianuocao.github.io/TEXEDO/
  code_url: https://github.com/JianuoCao/TEXEDO
  dataset_url: https://huggingface.co/datasets/JianuoCao/TEXEDO
  category: Motion-Imitation
  task_tags: [text-conditioned-motion, controller-aware, test-time-scaling, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Samples language-conditioned humanoid motions and selects candidates with a controller-feasibility verifier plus semantic alignment scoring.
  why_it_matters: Makes text-to-motion generation aware of what a real whole-body tracking controller can execute instead of optimizing only semantic plausibility.

- title: LP-NavOA: Integrated Local Navigation and Obstacle Avoidance for Humanoid Robots under Limited Perception
  authors: Yukun Luo; Jianjun Ma; Yuyao Min; Jinzhe Li; Kaihong Huang; Peng Li
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.23249
  paper_url: https://arxiv.org/abs/2606.23249
  project_url: ""
  code_url: ""
  category: WBC
  task_tags: [humanoid-navigation, obstacle-avoidance, limited-perception, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills a recurrent local planner on top of a raycast-conditioned humanoid locomotion policy for obstacle avoidance under short-range sensing.
  why_it_matters: Keeps the whole-body policy intact while adding local navigation behavior, a practical composition pattern for perception-limited humanoids.

- title: RGB: RL Guided Whole-Body MPPI for Humanoid Control
  authors: Yunsoo Seo; Sol Choi; Euncheol Im; Myo Taeg Lim; Yisoo Lee
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.25123
  paper_url: https://arxiv.org/abs/2606.25123
  project_url: ""
  code_url: ""
  category: WBC
  task_tags: [MPPI, RL-prior, whole-body-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses a pretrained RL policy as a dynamically feasible sampling prior for high-rate MPPI whole-body control on a 29-DoF G1 model.
  why_it_matters: Offers a way to add modular feedback objectives to learned humanoid controllers without retraining the base policy.

- title: Learning Asynchronous Upper-body Task-space Trajectory Tracking Policy for Humanoid Robots
  authors: Yumeng Liu; Dongqi Wang; Jiyu Yu; Yijun Fan; Rong Xiong; Yue Wang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.25706
  paper_url: https://arxiv.org/abs/2606.25706
  project_url: ""
  code_url: ""
  category: WBC
  task_tags: [upper-body-tracking, task-space-control, asynchronous-planning, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Tracks sparse low-rate upper-body task-space references with cached future trajectories, MPC-completed guidance, and self-guided post-training.
  why_it_matters: Directly addresses the planner/controller rate mismatch that appears when high-level humanoid planners emit sparse end-effector references.

- title: PressMimic: Pressure-Guided Motion Capture and Control for Humanoid Robot Imitation
  authors: Yi Lu; Shenghao Ren; Tianyu Xiong; Zhaoxiang Li; Jiaqi Li; He Zhang; Tao Yu; Qiu Shen
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.26741
  paper_url: https://arxiv.org/abs/2606.26741
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [pressure-sensing, contact-grounding, motion-capture, humanoid-imitation]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses pressure as a shared physical-grounding signal for RGB-pressure human motion capture and pressure-supervised humanoid imitation policies.
  why_it_matters: Brings contact/support observability into the perception-to-control pipeline, reducing foot sliding and unstable imitation artifacts.

- title: AnyBody: Free-Form Whole-Body Humanoid Control from Arbitrary Keypoint Guidance
  authors: Shuning Li; Sikai Li; Jiachen Li; Mingyu Ding
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.29209
  paper_url: https://arxiv.org/abs/2606.29209
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [free-form-control, keypoint-guidance, motion-tracking, latent-motor-prior]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains a single latent whole-body controller that can follow arbitrary subsets of body keypoints for tracking, teleoperation, locomotion, and reaching.
  why_it_matters: Reduces dependence on full-body retargeted references by making sparse keypoint control a native humanoid tracking interface.

- title: ReactiveBFM: Reactive Closed-Loop Motion Planning Towards Universal Humanoid Whole-Body Control
  authors: Xiao Chen; Weishuai Zeng; Xiaojie Niu; Zirui Wang; Jianan Li; Huayi Wang; Furui Xu; Jiahe Chen; Weixiang Zhong; Lihe Ding; Kailin Li; Jiangmiao Pang; Tai Wang; Tianfan Xue; Jingbo Wang
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.30362
  paper_url: https://arxiv.org/abs/2606.30362
  project_url: https://xiao-chen.tech/reactivebfm/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [behavior-foundation-model, closed-loop-planning, whole-body-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Combines a humanoid behavior foundation model with asynchronous closed-loop replanning so text-conditioned motions can react to tracking errors and moving targets.
  why_it_matters: Moves BFM-style humanoid motion generation from open-loop playback toward real-time reactive whole-body control on G1.

- title: FastDSAC: Enhancing Policy Plasticity via Constrained Exploration for Scalable Humanoid Locomotion
  authors: Guanchen Lu; Yajuan Dun; Yi Zhou; Letian Tao; Jingliang Duan; Jie Li; Guofa Li
  year: 2026
  venue: arXiv 2026.06
  arxiv_id: 2606.31691
  paper_url: https://arxiv.org/abs/2606.31691
  project_url: https://github.com/luge66/FastDSAC
  code_url: https://github.com/luge66/FastDSAC
  dataset_url: ""
  category: WBC
  task_tags: [off-policy-RL, humanoid-locomotion, MuJoCo-Playground, HumanoidBench]
  robot_platform: MuJoCo Playground / HumanoidBench
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Distributional actor-critic variant constrains exploratory actions to preserve policy plasticity under high-throughput humanoid locomotion training.
  why_it_matters: Provides a released fast-RL baseline for scalable humanoid locomotion experiments and benchmark comparisons.

- title: Reinforcement Learning-Based Control for an Inline Skating Humanoid Robot
  authors: Ethan Marot; Thomas Bi; Clemens Schwarke; Victor Klemm; Marco Hutter; Raffaello D'Andrea
  year: 2026
  venue: IROS 2026 / arXiv 2026.06
  arxiv_id: 2606.31807
  paper_url: https://arxiv.org/abs/2606.31807
  project_url: https://www.youtube.com/watch?v=-_APcOS7uFo
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-locomotion, skating, zero-shot-sim2real, Booster-T1]
  robot_platform: Booster T1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains RL policies that transfer zero-shot to a Booster T1 humanoid wearing passive inline skates, producing edge-driven propulsion and perturbation recovery.
  why_it_matters: Expands humanoid locomotion control beyond walking into underactuated high-speed contact modes with real hardware validation.

- title: Semantic Audio-driven Understanding for Dynamic Humanoid Whole Body Control
  authors: J. M. A. Marcelo; M. Brienza; E. Bugli; L. Comito; D. Nardi; D. D. Bloisi; V. Suriani
  year: 2026
  venue: RoboCup Symposium 2026 / arXiv 2026.07
  arxiv_id: 2607.14182
  paper_url: https://arxiv.org/abs/2607.14182
  project_url: https://lab-rococo-sapienza.github.io/semantic-WBC/
  code_url: https://github.com/Lab-RoCoCo-Sapienza/semantic-WBC
  dataset_url: ""
  category: WBC
  task_tags: [semantic-audio, skill-selection, whole-body-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Routes live music and speech through semantic audio branches that select and schedule imitation-learned whole-body skills on a G1.
  why_it_matters: Connects perception-grounded command interpretation to deployed humanoid whole-body policies rather than relying on fixed scripted triggers.

- title: RAVEN: Reinforcement-Adaptive Visibility-Graph Planning for Robust Humanoid Navigation with Collision-Free MPC
  authors: Ruochen Hou; Shiqi Wang; Beom Jun Kim; Hanzhang Fang; Mehak Singal; Dennis W. Hong
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.15701
  paper_url: https://arxiv.org/abs/2607.15701
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-navigation, RL-MPC, visibility-graph, collision-avoidance]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Hierarchical planner uses RL to adapt visibility-graph geometry while a constrained MPC tracks collision-free humanoid navigation trajectories.
  why_it_matters: Keeps interpretable long-horizon planning and hard safety constraints while compensating for humanoid tracking delays, noise, and overshoot.

- title: What Matters in Humanoid General Motion Tracking? An Empirical Study
  authors: Fabio Amadio; Enrico Mingo Hoffman
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.19903
  paper_url: https://arxiv.org/abs/2607.19903
  project_url: https://github.com/hucebot/yahmp
  code_url: https://github.com/hucebot/yahmp
  dataset_url: ""
  category: WBC
  task_tags: [general-motion-tracking, empirical-study, ablations, Unitree-G1, YAHMP]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Empirical study of humanoid general motion tracking design choices, released with the YAHMP training, evaluation, and deployment framework for G1.
  why_it_matters: Turns practical motion-tracking choices into reproducible ablations and provides a fresh open-source G1 baseline.

- title: Extreme-RGMT: Continual Learning of Highly Dynamic Skills for Robust Generalist Humanoid Control
  authors: Yubiao Ma; Han Yu; Kai Guo; Changtai Lv; Zhengquan Mao; Boyang Xing; Xuemei Ren; Dongdong Zheng
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.20110
  paper_url: https://arxiv.org/abs/2607.20110
  project_url: https://zeonsunlightyu.github.io/Extreme-RGMT.github.io/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [general-motion-tracking, continual-learning, dynamic-skills, inertial-teleoperation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Continual-learning framework adds difficult highly dynamic motions to a generalist humanoid tracker without sacrificing mastered everyday skills.
  why_it_matters: Directly targets the generalist-versus-specialist tradeoff that limits deployable humanoid whole-body tracking under extreme motions.

- title: Learning Reusable Hybrid Motion Priors for Humanoid Locomotion from Motion Imitation
  authors: Valerio Belli; Valerio Modugno; Enrico Mingo Hoffman; Fabio Amadio
  year: 2026
  venue: arXiv 2026.07
  arxiv_id: 2607.24083
  paper_url: https://arxiv.org/abs/2607.24083
  project_url: https://hucebot.github.io/hmp-project/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [hybrid-motion-prior, motion-imitation, RVQ-codebook, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Distills a retargeted motion-imitation expert into a frozen residual-vector-quantized hybrid motion prior reused by downstream locomotion policies.
  why_it_matters: Turns motion tracking from a reference-following controller into a reusable action interface for velocity tracking, point-goal navigation, and fall-recovery policies on G1.

- title: LooperMuscle: Fast and Stable Learning of Humanoid Whole-Body Tracking via Structured Mixture-of-Experts
  authors: Boyi Liu; Qijin Li; Tianqi Yu; Qinrui Yan; Xingxing Zuo
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.00820
  paper_url: https://arxiv.org/abs/2608.00820
  project_url: https://loopermuscle.github.io/
  code_url: https://github.com/LooperMuscle/Code
  dataset_url: ""
  category: WBC
  task_tags: [whole-body-tracking, mixture-of-experts, FastSAC, sim2real]
  robot_platform: Holosoma runtime / humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Uses a structured mixture-of-experts actor, expert-aware distributional critic, and contribution-routed replay to close the FastSAC-versus-PPO tracking-quality gap.
  why_it_matters: Provides a verified open implementation for faster humanoid whole-body tracking iteration while preserving practical sim-to-real deployment paths.

- title: First Deployable Dynamic-CoM: A Unified Policy and Method-Agnostic Benchmark for Humanoid Single-Leg Balance
  authors: Yikai Zhou; Xingyun Wang; Jieming Cui; Bozhou Chen; Yikai Fan; Yixin Zhu; Wenxin Li
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.00500
  paper_url: https://arxiv.org/abs/2608.00500
  project_url: ""
  code_url: ""
  dataset_url: https://huggingface.co/datasets/zhouyikai/FDDC-single-leg-balance
  category: WBC
  task_tags: [single-leg-balance, dynamic-CoM, FastSAC, Unitree-G1, benchmark]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 📦 Dataset
  one_line: Introduces a deployable support-relative dynamic-CoM observation and benchmark for clean single-leg humanoid balance on real Unitree G1 hardware.
  why_it_matters: Turns a basic but brittle balance capability into a reproducible stress test for general humanoid controllers rather than another task-specific demo.

- title: GenTrack: Physical Alignment for Robot-Native Motion Generation and Zero-Shot Humanoid Tracking
  authors: Zeyu Ling; Xinyao Yu; Renye Yan; Jikang Cheng; Zhanke Wang; Qing Shuai; Changqing Zou
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.01410
  paper_url: https://arxiv.org/abs/2608.01410
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [motion-generation, zero-shot-tracking, execution-grounded-alignment, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Alternates text-to-motion generator alignment with tracker training so generated references become more robot-executable for zero-shot humanoid tracking.
  why_it_matters: Addresses the gap between semantically plausible human motions and robot-native references that a humanoid tracker can execute without new data collection.

- title: StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking
  authors: Weihao Wu; Ming Huang; Ruofei Liu; Jinglei Nie; Shuxiang Guo; Chunying Li
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.02385
  paper_url: https://arxiv.org/abs/2608.02385
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [fall-recovery, motion-tracking, mixture-of-experts, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Blends tracking and recovery experts with a proprioceptive gate so a humanoid can recover from low-height fall states and resume reference tracking.
  why_it_matters: Makes recovery part of the deployed tracker rather than a separate reference retrieval or emergency policy switch.

- title: Learning Context-Aware Motion Priors for Humanoid Control
  authors: Yunyang Mo; Yi Gu; Yangchen Zhou; Hanyang Cao; Renjing Xu
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.03234
  paper_url: https://arxiv.org/abs/2608.03234
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [motion-priors, context-conditioning, AMP, score-matching, humanoid-control]
  robot_platform: humanoid control benchmarks
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Learns context-motion compatibility from high-advantage rollouts and reweights motion-prior supervision for the current humanoid control task.
  why_it_matters: Reduces the risk that broad motion priors guide policy learning toward irrelevant reference motions when task context changes.

- title: PFM-HR: Pose Flow Matching for Humanoid Robots
  authors: Yukang Gao; Yi Gu; Yangchen Zhou; Xingyu Chen; Zhaorui Wang; Fanghai Zhang; Hanyang Cao; Zhengyang Shen; Ji Ma; Runhan Zhang; Lei Han; Renjing Xu
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.03227
  paper_url: https://arxiv.org/abs/2608.03227
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [pose-flow-matching, motion-prior, unordered-pose-data, humanoid-tracking]
  robot_platform: humanoid tracking benchmarks
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains a reusable flow-matching pose prior from unordered pose data and uses a Pose Geometry Score to reward structured pose transitions during tracking.
  why_it_matters: Offers a motion-prior route that does not require ordered clips, potentially broadening reusable supervision for dynamic humanoid tracking.

- title: Tac4Loco: Learning Spatiotemporal Plantar Pressure Representations for Humanoid Locomotion
  authors: Ziyun Liu; Sikai Guo; Zheng Li; Jiahang Cao; Haichao Liu; Pei Qu; Yinghong Zhang; Jinni Zhou; Jun Ma
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.15766
  paper_url: https://arxiv.org/abs/2608.15766
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [plantar-pressure, tactile-feedback, humanoid-locomotion, sim2real, terrain-adaptation]
  robot_platform: humanoid / Unitree G1-class platforms
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Uses topology-preserving plantar-pressure features as direct post-contact feedback for humanoid locomotion over uncertain support.
  why_it_matters: Makes foot-ground contact sensing part of the policy observation rather than an indirect proprioceptive inference, improving uneven-terrain tracking and support adaptation.

- title: RoboStriker: Latent-Space Strategic Games for Autonomous Humanoid Boxing
  authors: Kangning Yin; Kaige Liu; Zhe Cao; Wentao Dong; Weishuai Zeng; Tianyi Zhang; Qiang Zhang; Jingbo Wang; Jiangmiao Pang; Yang Li; Ming Zhou; Weinan Zhang
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.16195
  paper_url: https://arxiv.org/abs/2608.16195
  project_url: ""
  code_url: https://github.com/yinkangning0124/RoboStriker-Preview
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-boxing, latent-action-space, multi-agent-RL, motion-tracking, Unitree-G1]
  robot_platform: humanoid robots / Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Constrains two-player self-play for humanoid boxing to a learned motion-latent manifold so strategic exploration stays dynamically feasible.
  why_it_matters: Extends motion-tracking priors into contact-rich adversarial whole-body behavior and ships an official preview implementation with training and replay code.

- title: Throwing a Tight Spiral American Football by a Humanoid Robot
  authors: Zaid Mahboob; Bowen Weng
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.16642
  paper_url: https://arxiv.org/abs/2608.16642
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [whole-body-throwing, trajectory-optimization, model-predictive-control, dexterous-release, Unitree-G1]
  robot_platform: Unitree G1 + Dex3-1 gripper
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Coordinates lower-body stabilization, upper-body throw tracking, and MPC follow-through to produce spin-stabilized football throws on a G1.
  why_it_matters: Shows whole-body humanoid control handling a fast transient hand-object release where contact timing and angular momentum matter.

- title: GigaBrain-WBC-0.5: A Behavior World Model for Robust Humanoid Whole-Body Tracking with Environment Interaction
  authors: Ziyang Cheng; Tianshu Tang; Jinxin Lan; Xinze Chen; Yuhan Gong; Zhichao Liu; Changzhong Wu; Yahao Mao; Zongyan Deng; Mingxuan Ma; Huasen Xi; Yilong Liu; Yutong Wu; Xiaofeng Wang; Yang Wang; Yun Ye; Guan Huang; Xiaojie Jin; Zheng Zhu; Jiwen Lu
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.18234
  paper_url: https://arxiv.org/abs/2608.18234
  project_url: https://shepherd1226.github.io/gigabrain-wbc-0.5/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [behavior-world-model, terrain-interaction, motion-tracking, fall-recovery, Unitree-G1]
  robot_platform: Unitree G1 / Maker L01
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Trains a causal behavior world model that predicts actions, proprioceptive futures, and feasible latent behavior commands for environment-aware WBC.
  why_it_matters: Moves humanoid trackers beyond flat-ground command following by modeling terrain/contact affordances and retracting implausible commands online.

- title: Towards Professional Tennis Styles for Humanoid Robots with Adaptive Motion Planning and Tracking
  authors: Tao Huang; Ruofei Liu; Xuchen Tang; Xinyin Zhang; Junli Ren; Huayi Wang; Feiyu Jia; Yukai Qi; Kangning Yin; Weishuai Zeng; Lipeng Chen; Xi Li; Ting Wu; Kailin Li; Ruoli Dai; Jingbo Wang; Lei Han; Jiangmiao Pang
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.20087
  paper_url: https://arxiv.org/abs/2608.20087
  project_url: https://humanoidtennis.github.io/AdaPT/
  code_url: https://github.com/noitom-robotics/AdaPT
  dataset_url: Project page dataset gallery
  category: WBC
  task_tags: [humanoid-tennis, adaptive-motion-planning, motion-tracking, sim2real, Unitree-G1]
  robot_platform: Unitree G1 / Dobot Atom
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: AdaPT learns tennis serving and rally styles from broadcast video, then adapts planner speed and tracker robustness for real humanoid execution.
  why_it_matters: Demonstrates sport-scale humanoid WBC where style, perception noise, real-time tracking, and sim-to-real degradation interact.

- title: SOLO: Stable Omni-terrain Long-Horizon Perceptive Humanoid Locomotion
  authors: Pihai Sun; Gang Han; Jingkai Sun; Jiahao Ma; Zeran Su; Zelin Tao; Peiran Liu; Shuai Shi; Wei Cui; Zifan Wang; Jialin Yu; Wen Zhao; Kangning Yin; Jiaxu Wang; Jiahang Cao; Lingfeng Zhang; Hao Cheng; Jian Tang; Yijie Guo; Qiang Zhang
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.26583
  paper_url: https://arxiv.org/abs/2608.26583
  project_url: https://sunpihai-up.github.io/solo/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-locomotion, long-horizon-traversal, depth-proprioception, terrain-reconstruction, sim2real]
  robot_platform: humanoid with chest-mounted depth camera
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines query-based terrain reconstruction with trajectory-aware distillation so a depth-conditioned humanoid locomotion policy remains stable over long outdoor traversals.
  why_it_matters: Targets accumulated perception-control drift, a practical failure mode for deploying perceptive humanoid locomotion beyond short obstacle-course demos.

- title: Closing the Loop on the Poppy Humanoid: Bipedal Locomotion with Linear-Quadratic Control and Learned Cost Functions
  authors: Xulin Chen; Borui He; Ruipeng Liu; Naveed Tahir; Zhenyu Gan; Garrett E. Katz
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.26505
  paper_url: https://arxiv.org/abs/2608.26505
  project_url: https://github.com/garrettkatz/poppy-muffin
  code_url: https://github.com/garrettkatz/poppy-muffin
  dataset_url: ""
  category: WBC
  task_tags: [bipedal-locomotion, LQR, learned-cost-functions, trajectory-tracking, Poppy-humanoid]
  robot_platform: Poppy Humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Learns an LQR cost function from open-loop Poppy walking data to close the control loop and improve reliable unassisted bipedal locomotion.
  why_it_matters: Adds a low-cost humanoid control baseline where classical trajectory tracking and learned costs are evaluated on accessible open hardware.

- title: Demonstration-Guided Humanoid Stand-Up on an Emulated Deformable Surface
  authors: Aniruddh Kushwah; Vyankatesh Ashtekar; Ashish Dutta
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.20852
  paper_url: https://arxiv.org/abs/2608.20852
  project_url: https://github.com/andireposit/Stand-Up-Motion-on-Compliant-Surface-for-Humanoid
  code_url: https://github.com/andireposit/Stand-Up-Motion-on-Compliant-Surface-for-Humanoid
  dataset_url: ""
  category: WBC
  task_tags: [stand-up, recovery, reference-guided-RL, compliant-terrain, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Adapts a reference-guided PPO stand-up policy from hard ground to emulated compliant terrain using MuJoCo soft-contact parameters.
  why_it_matters: Covers contact-intensive recovery under delayed support forces, a failure mode that flat rigid-ground humanoid trackers often ignore.

- title: Natural Sit-to-Stand Motion Synthesis For Humanoids via Guided Assistance Curricula and Staged Rewards
  authors: Meet Pal Singh; Vyankatesh Ashtekar; Ashish Dutta
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.20823
  paper_url: https://arxiv.org/abs/2608.20823
  project_url: https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids
  code_url: https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids
  dataset_url: ""
  category: WBC
  task_tags: [sit-to-stand, reference-free-RL, assistance-curriculum, staged-rewards, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Synthesizes smooth Unitree G1 sit-to-stand motions from scratch using a decaying assistance curriculum, IK pose sampling, and staged balance rewards.
  why_it_matters: Adds a reference-free recovery primitive for seated-to-standing transitions, with an evaluation package and pretrained policies but no released training environment.

- title: BRIDGE: An Open-Source Humanoid Platform via Morphology-Control Co-Design for Physical AI
  authors: Jianren Wang; Letian Qian; Zikai Wang; Weiwei Wu; Junjie Zong; Abhinav Gupta; Deepak Pathak
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.03497
  paper_url: https://arxiv.org/abs/2609.03497
  project_url: https://sites.google.com/view/bridgerobot
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [morphology-control-codesign, open-humanoid, motion-retargeting, dynamic-tracking, physical-AI]
  robot_platform: Bridge 88cm humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Co-designs a small open humanoid morphology against retargeting fidelity and dynamic tracking metrics, then demonstrates locomotion, balance, and dynamic maneuvers on the Bridge platform.
  why_it_matters: Connects humanoid hardware design directly to downstream whole-body-control performance instead of treating morphology and controller training as separate choices.

- title: World-Model-Augmented Visual Locomotion for Humanoids on Foothold-Constrained Terrain
  authors: Yuxi Liu; Lijun Han; Ziming Wang; Ao Zhang; Cong Yang; Wei Sui
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.02542
  paper_url: https://arxiv.org/abs/2609.02542
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [visual-locomotion, world-model, foothold-constrained-terrain, sparse-terrain, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains a recurrent world model with a PPO depth-conditioned locomotion policy so a G1 can anticipate gaps, stepping stones, and narrow stairs from onboard perception.
  why_it_matters: Targets sparse-foothold failures where short-horizon terrain perception is not enough for safe humanoid foot placement.

- title: Humanoid Safe Stop via Learned Stoppability Value
  authors: Junfeng Long; Pieter Abbeel; Koushil Sreenath; Roberto Horowitz; Guanya Shi; C. Karen Liu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.02358
  paper_url: https://arxiv.org/abs/2609.02358
  project_url: https://junfeng-long.github.io/safestop/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [safe-stop, reach-avoid, stoppability-value, fall-recovery, humanoid-safety]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns complementary stop-probability and reach-avoidance value estimators that decide whether an emergency stop is recoverable or should hand off to a fallback.
  why_it_matters: Adds an explicit safety layer for whole-body controllers that may enter states where a fixed emergency stop would cause a fall.

- title: ADAPT: Agile Diffusion Action Priors for Robust and Steerable Online Text-Driven Humanoid Control
  authors: Yan Wu; Chenhao Li; Kaifeng Zhao; Gen Li; Marco Hutter; Siyu Tang
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.00677
  paper_url: https://arxiv.org/abs/2609.00677
  project_url: https://wuyan01.github.io/ADAPT-project/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [text-conditioned-control, diffusion-action-prior, residual-RL, online-prompt-switching, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Uses a text-conditioned diffusion action prior plus lightweight residual RL to execute robust 50 Hz humanoid whole-body skills under online prompt switching.
  why_it_matters: Moves language-conditioned humanoid motion from offline kinematic generation toward closed-loop action execution with balance and transition robustness.

- title: Learning Agile Perceptive Traversal of Sparse 3D Structures for Humanoids
  authors: Efe Ongan; Chong Zhang; Boyang Sun; Andrei Cramariuc; Cesar Cadena; Marco Hutter
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.29769
  paper_url: https://arxiv.org/abs/2608.29769
  project_url: https://nemantor.github.io/sparse-3d-traversal-website/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-traversal, sparse-3D-structures, lidar-policy, brachiation, humanoid]
  robot_platform: humanoid with passive hook end-effectors
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains a lidar-conditioned policy through a phase-scheduled teacher-student pipeline for jump-up, brachiation, and jump-down traversal of sparse overhead structures.
  why_it_matters: Extends perceptive humanoid locomotion beyond foot-ground contacts into agile whole-body interaction with thin 3D structures.

- title: PAMoR: Parameterized Affective Motion Generation in Real Time for Humanoid Robots
  authors: Yan Pan; Lingfan Bao; Tianhu Peng; Chengxu Zhou
  year: 2026
  venue: arXiv 2026.08
  arxiv_id: 2608.28213
  paper_url: https://arxiv.org/abs/2608.28213
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [affective-motion, valence-arousal, diffusion-priors, real-time-generation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Composes action and affect priors in a shared latent space to generate editable valence-arousal-conditioned whole-body G1 motions in real time.
  why_it_matters: Treats expressive style as a physically measured robot-control parameter rather than a post-hoc animation label.

- title: CAP: Continuously Adaptive Perception-Blind Humanoid Locomotion via Learned Denoising
  authors: Hongjin Chen; Zijun Xu; Shihao Ma; Yi Zhao; Xilai Liu; Ke Ma; Wei Zhang; Chunyang Xie; Pengfei Li; Jieru Zhao; Wenchao Ding
  year: 2026
  venue: CoRL 2026 / arXiv 2026.09
  arxiv_id: 2609.11553
  paper_url: https://arxiv.org/abs/2609.11553
  project_url: https://hoshi-no-ai.github.io/CAP/
  code_url: https://github.com/Hoshi-No-Ai/CAP
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-locomotion, learned-denoising, perception-blind-adaptation, depth-corruption, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Trains a single G1 locomotion policy whose world-model encoder denoises corrupted depth while a proprioceptive pathway keeps control stable when perception degrades.
  why_it_matters: Addresses the practical failure mode where humanoid terrain perception is intermittent rather than simply present or absent.

- title: SwingBot: Learning Whole-Body Brachiation for Humanoid Robots
  authors: Yujie Xiong; Peng Zhai; Taixian Hou; Quancheng Qian; Cunwang Liu; Kangmai Hu; Long Yang; Zhiyan Dong; Lihua Zhang
  year: 2026
  venue: CoRL 2026 / arXiv 2026.09
  arxiv_id: 2609.10283
  paper_url: https://arxiv.org/abs/2609.10283
  project_url: https://ttbray.github.io/SwingBot/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [brachiation, whole-body-momentum, passive-hooks, privileged-state-estimation, humanoid]
  robot_platform: high-DoF humanoid with passive wrist hooks
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns continuous humanoid brachiation by structuring exploration around release-swing-capture keyframes and recurrent latent estimation for hook contact.
  why_it_matters: Adds an overhead-contact locomotion mode where whole-body momentum and alternating arm contacts replace ordinary footstep planning.

- title: GM-Loco: Terrain-Adaptive Humanoid Locomotion on Granular Media
  authors: Junnosuke Kamohara; Feiyang Wu; Andy Ningan Zong; Daniel I. Goldman; Yashwanth Nakka; Seth Hutchinson; Ye Zhao
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.10286
  paper_url: https://arxiv.org/abs/2609.10286
  project_url: https://humanoid-gm-locomotion.github.io/HUMANOID-GM/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [granular-terrain, terrain-adaptation, resistive-force-theory, teacher-student-RL, humanoid-locomotion]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Combines a 3D resistive-force granular contact model with teacher-student RL so humanoid locomotion policies adapt across sand, basalt, and beach terrain.
  why_it_matters: Pushes sim-to-real humanoid locomotion into deformable granular supports where rigid-contact terrain curricula break down.

- title: ViBe: Visual Behavior Adaptation for Perceptive Humanoid Whole-Body Control
  authors: Lokesh Krishna; Sarvesh Venkatesan; An Zhang; Quan Nguyen
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.09918
  paper_url: https://arxiv.org/abs/2609.09918
  project_url: https://lok-i.github.io/vibe-control/
  code_url: https://github.com/lok-i/vibe
  dataset_url: ""
  category: WBC
  task_tags: [visual-adaptation, perceptive-control, low-rank-adapters, motion-tracking, humanoid]
  robot_platform: humanoid whole-body trackers
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Post-trains humanoid motion trackers for visual tasks by grafting pretrained visual features into the tracker through parameter-efficient adapters.
  why_it_matters: Offers a modular route from strong proprioceptive whole-body trackers to visually robust parkour, dodgeball, and object loco-manipulation.

- title: TANGO: Humanoid Navigation in Cluttered Environments with a Whole-Body Vision-Language-Action Model
  authors: Anqi Li; Yuxin Chen; Zhaobo Li; Zhuo Cao; Junli Ren; Masayoshi Tomizuka; Dhruv Shah
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.09158
  paper_url: https://arxiv.org/abs/2609.09158
  project_url: https://tango-vla.github.io/tango-vla.github.io
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [vision-language-navigation, whole-body-actions, cluttered-environments, obstacle-aware-motion, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Predicts 29-DoF whole-body actions from language and egocentric RGB so a G1 can traverse cluttered indoor scenes rather than plan only 2D paths.
  why_it_matters: Turns vision-language navigation into a whole-body humanoid control problem with arm, torso, and gait adaptation around 3D obstacles.

- title: PGMT: Perceptive General Motion Tracking for Humanoid Robots
  authors: Hongyi Li; Li Peizhuo; Yucheng Tao; Ze Wang; Fangzhou Xu; Jinyi Chen; Yanyan Yuan; Dapeng Jia; Yongbin Jin; Mingfeng Fan; Guillaume Sartoretti; Hongtao Wang
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.08511
  paper_url: https://arxiv.org/abs/2609.08511
  project_url: https://luyili.github.io/pgmt/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-motion-tracking, terrain-glimpses, recovery-prior, teleoperation, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Extends general humanoid motion tracking with motion-conditioned terrain glimpses and relaxed terrain-aware tracking for uneven real-world terrain.
  why_it_matters: Keeps a single G1 tracking policy useful for flat-ground motion imitation, teleoperation, fall recovery, and terrain-adaptive whole-body execution.

- title: RoboDreamer: Anticipatory Humanoid Locomotion with Predictive State-Space Models
  authors: Zhe Li; Yangyang Wei; Xichen Yuan; Zhenzhe Zhang; Weihao Yuan; Shanghang Zhang; Jianfei Yang
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.07096
  paper_url: https://arxiv.org/abs/2609.07096
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [predictive-state-space-models, temporal-masking, Mamba, anticipatory-locomotion, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills clean-observation locomotion teachers into a temporal state-space student that infers masked observations from history and refines actions at inference time.
  why_it_matters: Makes history and prediction first-class tools for humanoid locomotion robustness under imperfect sensing and control latency.

- title: DWMP: Leveraging Dual World Models for Humanoid Obstacle Traversal
  authors: Rongjun Jin; Jianming Ma; Yue Gao
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.12347
  paper_url: https://arxiv.org/abs/2609.12347
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [dual-world-models, obstacle-traversal, depth-perception, Koopman-dynamics, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Fuses a Koopman proprioceptive dynamics world model with an RSSM visual world model so a G1 can traverse randomized obstacle fields from onboard observations.
  why_it_matters: Separates low-dimensional body dynamics from noisy egocentric depth, giving perceptive humanoid locomotion a more structured latent state than simple multimodal concatenation.

- title: EMoG: Emotion-Modulated Gait Generation for Expressive Humanoid Locomotion
  authors: Yi Lu; Tianhao Jiang; Honglong Tian; Yumeng Zhang; Qingrui Zhao; Zhengtao Wang; Xiao-Xiao Long; Qiu Shen; Xun Cao
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.14432
  paper_url: https://arxiv.org/abs/2609.14432
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [expressive-locomotion, emotional-style-code, gait-generation, language-conditioned, humanoid]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Generates command-consistent humanoid gait trajectories from continuous emotion/style codes and tracks them with a unified RL locomotion policy.
  why_it_matters: Treats expressive walking style as a controllable whole-body locomotion parameter instead of a post-processing animation layer.

- title: Flow-Matched Motion Priors: Online Optimal-Transport Rewards for Imitation Learning
  authors: Yilin Zou; Chenghua Liu; Chenglong Wu; Fanghua Jiang
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.15631
  paper_url: https://arxiv.org/abs/2609.15631
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [motion-prior, flow-matching, optimal-transport, imitation-learning, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns scalar imitation rewards from flow-matched optimal-transport paths between current rollouts and expert motion histories, improving G1 walking stability over AMP-style rewards.
  why_it_matters: Offers a non-adversarial reward model for humanoid imitation when policy and demonstration supports start far apart.

- title: ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids
  authors: Gechen Qu; Tong Zhang; Bike Zhang; Yen-Jen Wang; Koushil Sreenath; Claire Tomlin; Jason Jangho Choi
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.15988
  paper_url: https://arxiv.org/abs/2609.15988
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [safety-filtering, residual-RL, humanoid-control, robustness, falls]
  robot_platform: humanoid
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Decouples task performance and safety by training a residual policy that corrects unsafe nominal humanoid-control actions before they cause instability or falls.
  why_it_matters: Frames safety filtering as a learned residual controller, avoiding the usual reward-tuning fight between tracking quality and fall avoidance.

- title: Collision-Aware Humanoid Whole-Body Control under Imperfect Tracking Targets
  authors: Mohitvishnu S. Gadde; Ashish Malik; Pranay Dugar; Aayam Kumar Shrestha; Alan Fern
  year: 2026
  venue: Humanoids 2026 submission / arXiv 2026.09
  arxiv_id: 2609.16405
  paper_url: https://arxiv.org/abs/2609.16405
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [collision-aware-control, scene-geometry, cross-attention, object-carrying, Digit-V3]
  robot_platform: Digit V3
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Wraps blind WBC trackers with RECAL, a robot-environment cross-attention layer that trades target tracking against scene and held-object collision avoidance.
  why_it_matters: Addresses a common deployment failure where otherwise valid teleop or planner targets are geometrically unsafe for the robot body or carried objects.

- title: PASSAGE: Scaling Scene-Aligned Motion Learning for Perceptive Humanoid Traversal in Cluttered Environments
  authors: Yuxuan Ma; Zicheng Zeng; Chunlin Peng; Zhoujian Li; Zetong Zhao; Zhikai Zhang; Yunrui Lian; Han Xue; Sikai Liang; Weiyi Zhu; Mulin Chen; Chenghuai Lin; Jiayu Zeng; Yanwei An; Songan Zhang; Jiayuan Gu; Jilong Wang; Jingbo Wang; He Wang; Li Yi
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.18732
  paper_url: https://arxiv.org/abs/2609.18732
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-traversal, scene-aligned-motion, flow-matching, LiDAR, humanoid]
  robot_platform: humanoid with onboard Jetson AGX Orin
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Scales a planner-tracker stack with 100 hours of scene-aligned human motion so a humanoid can step over, squeeze past, and duck under clutter using onboard 3D perception.
  why_it_matters: Moves perceptive humanoid traversal away from hand-labeled skill policies toward data-scaled whole-body behavior composition in unseen scenes.

- title: Learning Safe Humanoid Navigation from Reduced Order Models
  authors: William D. Compton; Zachary Olkin; Ryan Bena; Aaron D. Ames
  year: 2026
  venue: ICRA 2027 submission / arXiv 2026.09
  arxiv_id: 2609.19272
  paper_url: https://arxiv.org/abs/2609.19272
  project_url: https://wdc3iii.github.io/rom-nav/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [safe-navigation, reduced-order-model, Poisson-safety-filter, stairs, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Transfers navigation knowledge from reduced-order dynamics into full-order G1 navigation with a frozen locomotion policy and a Poisson safety filter for OOD obstacles.
  why_it_matters: Gives mapless multi-floor humanoid navigation a safer training path than asking a full-order single-stage RL policy to discover stair and terrain interactions directly.

- title: Learning Slope-Adaptive Whole-Body Locomotion for Humanoid Robots in Roofing Construction
  authors: Songyang Liu; Shuai Li
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.20558
  paper_url: https://arxiv.org/abs/2609.20558
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [slope-adaptation, construction-robotics, scene-grounded-retargeting, roof-work, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Grounds retargeted human roofer motions to metric roof geometry and trains G1 policies that preserve support and work-clearance relations across sloped construction tasks.
  why_it_matters: Shows scene-grounded whole-body motion learning for practical construction primitives where the task surface defines both balance and manipulation constraints.

- title: FootQuery: Future-Touchdown-Guided Retrieval from Depth History for Perceptive Humanoid Locomotion
  authors: Tao Dong; Jia Yu; Yuxuan Fan; Linna Zhao; Jiaqi Gong; Andong Yang; Chao Gao; Guyue Zhou
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.21447
  paper_url: https://arxiv.org/abs/2609.21447
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-locomotion, depth-history, future-touchdown, terrain-memory, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Queries historical depth frames around predicted future touchdowns so a G1 can use terrain that is currently occluded or outside the latest camera view.
  why_it_matters: Makes contact-conditioned visual memory explicit for humanoid stairs, gaps, platforms, and mixed indoor/outdoor traversal.

- title: LIMBO: Learning and Internalizing Model-Free Barrier Objectives for Agile and Safe Whole-Body Control
  authors: Jake Gonzales; Arturo Flores Alvarez; Yu-Ming Chen; Aaron D. Ames; Lillian J. Ratliff; Manikantan Nambi
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.22075
  paper_url: https://arxiv.org/abs/2609.22075
  project_url: https://www.max-robotics.com/en/research/publications/cmuba8yjj0005mt42m7wu2goo
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [safe-whole-body-control, control-barrier-functions, residual-actions, humanoid-safety, hardware-transfer]
  robot_platform: 29-DoF humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns a state-action control-barrier certificate around a frozen base controller, then distills that safety structure into agile humanoid task policies.
  why_it_matters: Shows model-free safety synthesis scaling to full-body dodgeball avoidance and low-obstacle limbo-style locomotion without an online safety filter.

- title: EmoPose: Vision-Language Model Guided Emotion-Aware Gesture Generation for Humanoid Robots
  authors: Daojie Peng; Bingtao Wang; Fulong Ma; Wenjun Yue; Liang Zhang; Jun Ma
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.23414
  paper_url: https://arxiv.org/abs/2609.23414
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [gesture-generation, emotion-aware-motion, VLM-planning, motion-library, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Routes language, dialogue context, and visual cues through a structured VLM gesture plan that maps onto validated 14-DoF G1 joint trajectories.
  why_it_matters: Extends humanoid motion generation beyond locomotion into executable affective gestures with deterministic robot-side validation and interruption handling.

- title: UniPoint: Unified Point-Level Sensor Fusion for Humanoid Locomotion Across Challenging Terrains
  authors: Sicen Li; Zhen Chu; Chao Li; Qiuguo Zhu; Jun Wu
  year: 2026
  venue: RA-L submission / arXiv 2026.09
  arxiv_id: 2609.23666
  paper_url: https://arxiv.org/abs/2609.23666
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [point-level-fusion, LiDAR-depth, perceptive-locomotion, challenging-terrain, DR02-humanoid]
  robot_platform: DR02 humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Early-fuses 360-degree LiDAR and dual depth-camera point tokens with proprioception to drive a single humanoid locomotion policy across heterogeneous terrain.
  why_it_matters: Shows point-level perception can preserve thin obstacles and degrade gracefully under sensor failures while running onboard.

- title: Smoothness as a Constraint for Stable Humanoid Locomotion
  authors: Utsav Panchal; Denis Kleyko; Unal Artan; Amy Loutfi
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.24552
  paper_url: https://arxiv.org/abs/2609.24552
  project_url: https://panchalutsav.github.io/decap/
  code_url: https://github.com/panchalutsav/decap
  dataset_url: ""
  category: WBC
  task_tags: [constraint-aware-RL, smoothness-constraints, humanoid-locomotion, IsaacLab, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Introduces DeCap, a constrained RL policy that separates upper- and lower-body smoothness limits instead of hiding smoothness inside reward weights.
  why_it_matters: Provides a verified IsaacLab/Unitree implementation for training smoother G1 locomotion policies that transfer across terrains and payload settings.

- title: PredActor: Predictive Action Diffusion for Steerable Onboard Humanoid Control
  authors: Lei Ye; Haibo Gao; Yitang Li; Peng Xu; Zetong Jing; Junhan Sun; Fanrong Dong; Ziqi Han; Xue Wang; Jianhua Sun; Cewu Lu; Hao Zhao; Liang Ding
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.24840
  paper_url: https://arxiv.org/abs/2609.24840
  project_url: https://masteryip.github.io/predactor.github.io/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [action-diffusion, steerable-control, onboard-inference, text-conditioned-motion, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Jointly denoises executable actions and an internal future-state trajectory so a proprioceptive G1 policy can be steered by text and test-time objectives onboard.
  why_it_matters: Collapses generator-plus-tracker stacks into a direct action policy while preserving a future-motion handle for semantic and geometric steering.

- title: PLAT: Sparse Timed Keyframe Motion Tracking for Humanoid Control via Privileged Latent Transition Learning
  authors: Zepeng Wang; Jiangxing Wang; Chao Ma; Xiaochuan Shi; Zongqing Lu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.25754
  paper_url: https://arxiv.org/abs/2609.25754
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [sparse-keyframes, timed-motion-tracking, latent-transition, DAgger, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns a sparse timed-keyframe tracker by supervising latent transitions from dense expert motion and refining them with residual RL.
  why_it_matters: Gives planners and interactive motion generators a lower-bandwidth command interface than frame-by-frame humanoid tracking references.

- title: "Sample, Simulate, Select: Physics-in-the-Loop Text-to-Motion for Humanoids Without Training"
  authors: Raphael Memmesheimer; Sven Behnke
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.26420
  paper_url: https://arxiv.org/abs/2609.26420
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [text-to-motion, physics-in-the-loop, candidate-selection, SONIC-tracker, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Samples text-to-motion candidates, retargets them to G1, simulates them with a pretrained SONIC tracker, and selects the most executable motion without new training.
  why_it_matters: Quantifies how far simple simulator-in-the-loop selection can close the gap between human text-to-motion priors and real humanoid execution.

- title: Humanoid Locomotion with a Fly-Inspired Recurrent Controller
  authors: Isabel Guan; Yuntian Zhao; Dingyuan Zhang; Shipeng Lyu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.27001
  paper_url: https://arxiv.org/abs/2609.27001
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [recurrent-controller, embodied-control, circuit-analysis, locomotion, Unitree-G1]
  robot_platform: simulated Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Couples 3,609 recurrent neural states to a simulated G1 and analyzes which state pathways actually support deployed locomotion behavior.
  why_it_matters: Treats learned humanoid locomotion policies as embodied recurrent systems whose internal communication and memory can be inspected.

- title: Learning Expressive Humanoid Locomotion from Monocular Runway Videos for Robot Fashion Shows
  authors: Kyrylo Kolesnichenko; Irvin Steve Cardenas; Jong-Hoon Kim
  year: 2026
  venue: IROS 2026 / arXiv 2026.09
  arxiv_id: 2609.27003
  paper_url: https://arxiv.org/abs/2609.27003
  project_url: ""
  code_url: https://github.com/BoosterRobotics/booster_train
  dataset_url: https://github.com/BoosterRobotics/booster_deploy
  category: WBC
  task_tags: [monocular-video, expressive-locomotion, retargeting, fashion-walk, Booster-K1]
  robot_platform: Booster K1 humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Converts monocular runway videos into retargeted, corrected, and trained humanoid catwalk policies deployed on a Booster K1.
  why_it_matters: Shows a narrow but useful video-to-policy pipeline for expressive style transfer, with public Booster training/deployment frameworks but no paper-specific release.

- title: Banana Kick: Response-Informed Skill Evolution for Humanoid Soccer
  authors: Hao E. Zhang; Ruize Geng; Raihan Haque; Khalil Zbiss; Guanyang Luo; Hui-ping Wang; H. Eric Tseng; Ding Zhao
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.27269
  paper_url: https://arxiv.org/abs/2609.27269
  project_url: https://haozhang-thu.github.io/bananakick/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-soccer, contact-rich-kicking, curriculum, sim2real, ball-spin]
  robot_platform: humanoid soccer robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Evolves an ordinary humanoid kicking prior into a high-spin curved kick by adapting task objectives only when cached rollout responses show learnable progress.
  why_it_matters: Targets contact-rich skill adaptation failures where dense rewards saturate and no longer expose a gradient toward qualitatively new behavior.

- title: DAVIS: A Depth-Only End-to-End Active-Vision Framework for Humanoid Soccer Skills
  authors: Jiakang Jin; Yixiao Huo; Pengyuan Wang; Yinan Han; Tingxuan Zhang; Zhuobing Zhao; Xuanxin Zhou; Zhangchen Ye; Enxuan Ruan; Yifei Bao; Jiankun Yang; Chenghao Sun; Wenhao Cui; Xiaoyu Tian; Yiming Li
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.28175
  paper_url: https://arxiv.org/abs/2609.28175
  project_url: https://thusi-lab.github.io/DAVIS/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-soccer, active-vision, depth-only-policy, AMP, Noetix-E1]
  robot_platform: Noetix E1 humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns depth-only end-to-end humanoid soccer skills that close the loop over perception, approach, impact, and recovery from head-mounted depth plus proprioception.
  why_it_matters: Pushes humanoid ball-contact skills toward deployable onboard perception without a separate runtime detector or planner.

- title: ForgetMimic: Motion Unlearning for Reinforcement Learning Humanoid Control
  authors: Xukun Luan; Zhongxiang Lei; Chen Gong; Shaowei Li; Yuanguo Bi; Jinyan Liu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.28378
  paper_url: https://arxiv.org/abs/2609.28378
  project_url: ""
  code_url: https://github.com/Zili1000/ForgetMimic
  dataset_url: ""
  category: WBC
  task_tags: [motion-unlearning, humanoid-control, policy-safety, Unitree-G1, H2]
  robot_platform: Unitree G1 / H2 humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Selectively degrades target motions in a multi-motion humanoid RL policy while preserving the remaining repertoire.
  why_it_matters: Introduces motion-level unlearning as a safety and data-governance tool for deployed humanoid behavior libraries.

- title: TactileStep: Sole Tactile Learning for Regulating Foot-Terrain Interaction in Humanoid Locomotion
  authors: Zizhuo Wang; Ming-ju Lee; Shaoting Zhu; Haozhe Lou; Hang Zhao; Yiming Li
  year: 2026
  venue: CoRL 2026 / arXiv 2026.09
  arxiv_id: 2609.28959
  paper_url: https://arxiv.org/abs/2609.28959
  project_url: https://tactilestep.github.io/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [tactile-locomotion, sole-pressure, foot-terrain-contact, parkour, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Aligns simulated sole-pressure signals with real pressure insoles so humanoid policies can regulate touchdown force and stance contact area.
  why_it_matters: Adds tactile contact feedback to perceptive humanoid locomotion, reducing impact forces and noise on real G1 terrain traversal.

- title: "Echo in the Steps: Learning Perceptive Humanoid Parkour with Gated Memory"
  authors: Ming-Ju Lee; Zizhuo Wang; Shaoting Zhu; Haozhe Lou; Hang Zhao; Yiming Li
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.28960
  paper_url: https://arxiv.org/abs/2609.28960
  project_url: https://echo-in-the-steps.github.io/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-parkour, gated-memory, sparse-footholds, depth-observation, humanoid]
  robot_platform: humanoid
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Uses saliency-guided gated visual memory and gait alternation regularization to cross sparse footholds and narrow support regions from onboard depth.
  why_it_matters: Directly attacks the temporal perception problem in humanoid parkour where critical footholds vanish from the current camera frame before contact.

- title: SocialHumanoid: Towards Expressive Humanoid Behavior via One-Step Co-Speech Motion Generation
  authors: Chengqun Yang; Tengjie Zhu; Liang Xu; Fulong Liu; Guanzhu Ren; Yitong Xing; Xuefeng Lu; Fei Shi; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.33311
  paper_url: https://arxiv.org/abs/2609.33311
  project_url: https://rex0191.github.io/SocialHumanoid/
  code_url: ""
  dataset_url: AffectMoCap announced in paper
  category: Motion-Imitation
  task_tags: [co-speech-motion, expressive-humanoid, affect-control, real-time-generation, whole-body-tracking]
  robot_platform: physical humanoid social behavior
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Generates affect-conditioned full-body co-speech motion in one step and tracks it through an embodiment-compatible whole-body controller.
  why_it_matters: Extends humanoid WBC from athletic tracking toward low-latency expressive behavior with speech-synchronized full-body execution.

- title: Model-Informed Safe Reinforcement Learning for Bipedal Locomotion via Step-to-Step Prediction
  authors: Victor Paredes; Ayonga Hereid
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.34486
  paper_url: https://arxiv.org/abs/2609.34486
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [safe-RL, bipedal-locomotion, ALIP, control-barrier-function, Digit]
  robot_platform: Digit humanoid in MuJoCo
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses an ALIP step-to-step safety certificate as both a training signal and runtime swing-foot action filter for humanoid locomotion.
  why_it_matters: Offers a model-informed safety layer for learned bipedal policies instead of relying only on reward shaping.

- title: NEXUS: Perceptive Whole-Body Control for Terrain-Adaptive Teleoperation
  authors: Xiangyu Miao; Junsong Wu; Jiyuan Shi; Weiji Xie; Jinrui Han; Xingyi Wang; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.39000
  paper_url: https://arxiv.org/abs/2609.39000
  project_url: https://nexus-humanoid.github.io/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [terrain-adaptive-teleoperation, perceptive-control, teacher-student, whole-body-motion, humanoid]
  robot_platform: humanoid real-world teleoperation
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains a perceptive whole-body controller on nearly 1,000 hours of generated motion pairs so teleoperated behaviors adapt to terrain unseen by the operator.
  why_it_matters: Separates human motion intent from robot terrain response, which is essential for usable whole-body teleoperation outside flat labs.

- title: Locomotion-Grounded Humanoid Soccer: Task-Gated Reinforcement Learning of a Multi-Directional Kicking Library
  authors: Abu Hanif Muhammad Syarubany; Jaehyun Jang; Hwanhee Kim; Kyuwon Kim; Seungyeon Ryu; Chang D. Yoo
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.38852
  paper_url: https://arxiv.org/abs/2609.38852
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-soccer, kicking-library, task-gated-RL, locomotion-substrate, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Builds a command-conditioned locomotion substrate first, then gates a multi-directional library of retargeted kicking skills on top.
  why_it_matters: Treats locomotion as the composition hub for humanoid soccer instead of overfitting gait to a narrow ball-approach distribution.

- title: CompliantWBC: Whole-Body Compliance for Heavy Humanoids via Force Latent Estimation and Residual Impedance Targets
  authors: Tan-Dzung Do; Cuc T. Trinh; Tuan Dat Phuong; Chien Le; Thanh Ly; Vien Anh Ngo; An Thai Le
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.33310
  paper_url: https://arxiv.org/abs/2609.33310
  project_url: https://dotandung.github.io/compliantwbc/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [whole-body-compliance, residual-impedance, force-latent-estimation, heavy-humanoid, payload]
  robot_platform: heavy humanoid hardware
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns residual per-link impedance targets over a structured compliance base policy so heavy humanoids can yield or resist arbitrary-site forces.
  why_it_matters: Moves force-aware humanoid control beyond end-effector compliance to lower-body-inclusive whole-body interactions and payload tasks.

- title: Humanoid Badminton: Learning Dynamic Racket Skills from Limited Human Motion Data
  authors: Jingzhi Cui; Zhexiong Wang; Bangjie Xu; Pengyu Zhao; Youyuan Li; Zhi Su; et al.
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.31840
  paper_url: https://arxiv.org/abs/2609.31840
  project_url: https://sunlight02.github.io/humanoid-badminton/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [humanoid-sports, racket-skills, hierarchical-RL, motion-augmentation, dynamic-contact]
  robot_platform: physical humanoid badminton
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains a hierarchical racket-skill controller from sparse human badminton strokes and deploys multi-skill rallies with jump returns on hardware.
  why_it_matters: Adds time-critical projectile interception and high-speed impact control to the growing set of real humanoid athletic skills.

- title: Generate, Track, Improve: Perceptive Multi-Skill Humanoid Locomotion with RL-Fine-Tuned Motion Generators
  authors: Zachary Olkin; William D. Compton; Aaron D. Ames
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.31577
  paper_url: https://arxiv.org/abs/2609.31577
  project_url: https://zolkin1.github.io/generate-track-improve/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [perceptive-locomotion, flow-matching, RL-fine-tuning, terrain-traversal, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines a depth-conditioned flow-matching motion generator with a perceptive tracker, then improves the generator through off-policy RL fine-tuning.
  why_it_matters: Shows a practical loop for improving multi-skill humanoid locomotion generators after deployment failures on stairs, boxes, and outdoor terrain.

- title: AMBIT: Anticipatory Multimodal Body Recruitment for Bimanual Tracking on a Humanoid
  authors: Hanlong Li; Sihan Tan; Takeshi Ashizawa; Benjamin Yen; Kazuhiro Nakadai
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.33484
  paper_url: https://arxiv.org/abs/2609.33484
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [bimanual-tracking, body-recruitment, CVAE, whole-body-IK, Unitree-G1]
  robot_platform: Unitree R1 / Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Samples diverse pelvis and waist recruitment strategies before arm saturation, then verifies them inside a receding-horizon whole-body IK loop.
  why_it_matters: Makes underactuated humanoid arms more capable by planning when the body should join a bimanual tracking task.

- title: Passive-Dynamic-Walking-Inspired Dynamics Guidance for Energy-Efficient Humanoid Locomotion
  authors: Hyeonjin Choi; Joongheon Kim; Daekyum Kim
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.35935
  paper_url: https://arxiv.org/abs/2609.35935
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [energy-efficient-locomotion, passive-dynamic-walking, RL-curriculum, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Temporarily shapes RL training with passive-dynamic-walking-inspired tilted-gravity guidance, then removes the guidance for nominal humanoid walking.
  why_it_matters: Provides a simple curriculum for lowering mechanical cost of transport on G1 without hard-coding reference trajectories or gait phases.

- title: Continue, Abort, or Fall: Viability-Aware Policy Selection (VAPS) for Safe Humanoid Acrobatics
  authors: Siwei Ju; Lu Liu; Jan Peters; Oleg Arenz
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.01397
  paper_url: https://arxiv.org/abs/2610.01397
  project_url: https://vaps-r-al.github.io/
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [safe-acrobatics, viability-prediction, policy-selection, abort-policy, Unitree-G1]
  robot_platform: Unitree G1 / LimX Oli
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Routes between nominal tracking, abort, and protective fall policies using learned short-horizon viability predictors during risky acrobatic motions.
  why_it_matters: Gives dynamic humanoid skills a damage-reducing fallback hierarchy instead of assuming the tracker can always recover.

- title: Reactive Humanoid Multi-Contact Using Learned Stability Models
  authors: Stephen McCrory; Beomyeong Park; Nicholas Kitchel; Nehar Poddar; Robert Griffin
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.00823
  paper_url: https://arxiv.org/abs/2610.00823
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: WBC
  task_tags: [multi-contact-recovery, hand-bracing, learned-stability-model, push-recovery, humanoid]
  robot_platform: humanoid hardware
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Scores reachable hand-contact regions with a learned post-impact CoP model so the humanoid can brace itself during standing and walking pushes.
  why_it_matters: Converts nearby walls and supports into reactive stability resources for humanoid recovery instead of treating them as collision hazards.

- title: ECHO-G: Embodied Co-speech Humanoid mOtion Generation
  authors: Yizhao Li; Pusen Gao; Ming Wang; Shaojie Shen; Shuo Yang; Hao Xu
  year: 2026
  venue: arXiv 2026.09
  arxiv_id: 2609.39575
  paper_url: https://arxiv.org/abs/2609.39575
  project_url: ""
  code_url: ""
  dataset_url: audio-text-robot co-speech dataset announced in paper
  category: Motion-Imitation
  task_tags: [co-speech-motion, humanoid-motion-generation, audio-text-conditioning, rectified-flow, robot-space-generation]
  robot_platform: physical humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Generates robot-space full-body co-speech motion from aligned audio and timed transcripts with a speech-grounded diffusion transformer.
  why_it_matters: Avoids a human-motion-then-retarget pipeline for social humanoid gestures by learning directly in the robot action space.

- title: KungfuAthleteBot: learning high-dynamic humanoid motion from video with unified robust recovery
  authors: Zhongxiang Lei; Lulu Cao; Xuyang Wang; Tianyi Qian; Jinyan Liu; Xuesong Li
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.03388
  paper_url: https://arxiv.org/abs/2610.03388
  project_url: ""
  code_url: ""
  dataset_url: KungfuAthlete dataset announced in paper
  category: Motion-Imitation
  task_tags: [video-to-humanoid, athletic-motion, robust-recovery, policy-in-the-loop, Unitree-G1]
  robot_platform: Unitree G1 / humanoid athletic motion
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Converts high-dynamic martial-arts video into humanoid-executable references with physics-guided correction, robust recovery learning, and rollout-based self-improvement.
  why_it_matters: Targets the failure modes that make athletic video imitation brittle: inconsistent trajectories, missing force information, and poor recovery after failed landings.

- title: Continual Humanoid Motion Learning
  authors: Zhewen He; Hao Huang; Geeta Chandra Raju Bethala; Chong Yu; Tao Chen; Anthony Tzes; Yi Fang
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.04231
  paper_url: https://arxiv.org/abs/2610.04231
  project_url: ""
  code_url: https://anonymous.4open.science/r/continual-humanoid-learning-35D3
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [continual-learning, progressive-neural-networks, LoRA, motion-similarity, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Uses similarity-guided LoRA progressive networks to add humanoid motion skills sequentially while preventing catastrophic forgetting.
  why_it_matters: Makes a motion tracker extensible after deployment instead of forcing full offline retraining whenever a new skill category is added.

- title: BRACE: Adapting Whole-Body References for Force and Terrain Aware Humanoid Motion Tracking
  authors: Sudarshan Harithas; Chen Yu; Juan Borbon; Shubhankar Mondal; Winston Zha; Srinath Sridhar; Dingqi Zhang; Jiuguang Wang
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.07052
  paper_url: https://arxiv.org/abs/2610.07052
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [reference-adaptation, force-aware-tracking, terrain-aware-tracking, whole-body-motion]
  robot_platform: humanoid motion tracking
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adapts whole-body reference motions online so humanoid trackers account for terrain changes and external forces rather than blindly following nominal clips.
  why_it_matters: Improves the interface between motion-generation pipelines and real-world humanoid execution under contact and terrain disturbances.

- title: MimicX: Policy-in-the-Loop Supervision Refinement for Video-Driven Humanoid Motion Tracking
  authors: Shuaijun Liu; Chenglong Zhang; Xuhao Liu; Feiyang You; Yifan Liao; Shuyang Hao; Chaozhe Zhang; Chengyu Wu; Zhen Sun; Ningxin Su
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.09055
  paper_url: https://arxiv.org/abs/2610.09055
  project_url: https://nebulis-lab.com/MimicX/
  code_url: https://github.com/NEBULIS-Lab/MimicX
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [video-driven-tracking, policy-in-the-loop, supervision-refinement, rollout-verification]
  robot_platform: humanoid video-motion tracking
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Uses rollout failures to refine video-derived humanoid tracking objectives and reset curricula, selecting improvements through execution-priority guards.
  why_it_matters: Treats failed physics execution as supervision for repairing video-to-humanoid motion pipelines instead of discarding hard clips.

- title: HuMBLE: Human Motion-Driven Behavior Learning for Embodied Locomotion
  authors: Mike Zhang; Dongho Kang; Kevin Bergamin; Nicola Burger; Robin Deits; Jonathan Foster; Bilal Hammoud; Katie Hughes; Francesco Iacobelli; Twan Koolen; M. Eva Mungai; Zach Nobles; Shane Rozen-Levy; Jean Pierre Sleiman; Fangzhou Yu; Yunbo Zhang; Alfred Rizzi; Jessica Hodgins; Scott Kuindersma; Yeuhi Abe; Sylvain Bertrand; Farbod Farshidian
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.10489
  paper_url: https://arxiv.org/abs/2610.10489
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [human-motion-priors, locomotion, biomimetic-control, teacher-student-distillation]
  robot_platform: humanoid locomotion
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills human-motion-conditioned locomotion into a steerable prior, then fine-tunes it for broader command coverage and robustness.
  why_it_matters: Balances natural humanlike gait with command tracking, addressing the common tradeoff between biomimetic motion and deployable locomotion robustness.

- title: DAMP: Humanoid Locomotion via Denoised Belief Learning and Adversarial Motion Priors
  authors: Puying Shen; Wenhao Cui; Huaxing Huang; Bangyu Qin; Shengtao Li; Ziyang Dong; Guoteng Zhang
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.11505
  paper_url: https://arxiv.org/abs/2610.11505
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [humanoid-locomotion, denoised-belief-learning, adversarial-motion-prior, sim2real]
  robot_platform: humanoid locomotion
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns robust humanoid locomotion without exteroceptive perception by denoising recurrent belief states and shaping behavior with adversarial motion priors.
  why_it_matters: Adds another proprioceptive-only route for naturalistic terrain traversal when depth or map inputs are unavailable or unreliable.

---

## Notes on Verification

## Weekly additions — 2026-10-23

- title: BeJEPA: A Goal-Conditioned Humanoid Behavior World Model via Unsupervised RL
  authors: Liyun Yan et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.23127
  paper_url: https://arxiv.org/abs/2610.23127
  project_url: https://ylyem9x.github.io/BeJEPA-project
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [world-model, unsupervised-RL, global-pose, recovery, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns a JEPA behavior world model that couples global body pose, goal attainment, and motion-prior control.
  why_it_matters: Addresses world-frame recovery and heading goals that root-frame tracking policies commonly lose after disturbance.

- title: SWAP: Test-Time Steerable Humanoid Whole-Body Collision Avoidance
  authors: Zeji Yi et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.25711
  paper_url: https://arxiv.org/abs/2610.25711
  project_url: https://iscoyizj.github.io/SWAP-steerable-humanoid-oa-website/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [collision-avoidance, diffusion, perception, test-time-steering, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses a perceptive diffusion proposal policy plus an RL tracker for collision-aware, steerable whole-body motion.
  why_it_matters: Separates multimodal obstacle-avoidance planning from stabilizing low-level control and validates on G1.

- title: OmniInteract: Towards Unified Whole-Body Interaction Control for Dual Humanoids
  authors: Yinghao Li et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.26043
  paper_url: https://arxiv.org/abs/2610.26043
  project_url: https://calvinyhli.github.io/omniinteract.github.io/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [dual-humanoid, contact, retargeting, flow-policy, real-robot]
  robot_platform: humanoid robots
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines surface-contact-aware dual-human retargeting with a residual flow policy for scalable paired-humanoid skills.
  why_it_matters: Directly targets coordinated physical interaction and contact recovery between two humanoids.

- title: SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model
  authors: Qiayuan Liao et al.
  year: 2026
  venue: CoRL 2026
  arxiv_id: 2610.28480
  paper_url: https://arxiv.org/abs/2610.28480
  project_url: https://supermimic.github.io/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [differentiable-world-model, motion-tracking, G1, sim-to-real]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains a general humanoid motion tracker through a differentiable world model and transfers it zero-shot to G1.
  why_it_matters: Reports large compute-efficiency gains for whole-body tracking while retaining hardware transfer.

- title: Watch Your Step: Anticipated Perception for Humanoid Locomotion
  authors: Matthias Heyrman et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.29612
  paper_url: https://arxiv.org/abs/2610.29612
  project_url: https://leggedrobotics.github.io/watch-your-step
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [perceptive-locomotion, footholds, terrain, G1, sim-to-real]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Predicts future footholds and supplies terrain patches around them rather than a dense elevation map to the policy.
  why_it_matters: Provides a lightweight perception interface that improves terrain generalization and transfers zero-shot to G1.

- title: HuMiT: Low-Latency Whole-Body Humanoid Teleoperation via Compact Reference Tracking
  authors: Xiaohu Zhang et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.29903
  paper_url: https://arxiv.org/abs/2610.29903
  project_url: https://xiaohu-art.github.io/Track/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [teleoperation, compact-reference, motion-tracking, low-latency]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Replaces dense, future-conditioned tracking targets with compact references for real-time whole-body teleoperation.
  why_it_matters: Reduces upstream retargeting burden while preserving a controllable motion-tracking interface.

- title: Test-Time Motion Steering for Perceptive Humanoid Fall Recovery
  authors: Yifan Xu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.30061
  paper_url: https://arxiv.org/abs/2610.30061
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [fall-recovery, test-time-steering, perception, motion-prior]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Steers a perceptive recovery motion prior at inference time toward scene- and task-specific stand-up trajectories.
  why_it_matters: Treats recovery as a controllable multi-solution behavior instead of a single fixed stabilization routine.

- title: Robot Motion Transition with Human Motion Prior
  authors: Taehyun Byun et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.30817
  paper_url: https://arxiv.org/abs/2610.30817
  project_url: https://childtoy.github.io/STAMP-project
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [motion-transition, retargeting, motion-prior, G1, K1]
  robot_platform: Unitree G1 and ROBOTIS K1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Aligns motion boundaries in human space, generates an inbetweening transition, and retargets it to robot trackers.
  why_it_matters: Enables long-horizon composition of independently obtained humanoid motions on hardware.

- title: Humanoid Mobility via Attention-based Contacts
  authors: Junzhe He et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.31608
  paper_url: https://arxiv.org/abs/2610.31608
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [locomotion, contacts, attention, RL, motion-prior]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses a self-supervised attention contact planner and contact-conditioned tracker to combine motion priors with adaptive locomotion.
  why_it_matters: Makes contact a learned bridge between onboard perception and coordinated whole-body control.

## Weekly additions — 2026-10-30

- title: ViT-H: Generative Video-To-Humanoid Control with Motion Tracking Feedback
  authors: Zimo He et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.32966
  paper_url: https://arxiv.org/abs/2610.32966
  project_url: https://awfuact.github.io/vit-h/
  code_url: https://github.com/mileret/ViT-H-release
  dataset_url: null
  category: Motion-Imitation
  task_tags: [video-to-humanoid, diffusion, motion-tracking-feedback, DPO, G1, teleoperation]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🧩 Partial Code
  one_line: Generates executable humanoid motion directly from monocular video and post-trains the generator from downstream tracker feedback.
  why_it_matters: Couples reference-motion generation to physical executability and reports sub-400 ms video teleoperation on G1.

- title: FORGE: Feasible Online Reduced-Order Reference Generation and Whole-Body Execution for Agile Humanoid Locomotion
  authors: Adrian B. Ghansah et al.
  year: 2026
  venue: Humanoids 2026
  arxiv_id: 2610.37974
  paper_url: https://arxiv.org/abs/2610.37974
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [locomotion, reduced-order-model, reference-generation, whole-body-tracking, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains a reduced-order reference generator and a full-order tracker to produce agile command-conditioned G1 locomotion.
  why_it_matters: Uses a feasible low-dimensional reference interface to obtain one controller spanning walking, hopping, and continuous command transitions.

- title: Whole-Body Humanoid Control via Stochastic Motion Tokenization
  authors: Michael Drolet et al.
  year: 2026
  venue: Humanoids 2026
  arxiv_id: 2610.36452
  paper_url: https://arxiv.org/abs/2610.36452
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [motion-tokenization, discrete-motion, tracking, text-conditioned, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns stochastic discrete motion tokens that condition a whole-body tracker from behavior labels or text commands.
  why_it_matters: Presents a compact high-level interface for long, compositional real-robot motion execution.

- title: HumanoidNDM: Closing the Training-Deployment Gap of Motion Tracking via Humanoid Neural Dynamics Model
  authors: Chao Chen et al.
  year: 2026
  venue: CoRL 2026
  arxiv_id: 2610.34126
  paper_url: https://arxiv.org/abs/2610.34126
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [online-finetuning, neural-dynamics, sim-to-real, motion-tracking, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Fine-tunes a humanoid tracker using gradients through a real-world-trained proprioceptive neural dynamics model.
  why_it_matters: Targets the deployment gap with MoCap-free online adaptation to real disturbances.

- title: SONIC-K1: Porting a Universal Humanoid Motion Tracker to a Small Humanoid on a Single GPU
  authors: Kyrylo Kolesnichenko; Jong-Hoon Kim
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.39327
  paper_url: https://arxiv.org/abs/2610.39327
  project_url: https://kyry.me/sonic-k1
  code_url: https://github.com/Kyk0/sonic-k1
  dataset_url: null
  category: Motion-Imitation
  task_tags: [motion-tracking, SONIC, small-humanoid, open-weights, K1]
  robot_platform: Booster K1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Ports a universal whole-body tracker to Booster K1 with open policy weights, training and evaluation tools.
  why_it_matters: Makes a modern humanoid tracker reproducible on a smaller platform and a modest single-GPU budget.

- title: METATRON: A Promptable Whole-Body Execution Layer for Humanoids
  authors: Chen Tessler et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.38027
  paper_url: https://arxiv.org/abs/2610.38027
  project_url: https://research.nvidia.com/labs/par/projects/metatron/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [promptable-control, generative-policy, skill-layer, whole-body, humanoid]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Combines a generative base policy with programmable partial-body prompts for reusable whole-body execution.
  why_it_matters: Offers a practical prompt interface between task-level programs and balanced humanoid behavior.

- title: GRAFT: Geometry-Aware Residual Adaptation for Foundation Trackers
  authors: Liang Li et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.36507
  paper_url: https://arxiv.org/abs/2610.36507
  project_url: https://graft-humanoid.github.io/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [terrain-adaptation, foundation-tracker, residual-control, depth, G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adds a lightweight terrain-conditioned residual adapter to frozen whole-body foundation trackers.
  why_it_matters: Retains an existing motion interface while adapting execution over stairs, gaps, and platforms from onboard depth.

GitHub repos verified to exist (HTTP 200) at time of writing:
ASAP, human2humanoid (H2O+OmniH2O), PHC, PULSE, ProtoMotions, TWIST, GMR, PBHC (KungfuBot), metamotivo (FB-CPR/Meta Motivo), MoCapAct, DeepMimic, MimicKit, TWIST2, GMT, gentle-humanoid, expressive-humanoid (ExBody), NVlabs/HOVER, NVlabs/CALM, NVlabs/GR00T-WholeBodyControl (SONIC), wyhuai/SkillMimic, wyhuai/SkillMimic-V2, ZhengyiLuo/UHC, Tencent-RoboticsX/NCP, heyuanYao-PKU/MoConVQ, MarkFzp/humanplus, BeingBeyond/Jaeger, LeCAR-Lab/BFM-Zero, LeCAR-Lab/FALCON, Evm7/I-CTRL, GalaxyGeneralRobotics/OpenTrack (Any2Track), HybridRobotics/whole_body_tracking (BeyondMimic), yinkangning0124/Humanoid-UniTracker, BAAI-Humanoid/MOSAIC, LeCAR-Lab/HumanoidVerse, visualmimic/VisualMimic, OpenDriveLab/WholebodyVLA, zixuan417/humanoid-general-motion-tracking (GMT), garrettkatz/poppy-muffin, andireposit/Stand-Up-Motion-on-Compliant-Surface-for-Humanoid, meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids.

ExBody2, ResMimic, OmniRetarget, HugWBC, MaskedMimic (NVIDIA), and several 2026 arXiv papers (CLOT, MOSAIC, Robust-Generalized-Tracking, Iterative-Closed-Loop, Perceptive-Parkour, Deep-Parkour, PhysiFlow) currently have project pages or paper-only releases. MaskedMimic's official code now ships inside NVlabs/ProtoMotions.

- title: STEP: Spatiotemporal Training with Explicit Prediction for Perceptive Humanoid Locomotion
  authors: Youhao Lyu et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.08097
  paper_url: https://arxiv.org/abs/2611.08097
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Perceptive-Locomotion
  task_tags: [depth, proprioception, predictive-representation, terrain, Noetix-E1]
  robot_platform: Noetix E1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Learns a compact depth-proprioceptive control state with masked cross-modal and action-conditioned predictive objectives.
  why_it_matters: Demonstrates 98/100 onboard-sensing hardware successes across stairs, gaps, platforms, and stepping stones.

- title: Terrain-Indexed Motion Priors and Geometric Support for Extreme Humanoid Parkour
  authors: Chenghao Sun et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.08056
  paper_url: https://arxiv.org/abs/2611.08056
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [parkour, terrain-indexed-motion-prior, contact-adaptation, depth, Noetix-E1]
  robot_platform: Noetix E1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Progressively imitates human traversal, then relaxes its motion prior to adapt hand-knee contacts to terrain geometry.
  why_it_matters: Separates demonstration-driven skill acquisition from robot-specific support adaptation for demanding perceptive parkour.

- title: Playing Soccer Like Humans Do: Learning Versatile and Agile Humanoid Soccer via Latent Motion Priors
  authors: Haoyu Shao et al.
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.06564
  paper_url: https://arxiv.org/abs/2611.06564
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [soccer, latent-motion-prior, hierarchical-RL, agility, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills a human soccer motion prior into a unified skill-conditioned policy for dribbling, trapping, and kicking.
  why_it_matters: Shows a single real G1 policy switching fluidly among impact-rich soccer skills while retaining human-like movement.

- title: DiffWBC: Unlocking Steerable General Humanoid Motion Tracking via One-Step Diffusion Whole-Body Control
  authors: Yifei Huang et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.41354
  paper_url: https://arxiv.org/abs/2610.41354
  project_url: https://diffwbc.github.io/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [diffusion, motion-tracking, test-time-steering, failure-discovery, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses a one-step diffusion controller for general tracking, gradient-based online steering, and simulation-free failure discovery.
  why_it_matters: A practical generative tracker that steers around constraints and detects likely physical failures before hardware trials.

- title: ROOF: Learning Humanoid Fall Recovery under Overhead Constraints
  authors: Yidan Lu et al.
  year: 2026
  venue: arXiv 2026.10
  arxiv_id: 2610.42097
  paper_url: https://arxiv.org/abs/2610.42097
  project_url: https://lu-yidan.github.io/ROOF/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [fall-recovery, obstacle-clearance, motion-prior, contact, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns to create overhead clearance and establish support before standing from obstructed fallen poses.
  why_it_matters: Extends fall recovery to cluttered, under-furniture settings demonstrated across seven real G1 obstacle scenes.

## Weekly additions — 2026-11-13

- title: BlinkMimic: Training a Humanoid Motion Tracker in Minutes on a Single GPU
  authors: Fuyi Chen
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.16422
  paper_url: https://arxiv.org/abs/2611.16422
  project_url: ""
  code_url: https://github.com/fuyichen0725/blinkmimic
  dataset_url: null
  category: Motion-Imitation
  task_tags: [motion-tracking, differentiable-world-model, fast-training, Unitree-G1, LAFAN1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⭐ Code
  one_line: Speeds single-GPU humanoid motion-tracker training with scheduled steps, failure-directed resets, and captured GPU iterations.
  why_it_matters: Official source and scripts substantiate a reproducible recipe that trains a 40-clip G1 tracker in minutes.

- title: PERA: Plug-in Experts for Robotic Actions in Continual Whole-Body Control
  authors: Shangchao Hu; Yadan Sun; Xibo Yu; Wei Huang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.16188
  paper_url: https://arxiv.org/abs/2611.16188
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [continual-learning, mixture-of-experts, motion-imitation, Unitree-G1, skill-composition]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adds small routed experts to a frozen mixture-of-experts tracker to learn new whole-body skills without erasing base motions.
  why_it_matters: Offers a parameter-efficient continual-learning path for extending pretrained humanoid motion libraries.

- title: ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking
  authors: ZhuoChang Cai; Zihao Yan; Jinxuan Zhu; Yanjie Li; Hao Xiong
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.14985
  paper_url: https://arxiv.org/abs/2611.14985
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [compliant-tracking, physical-human-robot-interaction, reference-adaptation, simulation-to-real]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adapts a tracker reference from observation history so existing humanoid policies can yield safely to physical guidance without force sensors.
  why_it_matters: Makes compliance a reusable interface-level capability across pretrained trackers instead of a tracker-specific retraining objective.

## Weekly additions — 2026-11-20

- title: MixReact: Physics-Based Reactive Humanoid Control from Multimodal Cues via a Discrete-Continuous Mixture of Transformers
  authors: Bin Li; Xing Zhu; Jingya Wang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.26218
  paper_url: https://arxiv.org/abs/2611.26218
  project_url: https://binlee26.github.io/MixReact_Page/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [reactive-control, text-audio-video, physics-based, transformer]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Combines discrete-continuous state prediction with history-aware action control for reactive humanoid behavior from text, audio, and video.
  why_it_matters: Targets physically executable multimodal reactions rather than a kinematic-only generation pipeline.

- title: SemPhys: Semantic-Physical Co-Learning for Humanoid Motion Generation via Differentiable World Models
  authors: Zejian Kang; Yeqiang Wang; Zekai Chen; Boyang Shen; Mingyu Ma; Bingqian Wu; Fan Zhou; Jianjie Zhang; Chentao Shen; Wentao Yang; Rui Qian; Xiangru Huang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.24074
  paper_url: https://arxiv.org/abs/2611.24074
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [language-conditioned-motion, differentiable-world-model, semantic-alignment]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains language-conditioned humanoid motion generation from semantic feedback on physically executed simulated trajectories.
  why_it_matters: Evaluates instruction fidelity after tracking dynamics, where semantically meaningful deviations actually occur.

- title: ReLoco: Unified Humanoid Locomotion and Fall Recovery via Behavior-Conditioned Motion Priors
  authors: Lequn Fu; Yufeng Hu; Yijun Zhong; Jie Zhang; Xiao Li; Lingxiang Ji; Zhiyuan Xu; Jian Tang; Shiqi Li
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.23916
  paper_url: https://arxiv.org/abs/2611.23916
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [locomotion, fall-recovery, motion-prior, humanoid]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Conditions adversarial motion priors on behavior to combine commanded locomotion and recovery from ground contact in one policy.
  why_it_matters: Avoids a brittle handoff between upright locomotion and recovery controllers.

- title: Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration
  authors: Ting-Hsuan Chen; Siheng Zhao; Han Jiang; Qi Pan; Louison Lu; Jiaheng Luo; Henghui Bao; Yiyu Chen; Quan Nguyen; Yue Wang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.22275
  paper_url: https://arxiv.org/abs/2611.22275
  project_url: https://heaveho-humanoid.github.io/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [multi-humanoid, collaboration, decentralized-control, loco-manipulation]
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Adapts a humanoid foundation tracker for decentralized physically coupled team loco-manipulation with speech-based coordination.
  why_it_matters: Demonstrates coordination from local observations across teams of up to ten humanoids.

- title: ALERT: Extending Humanoid Motion Trackers with a General and Lightweight Human Avoidance Pipeline
  authors: Zhaoyang Li; Chiyu Zhang; Chengxin Xu; Peng Yang; Zhonghao Guo; Wanting Li; Ziyu Chen
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.22258
  paper_url: https://arxiv.org/abs/2611.22258
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [human-avoidance, motion-tracking, safety, humanoid]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adds a lightweight human-aware avoidance layer to whole-body motion trackers without retraining the base tracker.
  why_it_matters: Makes social-space avoidance a modular extension for reusable tracking policies.

- title: Driving the Style: Velocity-Conditioned Whole-Body Control from Motion Demonstrations
  authors: Murad Dawood; Oezge Drama Berkenkamp; Antonio Gonzales Marin; Nutan Chen
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.20888
  paper_url: https://arxiv.org/abs/2611.20888
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [style-control, velocity-command, motion-demonstration, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Encodes demonstrated whole-body style in a velocity-commanded policy without requiring a reference trajectory at runtime.
  why_it_matters: Reports robust real-G1 style control where reference-conditioned tracking policies fail on held-out slow walking.

- title: QTOP: Scaling Humanoid Motion Tracking with Quantile Critics
  authors: Markus Peschl; Dana Kianfar; Daniel Dijkman
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.20791
  paper_url: https://arxiv.org/abs/2611.20791
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [motion-tracking, distributional-rl, quantile-critic, scaling]
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses a distributional advantage estimate conditioned on state-reference pairs to improve large-scale humanoid tracker training.
  why_it_matters: Studies scaling laws for tracker compute and reports real-world tracking gains.

- title: XMimic and XSoma: Learning Humanoid Motion Tracking and Locomotion in Under a Minute
  authors: Nico Bohlinger; Jan Peters
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.20452
  paper_url: https://arxiv.org/abs/2611.20452
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [fast-training, motion-tracking, rough-terrain, world-model]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Uses analytic gradients through a learned robot world model to train tracking and terrain locomotion policies in under a minute.
  why_it_matters: Pushes the fast-training line from a single tracker to both imitation and rough-terrain locomotion.

- title: MoViC: Real-Time Humanoid Whole-Body Control from Monocular Video Streams
  authors: Yimin Han; Jiahui Zhang; Wanyue Li; Zeren Luo; Yeke Chen; Liu Zhao; Peizhuo Li; Xiaoyu Ji; Shihao Dong; Xuechao Chen; Zhangguo Yu; Annan Tang; Peng Lu
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.19998
  paper_url: https://arxiv.org/abs/2611.19998
  project_url: https://movicproject.github.io/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [monocular-video, real-time, teleoperation, behavior-foundation-model]
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Couples monocular reconstruction, retargeting, and a behavior model for asynchronous device-free humanoid teleoperation.
  why_it_matters: Demonstrates dynamic bimanual and single-arm tasks from live RGB without wearable tracking.

- title: ImpedanceMimic: Learned Impedance as Action Space for Force-Accurate Motion Imitation
  authors: Matthias Jammot; Pembe Gizem Özdil
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.19153
  paper_url: https://arxiv.org/abs/2611.19153
  project_url: https://impedancemimic.github.io/ImpedanceMimic/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [impedance-control, force-accurate, motion-imitation, physics]
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns impedance parameters as the action space to reproduce contact forces as well as demonstrated motion.
  why_it_matters: Treats force fidelity as a first-class motion-imitation target instead of relying on fixed-gain PD tracking.

- title: Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints
  authors: Sol Choi; Mingon Kim; Seokin Seo; Jongeun Choi; Donghyeon Kim; Yisoo Lee
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.18003
  paper_url: https://arxiv.org/abs/2611.18003
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [locomotion, cross-robot-transfer, virtual-joints, Unitree-G1]
  robot_platform: Unitree G1 and two other humanoids
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Standardizes policy actions and observations in a body-aligned virtual-joint space before mapping to robot-native joints.
  why_it_matters: Enables one locomotion recipe across distinct humanoid joint layouts and reduces real-G1 heading drift.

## Weekly additions — 2026-11-27

- title: Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain
  authors: Yinglei Zhu; Qin Li; Honghao Pan; Bozhao Wang; Binghui Xu; Jie Lu; Wentao Song; Xiyu Wang; Xinyu Zhu; Wei Liu; Xinjun Liu; Kai Lu; Huichan Zhao
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.34569
  paper_url: https://arxiv.org/abs/2611.34569
  project_url: https://fly-pigTH.github.io/wave_rider/
  code_url: ""
  dataset_url: null
  category: Perceptive-Locomotion
  task_tags: [sim-to-real, elastic-terrain, balance, jumping, deformable-contact]
  robot_platform: MagicBot Z1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Trains proprioceptive humanoid policies with an elastic-membrane terrain model for zero-shot balance and jumping on deformable surfaces.
  why_it_matters: Isolates spatially coupled compliant terrain dynamics, a difficult sim-to-real setting, with real trampoline deployment.

- title: DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking
  authors: Chaoyue Xing; Linyi Huang; Yiting He; Yixuan Yin; Siqi Hou; Yi Zhang; Liyuan Pan; Miaomiao Liu; Daqi Liu
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.32944
  paper_url: https://arxiv.org/abs/2611.32944
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [world-model, differentiable-dynamics, motion-tracking, contact-wrench, humanoid]
  robot_platform: AgiBot A3
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Predicts contact wrenches and residual forces inside closed-form forward dynamics for differentiable humanoid motion tracking.
  why_it_matters: Improves terrain and motion-tracking accuracy over SuperMimic while demonstrating recovery, cartwheel, and vault skills on A3.

- title: BARE: Body-Aware Reflexive Evasion for Humanoid Robots
  authors: Zihao Li; Tong Chen; Hua Song; Zitong Ding; Zihao Xu; Ce Hao; Weibang Bai
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.32642
  paper_url: https://arxiv.org/abs/2611.32642
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [reflexive-evasion, collision-avoidance, human-motion-prior, whole-body-stability]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Selects and time-warps retargeted evasive motions using link-level risk, then stabilizes localized whole-body avoidance responses.
  why_it_matters: Treats evasive behavior as a fast local whole-body-control problem rather than requiring a full base reposition.

- title: Trust What Repeats: Capped World-Model Policy Gradients for Humanoid Motion Tracking
  authors: Xuzhe Dang; Stefan Edelkamp
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.27648
  paper_url: https://arxiv.org/abs/2611.27648
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [world-model, policy-gradients, motion-tracking, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Caps unreliable high-norm imagined gradients and prioritizes verified world-model rollout starts for fast motion-tracker training.
  why_it_matters: Quantifies where differentiable-world-model gradients stop agreeing with the simulator and turns that diagnosis into a robust training rule.

- title: S-BFM: A Behavioral Foundation Model for Humanoid Control from Sparse Spatiotemporal Goals
  authors: Kun Yang; Xuanyu Chen; Jing Tan; Yanjing Liu; Yubo Zhao; Renjing Xu; Addison Lin Wang
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.27552
  paper_url: https://arxiv.org/abs/2611.27552
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [behavior-foundation-model, sparse-goals, spatiotemporal-control, humanoid]
  robot_platform: Unitree G1 and AgiBot A3
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Generates natural whole-body transitions from target posture, world pose, and arrival time without a dense reference trajectory.
  why_it_matters: Gives a foundation controller a more autonomous sparse-goal interface and reports A3 hardware deployment.

- title: RedirectMimic: Local Motion Content Redaction for Humanoid Whole-Body Control
  authors: Zepeng Wang; Xiaochuan Shi
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.14049
  paper_url: https://arxiv.org/abs/2611.14049
  project_url: https://xiaopeng-whu.github.io/RedirectMimic/
  code_url: ""
  dataset_url: null
  category: Motion-Imitation
  task_tags: [motion-editing, constraint-aware-control, whole-body-control, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Trains against locally edited targets while retaining the original reference interface to replace prohibited motions without disrupting the rest.
  why_it_matters: Provides a direct mechanism for safety or application-specific local constraints in reusable whole-body motion interfaces.

- title: STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards
  authors: Nico Bohlinger; Jan Peters
  year: 2026
  venue: arXiv 2026.11
  arxiv_id: 2611.08857
  paper_url: https://arxiv.org/abs/2611.08857
  project_url: ""
  code_url: ""
  dataset_url: null
  category: Perceptive-Locomotion
  task_tags: [onboard-imu, reinforcement-learning, locomotion, Unitree-G1, Booster-T1]
  robot_platform: Unitree G1 and Booster T1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Replaces unobservable base-velocity rewards with commanded acceleration tracking to learn humanoid walking from onboard IMU signals.
  why_it_matters: Targets a practical reward interface for rapid locomotion learning without external motion capture.

## Weekly additions — 2026-12-04

- title: MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions
  authors: Yuwei Gui; Shuai Yuan; Siyuan Meng; Wenhao Cui; Ruibing Hou; Bingpeng Ma; Shiguang Shan
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.05191
  paper_url: https://arxiv.org/abs/2612.05191
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [motion-generation, motion-tracking, online-execution, text-to-motion, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Coordinates streaming text- or music-conditioned motion generation with continuous whole-body tracking across segment and command boundaries.
  why_it_matters: Demonstrates uninterrupted minute-scale tracking and responsive command switches on a physical Unitree G1.

- title: Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers
  authors: Yifei Huang; Yazhao Yang; Zhihui Cai; Xiaolong Wu; Weijia Li; Tianle Shi; Ji Jin; Zihao Liu; Jianzhuang Zhao; Songlin Dong; Xinyuan Chang; Yihong Gong; Dian Shen; Zhiheng Ma
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.05294
  paper_url: https://arxiv.org/abs/2612.05294
  project_url: https://zero-tracker.github.io/
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [cross-embodiment, motion-tracking, jacobian-transformer, impedance-control, humanoid]
  robot_platform: 33 simulated commercial humanoids
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Uses Jacobian-structured motion--wrench dual-space attention to track motions zero-shot across unseen humanoid embodiments.
  why_it_matters: Reports cross-platform tracking across 33 commercial humanoids without target-robot rollouts or per-robot PD tuning.

- title: Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control
  authors: Han Yu; Yubiao Ma
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.05318
  paper_url: https://arxiv.org/abs/2612.05318
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [differentiable-world-model, motion-tracking, first-order-gradients, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Stabilizes differentiable world-model training with capped long-horizon gradients, derivative-aligned critics, and error-aware rollouts.
  why_it_matters: Targets contact-induced gradient failure modes that limit agile whole-body tracking in learned differentiable simulators.

- title: Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors
  authors: Gangyang Li; Weitao Zhang; Hongwu Wang; Hongzhe Shi; Chenhao Yu; Zhongyuan Wang; Shaqi Luo
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.05666
  paper_url: https://arxiv.org/abs/2612.05666
  project_url: https://github.com/BAAI-AETHER/Thor2
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [force-aware-control, motion-force-priors, whole-body-control, sim-to-real, Unitree-G1]
  robot_platform: Unitree G1
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: 🌐 Project Page
  one_line: Learns force-aware whole-body control from aligned VR motion and hand-force demonstrations without force sensors at deployment.
  why_it_matters: Transfers loaded contact-rich tasks from simulation to a G1 and improves a downstream cart-pushing/pulling controller.

## Weekly additions — 2026-12-11

- title: CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids
  authors: Gaoxiang Zhao; Geng Chen; Lingjie Liu
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.17317
  paper_url: https://arxiv.org/abs/2612.17317
  project_url: https://canonmimic.github.io/
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [zero-shot, cross-embodiment, motion-tracking, differentiable-world-model, humanoid]
  robot_platform: 16 unseen simulated humanoids
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ⏳ Code Coming Soon
  one_line: Canonicalizes observations, actions, and body descriptions so a morphology-conditioned tracker can transfer to unseen humanoids.
  why_it_matters: Separates interface conventions from dynamics and reports 94.4% zero-shot tracking success across 16 held-out humanoids; code and policy are announced as coming soon.

- title: BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion
  authors: Yiwen Wang; Sicen Li; Xikun Liu; Ruiqi Yu; Linqiang Zheng; Chao Li; Jun Wu; Qiuguo Zhu
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.16671
  paper_url: https://arxiv.org/abs/2612.16671
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [humanoid-locomotion, LiDAR, terrain-perception, sim-to-real, height-map]
  robot_platform: full-size humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Fuses height-reference-invariant LiDAR maps and proprioception to traverse noisy, occluded terrain with one humanoid policy.
  why_it_matters: Addresses a practical perception mismatch that otherwise breaks simulated-terrain locomotion at deployment.

- title: TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback
  authors: Tianyu Xiong; Yi Lu; Qingrui Zhao; Xiao-Xiao Long; Qiu Shen; Xun Cao
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.16392
  paper_url: https://arxiv.org/abs/2612.16392
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [video-to-humanoid, motion-refinement, differentiable-world-model, closed-loop-feedback]
  robot_platform: humanoid robot
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Refines video-derived joint references by backpropagating closed-loop tracking dynamics while preserving the estimated root trajectory.
  why_it_matters: Makes monocular-video motions more executable in one low-latency refinement pass without retraining the tracker.

- title: Reflexshield: force-estimated action blending for compliant humanoid control
  authors: Cunwang Liu; Zhixiang Liu
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.16264
  paper_url: https://arxiv.org/abs/2612.16264
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [compliance, force-estimation, safety-layer, locomotion, humanoid]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Adds a learned proprioceptive force-estimation layer that blends a frozen locomotion policy with compliant joint targets.
  why_it_matters: Provides protective arm yielding and lower-body softening without fine-tuning the nominal policy.

- title: LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze
  authors: Fan Yang; David Hoeller; Mitja Alge; Dylan Vogel; Julian Nubert; Nikita Rudin; Cesar Cadena; Marco Hutter
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.15247
  paper_url: https://arxiv.org/abs/2612.15247
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [humanoid-navigation, locomotion, gaze-control, rough-terrain, depth-perception]
  robot_platform: humanoid robot
  uses_real_robot: true
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Trains locomotion, obstacle navigation, and active gaze jointly in one policy with separate stability and navigation horizons.
  why_it_matters: Demonstrates a single deployed policy traversing stairs, detouring obstacles, and reaching distant terrain goals.

- title: Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies
  authors: William Thibault; William Melek; Katja Mombaur
  year: 2026
  venue: arXiv 2026.12
  arxiv_id: 2612.13867
  paper_url: https://arxiv.org/abs/2612.13867
  project_url: ""
  code_url: ""
  dataset_url: ""
  category: Motion-Imitation
  task_tags: [skateboarding, whole-body-control, contact-rich, distillation, Unitree-G1]
  robot_platform: Unitree G1 in MuJoCo
  uses_real_robot: false
  uses_humanoid: true
  uses_simulation: true
  code_status: ❌ No Code Found
  one_line: Distills reference-free specialist trick policies into a proprioceptive generalist for chained skateboard maneuvers.
  why_it_matters: Targets long-horizon whole-body coordination with an unactuated articulated object and changing unilateral contacts.
