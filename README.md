# Awesome VLA

An index of Vision-Language-Action (VLA), world-action-model (WAM), and robot foundation model methods, with public results on common manipulation benchmarks.

> [!IMPORTANT]
> This is a literature table, not a controlled leaderboard. Scores are taken from the linked papers, project pages, model cards, or official challenge boards. Many rows are author-reported; some are baselines re-evaluated or cited by later papers. Do not compare one number across methods unless the benchmark split, robot embodiment, camera setup, action space, fine-tuning data, episode count, simulator version, and evaluation protocol match.

## Methods

Rows are sorted by the first listed release year; undated baselines are placed at the end.

| Method | Year | Category | Open form | Short description | Representative public results |
|---|---:|---|---|---|---|
| [RT-1](https://arxiv.org/abs/2212.06817) | 2022 | General VLA / robot foundation model | Paper; no open weights | Early large-scale Robotics Transformer trained on real Google Robot data. | SimplerEnv Google Robot VM/VA 67.6/57.4 (baseline report); CALVIN ABC->D 0.9 to 2.45 avg-len across later reports. |
| [PerAct](https://arxiv.org/abs/2209.05451) | 2022 | Classic baseline / RLBench | Open code | Perceiver-style 6-DoF action policy for RLBench. | RLBench 55.3 in later tables. |
| [HULC](https://arxiv.org/abs/2204.06252) | 2022 | Classic baseline / hierarchical policy | Paper/code | Hierarchical language-conditioned policy, common CALVIN baseline. | CALVIN chain-success results in many papers. |
| [RT-1-X](https://arxiv.org/abs/2310.08864) | 2023 | Cross-embodiment VLA | Paper; no open weights | RT-1 trained in the Open X-Embodiment cross-robot setting. | SimplerEnv Google Robot VM/VA 53.4/39.6 and WidowX VM 1.1 in SpatialVLA-style reports. |
| [RT-2 / RT-2-X](https://robotics-transformer2.github.io/) | 2023 | Web-scale VLA | Paper; no open weights | Transfers web-scale VLM knowledge into robot action tokens. | SimplerEnv Google Robot VM/VA 60.5/65.6 in standard 3-task reports; partial later reports can be higher. |
| [RoboFlamingo](https://arxiv.org/abs/2311.01378) | 2023 | VLM-to-policy | Code/checkpoints vary | Flamingo-style VLM adapted to robot manipulation. | LIBERO 58.0; CALVIN chain-success tables reported in later baseline studies. |
| [GR-1](https://arxiv.org/abs/2312.13139) | 2023 | Generative robot policy | Paper/project | Generative robot policy using video prediction and language conditioning. | CALVIN chain success reported in the GR-1 paper; LIBERO 90.1 in later reports. |
| [SuSIE](https://arxiv.org/abs/2310.10639) | 2023 | Image-editing policy | Open project/assets | Instruction-guided image editing model used as a high-level robot policy component. | CALVIN 2.69 to 3.69 avg-len in later reports; RLBench 21.8 in some baseline tables. |
| [UniPi](https://arxiv.org/abs/2302.03018) | 2023 | Video policy / planning | Paper/project | Video-generation policy baseline for embodied control. | CALVIN 0.92 to 1.56 avg-len depending on report. |
| [ACT](https://arxiv.org/abs/2304.13705) | 2023 | Classic baseline / action chunking | Paper/code | Action Chunking Transformer, common low-level imitation baseline. | RoboTwin2 and RoboCasa baseline rows are common; some later variants report LIBERO above 90. |
| [Diffusion Policy](https://arxiv.org/abs/2303.04137) | 2023 | Classic baseline / diffusion policy | Open code | Diffusion-based continuous control policy. | RoboCasa 54.0; RoboTwin2 Easy around 51.1 in some reports; LIBERO variants can reach 86.5. |
| [MDT](https://arxiv.org/abs/2309.10685) | 2023 | Classic baseline / diffusion transformer | Paper/code | Multimodal Diffusion Transformer baseline. | CALVIN chain-success tables; LIBERO baseline rows around 76.5 in later reports. |
| [RVT](https://arxiv.org/abs/2306.14896) | 2023 | Classic baseline / RLBench | Open code | Multi-view transformer for RLBench. | RLBench results commonly reported around 60 to 70 depending setup. |
| [Act3D](https://arxiv.org/abs/2306.17817) | 2023 | Classic baseline / 3D action policy | Paper/code | 3D action transformer for RLBench manipulation. | RLBench 65.3. |
| [RoboVLM / RoboVLMs](https://arxiv.org/abs/2311.01378) | 2023-2025 | VLM-to-policy baseline | Paper/code status varies | VLM-to-robot baselines used in CALVIN/SimplerEnv papers. | CALVIN up to 4.49 avg-len in some later reports; SimplerEnv around 43.3. |
| [Octo / Octo-Base](https://octo-models.github.io/) | 2024 | Generalist robot policy | Open code and weights | Open generalist robot policy trained on Open X-Embodiment data. | LIBERO 75.1 to 75.2; SimplerEnv WidowX VM 16.0 to 17.5 in later baseline reports. |
| [OpenVLA](https://github.com/openvla/openvla) | 2024 | General VLA | Open code and weights | Canonical 7B open autoregressive VLA with discretized continuous actions. | LIBERO 76.5 in the original paper; LIBERO-Pro 57.5 and MIKASA 11.2 in later benchmark papers. |
| [CogACT](https://github.com/microsoft/CogACT) | 2024 | Continuous-action VLA | Open code and weights | Decouples cognition from continuous action with a DiT action head. | LIBERO 93.5; CALVIN 3.25 avg-len; SimplerEnv Google Robot VM 73.1; ManiSkill2 40.0. |
| [pi0](https://github.com/Physical-Intelligence/openpi) | 2024 | Flow-matching VLA | Open code and selected checkpoints | Flow-matching VLA/action expert for general robot control. | LIBERO about 94.1 in standard reports; CALVIN 3.65 to 3.92 avg-len; LIBERO-Pro 54.6. |
| [RDT-1B](https://arxiv.org/abs/2410.07864) | 2024 | Diffusion / transformer policy | Open project reported | Diffusion Transformer policy for high-dimensional robot actions. | RoboTwin and VLABench results are often subset-specific; reported examples include RoboTwin2 Hard 20.3 and VLABench legacy composite 3.34. |
| [3D-VLA](https://arxiv.org/abs/2403.09631) | 2024 | 3D VLA | Paper | Early 3D-aware VLA direction. | CALVIN-style success tables reported; exact metrics vary. |
| [MoDE](https://arxiv.org/abs/2412.12953) | 2024 | Demonstration / correction | Paper | Demonstration-enhanced manipulation method. | LIBERO 94.0 to 94.3; CALVIN chain-success tables reported. |
| [DP3](https://arxiv.org/abs/2403.03984) | 2024 | Classic baseline / 3D diffusion policy | Open code | 3D point-cloud diffusion policy. | RoboTwin1 83.0 on the original subset; RoboTwin2 Easy values vary by task subset. |
| [RVT-2](https://arxiv.org/abs/2406.08545) | 2024 | Classic baseline / RLBench | Paper/code | Improved RVT. | RLBench 81.4 on the 18-task PerAct subset. |
| [3D Diffuser Actor](https://arxiv.org/abs/2402.10885) | 2024 | Classic baseline / 3D diffusion policy | Paper/code | 3D diffusion actor for manipulation. | RLBench 81.3; CALVIN around 3.9 avg-len in later reports. |
| [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | 2025 | Fine-tuning / efficient VLA | Open code and weights | Optimized OpenVLA fine-tuning with wrist image, proprioception, action chunks, and parallel decoding. | LIBERO 96.8 to 97.1; CALVIN up to 4.28 in later reports; LIBERO-Plus 72.9; MIKASA 28.4. |
| [pi0.5](https://www.physicalintelligence.company/research/pi05) | 2025 | General VLA / open-world transfer | OpenPI code and selected checkpoints | Open-world pi0 successor with stronger semantic transfer. | LIBERO 96.8 to 96.9 in standard reports; LIBERO-Plus 86.5; LIBERO-Pro 62.0 to 62.3; RoboMME no-memory baseline 17.9. |
| [pi0-FAST](https://github.com/Physical-Intelligence/openpi) | 2025 | Efficient VLA | OpenPI code and selected checkpoints | Faster pi-style action generation and tokenization variant. | LIBERO 85.5 to 95.8 depending on fine-tune; LIBERO-Plus 62.5; RoboCasa 63.6 in later reports. |
| [GR00T N1](https://arxiv.org/abs/2503.14734) | 2025 | Generalist robot foundation model | Open code/checkpoints, some gated assets | NVIDIA generalist robot foundation model line. | LIBERO 97.0 in standard reports; SimplerEnv Google Robot VA 51.5 and WidowX VM 49.5 in SimVLA-style reports. |
| [GR00T N1.5 / N1.6 / N1.7](https://github.com/NVIDIA/Isaac-GR00T) | 2025-2026 | Generalist robot foundation model | Open code/checkpoints, some gated assets | Later GR00T releases and conversions for LIBERO, SimplerEnv, RoboCasa, and LeRobot. | LIBERO 97.0 to 98.1 in reports; SimplerEnv Google Robot VM 67.7; RoboCasa 70.1 to 72.6; LIBERO Object single-suite 81 to 99 depending checkpoint/report. |
| [X-VLA](https://github.com/2toinf/X-VLA) | 2025 | Cross-embodiment VLA | Open code and weights | Cross-embodiment VLA using lightweight domain soft prompts. | LIBERO 98.1; CALVIN 4.43 avg-len; SimplerEnv WidowX VM 95.8; VLABench PS 51.1; RoboTwin2 Easy/Hard reported up to 72.9/72.8. |
| [UniVLA](https://github.com/baaivision/UniVLA) | 2025 | Unified action modeling | Open code and weights | Unified discrete/continuous action modeling with temporal history. | LIBERO 95.2 to 97.1; CALVIN 4.41 avg-len; SimplerEnv WidowX VM 69.8; LIBERO-Pro 56.8. |
| [SmolVLA](https://github.com/huggingface/lerobot) | 2025 | Compact VLA | Open code and weights | Compact LeRobot VLA family for efficient local training and deployment. | LIBERO 87.2 for 450M; later 2.2B/derived reports around 88.8 to 95.8 depending setup. |
| [SpatialVLA](https://arxiv.org/abs/2501.15830) | 2025 | 3D / spatial VLA | Paper/assets vary | Adds explicit spatial/3D grounding to VLA policies. | LIBERO 78.1 original; SimplerEnv Google Robot VM/VA 73.8/67.5 for fine-tuning; MIKASA 21.0. |
| [MolmoAct](https://arxiv.org/abs/2508.07917) | 2025 | Continuous-action VLA | Open weights for selected checkpoints | Molmo VLM adapted to continuous robot actions. | LIBERO 86.6 to 86.8; SimplerEnv Google Robot VM/VA 71.6/72.1. |
| [DB-CogACT / Dexbotic](https://github.com/Dexmal/dexbotic) | 2025 | Fine-tuned VLA checkpoint | Open code and weights | Dexbotic fine-tuned CogACT-family checkpoints across several simulators. | LIBERO 94.9; CALVIN 4.06 avg-len; SimplerEnv WidowX VM 69.5; ManiSkill2 58.0. |
| [DB-OFT](https://github.com/Dexmal/dexbotic) | 2025 | Fine-tuned VLA checkpoint | Open weights | Dexbotic fine-tune of OpenVLA-OFT-style policy. | CALVIN 3.54 avg-len; ManiSkill2 63.0. |
| [DB-MemVLA](https://github.com/Dexmal/dexbotic) | 2025 | Memory VLA checkpoint | Open weights | Dexbotic memory-augmented VLA checkpoint. | LIBERO 97.0 reported. |
| [RynnVLA-002](https://arxiv.org/abs/2511.17502) | 2025 | General VLA | Paper/project status varies | RynnVLA policy family with continuous and discrete action variants. | RynnVLA-002-Continuous LIBERO 97.4; discrete variant reported around 93.3. |
| [Motus](https://motus-robotics.github.io/motus) | 2025 | WAM / latent action model | Open code and model | Unified latent action world-action model that combines understanding, video generation, and action experts with optical-flow latent actions. | RoboTwin2 50+ task multi-task Clean/Randomized 88.66/87.02; real-world partial-success averages AC-One 63.22 and Agilex-Aloha-2 59.30. Not directly comparable with RoboTwin2 Protocol A rows. |
| [CoT-VLA](https://arxiv.org/abs/2503.02310) | 2025 | Reasoning / action traces | Paper | Uses chain-of-thought style supervision for VLA action generation. | LIBERO 83.9 to 98.8 depending variant/report; related ACoT-VLA row below reports stronger numbers. |
| [MemoryVLA](https://arxiv.org/abs/2508.19236) | 2025 | Memory VLA | Paper/project status varies | Adds memory mechanisms for multi-step manipulation. | LIBERO 96.7 to 98.5 in later reports; SimplerEnv WidowX VM 71.9; MIKASA 41.2. |
| [ContextVLA](https://arxiv.org/abs/2510.04246) | 2025 | Multi-frame context | Paper | Compresses past observations into a single context token so VLAs can use temporal context efficiently. | LIBERO avg 96.5 with pi0 backbone; Simpler-WidowX avg 56.2 with pi0; real-world PnP Twice 65.0 versus 25.0 single-frame baseline. |
| [TA-VLA](https://arxiv.org/abs/2509.07962) | 2025 | Force / torque feedback | Paper | Studies where and how to inject joint torque history into pretrained VLAs for contact-rich manipulation. | Contact-rich real-world ablations: button pushing up to 15/20 and charger plugging up to 16/20 with decoder-side torque history; accepted to CoRL 2025. |
| [SimpleVLA-RL](https://arxiv.org/abs/2509.09674) | 2025 | RL post-training | Paper | RL-improved VLA policy on LIBERO. | LIBERO 99.0 to 99.2 depending report. |
| [VLA-Adapter](https://arxiv.org/abs/2511.18810) | 2025 | Adapter / fine-tuning | Paper | Lightweight adaptation layer for VLA policies. | LIBERO 97.3 to 98.4; CALVIN up to 4.5 avg-len; LIBERO-Plus 60.4. |
| [VLA-Reasoner](https://arxiv.org/abs/2509.22643) | 2025 | Test-time reasoning | Paper | Uses search/reasoning around a VLA policy. | LIBERO 81.0; SimplerEnv WidowX task average about 41.8. |
| [VITA](https://arxiv.org/abs/2511.19859) | 2025 | General VLA | Paper | General manipulation model with strong CALVIN reporting. | LIBERO 96.7; CALVIN 4.73 avg-len; SimplerEnv WidowX VM 71.5. |
| [UD-VLA](https://arxiv.org/abs/2511.01718) | 2025 | Unified decoding | Paper | Unified decoding/action formulation for VLA. | LIBERO 92.7 to 96.8; CALVIN 4.64 avg-len; SimplerEnv 62.5. |
| [AVA-VLA](https://arxiv.org/abs/2511.18960) | 2025 | Adaptation / value-aware VLA | Paper | VLA adaptation method with strong LIBERO/CALVIN rows. | LIBERO 98.0; CALVIN 4.65 avg-len. |
| [HAMLET](https://arxiv.org/abs/2510.00695) | 2025 | Kitchen manipulation | Paper | RoboCasa/LIBERO manipulation policy. | LIBERO 97.6; RoboCasa 65.4 to 66.4. |
| [GLaD](https://arxiv.org/abs/2512.09619) | 2025 | Generalization VLA | Paper | Robust/generalized language-action policy. | LIBERO 94.1; LIBERO-Pro 59.5. |
| [FLOWER](https://arxiv.org/abs/2509.04996) | 2025 | CALVIN-focused VLA | Paper | Strong CALVIN VLA baseline. | CALVIN 4.53 to 4.56 avg-len; LIBERO 96.9 in later reports. |
| [FASTerVLA](https://arxiv.org/abs/2512.04952) | 2025 | Efficient VLA | Paper | Faster inference/training VLA variant. | LIBERO 97.8; SimplerEnv WidowX VM 87.9. |
| [GeoVLA](https://arxiv.org/abs/2508.09071) | 2025 | 3D / geometric VLA | Paper | Geometry-aware VLA for manipulation. | LIBERO 97.7; ManiSkill2 77.0. |
| [3D-CAVLA](https://arxiv.org/abs/2511.15605) | 2025 | 3D / action VLA | Paper | 3D-conditioned action VLA variant. | LIBERO 98.1. |
| [TraceVLA](https://arxiv.org/abs/2501.15830) | 2025 | Trace / action history | Paper | Uses trajectory traces for VLA control. | LIBERO 74.8; SimplerEnv average around 47.7 in later reports. |
| [CronusVLA](https://arxiv.org/abs/2506.19816) | 2025 | General VLA | Paper | VLA method with LIBERO and SimplerEnv reports. | LIBERO 96.9; SimplerEnv 75.4; MIKASA 18.0. |
| [FlowVLA](https://arxiv.org/abs/2508.18269) | 2025 | Flow matching | Paper | Flow-based VLA action modeling. | LIBERO 88.1; SimplerEnv 74.0. |
| [WorldVLA](https://arxiv.org/abs/2506.21539) | 2025 | World model VLA | Paper | World-model-enhanced VLA. | LIBERO 79.0 to 82.4; LIBERO-Plus 25.6 in later reports. |
| [VPP](https://arxiv.org/abs/2508.00795) | 2025 | Video policy / planning | Paper | Video-policy/planning baseline for manipulation. | LIBERO 90.0; CALVIN 4.46 avg-len; RoboTwin2 Easy/Hard 35.8/4.0. |
| [SAM2Act](https://arxiv.org/abs/2501.18564) | 2025 | Segmentation-based action model | Paper | SAM-based action model. | RLBench 86.8; RoboMME 21.4 in benchmark reports. |
| [BridgeVLA](https://arxiv.org/abs/2506.07961) | 2025 | RLBench VLA | Paper | VLA/RLBench bridge method. | RLBench 88.2. |
| [ELMUR](https://arxiv.org/abs/2510.07151) | 2025 | Memory manipulation | Paper | Memory-focused manipulation method. | MIKASA 58.2. |
| [Seer](https://arxiv.org/abs/2510.10274) | 2025 | VLA baseline | Paper | VLA baseline appearing in X-VLA comparisons. | LIBERO 87.7; CALVIN per-chain results reported. |
| [Video Policy](https://arxiv.org/abs/2508.00795) | 2025 | Video-conditioned policy | Paper | Video-conditioned policy baseline. | LIBERO 94.0; RoboCasa 66.0. |
| [FLARE](https://arxiv.org/abs/2505.15659) | 2025 | RoboCasa policy | Paper | RoboCasa-focused policy/training method. | RoboCasa 70.1; LIBERO rows vary by source. |
| [MolmoAct2](https://huggingface.co/allenai/MolmoAct2-LIBERO) | 2026 | Continuous-action VLA | Open weights | LeRobot-ready continuation of the MolmoAct line. | LIBERO Goal single-suite 98.0 reported on the model card. |
| [VLA-JEPA](https://huggingface.co/lerobot/VLA-JEPA-LIBERO) | 2026 | Predictive representation VLA | Open weights | Predictive representation learning for robot policies. | LIBERO 97.2; LIBERO-Plus 79.5; SimplerEnv Google Robot VM 65.2 and WidowX VM 57.3. |
| [MolmoBot](https://github.com/allenai/MolmoBot) | 2026 | Generalist robot policy | Open code and weights | Molmo2-4B plus DiT flow action head for MolmoSpaces manipulation. | MolmoSpaces Pick-and-Place 57.7; Pick 64.0; RB-Y1 Door Opening 77.7. |
| [starVLA](https://github.com/starVLA/starVLA) | 2026 | VLA framework / checkpoints | Open framework/checkpoints | Community framework swapping Qwen-VL backbones with OFT, GR00T, FAST, and pi-style action heads. | StarVLA-OFT LIBERO 96.5 to 96.6; SimplerEnv Google Robot VM 76.0; RoboCasa-GR1 48.8; StarVLA-alpha LIBERO 97.8. |
| [VLANeXt](https://github.com/DravenALG/VLANeXt) | 2026 | General VLA / robustness | Open code and weights | Strong LIBERO and robustness-oriented VLA. | LIBERO 97.4; LIBERO-Plus 84.5. |
| [SimVLA](https://arxiv.org/abs/2602.18224) | 2026 | Compact VLA | Public status varies | Compact VLA baseline with careful training and small parameter count. | LIBERO 98.6; SimplerEnv WidowX VM 95.8 and Google Robot VA 76.1; LIBERO-Pro 58.6. |
| [CORAL-SimVLA](https://arxiv.org/abs/2603.09298) | 2026 | Compact VLA / rollout correction | Public status varies | Stronger SimVLA-family variant with rollout correction/training improvements. | LIBERO 99.3; SimplerEnv WidowX VM 97.9 and Google Robot VA 84.9. |
| [Cosmos Policy](https://arxiv.org/abs/2601.16163) | 2026 | Generalist robot policy | Checkpoints reported | NVIDIA Cosmos-era policy for manipulation and RoboCasa-style kitchens. | LIBERO 98.5; RoboCasa 67.1; LIBERO-Plus 80.7 in later reports. |
| [Xiaomi-Robotics-0](https://arxiv.org/abs/2602.12684) | 2026 | Generalist robot foundation model | Paper/project status varies | General VLA/robotics foundation model from Xiaomi. | LIBERO 98.7; CALVIN 4.75 avg-len; SimplerEnv Google Robot VM/VA and WidowX VM 89.03/77.4/79.2. |
| [VLA-0](https://arxiv.org/abs/2602.15397) | 2026 | General VLA | Paper/project status varies | Attempts strong VLA performance with minimal or no robotics-specific architecture changes. | LIBERO 94.7. |
| [ACoT-VLA](https://arxiv.org/abs/2601.11404) | 2026 | Reasoning / action chain-of-thought | Paper | Adds explicit action chain-of-thought supervision. | LIBERO 98.5; LIBERO-Plus zero-shot 87.5; VLABench PS 45.6. |
| [MemoryVLA++](https://arxiv.org/abs/2606.09827) | 2026 | Memory VLA | Paper | Memory-and-imagination extension of MemoryVLA. | CALVIN 4.29 avg-len; SimplerEnv 73.9; MIKASA 44.4. |
| [EventVLA](https://ganlin-yang.github.io/EventVLA.github.io/) | 2026 | Event memory VLA | Project page/paper | Stores sparse task-critical visual keyframes through a Keyframe Evidence Memory module for long-horizon non-Markovian manipulation. | RoboTwin-MeM 75.2 avg; RMBench 67.8 avg; RoboTwin2 Easy/Hard 83.8/81.6; real-world bimanual task successes 90/60/90/75. |
| [MME-VLA FrameSamp+Modul](https://arxiv.org/abs/2603.04639) | 2026 | Memory VLA | Paper | Perceptual frame memory injected with modulation layers. | RoboMME 44.5 overall. |
| [MME-VLA TokenDrop+Modul](https://arxiv.org/abs/2603.04639) | 2026 | Memory VLA | Paper | Token-drop memory with modulation integration. | RoboMME 38.0 overall. |
| [FM-VLA](https://qft-333.github.io/FM-VLA-Page/) | 2026 | Force memory VLA | Project page/paper | Adds compact force-history memory tokens and short state history to a pi0.5-style flow action expert for visually ambiguous contact events. | Contact-memory tasks: Cups/Button/Wipe 100.0/72.2/77.8, 83.3 avg over 18 trials each; about +3.3 ms latency over pi0.5. |
| [AcceRL](https://arxiv.org/abs/2603.18464) | 2026 | RL post-training | Paper | Accelerated RL fine-tuning for OpenVLA-OFT-style policies. | LIBERO 99.4. |
| [LaST-R1](https://arxiv.org/abs/2604.28192) | 2026 | RL post-training | Paper | One-shot SFT warm-up followed by RL. | LIBERO 99.9; note the 1-shot warm-up differs from standard 50-demo SFT. |
| [QuoVLA](https://arxiv.org/abs/2605.24890) | 2026 | Robustness / quotient space | Paper | Uses quotient-space formulation for perturbation robustness. | LIBERO 99.6; LIBERO-Plus 90.3; LIBERO-Pro 69.8; RoboTwin2 Easy/Hard 45.1/58.6. |
| [GEAR-VLA](https://arxiv.org/abs/2606.08530) | 2026 | Robustness / geometry | Paper | Geometry and environment-aware robustness module. | LIBERO 98.7; LIBERO-Plus 88.7; RoboTwin2 Easy/Hard 91.1/89.9, protocol needs checking. |
| [RLDX-1](https://arxiv.org/abs/2605.03269) | 2026 | Data / robustness | Paper | Studies robust VLA learning and transfer under perturbations. | LIBERO 97.8; LIBERO-Plus 87.5; SimplerEnv average 77.6; RoboCasa 64.6. |
| [MoLA](https://arxiv.org/abs/2605.12167) | 2026 | Mixture / adaptation | Paper | Mixture-style VLA adaptation for CALVIN and LIBERO robustness. | LIBERO 97.0; CALVIN 4.55 avg-len; LIBERO-Plus 92.7. |
| [NS-VLA](https://arxiv.org/abs/2603.09542) | 2026 | Neural-symbolic / structured VLA | Paper | Structured policy variant with strong CALVIN. | CALVIN 4.72 avg-len; LIBERO-Plus 79.4. |
| [OASIS](https://arxiv.org/abs/2605.25829) | 2026 | General VLA | Paper | VLA method reporting both LIBERO and CALVIN. | LIBERO 97.6; CALVIN 4.57 avg-len. |
| [MINT-4B](https://arxiv.org/abs/2602.08602) | 2026 | Compact VLA | Paper | 4B VLA with strong reported LIBERO/CALVIN/Plus rows. | LIBERO 98.2; CALVIN 4.57 avg-len; LIBERO-Plus 80.1. |
| [BehaviorVLA](https://arxiv.org/abs/2605.22671) | 2026 | Behavior learning VLA | Paper | VLA variant focused on behavior-level learning. | LIBERO 98.0; CALVIN 4.36 avg-len; RoboTwin2 Hard 58.0. |
| [TBD-VLA](https://arxiv.org/abs/2606.07895) | 2026 | Generalization VLA | Paper | VLA method evaluated on LIBERO, SimplerEnv, and LIBERO-Plus. | LIBERO 97.8; SimplerEnv Google Robot VM/VA/WidowX 91.0/86.3/66.8; LIBERO-Plus 83.0. |
| [GAM](https://arxiv.org/abs/2606.17046) | 2026 | Geometric action model | Paper | Geometric action modeling for manipulation. | LIBERO 97.6 to 98.5; LIBERO-Plus 86.3; RoboCasa 69.4. |
| [GST-VLA](https://arxiv.org/abs/2603.09079) | 2026 | Spatial-temporal VLA | Paper | Spatial-temporal VLA training. | LIBERO 96.3; SimplerEnv Google Robot VM 80.2. |
| [LaWAM](https://arxiv.org/abs/2606.15768) | 2026 | WAM / generalization | Paper | World-action-model style policy for VLA transfer. | LIBERO 98.6; RoboTwin2 Easy/Hard about 92.6/89.8. |
| [GeoAlign](https://arxiv.org/abs/2606.03240) | 2026 | Geometry alignment | Paper | Geometry-aligned VLA training. | LIBERO 99.0; SimplerEnv Google Robot VM 85.3. |
| [PriorVLA](https://arxiv.org/abs/2605.10925) | 2026 | Prior / generalization | Paper | Uses prior knowledge to improve VLA policy learning. | LIBERO 99.1; RoboTwin2 Easy/Hard 77.0/53.0. |
| [FUTURE-VLA](https://arxiv.org/abs/2602.15882) | 2026 | Future prediction | Paper | Uses future-aware modeling for VLA actions. | LIBERO 99.2; RoboTwin2 Easy 75.4. |
| [ReconVLA](https://arxiv.org/abs/2603.26320) | 2026 | Reconstruction / 3D VLA | Paper | Reconstruction-augmented VLA. | CALVIN 4.23 avg-len. |
| [4D-VLA](https://arxiv.org/abs/2602.18224) | 2026 | 4D / temporal-spatial VLA | Paper | 4D representation baseline in later VLA papers. | LIBERO 88.5 to 92.2 in later reports. |
| [NORA](https://arxiv.org/abs/2602.10503) | 2026 | General VLA | Paper | Reported VLA model in LIBERO/Plus studies. | LIBERO 95.5; LIBERO-Plus 40.5. |
| [DreamVLA](https://arxiv.org/abs/2603.22991) | 2026 | Dreaming / data | Paper | Uses generated/dreamed trajectories or visual plans for VLA. | LIBERO 97.4; CALVIN 4.45 avg-len; SimplerEnv 59.3; LIBERO-Plus 71.0. |
| [UP-VLA](https://arxiv.org/abs/2603.26320) | 2026 | VLA baseline | Paper | Unified policy VLA in CALVIN comparisons. | CALVIN 4.42 avg-len. |
| [ActiveVLA](https://arxiv.org/abs/2601.08325) | 2026 | Active perception VLA | Paper | Active perception/action VLA for RLBench. | RLBench 91.8. |
| [TGM-VLA](https://arxiv.org/abs/2603.00615) | 2026 | Task/generalization VLA | Paper | Task/generalization VLA for RLBench. | RLBench 90.5. |
| [LAPA](https://arxiv.org/abs/2602.10098) | 2026 | Predictive representation baseline | Paper | Predictive representation/policy baseline. | LIBERO 65.6; SimplerEnv 57.3 to 57.9 in VLA-JEPA reports. |
| [Behavior Cloning (BC)](https://arxiv.org/abs/2306.03310) | - | Classic baseline | Benchmark baseline | Standard supervised imitation baseline. | Strong only when heavily tuned; reported LIBERO/RoboCasa/CALVIN values vary widely by paper. |

## Benchmarks and Public Leaderboards

| Benchmark | What it measures | Public source |
|---|---|---|
| [LIBERO](https://arxiv.org/abs/2306.03310) | Language-conditioned tabletop manipulation across Spatial, Object, Goal, and Long suites. | Benchmark paper and method papers. |
| [LIBERO-Plus](https://arxiv.org/abs/2510.13626) | Zero-shot robustness under camera, robot, language, light, background, noise, and layout perturbations. | Benchmark paper and method papers. |
| [LIBERO-Pro](https://arxiv.org/abs/2510.03827) | Robustness across original/object/position/semantic/task perturbations. | Benchmark paper and method papers. |
| [LIBERO-Mem](https://arxiv.org/abs/2511.11478) | Long-horizon memory tasks with subgoal completion metrics. | Benchmark paper. |
| [CALVIN](https://arxiv.org/abs/2112.03227) | Long-horizon chained manipulation, usually ABC->D average sequence length. | Benchmark paper and method papers. |
| [SimplerEnv](https://arxiv.org/abs/2405.05941) | Google Robot and WidowX simulation protocols for sim-to-real-style evaluation. | Benchmark paper and method papers. |
| [RoboCasa](https://arxiv.org/abs/2406.02523) | Kitchen manipulation in diverse household scenes. | Benchmark paper; [RoboCasa365 board](https://robocasa.ai/leaderboard.html). |
| [RoboTwin v1](https://arxiv.org/abs/2409.02920) / [v2](https://arxiv.org/abs/2506.18088) | Bimanual manipulation and domain-randomization generalization. | Benchmark papers and method papers. |
| [RLBench](https://arxiv.org/abs/1909.12271) | Multi-task simulated manipulation, often the 18-task PerAct subset. | Benchmark paper and method papers. |
| [ManiSkill2](https://arxiv.org/abs/2302.04659) | Diverse simulated manipulation tasks; task subsets vary heavily. | Benchmark paper and method papers. |
| [VLABench](https://arxiv.org/abs/2412.18194) | Embodied reasoning/manipulation tracks with progress and intention metrics. | Benchmark paper and method papers. |
| [MIKASA-Robo](https://arxiv.org/abs/2502.10550) | Memory and multi-step robot manipulation. | Benchmark paper. |
| [RoboMME](https://arxiv.org/abs/2603.04639) | Counting, permanence, reference, and imitation memory demands. | Benchmark paper. |
| [RoboDojo](https://arxiv.org/abs/2607.04434) | Sim-and-real generalist manipulation across multiple dimensions. | [Official leaderboard](https://robodojo-benchmark.com/leaderboard). |
| [RoboArena](https://arxiv.org/abs/2506.18123) | Distributed real-world policy evaluation. | [Official leaderboard](https://robo-arena.github.io/leaderboard). |
| [RoboChallenge](https://arxiv.org/abs/2510.17950) | Large-scale real-robot embodied policy evaluation. | [Official leaderboard](https://robochallenge.ai/leaderboard). |
| [BEHAVIOR-1K](https://behavior.stanford.edu/challenge/leaderboard.html) | Household activity tasks in OmniGibson. | [Challenge leaderboard](https://behavior.stanford.edu/challenge/leaderboard.html). |

## Inclusion Policy

- Prioritize VLA, WAM, robot foundation models, and frequently cited manipulation baselines with open weights, open code, project pages, model cards, papers, leaderboards, or enough public material to verify their claims.
- Each score should identify the benchmark, metric value, source URL, and check date when the information is added or updated.
- Prefer primary sources: official model cards, project pages, code repositories, papers, and benchmark leaderboards. News posts and social media can be discovery leads, but should not be the only evidence for a score.
- Mark author-reported numbers, official leaderboard entries, and baseline numbers quoted by later papers separately when the distinction matters.
- Do not treat results from different robot embodiments, simulator versions, camera setups, action spaces, training data, fine-tuning recipes, or evaluation protocols as a strict same-condition ranking.
- Keep `Category` as a filtering aid, not an importance label. Keep `Open form` as a coarse availability label; upstream licenses, gated weights, and released assets can change.
- Add new methods even if only one benchmark is available, but mark partial, subset, or non-standard protocol results clearly.

Last checked: 2026-07-25.

## License

This index is released under the [MIT License](LICENSE). Models, code, datasets, papers, and leaderboards remain under their own upstream licenses.
