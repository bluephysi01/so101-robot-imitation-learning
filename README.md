# 🤖 SO-101 로봇 조작을 위한 LeRobot 기반 데이터셋 구축·학습·추론 실험 기록

이 레포지토리는 **SO-101 로봇 플랫폼**과 **LeRobot 프레임워크**를 활용하여  
“**Pick up the doll and place it into the basket**” 작업에 대한

- 📸 **멀티뷰 기반 데이터셋 수집**
- 🧠 **SmolVLA / ACT / Diffusion 정책 모델 학습**
- 🤖 **실로봇 기반 정성적(in-situ) 평가**

까지의 전체 로봇 학습 흐름을 정리한 프로젝트입니다.

본 문서는 실험 과정에서 생성된 **여러 버전의 데이터셋**,  
해당 데이터셋으로 학습한 **정책 모델의 성능 특성**,  
그리고 최종적으로 **실제 로봇 움직임을 통해 관찰한 결과**를 체계적으로 기록합니다.

---

# 1️⃣ Dataset Summary

다음은 실험에서 생성된 데이터셋 목록입니다.

## 📦 데이터셋 특성 비교

| 데이터셋 | 에피소드 수 | 에피소드 시간(초) | FPS | 총 프레임 수 | 이미지 크기 | 카메라 수 | 카메라 위치 | 바닥 배경 |
|---------|-------------|---------------------|------|--------------|------------|-----------|--------------|-----------|
| test_29 | 50 | 15 | 5 | 3721 | 640×480 | 3 | top_middle / side_right / wrist_up | 검정 |
| test_28 | 100 | 15 | 5 | 7486 | 640×480 | 2 | top_middle / wrist_up | 검정 |
| test_27 | 50 | 15 | 5 | 3726 | 640×480 | 2 | top_middle / wrist_side | 검정 |
| test_26 | 50 | 15 | 5 | 3750 | 640×480 | 2 | top_side / wrist_side | 흰색 |

### 📌 데이터셋에서 관찰된 특징  
- **카메라 구성이 성능에 큰 영향**  
  - wrist_up, wrist_side의 차이로 인해 로봇이 손목 근처의 객체 이동 상황을 다르게 파악함  
- **바닥 배경(검정/흰색)의 변화가 모델의 안정성 차이를 유발**  
- **에피소드 수가 많을수록(특히 test_28), 학습 안정성이 증가**  
- **top_middle 카메라는 전반적 시야 확보에 항상 유효**

![Dataset test_29](assets/test_29.png)
![Dataset test_28](assets/test_28.png)
![Dataset test_27](assets/test_27.png)
![Dataset test_26](assets/test_26.png)
---

# 2️⃣ Model Training Summary

각 데이터셋으로 학습한 모델들을 아래 표로 정리했습니다.  
정량적인 수치 평가 대신 **학습 경향성과 실제 추론 시 로봇의 움직임 변화**를 중심으로 분석했습니다.

## 🧠 학습 모델 비교

| 모델 | 데이터셋 | 정책 | 총 프레임 수 | 배치 사이즈 | 학습 스텝 수 | 에포크 |
|------|----------|--------|--------------|---------------|----------------|--------|
| smolvla_test29 | test_29 | smolVLA | 3721 | 16 | 20000 | 86 |
| smolvla_test28 | test_28 | smolVLA | 7486 | 16 | 20000 | 43 |
| smolvla_test27 | test_27 | smolVLA | 3726 | 8 | 50000 | 108 |
| smolvla_test26-1 | test_26 | smolVLA | 3750 | 8 | 200000 | 428 |
| smolvla_test26 | test_26 | smolVLA | 3750 | 4 | 50000 | 53 |
| act_test26-1 | test_26 | ACT | 3750 | 8 | 50000 | 106 |
| act_test26 | test_26 | ACT | 3750 | 8 | 100000 | 212 |
| diffusion_test26 | test_26 | diffusion | 3750 | 8 | 50000 | 106 |

---

# 3️⃣ Training & Inference Process

## 📥 데이터 수집 예시

```bash
python -m lerobot.scripts.lerobot_record \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM1 \
    --robot.id=my_awesome_follower_arm \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM0 \
    --dataset.repo_id=${HF_USER}/test_29 \
    --dataset.fps=5 \
    --dataset.num_episodes=50 \
    --dataset.single_task="Pick up the doll and place it into the basket"
```

🧠 모델 학습 예시

```bash
python -m lerobot.scripts.lerobot_train \
  --dataset.repo_id=bluephysi01/test_29 \
  --policy.path=lerobot/smolvla_base \
  --policy.device=cuda \
  --batch_size=16 \
  --steps=20000 \
  --policy.push_to_hub=true \
  --policy.repo_id=bluephysi01/smolvla_test29
```

🤖 추론 평가 (정성적 평가 중심)

본 프로젝트는 정량적 메트릭 기반 평가 대신,
실 로봇의 움직임을 관찰하며 다음과 같은 요소를 분석하는 방식으로 진행하였습니다.
✔ 관찰 기반 평가 요소

    물체 접근 경로의 안정성

    손목 관절의 미세 조정 능력

    pick 동작의 일관성

    basket 위치를 향한 이동 정확도

    카메라 시야 조건 변화(top/wrist)에서의 정책 적응성

4️⃣ 실험 결과 (Qualitative Observations)
🔎 데이터셋별 정책 특성 및 경향
1) test_29

    wrist_up + side_right + top_middle (3뷰)

    가장 안정적으로 pick & place 수행

    손목 회전 각도 조절이 부드러움

    시야 확보가 잘 되어 경로 흔들림이 적음

2) test_28

    에피소드 수 100으로 데이터가 풍부

    초기 접근은 안정적

    wrist_up 의존성으로 카메라 사각 시 정확도 저하 발생

3) test_27

    wrist_side 구성으로 pick 직전 회전이 다소 불안정

    전체 동작 중 중반부 흔들림 존재

4) test_26

    바닥 배경이 흰색 → 조명 반사 영향

    그리퍼 인식 안정성이 떨어짐

    20만 스텝 학습 버전에서는 개선되었으나 완전 해결되지 않음

5️⃣ Insights & Lessons Learned
📌 1) 카메라 구성의 중요성

특히 wrist_up 뷰는 pick 과정에 결정적이며
side_right는 경로 안정성 향상에 도움을 줌.
📌 2) 배경의 중요성

흰색 배경(test_26)보다 검정 배경(test_29)이 모델 안정성이 크게 높음.
📌 3) 데이터셋의 일관성

에피소드 수보다 시각 조건의 일관성이 성능에 더 큰 영향을 미침.
📌 4) 정책 모델 차이

    SmolVLA: 가장 안정적인 경로 생성

    ACT: 매우 민첩하지만 가끔 불안정

    Diffusion: 부드럽지만 결정성이 약함

6️⃣ Video Demos

![Demo GIF](assets/smolvla_test29.gif)

![Demo GIF](assets/smolvla_test28.gif)

예)

[smolVLA_test29 결과 영상]
https://github.com/<user>/<repo>/assets/<id>

7️⃣ Repository Structure

.
├── data/            # 데이터셋 설명
├── training/        # 학습 스크립트
├── inference/       # 추론 스크립트
├── analysis/        # 실험 결과 및 시각화
├── assets/          # 영상, 이미지
└── README.md

8️⃣ Conclusion

본 프로젝트에서는
데이터셋 수집 → 모델 학습 → 실 로봇 평가까지 전 과정을 반복하며
다양한 조건에서 로봇 조작 정책의 성능을 비교·관찰했습니다.

특히…

    멀티뷰 카메라 구성

    바닥 배경 색상

    wrist 카메라 방향

    데이터셋 크기

    정책 모델의 종류

가 실제 로봇 동작의 품질에 매우 큰 영향을 미친다는 것을 확인했습니다.

이번 기록은 향후 multi-modal robot learning 연구 및
강건한 로봇 정책 구축을 위한 중요한 기반이 됩니다.
