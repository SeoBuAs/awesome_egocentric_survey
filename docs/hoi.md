# 번외 · 물리 기반 잡기/HOI 합성

> `scripts/build.py`가 `data/hoi.csv`에서 자동 생성합니다. 직접 수정하지 마세요.
> 에고센트릭 지형도와 별개인 번외 정리입니다. 그래프·통계·검토 대기·데일리 스캔에 포함되지 않습니다.

## 정지 잡기 생성·접촉 보정 (21)

| 연구 | 게재처 | arXiv | 대상 | 방식 | 물리 고려 | 관련성 |
| --- | --- | --- | --- | --- | --- | --- |
| GRAB: A Dataset of Whole-Body Human Grasping of Objects (GrabNet) | ECCV 2020 | [2008.11200](https://arxiv.org/abs/2008.11200) | SMPL-X 전신 + MANO 손 | 전신 잡기 모캡 데이터셋과 정지 잡기 생성기 GrabNet | 없음 (운동학) | D-Grasp 등 물리 RL이 목표 잡기 자세(reference)로 가져다 쓰는 출발점 |
| Hand-Object Contact Consistency Reasoning for Human Grasps Generation (GraspTTA) | ICCV 2021 | [2104.03304](https://arxiv.org/abs/2104.03304) | MANO 손 | 생성한 잡기를 시험 시점에 손-물체 접촉 일관성(자기지도)으로 보정. 처음 보는 물체에서 효과 큼 | 간접적 (시뮬레이션 안정성으로 평가) | 물리 RL 전에 목표 잡기 품질을 올리는 전처리 후보 |
| ContactOpt: Optimizing Contact to Improve Grasps | CVPR 2021 | [2104.07267](https://arxiv.org/abs/2104.07267) | MANO 손 | DeepContact가 접촉 위치 예측 → DiffContact로 손 자세를 경사 최적화. 연조직을 흉내 내 약간의 관통 허용 | 간접적 (접촉 품질, 관통·떠 있음 감소) | 영상 추정 손 자세를 물리 시뮬레이터에 넣기 전 정리 |
| FLEX: Full-Body Grasping Without Full-Body Grasps | CVPR 2023 | [2211.11903](https://arxiv.org/abs/2211.11903) | SMPL-X 전신 + 오른손 | 사전학습된 오른손 잡기 모델과 전신 포즈 prior의 잠재 공간을 3D 기하 제약(접촉·관통·지면 등)으로 함께 탐색해 전신 잡기 자세 생성. 3D 전신 잡기 데이터 불필요 | 없음 (운동학·기하 제약) | 전신 데이터 없이 전신 목표 잡기 자세를 만들 수 있음. 물리 기반 전신 제어기(Braun et al., Omnigrasp 계열)에 넣을 목표 자세 후보 |
| Generalizable Feed-Forward 3D Hand-Object Reconstruction with Coarse-to-Fine Contact Estimation | arXiv | [2611.31812](https://arxiv.org/abs/2611.31812) | MANO 손 + 미지 물체 (단일 이미지) | 미지 물체에 일반화하는 피드포워드 손-물체 복원 트랜스포머와 명시적 기하 기반 거친→세밀 접촉 추정 | 간접적 (접촉 위치 정확도) | 접촉을 기하로 국소화하는 피드포워드 HOI 복원 |
| Beyond Rigid Hands: Deforming Skin into Contact-Consistent Hand Meshes | arXiv | [2611.31950](https://arxiv.org/abs/2611.31950) | MANO 손 + 피부 변형 | 관절·손목을 조금 조정하고 피부를 변형해 강체 손 메시를 물체에 닿는 접촉 일관 메시로 올리는 최적화 | 간접적 (접촉 일관성·관통 감소) | 강체 손 가정을 깨고 피부 접촉을 모델링. ContactOpt류 보정의 대안 |
| HaNDF: Object-Conditioned Geometric Neural Hand Distance Fields | NeurIPS 2026 (저자 표기) | [2611.08578](https://arxiv.org/abs/2611.08578) | MANO 손 (물체 조건) | 물체 조건 신경 거리장의 영준위 집합으로 그럴듯한 손 관절을 표현하고 리만 기하로 투영하는 HOI prior | 없음 (기하 prior) | 잡기 생성·보정에 쓸 수 있는 물체 조건 손 자세 prior |
| DenseHap: Dense Hand Haptic Estimation from Monocular Images | arXiv | [2610.26583](https://arxiv.org/abs/2610.26583) | 손 (단일 이미지) | 단일 이미지에서 손 거리장·접촉·압력과 손 복원을 세 헤드로 함께 추정 | 간접적 (접촉·압력 추정) | 보지 않은 데이터셋에서 접촉 F1 +8.5%p 보고 |
| VACO: Vertex-Aligned Decoding for Dense Hand Contact Estimation from a Single Image | arXiv | [2611.17755](https://arxiv.org/abs/2611.17755) | MANO 손 (단일 이미지) | MANO 정점마다 투영 위치의 국소 특징을 읽는 정점 정렬 디코더로 조밀 손 접촉 추정 | 간접적 (정점별 접촉) | 접촉이 이웃 비접촉 표면으로 번지는 문제를 줄임 |
| HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction | arXiv | [2611.36369](https://arxiv.org/abs/2611.36369) | MANO 손 (보정 멀티뷰 영상) | 시공간·교차 뷰 융합 인코더와 독립 MANO 정점 질의로 조밀 2D 랜드마크·가시성·불확실도를 예측하고 불확실도 인지 멀티뷰 피팅으로 4D 손 메시 복원 | 없음 (운동학) | 마커리스 멀티뷰 손 캡처 품질 향상. 모방학습·HOI 분석용 손 관측 |
| Tool Pose Estimation and Tracking Needs a Helping Hand | arXiv | [2611.36594](https://arxiv.org/abs/2611.36594) | 손 + 손에 쥔 도구 (RGB-D) | 손·물체 마스크를 입력으로 쓰는 렌더-비교 반복 정제와 실루엣이 손·물체 영역 안에 있도록 하는 손실로 가려진 도구 6-DoF 포즈 추적 | 간접적 (손-도구 기하 관계) | 손을 가림 요인이 아니라 정보원으로 쓰는 도구 포즈 추정. 도구 사용 MoCap 데이터셋 공개 |
| Object-Centric Tactile Sensing for Human-to-Robot Grasp Interaction | ROBIO 2026 | [2612.24003](https://arxiv.org/abs/2612.24003) | 사람 손 + 촉각 피부를 입힌 일상 물체 | 물체 표면에 직물 압저항 촉각 피부를 입혀 고해상도 압력 지도를 얻고, 물체 형상별 잡기 전략·손가락 기여·압력 분포를 사람 실험으로 분석 | 간접적 (접촉 압력 측정) | 가림 없이 손-물체 접촉을 물체 쪽에서 측정. 정밀 잡기는 손끝 집중, 손바닥 지지 시 분산 |
| HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction | arXiv | [2612.27022](https://arxiv.org/abs/2612.27022) | MANO 손 (RGB 영상) | 이미지 없이 9개 데이터셋 손 궤적으로 사전학습한 궤적 월드 모델에 시각을 루프로 넣어 가림·깊이 모호성 아래 3D 손 동작 복원과 미래 궤적 예측 | 없음 (운동학 동작 prior) | 사람 시연→로봇 데이터 변환용 손 동작 복원. 손 동작 prior를 사후 보정이 아닌 루프로 사용 |
| Contact Compensates for Occlusion: Adapting Pose Trackers with Contacts | arXiv | [2612.31204](https://arxiv.org/abs/2612.31204) | 손 + 물체 (RGB-D) | 알려진 손 포즈의 3D 접촉점을 추가 입력 채널과 접촉 손실로 넣어 FoundationPose를 미세조정, 손에 가린 물체 6D 추적. 학습 접촉은 MoCap 데이터 기하에서 유도 | 간접적 (접촉 기하 제약) | 심한 가림 구간 ADD<0.1d 재현율 17.5%→34.3% |
| EvUBody: Resolving Kinematic Ambiguity in Event-Assisted Joint Upper-Body and Hand Reconstruction | ICLR 2027 | [2612.33069](https://arxiv.org/abs/2612.33069) | 상체 + 손 (이벤트 카메라 + RGB) | 손만 다루던 이벤트 기반 방법을 상체-손 결합 표현으로 확장해 상체 움직임이 손에 만드는 모호한 이벤트 패턴을 풀고 조작 궤적 복원 | 없음 (운동학) | 고주파 손 조작 궤적 추출. 로봇 학습용 |
| ContAff: Measuring Interaction Responsiveness in Contact-Aligned 3D Affordance Grounding | AAAI 2027 | [2612.33503](https://arxiv.org/abs/2612.33503) | 사람-물체 상호작용 이미지 → 3D 물체 | 같은 물체의 서로 다른 접촉에 다른 3D 어포던스를 내는지(상호작용 반응성)를 재는 접촉 정렬 3D 어포던스 접지 벤치(같은 물체 쌍 331만) | 간접적 (접촉 위치 정렬) | 물체 사전만 따르는 어포던스 모델을 걸러내는 평가 |
| Video Diffusion Models as Critics: Learning 3D Hand Reconstruction from Unlabeled Video | arXiv | [2612.43640](https://arxiv.org/abs/2612.43640) | MANO 손 (무라벨 영상) | 예측 손을 조건으로 받은 동결 영상 확산 모델을 위치·깊이에 민감한 미분 가능 비평가로 써서 라벨 없는 영상으로 3D 손 복원 학습 | 없음 (운동학) | 특수 캡처·수동 주석 의존을 줄이는 손 복원 학습 |
| Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction | arXiv | [2612.44439](https://arxiv.org/abs/2612.44439) | SMPL 사람 + 물체 (단일 이미지) | 파운데이션 모델로 사람·물체를 따로 복원하고 단안 깊이로 정렬한 145만 개 야생 상호작용 잡음 라벨로 대규모 사전학습, 테스트 시 최적화 없이 HOI 복원 | 간접적 (깊이 정렬) | 실험실 데이터 한계를 대규모 잡음 감독으로 대체 |
| HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video Diffusion Priors | arXiv | [2612.45443](https://arxiv.org/abs/2612.45443) | MANO 손 (손-물체 상호작용 단안 영상) | 기하 파운데이션 모델로 입력 영상을 새 시점으로 와핑하고 적응한 영상 확산 모델로 보완해 합성한 다시점 표현에서 3D 손 동작 복원, 손 검출·크롭 불필요 | 없음 (운동학) | 물체 가림이 심한 HOI 영상의 손 복원을 생성 다시점으로 보완 |
| HandVista: Scaling and Diversifying 3D Hand Pose Data through Rendering-Conditioned Image Generation | arXiv | [2612.46295](https://arxiv.org/abs/2612.46295) | 손 (+ 손-물체 상호작용, 합성 이미지) | 기하 보존 렌더링 조건 이미지 생성으로 손 포즈·배경·손-물체 상호작용·손 위치·카메라·몸 설정이 다양한 대규모 합성 3D 손 데이터셋 구축 | 없음 (데이터 합성) | 기존 그래픽 합성 데이터의 배경·시점 다양성 한계 보완 |
| ViMo: Visual-Motion Context for Causal 3D Hand Pose Reconstruction | arXiv | [2612.48197](https://arxiv.org/abs/2612.48197) | MANO 손 (손-물체 상호작용 영상) | 현재 프레임 질의로 과거 공간 증거를 선택적으로 가져오고 운동 맥락으로 관련성을 조절하는 인과적 3D 손 포즈 복원 | 없음 (운동학) | 가림·손-물체 운동 아래 무분별한 시간 집계의 오보정 방지 |

## MANO 손 + 물리 강화학습 (4)

| 연구 | 게재처 | arXiv | 대상 | 방식 | 물리 고려 | 관련성 |
| --- | --- | --- | --- | --- | --- | --- |
| D-Grasp: Physically Plausible Dynamic Grasp Synthesis for Hand-Object Interactions | CVPR 2022 | [2112.03028](https://arxiv.org/abs/2112.03028) | MANO 손 (물리 시뮬레이터) | 정지 잡기 하나를 목표로 받아 강화학습으로 잡고 목표 6D 포즈까지 옮김. 저수준 잡기 + 고수준 동작 계층 구조 | 잡기 + 들어 올리기·이동을 물리로 성공시키는 것이 목표 | 계보의 출발점. 목표 잡기는 데이터셋·생성기·영상 추정 어디서든 받을 수 있음 |
| ArtiGrasp: Physically Plausible Synthesis of Bi-Manual Dexterous Grasping and Articulation | 3DV 2024 | [2309.03891](https://arxiv.org/abs/2309.03891) | MANO 양손 | D-Grasp 확장. 정책 하나로 양손 잡기와 관절 물체(뚜껑·서랍 등) 조작. 잡음 섞인 영상 추정 자세로도 동작 | 물리 기반 (RaiSim) | 양손·관절 물체 작업이 필요할 때 |
| GraspXL: Generating Grasping Motions for Diverse Objects at Scale | ECCV 2024 | [2403.19649](https://arxiv.org/abs/2403.19649) | MANO 손 + 로봇손 | 물체 58개로 학습한 RL 정책 하나로 처음 보는 물체 50만 개 이상을 82.2% 성공률로 잡고 움직임. 손-물체 상호작용 데이터 불필요 | 물리 기반 | 가장 유력. 물체별 학습 없이 쓰거나, 공개된 50만+ 물체 생성 동작을 바로 가져다 쓸 수 있음 |
| PiHand: Latent Hand-Object Interaction Priors for Physics-Based Policy Learning | — | [2610.31299](https://arxiv.org/abs/2610.31299) | 손 (MANO 사용 여부 미확인) | 모캡 추종 전문가 정책들을 목표 조건 VAE로 증류해 잠재 HOI prior를 만들고, 그 잠재 공간에서 잔차 탐색으로 조작 과제 해결. 단일 보상·커리큘럼 없음 | 물리 기반 | 최신(10월). 손 동작 prior를 재사용하는 방식이라 새 과제 적응이 빠를 가능성 |

## 미분 가능 물리·영상→물리 보정 (12)

| 연구 | 게재처 | arXiv | 대상 | 방식 | 물리 고려 | 관련성 |
| --- | --- | --- | --- | --- | --- | --- |
| Grasp'D: Differentiable Contact-rich Grasp Synthesis for Multi-fingered Hands | ECCV 2022 | [2208.12250](https://arxiv.org/abs/2208.12250) | MANO 손 + 로봇손 | 미분 가능 시뮬레이션으로 잡기 자세 최적화. 해석적 방법보다 접촉이 4배 이상 조밀 | 접촉력과 안정성을 최적화에 직접 반영 | 정적 잡기 품질 기준. 동작(시간축)은 다루지 않음 |
| Fast-Grasp'D: Dexterous Multi-finger Grasp Generation Through Differentiable Simulation | — | [2306.08132](https://arxiv.org/abs/2306.08132) | 로봇손 (3·4·5지) | Grasp'D 가속 (GraspIt! 대비 10배, Grasp'D 대비 20배). Grasp'D-1M 데이터셋 공개 | 물리 기반 (미분 가능) | 로봇손 쪽이라 참고용 |
| Hand-Object Interaction Controller (HOIC): Deep Reinforcement Learning for Reconstructing Interactions with Physics | — | [2405.02676](https://arxiv.org/abs/2405.02676) | 손 + 물체 (RGBD 입력) | 단일 RGBD 카메라 관측을 물리 안에서 강화학습 제어기로 따라가며 손-물체 동작을 복원 | 물리 기반 | 영상 → 물리 복원의 RL 버전 |
| Grasp-and-Lift: Executable 3D Hand-Object Interaction Reconstruction via Physics-in-the-Loop Optimization | — | [2601.18121](https://arxiv.org/abs/2601.18121) | MANO 손 (영상 복원 결과) | 영상으로 복원한 손-물체 시연을 시뮬레이터 안 블랙박스 최적화로 보정. 잡고 들어 올리기 성공을 최대화하면서 원래 시연과의 차이는 최소화 | 물리 성공(잡기·들기)을 직접 목표로 함 | 영상에서 얻은 HOI를 물리적으로 실행 가능하게 만드는 후처리. DexYCB·HO-3D |
| StableGrasp: Reconstructing Physically Stable Human Hand Grasps from Single Images | arXiv | [2610.09195](https://arxiv.org/abs/2610.09195) | MANO 손 (단일 이미지) | 미분 가능 시뮬 최적화로 보이는 손 자세와 잡기를 안정시키는 제어 목표를 분리해 복원 | 물리 기반 (미분 가능 시뮬레이션) | 영상 복원 잡기를 물리적으로 유효하게 만드는 영상→물리 보정 사례 |
| CodeHOI: Code with Agents for Physically Plausible 4D Hand-Object Interaction | arXiv | [2611.31976](https://arxiv.org/abs/2611.31976) | 손 + 다양한 재질 물체 | 코딩 에이전트가 물체 물성과 손 구동을 프로그램으로 작성해 물리적으로 그럴듯한 4D HOI 생성 | 물리 기반 (프로그램으로 재질별 물리 기술) | 강체 밖 재질까지 다루는 물리 HOI 생성. 빈칸 G9(변형 물체)과 연결 |
| HARI4D: Hand-Articulation Aware 4D Reconstruction of Human-Object Interaction | arXiv | [2611.32932](https://arxiv.org/abs/2611.32932) | 전신 + 관절 손 + 물체 (단안 RGB) | 이력 인지 물체 추적기와 손 관절 인지 복원으로 손이 물체를 뚫거나 뜨지 않는 4D 사람-물체 상호작용 복원 | 간접적 (관통·떠 있음 감소) | 전신 HOI 복원에서 손을 놓치던 문제를 보완 |
| HapTwin: Learning Articulated Object Dynamics from a Single Visuo-Haptic Hand Interaction | arXiv | [2611.41593](https://arxiv.org/abs/2611.41593) | 손 + 관절 물체 (RGB-D + 손끝 힘 센서) | 측정 힘·표면 제약 접촉·프레임별 포즈로 관절 저항 법칙을 학습, 미분 가능 롤아웃으로 포즈·영상·접촉력을 함께 맞춤 | 물리 기반 (미분 가능 롤아웃) | 자연스러운 손 상호작용 한 번으로 저항까지 재현하는 관절 물체 디지털 트윈 |
| GEMS: Geometry-Enhanced Modeling and Sampling for HOI Video Generation | arXiv | [2612.32805](https://arxiv.org/abs/2612.32805) | 손 + 물체 (영상 생성) | RGB 잠재 예측에 명시적 기하 제약을 모델링과 샘플링 양쪽에 넣어 지속 접촉·가림 중에도 형상·관절·운동이 일관된 HOI 영상 생성 | 간접적 (기하 제약) | 물리적으로 그럴듯한 HOI 영상 생성 |
| Physics-based Reconstruction of Hand-Object Interaction | arXiv | [2612.35608](https://arxiv.org/abs/2612.35608) | MANO 손 + 물체 (영상) | 외형·기하·힘이 서로를 제약한다는 관점에서 3D 손 포즈·물체 형상·접촉력을 함께 추정하는 물리 기반 최적화로 영상 HOI 복원의 관통·접촉 미끄러짐·유령 힘 제거 | 물리 기반 (접촉력 최적화) | 영상 HOI 복원을 물리적으로 유효하게 보정. 로봇 정책 학습·주석용 |
| HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction | arXiv | [2612.40471](https://arxiv.org/abs/2612.40471) | 손 + 물체 (영상·점군 생성) | 사전학습 잠재 영상 확산 모델에 점군 잠재 가지를 붙여 영상과 정준 기하를 하나의 잠재 공간에서 함께 디노이징하는 4D HOI 예측 | 간접적 (4D 기하 일관성) | 영상 생성 사전을 기하 인지 HOI 추론에 연결 |
| HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction | arXiv | [2612.42892](https://arxiv.org/abs/2612.42892) | 손 + 물체 (영상·3D 손 동작 생성) | 사전학습 영상 확산 모델 안에서 영상·3D 손 동작·조작 물체 2D 궤적의 공동 표현을 학습해 동작과 영상을 함께 생성 | 간접적 (동작-영상 정렬) | 생성 동작을 구조화된 체화 시연으로 활용 |

## 전신 휴머노이드 + 물리 (19)

| 연구 | 게재처 | arXiv | 대상 | 방식 | 물리 고려 | 관련성 |
| --- | --- | --- | --- | --- | --- | --- |
| Physically Plausible Full-Body Hand-Object Interaction Synthesis | 3DV 2024 | [2309.07907](https://arxiv.org/abs/2309.07907) | SMPL-X 계열 전신 + 손 | 몸·손 스킬 prior를 따로 학습한 뒤 그 잠재 공간에서 고수준 정책을 RL로 학습. 적대적 스타일 보상 + 과제 보상 | 물리 기반 | 전신 + 손 + 물리를 처음 묶은 작업. Omnigrasp의 비교 대상 |
| PhysHOI: Physics-Based Imitation of Dynamic Human-Object Interaction | — | [2312.04393](https://arxiv.org/abs/2312.04393) | 휴머노이드 | 운동학 HOI 시연을 물리 안에서 모방. 신체 부위-물체 접촉 그래프 보상이 핵심. BallPlay(농구 8개 기술) 데이터셋 | 물리 기반 | 물체 다양성보다 동작 모방이 목적 |
| Omnigrasp: Grasping Diverse Objects with Simulated Humanoids | NeurIPS 2024 | [2407.11385](https://arxiv.org/abs/2407.11385) | SMPL-X 전신 휴머노이드 + 양손 | 사전학습한 범용 동작 표현(PULSE-X)을 행동 공간으로 써서, 1,200개 이상 물체를 집고 무작위 궤적으로 옮김. 짝지은 전신-물체 데이터 불필요 | 물리 기반 (Isaac Gym) | 전신(SMPL-X) + 손 + 물리라 최종 목표와 가장 비슷함 |
| SkillMimic: Learning Basketball Interaction Skills from Demonstrations | CVPR 2025 | [2408.15270](https://arxiv.org/abs/2408.15270) | 휴머노이드 | PhysHOI 후속. 손으로 설계한 기술별 보상 없이 한 설정으로 여러 HOI 기술 학습 | 물리 기반 | PhysHOI 계열. 후속 SkillMimic-V2 (2505.02094) |
| MaskedMimic: Unified Physics-Based Character Control Through Masked Motion Inpainting | SIGGRAPH Asia 2024 | [2409.14393](https://arxiv.org/abs/2409.14393) | 휴머노이드 | 캐릭터 제어를 동작 인페인팅으로 정식화해, 희소한 관절 목표 등 다양한 조건에서 하나의 모델로 제어 | 물리 기반 | 범용 전신 제어기. 아래 MaskedManipulator의 기반 |
| MaskedManipulator (MaskedMimic의 전신 물체 조작 확장) | — | [2505.19086](https://arxiv.org/abs/2505.19086) | 전신 휴머노이드 + 손 | MaskedMimic을 전신 물체 조작으로 확장 | 물리 기반 | 전신 조작 제어기 후보 |
| InterReal: A Unified Physics-Based Imitation Framework for Learning Human-Object Interaction Skills | — | [2603.07516](https://arxiv.org/abs/2603.07516) | 휴머노이드 (실제 로봇 포함) | 물리 기반 HOI 모방을 실제 휴머노이드 로봇까지 확장 | 물리 기반 | PhysHOI 계열의 실로봇 방향 |
| CoorDex: Coordinating Body and Hand Priors for Continuous Dexterous Humanoid Loco-Manipulation | — | [2606.23680](https://arxiv.org/abs/2606.23680) | 전신 휴머노이드 + 손 | 몸·손 prior를 고정 잠재 행동 공간으로 두고 잔차 RL로 이동하며 조작 | 물리 기반 | Omnigrasp와 가장 가까운 2026년 후속 방향 (잡기보다 연속 이동 조작) |
| WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos | arXiv | [2612.13359](https://arxiv.org/abs/2612.13359) | 단안 사람 영상 → 휴머노이드 (Unitree G1) | 손 자세를 로봇-물체 운동의 양방향 인터페이스로 삼아 물체 궤적·손가락 관절 복원 없이 전신 덱스터러스 조작 참조 생성 | 물리 기반 (시뮬레이션, 예비 결과) | 시연 하나를 호환 물체·잡기에 재사용하는 조합형 데이터 생성 |
| Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos | arXiv | [2612.23185](https://arxiv.org/abs/2612.23185) | 단안 3인칭 영상 → 휴머노이드 | 에이전트가 찾은 접촉 구간으로 사람·물체 4D 복원, 접촉 유도 전신 리타게팅, 미분 가능 월드 모델 제어의 3단계로 실행 가능한 휴머노이드 시연 생성 | 물리 기반 (미분 가능 월드 모델 제어) | 3인칭 일상 영상에서 전신 덱스터러스 휴머노이드 데이터 확장. 기술 보고서 |
| HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction | arXiv | [2612.26246](https://arxiv.org/abs/2612.26246) | 생성 HOI → 휴머노이드 | 동결된 HOI 생성기의 재배치 동작을 SONIC 추적기로 실행할 때 생기는 관통·떠 있음·속도/위치 드리프트를 실행 단계에서 보정해 실내 이동-조작을 안정화 | 물리 기반 (전신 추적 제어) | HOI 생성기를 제로샷 기술 계획기로 쓰는 연결 문제 |
| Extending Behavior Foundation Models for Interaction-Aware Humanoid Control | arXiv | [2612.26057](https://arxiv.org/abs/2612.26057) | 휴머노이드 전신 | 행동 파운데이션 모델 사전학습 목표를 사람-물체 상호작용까지 확장해 상호작용 인지 휴머노이드 제어를 학습 | 물리 기반 (RL 사전학습) | 보행 중심 BFM을 상호작용 과제로 확장 |
| InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation | arXiv | [2612.29980](https://arxiv.org/abs/2612.29980) | 휴머노이드 (자체 손) | 코딩 에이전트가 기술 라이브러리 위에 프로그램을 써서 로봇 자체 손의 물리 검증 잡기·희소 전신 추적기·실행 검사를 묶고 VLM 비평을 새 검사로 바꾸며 시연 없이 데이터 합성 | 물리 기반 (시뮬레이션 검증) | 사람 접촉을 다른 몸에 강요하는 리타게팅 대신 몸체 고유 데이터 합성 |
| CodeMotion: Agentic, Teleop-Free Humanoid Loco-Manipulation Data Generation with Human Motion Priors | arXiv | [2612.32134](https://arxiv.org/abs/2612.32134) | 사람 동작 prior → 휴머노이드 | 시드 시연이나 과제별 계획 없이 에이전트가 사람 동작 prior를 써서 휴머노이드 이동-조작 데이터를 생성, 원격조작 수준 정책 학습을 목표 | 물리 기반 (시뮬레이션) | InterHarness와 같은 에이전트 기반 휴머노이드 데이터 합성 흐름 |
| MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation | arXiv | [2612.34555](https://arxiv.org/abs/2612.34555) | 단안 사람 영상 → 휴머노이드 | 포즈 추정·리타게팅을 하드 목표가 아닌 안내 prior로 낮추고 실행된 로봇 동작과 실제 사람의 일치를 시스템 목표로 삼아 영상→행동 사슬 전체를 폐루프로 학습 | 물리 기반 (실시간 추적 제어) | 개방 루프 오차 누적과 수 초 지연을 줄인 실시간 모방 |
| Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video | arXiv | [2612.37691](https://arxiv.org/abs/2612.37691) | 생성 사람 영상 → 덱스터러스 휴머노이드 | 생성 시연 영상의 몸-물체·바닥 접촉 시점·위치를 표현해 3D 사람 복원·리타게팅·미분 가능 월드 모델 정책 학습을 모두 같은 접촉으로 유도 | 물리 기반 (미분 가능 월드 모델) | 생성 영상 하나로 다물체 과제 학습. 리타게팅 후 접촉 이탈 문제 해결 |
| RGBMimic: Direct Humanoid Control from Monocular RGB Video | arXiv | [2612.37182](https://arxiv.org/abs/2612.37182) | 단안 RGB 영상 → 휴머노이드 | 영상 특징을 모터 명령으로 직접 매핑하고 미분 가능 월드 모델의 20단계 폐루프 예측으로 발 들기·착지 오차를 앞선 명령까지 역전파 | 물리 기반 (미분 가능 월드 모델) | 포즈 참조 추적 없이 영상에서 바로 제어 |
| YanLing: Contact-Centric Humanoid Skill Learning from Language and Human Demonstrations | arXiv | [2612.41243](https://arxiv.org/abs/2612.41243) | 사람 시연(GRAB 등) → 덱스터러스 휴머노이드 | 로봇과 움직이는 표면 사이 접촉으로 상호작용을 표현해 리타게팅·배치 일반화·물체 조건 제어의 목표로 사용 | 물리 기반 (접촉 인지 탐색·궤적 정제) | GRAB 47종 물체 탁상 재생 84.5% |
| PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction | arXiv | [2612.41247](https://arxiv.org/abs/2612.41247) | 사람 전신-물체 동작 → 휴머노이드 | 범용 보행 추적 정책을 궤적 최적화 루프에 넣어 전신 물체 상호작용 동작의 물리 기반 리타게팅 탐색 공간을 줄임 | 물리 기반 (궤적 최적화 + 정책 prior) | 손만 또는 물체 없는 전신에 머물던 궤적 최적화를 전신 HOI로 확장 |

## 사람 손 → 로봇손 전이 (22)

| 연구 | 게재처 | arXiv | 대상 | 방식 | 물리 고려 | 관련성 |
| --- | --- | --- | --- | --- | --- | --- |
| QuasiSim: Parameterized Quasi-Physical Simulators for Dexterous Manipulations Transfer | ECCV 2024 | [2404.07988](https://arxiv.org/abs/2404.07988) | 사람 손 → 로봇손 | 준물리 시뮬레이터 커리큘럼으로 사람 조작 동작을 로봇손이 따라가게 전이 | 물리 기반 | 로봇 쪽 |
| DexTrack: Towards Generalizable Neural Tracking Control for Dexterous Manipulation from Human References | ICLR 2025 | [2502.09614](https://arxiv.org/abs/2502.09614) | 사람 손 → 로봇손 | 사람 참조 동작-로봇 행동 쌍을 대량으로 모아 범용 추종 제어기 학습 | 물리 기반 | 로봇 쪽. QuasiSim 후속 |
| ManipTrans: Efficient Dexterous Bimanual Manipulation Transfer via Residual Learning | CVPR 2025 | [2503.21860](https://arxiv.org/abs/2503.21860) | 사람 양손 → 로봇 양손 | 범용 궤적 모방기 사전학습 + 상호작용 제약 하 잔차 모듈 미세조정. DexManipNet(3.3K 에피소드) 구축 | 물리 기반 | 로봇 쪽이라 목적과는 거리가 있음 |
| DexMachina: Functional Retargeting for Bimanual Dexterous Manipulation | ICML 2026 (NVIDIA 페이지 표기) | [2505.24853](https://arxiv.org/abs/2505.24853) | 사람 손 → 로봇 양손 | 시연 하나에서 물체 상태를 따라가도록 학습. 점점 약해지는 가상 물체 제어기 커리큘럼 | 물리 기반 | 로봇 쪽 |
| EmbodyHOI: Embodiment-Aware Generation of Hand-Object Interactions for Humanoid Dexterous Manipulation | arXiv | [2610.27242](https://arxiv.org/abs/2610.27242) | MANO 손 → 휴머노이드 손 (G1, H1-2) | 동결된 flow matching HOI 생성기 샘플링 루프 안에서 미분 가능 IK로 로봇 도달 가능성을 유도 | 운동학 (IK 유도, 물리 시뮬 아님) | ARCTIC 궤적 기준 리타게팅 손목 오차 8.9 cm→0.6 cm. 생성 단계에서 체현 차이를 반영 |
| OATH: Object-Agnostic Tracking for Dexterous Hands, Enabling Rapid Physics-based Retargeting | arXiv | [2610.14379](https://arxiv.org/abs/2610.14379) | 사람 손 → 로봇손 | 물리 기반 리타게팅을 잔차 학습 문제로 바꿔 물체별 학습 없이 임의 형상에 제로샷 일반화 | 물리 기반 (RL 잔차 추적) | ManipTrans·DexMachina류 물리 리타게팅을 물체 비의존으로 확장 |
| DexMimicAnything: Learning Generalizable In-Hand Manipulation Skills from Human Demonstrations | arXiv | [2611.39288](https://arxiv.org/abs/2611.39288) | 사람 손 시연 → 로봇손 | 사람 시연 40.1시간(DexEmpla)의 리타깃 손-물체 동작을 단일 정책이 추적하도록 모델 기반 RL로 학습, 새 물체·동작에 일반화 | 물리 기반 (모델 기반 RL) | 손 안 조작(회전·이동·재파지) 추적. 시뮬 미관측 동작 80.4%·새 물체 69.7% |
| EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands | arXiv | [2612.03948](https://arxiv.org/abs/2612.03948) | 사람 동작 → 휴머노이드·로봇손 | 사전 계산한 경량 기하 대리체와 선형화·가지치기 제약으로 이동·덱스터러스 조작·전신 HOI 리타게팅을 CPU에서 통합 처리 | 운동학 (접촉·충돌 제약) | 접촉 인지 최적화 대비 8~600배 빠름. 6개 데이터셋·휴머노이드 2종·로봇손 2종 |
| Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients | arXiv | [2612.06199](https://arxiv.org/abs/2612.06199) | 사람 HOI → 로봇손 | 접촉 렌치로만 물체를 움직이는 물체 조건 월드 모델의 기울기와 접촉 전 SDF 유도로 범용 덱스터러스 손-물체 추적 정책 학습 | 물리 기반 (월드 모델 기울기) | RL 계산량 문제를 미분 가능 대리 모델로 해결. 무작위 동역학 1,944궤적 평가 |
| TouchHub: Tactile Retargeting from Human Gloves to Dexterous Hands without Retraining | arXiv | [2612.07347](https://arxiv.org/abs/2612.07347) | 촉각 장갑 → 로봇손 촉각 센서 | 센서 배치를 공유 MANO 표면에 등록해 접촉을 국소화하고 자기지도 트랜스포머·단조 보정기로 장갑 촉각을 로봇손 고유 택셀로 재학습 없이 변환 | 간접적 (촉각 신호 변환) | 운동학 리타게팅에 빠져 있던 촉각 전이 |
| Hear the Contact: Retargeting Human Hand Motion and Sound to a Dexterous Robot Hand with an Acoustic World Model | arXiv | [2612.09437](https://arxiv.org/abs/2612.09437) | 사람 손 + 접촉 소리 → 로봇손 | 손 동작과 접촉 소리를 함께 참조로 삼아 음향 월드 모델로 두드리기·긁기 기술을 로봇손에 리타게팅 | 물리 기반 (음향 월드 모델) | 물체가 움직이지 않는 기술에서 소리로 접촉 정보를 보충 |
| SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model | arXiv | [2612.09444](https://arxiv.org/abs/2612.09444) | 사람 손 + 접촉 소리 → 로봇손 | 미분 가능 음향 월드 모델로 손 동작과 접촉 소리 두 참조를 추적하는 피드백 정책 | 물리 기반 (미분 가능 음향 모델) | Hear the Contact의 폐루프 확장 |
| DexCoRe: Hand-Only Dexterous Retargeting from Offline Hand--Object Interactions | arXiv | [2612.14623](https://arxiv.org/abs/2612.14623) | 사람 손 (장갑) → 로봇손 | 시뮬 장갑 잡기에서 접촉 메모리 상호작용 그래프로 만든 오프라인 접촉 일관 쌍으로 손만 보는 리타게터를 감독, CPU 0.99ms | 운동학 (접촉 일관 쌍 감독) | 실행 시 물체 인식 없이 접촉 기하 보존. 예비(1단계) 결과 |
| UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation | arXiv | [2612.30212](https://arxiv.org/abs/2612.30212) | 사람 손 → 여러 로봇손 | 물체 운동·접촉 변화로 고정한 공유 잠재 공간에 HandVAE와 몸체별 RobotVAE를 정렬해 관절 궤적 대신 물체 중심 상호작용 표현으로 전이 | 운동학 (접촉 유도 잠재 정렬) | 형태가 다른 로봇손에 같은 상호작용을 옮기는 교차 몸체 전이 |
| TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control | arXiv | [2612.30622](https://arxiv.org/abs/2612.30622) | 손-물체 참조 → 로봇손 | 국소 접촉 힘 벡터를 쓰는 촉각 인지 미분 가능 월드 모델로 접촉 전이에 민감한 물체 운동을 정확히 예측해 덱스터러스 손-물체 추적 정책을 모델 기반 RL로 학습 | 물리 기반 (촉각 월드 모델 기울기) | 접촉이 많은 추적에서 월드 모델 기울기 신뢰도 개선 |
| Grasp2Use: Human-Guided Grasp Scoring for Reinforcement Learning in Functional Tool Manipulation | arXiv | [2612.36388](https://arxiv.org/abs/2612.36388) | 사람 잡기 참조 → 로봇손 | 사람 참조 잡기와 정렬된 접촉에 보상하고 어긋난 접촉에 벌점을 주는 잡기 점수기를 RL과 결합해 도구 용도별 기능적 잡기 학습 | 물리 기반 (RL) | 기하적으로 유효해도 사용을 막는 잡기를 걸러냄 |
| CrossFunGrasp: Cross-Embodiment Functional Grasp Synthesis via Coordinated Optimization of Functional Contacts and Grasp Stability | arXiv | [2612.38805](https://arxiv.org/abs/2612.38805) | 사람 기능적 잡기 → 여러 로봇손 | 사람 잡기에서 조작 접촉과 지지 접촉을 분리해 기능 손가락을 기능 부위에 맞추고 손목 자세·지지 손가락을 잡기 안정성과 함께 최적화 | 물리 기반 (접촉·안정성 최적화) | 손별 학습 없이 드릴 방아쇠 같은 기능적 잡기를 다른 로봇손에 전이 |
| DexTrust: Learning Dexterous Manipulation from Noisy Hand-Object Estimates in Monocular Videos | arXiv | [2612.40788](https://arxiv.org/abs/2612.40788) | 단안 영상 손-물체 추정 → 로봇손 | 접촉 전에는 손 전체 오차, 접촉 후에는 손가락 오차가 성공을 좌우한다는 관찰로 참조의 어느 부분을 언제 믿을지 결정하는 잔차 RL | 물리 기반 (잔차 RL) | 추정 오차가 남은 사람 영상 참조로도 로봇손 조작 학습 |
| LeanRetarget: Are We Overcomplicating Physics-Based Dexterous Retargeting? | arXiv | [2612.40583](https://arxiv.org/abs/2612.40583) | 사람 손 시연 → 로봇손 | 동역학 커리큘럼·접촉 감독 같은 복잡한 장치 대신 RL 전에 해결 가능한 두 가지 어려움을 먼저 다뤄 물리 기반 덱스터러스 리타게팅을 단순화 | 물리 기반 (RL) | ManipTrans·DexMachina 계열 장치의 필요성을 재검토 |
| O2RFlow: Object-to-Robot Flow for Embodiment-Agnostic One-Shot Imitation from Human Video | arXiv | [2612.39984](https://arxiv.org/abs/2612.39984) | 사람 영상 물체 운동 → 로봇 | 사람 시연의 물체 흐름을 새 장면 구성에 맞게 옮기고 그 물체 운동을 만드는 로봇 표면 흐름을 예측해 몸체 무관 원샷 모방 | 운동학 (흐름 전이) | 손이 물체와 강체로 함께 움직인다는 가정 없이 물체 중심 전이 |
| Unifying Fingertip Motion and Joint Posture for Dexterous Hand Retargeting | arXiv | [2612.44305](https://arxiv.org/abs/2612.44305) | 조작자 손 → 로봇손 | 손끝 위치 목표만으로 모호한 자세를 관절 굴곡 범위 비율로 정의한 관절 의미 정렬로 보완하는 비지도 피드포워드 리타게팅 | 운동학 | 손가락 감싸기 같은 잡기가 다른 관절로 굽혀 실패하는 문제 해결 |
| DexGenTransfer: Cross-Embodiment Dexterous Grasp Generation with Training-Free Interaction Adaptation | arXiv | [2612.49752](https://arxiv.org/abs/2612.49752) | MANO 잡기 → 여러 로봇손 | 부분 물체 점군에서 CVAE+확산 디코더로 MANO 잡기를 생성하고 의미 랜드마크 피팅과 손가락 접촉 보정으로 학습 없이 대상 로봇손에 전이 | 운동학 (접촉 보정) | 사람 손 모델을 정준 표현으로 삼은 교차 몸체 잡기. 물체 데이터셋 4종·로봇손 5종 |

## 로봇손 잡기 (참고) (8)

| 연구 | 게재처 | arXiv | 대상 | 방식 | 물리 고려 | 관련성 |
| --- | --- | --- | --- | --- | --- | --- |
| DexGraspNet: A Large-Scale Robotic Dexterous Grasp Dataset for General Objects Based on Simulation | ICRA 2023 | [2210.02697](https://arxiv.org/abs/2210.02697) | 로봇손 (ShadowHand) | 물체 5,355개에 대한 잡기 132만 개를 Isaac Gym에서 검증한 데이터셋 | 물리 기반 | 사람 손이 아님. 물체 다양성 참고 |
| UniDexGrasp: Universal Robotic Dexterous Grasping via Learning Diverse Proposal Generation and Goal-Conditioned Policy | CVPR 2023 | [2303.00938](https://arxiv.org/abs/2303.00938) | 로봇손 | 잡기 제안 생성 + 목표 조건 정책 2단계 | 물리 기반 (RL) | 사람 손이 아님 |
| UniDexGrasp++: Improving Dexterous Grasping Policy Learning via Geometry-aware Curriculum and Iterative Generalist-Specialist Learning | ICCV 2023 | [2304.00464](https://arxiv.org/abs/2304.00464) | 로봇손 | 기하 인지 커리큘럼 + 일반-전문 정책 반복 학습. 학습/시험 성공률 85.4/78.2% | 물리 기반 (RL) | 사람 손이 아님 |
| Dex-S0: A Hand-Object Interaction Controller to Map Coarse Behaviors into Fine-Grained Actions | arXiv | [2611.38281](https://arxiv.org/abs/2611.38281) | 다지 로봇손 | 범용 정책의 기술 라벨·거친 궤적을 고유감각·손목 깊이로 접지해 손가락 단위 행동으로 바꾸는 국소 HOI 제어기 | 물리 기반 (시뮬·실로봇 정책) | 사람 손이 아님. 상위 계획과 손가락 접촉 실행을 잇는 하위 제어기 |
| DexNDF: Object-Aware Geometric Dexterous Hand Priors | arXiv | [2612.06306](https://arxiv.org/abs/2612.06306) | 여러 로봇손 (교차 몸체) | 회전 관절을 원환면 곱(TorusHand)으로 표현한 물체 인지 신경 거리장을 에너지 모델로 학습, 몸체 임베딩과 경량 어댑터로 미관측 로봇손에 제로샷 | 없음 (기하 prior) | HaNDF의 로봇손 확장. 6개 몸체 학습 + 미관측 손 1종 |
| CR-Grasp: Dexterous Grasp Optimization via Differentiable Contact Refinement | arXiv | [2612.23841](https://arxiv.org/abs/2612.23841) | 다지 로봇손 | 실행 중 이진 접촉 측정을 고정해 순기구학으로 미분 가능한 접촉 목표를 만들고 손목·손가락 관절을 힘 폐쇄 쪽으로 학습 없이 보정 | 물리 기반 (접촉 피드백·힘 폐쇄) | 사람 손이 아님. 손·센서 배치가 달라도 재학습 불필요 |
| EnvDex: Learning Dexterous Manipulation with Environmental Contacts from One Object Trajectory and Scene Geometry | arXiv | [2612.23722](https://arxiv.org/abs/2612.23722) | 다지 로봇손 | 물체 포즈 궤적 하나와 복원 씬 기하로 접촉 리셋 상태를 역방향 탐색해 미끄러뜨리기·피벗 후 잡기 같은 환경 접촉 조작을 RL로 학습 | 물리 기반 (RL) | 사람 손이 아님. 비파지 단계를 포함한 다단계 접촉 조작 |
| MonoCatch: Learning to Intercept and Secure Thrown Objects with a Dexterous Hand | arXiv | [2612.26945](https://arxiv.org/abs/2612.26945) | 다지 로봇손 + 팔 | 고정 RGB 첫 몇 프레임으로 깊이 prior+중력 궤적 피팅으로 요격 위치·시점을 예측하고 다중 에이전트 RL로 팔·손을 학습해 던진 물체를 잡음 | 물리 기반 (RL) | 사람 손이 아님. 미관측 물체 10종 평균 79.55% 포착 |

## 연결

| source → target | 관계 | 근거 | 메모 |
| --- | --- | --- | --- |
| GRAB → D-Grasp | 백본으로 사용 | 추정 | 정지 잡기를 목표 자세(reference)로 사용 |
| D-Grasp → ArtiGrasp | 직접 확장 | 확인 | 양손·관절 물체로 확장 (같은 그룹) |
| D-Grasp → GraspXL | 직접 확장 | 추정 | 같은 그룹, 물체 규모 확장 |
| ArtiGrasp → GraspXL | 개념 연결 | 추정 | 같은 그룹 후속 |
| D-Grasp → Braun et al. | 개념 연결 | 추정 | 손 → 전신으로 확장 (공저자 Christen) |
| GRAB → Braun et al. | 평가 데이터 | 확인 | GRAB 기준 평가 |
| Braun et al. → Omnigrasp | 비교 기준선 | 확인 | Omnigrasp의 비교 대상 |
| Omnigrasp → CoorDex | 개념 연결 | 추정 | 몸·손 prior를 행동 공간으로 쓰는 방향 |
| GRAB → PiHand | 평가 데이터 | 확인 | GRAB·DexYCB 평가 |
| D-Grasp → PiHand | 개념 연결 | 추정 | MANO 손 물리 RL 계보 |
| PhysHOI → SkillMimic | 직접 확장 | 추정 | 같은 1저자 후속 |
| PhysHOI → InterReal | 개념 연결 | 추정 | HOI 모방을 실로봇으로 |
| MaskedMimic → MaskedManipulator | 직접 확장 | 확인 | 전신 물체 조작으로 확장 |
| MaskedManipulator → CoorDex | 개념 연결 | 추정 | 전신 조작 제어기 |
| Grasp'D → Fast-Grasp'D | 직접 확장 | 확인 | 20배 가속 |
| ContactOpt → GraspTTA | 개념 연결 | 추정 | 접촉 기반 잡기 보정 |
| ContactOpt → Grasp-and-Lift | 개념 연결 | 추정 | 영상 추정 HOI 보정 (접촉 → 물리 성공) |
| HOIC → Grasp-and-Lift | 개념 연결 | 추정 | 영상 → 물리 복원 |
| GraspTTA → UniDexGrasp | 비교 기준선 | 확인 | UniDexGrasp의 기준선 |
| DexGraspNet → UniDexGrasp | 학습 데이터 | 추정 |  |
| UniDexGrasp → UniDexGrasp++ | 직접 확장 | 확인 | 성공률 +11%p |
| QuasiSim → DexTrack | 직접 확장 | 추정 | 같은 그룹 후속 |
| QuasiSim → ManipTrans | 비교 기준선 | 추정 |  |
| ManipTrans → DexMachina | 비교 기준선 | 추정 |  |
| Grasp'D → GraspXL | 개념 연결 | 추정 | MANO + 로봇손 양쪽 대상 |
| GRAB → FLEX | 백본으로 사용 | 추정 | GrabNet 계열 손 잡기 모델과 GRAB 물체를 사용한 것으로 보임 |
| FLEX → Braun et al. | 개념 연결 | 추정 | 운동학 전신 잡기 → 물리 전신 잡기 |
| ContactOpt → Beyond Rigid Hands | 개념 연결 | 추정 | 둘 다 추정된 손 메시를 물체 접촉에 맞게 보정. 피부 변형을 허용하는 점이 다름 |
| Beyond Rigid Hands → CodeHOI | 개념 연결 | 추정 | 같은 저자 그룹(Seonghwan Park·Min-Gyu Park)의 동시기 접촉·물리 일관 HOI 연구 |
| HORCRUX → Beyond Rigid Hands | 개념 연결 | 추정 | 같은 저자 그룹의 동시기 연구. 복원(HORCRUX) 결과를 피부 접촉으로 다듬는 관계로 볼 수 있음 |
| ManipTrans → OATH | 개념 연결 | 추정 | 사람 손 시연을 물리 시뮬레이션에서 로봇손으로 옮기는 같은 과제. OATH는 물체 비의존 |
| PiHand → HARI4D | 개념 연결 | 추정 | 같은 그룹(Pons-Moll) 동시기 손-물체 연구. PiHand는 물리 정책, HARI4D는 4D 복원 |
| HaNDF → DexNDF | 개념 연결 | 추정 | 같은 저자(Zuhao Liu·Tolga Birdal)의 물체 조건 신경 거리장 손 prior. DexNDF는 로봇손 교차 몸체 확장 |
| Hear the Contact → SoundMimic | 개념 연결 | 추정 | 같은 저자(Ruochen Hou·Dennis W. Hong)의 동시기 연구. 음향 기반 리타게팅 → 폐루프 추적 |
| OATH → Toccata | 개념 연결 | 추정 | 사람 HOI 시연을 로봇손 물리 추적으로 옮기는 같은 과제. Toccata는 월드 모델 기울기 사용 |
| WholeDex → Human→Meta-Human→Humanoid | 개념 연결 | 추정 | 둘 다 단안 사람 영상에서 휴머노이드 전신 덱스터러스 조작 참조를 만드는 같은 과제 |
| Toccata → TacMimic | 개념 연결 | 추정 | 둘 다 미분 가능 월드 모델 기울기로 덱스터러스 손-물체 추적 정책 학습. TacMimic은 촉각 힘 추가 |
| Dex-S0 → Contact CO. | 개념 연결 | 추정 | 공동 저자(Jitendra Malik·Homanga Bharadhwaj)의 동시기 손-물체 접촉 연구 |
| InterHarness → CodeMotion | 개념 연결 | 추정 | 둘 다 원격조작 없이 에이전트가 휴머노이드 이동-조작 데이터를 합성 |
| HandLoop → EvUBody | 개념 연결 | 추정 | 둘 다 로봇 학습용 손 조작 궤적 복원. EvUBody는 이벤트 카메라와 상체 결합 |
| StableGrasp → PB-HOI | 개념 연결 | 추정 | 둘 다 영상 손-물체 복원을 물리 최적화로 보정. PB-HOI는 접촉력과 물체 형상까지 추정 |
| MirrorMan → RGBMimic | 개념 연결 | 추정 | 둘 다 단안 영상에서 휴머노이드 모방을 폐루프로 학습해 포즈 추정·리타게팅 오차 누적을 줄임 |
| CR-Grasp → CrossFunGrasp | 개념 연결 | 추정 | 같은 저자 그룹(Xiangyu Zhang·Aiguo Song·Zhiyuan Wu)의 로봇손 잡기 최적화 연구 |
| Grasp2Use → CrossFunGrasp | 개념 연결 | 추정 | 둘 다 사람 참조 잡기로 도구 용도에 맞는 기능적 잡기를 만듦 |
| GEMS → HOI-World | 개념 연결 | 추정 | 둘 다 영상 생성 모델에 기하를 결합해 손-물체 상호작용 영상의 물리적 일관성을 높임 |
| ManipTrans → LeanRetarget | 개념 연결 | 추정 | LeanRetarget이 ManipTrans류 물리 리타게팅의 복잡한 학습 장치를 재검토 |
| Keep-In-Touch → YanLing | 개념 연결 | 추정 | 둘 다 접촉을 중심 표현으로 삼아 사람 시연을 휴머노이드 기술로 옮김 |
| HOI-World → HOIDirector | 개념 연결 | 추정 | 둘 다 영상 확산 모델에 3D 손/기하 표현을 붙여 손-물체 상호작용을 함께 생성 |
| HARI4D → Crumble | 개념 연결 | 추정 | 같은 그룹(Pons-Moll)의 사람-물체 상호작용 복원 연구. Crumble은 대규모 잡음 라벨 사전학습 |
| CriticHand → HandCrafter | 개념 연결 | 추정 | 둘 다 영상 확산 모델의 사전 지식을 3D 손 복원에 활용 (비평가 vs 다시점 합성) |
| HandLoop → ViMo | 개념 연결 | 추정 | 둘 다 시간 맥락을 써서 가림 아래 3D 손 동작을 복원 |
| CrossFunGrasp → DexGenTransfer | 개념 연결 | 추정 | 둘 다 사람 잡기를 기준으로 여러 로봇손에 잡기를 학습 없이 전이 |
