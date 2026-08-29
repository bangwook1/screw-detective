# Screw Detective

Reference images만 있고 장면별 bounding box와 class label이 없는 조건에서 **8종 산업용 나사를 탐지/분류/카운팅할 학습 신호를 설계한** 3인 팀 프로젝트입니다.

## At a Glance

| | |
|---|---|
| Problem | 장면별 정답 라벨 없이 8종 산업용 나사 탐지 |
| Team | 3명 |
| Core Challenge | label scarcity, class imbalance, synthetic-to-field domain shift |
| Stack | Python, OpenCV, SAM, DINOv2, YOLO, RF-DETR |
| My Role | synthetic data, DINOv2 pseudo-labeling, auto bounding box, YOLO 평가와 오류 분석 |
| Result | Team final RF-DETR Public LB NCS **0.7890** |

## My Contribution

- 라벨 부족 문제에 **synthetic-data 접근**을 제안하고 reference 객체 분리 작업을 보조했습니다.
- SAM 기반 전처리와 **DINOv2 embedding/clustering을 이용한 pseudo-labeling**을 수행했습니다.
- DINOv2 학습용 **Copy-Paste synthetic pipeline 1개를 직접 구현**하고 bounding box 자동 생성 코드를 작성했습니다.
- YOLO 학습/평가와 class 6 희소성, upright 누락, washer 혼동 등 오류 분석을 수행했습니다.
- 본인 담당 전처리, 합성, 학습, 평가 코드를 작성했습니다.

Reference 객체 분리의 기본 방법은 팀원이 주도했습니다. RF-DETR 학습/평가, 최종 제출, 학회 포스터 제작과 발표도 팀원 담당이며 **팀 최종 성과를 개인 단독 기여로 주장하지 않습니다.**

## Problem

실제 장면에는 겹침, 회전, 크기 변화, 배경 차이와 유사한 washer/head 형상이 존재합니다. 그러나 학습 시작점은 클래스별 reference image뿐이어서, 먼저 탐지와 분류에 사용할 수 있는 학습 데이터 자체를 만들어야 했습니다.

## Data

- 8개 나사 클래스의 reference images
- 장면 label 없이 제공된 field images
- 정제한 객체로 생성한 Copy-Paste synthetic images
- 대회 원본 이미지, pseudo labels, checkpoints, submissions는 공개하지 않습니다.

## Approach

```text
Reference images
→ object cleanup and alignment
→ Copy-Paste synthetic data
→ YOLO object extraction
→ DINOv2 embedding and clustering
→ cluster-level pseudo labeling
→ team final RF-DETR
```

![End-to-end pipeline](assets/pipeline_overview.png)

Reference 객체는 OpenCV와 SAM 기반 마스크로 배경을 제거하고 중심과 방향을 정렬했습니다.

![Object refinement](assets/sam_refinement.png)

Field image에서 추출한 객체는 DINOv2 embedding 공간에서 군집화한 뒤 reference 정보와 결합해 pseudo label을 구성했습니다.

![DINOv2 clustering](assets/tsne_clusters.png)

정제한 reference/field 객체에 회전, 겹침, 밝기, blur, noise를 적용해 synthetic scenes를 생성했습니다.

![Final synthetic image](assets/synthetic_example.png)

## Results

| Evaluation stage | Metric | Result |
|---|---|---:|
| Baseline YOLOv11n | Public LB NCS | **0.4984** |
| Team final RF-DETR | Public LB NCS | **0.7890** |

두 값은 최종 보고서에서 확인한 동일 대회 Public Leaderboard 지표입니다. Synthetic validation mAP 값은 실행 로그에서 최종 근거가 확정되지 않아 대표 성과에서 제외했습니다.

## Error Analysis

- Class 6 표본 희소성 때문에 분류와 카운팅이 불안정했습니다.
- Upright 또는 일부만 보이는 객체의 누락이 반복됐습니다.
- 유사한 washer/head 형상, 특히 classes 5-8 사이에서 혼동이 발생했습니다.
- Synthetic-to-field domain shift가 커서 field instance와 photo augmentation이 중요했습니다.
- Public leaderboard 성능은 독립 held-out 일반화 성능과 같지 않습니다.

## Limitations

- 소규모, 불균형 field sample 때문에 클래스별 성능 해석에 한계가 있습니다.
- 대회 데이터와 팀 공동 학습 코드는 공개하지 않아 end-to-end 재현 저장소는 아닙니다.
- 이미지 재배포 조건 때문에 원본 및 오류 사례 이미지는 포함하지 않았습니다.

## Repository Structure

```text
assets/          selected pipeline and experiment figures
results/         metric provenance and exclusion notes
README.md
requirements.txt reference environment only
```

대회 데이터와 소유권이 확인되지 않은 팀 코드는 제외했습니다. 현재 공개본은 **라벨 부족 문제를 어떻게 학습 가능한 문제로 바꿨는지와 본인 기여를 보여주는 포트폴리오**입니다.

## Code / Reproduction

현재 공개본에는 실행 코드를 포함하지 않습니다. 당시 notebook의 파일 단위 작성자를 확정할 근거가 부족했고 RF-DETR 학습·최종 제출은 팀원 기여이므로, 공동 소유권이 불명확한 코드를 본인 구현물로 공개하지 않았습니다. **Selected portfolio evidence only**이며 데이터 재배포 조건상 end-to-end 재현도 제공하지 않습니다.
