# SO-101 로봇 조작 LeRobot 기반 데이터셋 구축·학습·추론 실험 기록

이 레포지토리는 **SO ARM 101 로봇 플랫폼**과 **LeRobot 프레임워크**를 활용하여  
“**Pick up the doll and place it into the basket**” Single Task에 대한

- **멀티뷰 기반 데이터셋 수집**
- **SmolVLA / ACT / Diffusion 정책 모델 학습**
- **실로봇 기반 정성적(in-situ) 평가**

까지의 전체 로봇 학습 흐름을 정리한 프로젝트입니다.

본 문서는 실험 과정에서 생성된 **여러 버전의 데이터셋**,  
해당 데이터셋으로 학습한 **정책 모델의 성능 특성**,  
그리고 최종적으로 **실제 로봇 움직임을 통해 관찰한 결과**를 체계적으로 기록합니다.

---

# Dataset Summary

다음은 실험에서 생성된 데이터셋 목록입니다.

## 데이터셋 특성 비교

| 데이터셋 | 에피소드 수 | 에피소드 시간(초) | 데이터셋 FPS | 총 프레임 수 | 이미지 크기 | 카메라 수 | 카메라 위치 | 바닥 배경 |
|---------|-------------|---------------------|------|--------------|------------|-----------|--------------|-----------|
| test_29 | 50 | 15 | 5 | 3721 | 640×480 | 3 | top_middle / side_right / wrist_up | 검정 |
| test_28 | 100 | 15 | 5 | 7486 | 640×480 | 2 | top_middle / wrist_up | 검정 |
| test_27 | 50 | 15 | 5 | 3726 | 640×480 | 2 | top_middle / wrist_side | 검정 |
| test_26 | 50 | 15 | 5 | 3750 | 640×480 | 2 | top_side / wrist_side | 흰색 |

### 데이터셋 구성 변화에 따른 비교 
- **카메라 구성이 성능에 큰 영향**
  - 작업영역의 카메라 수에 따른 모델의 파지 정확도의 차이 비교  
  - wrist_up, wrist_side의 차이로 인해 로봇이 물체를 집을 때 시야의 가림 정도가 달라짐  
- **바닥 배경(검정/흰색)의 변화가 모델의 안정성 차이를 유발하는지**  
- **에피소드 수가 많을수록 학습 안정성이 증가하는지**  
- **top_middle 카메라는 전반적 시야 확보에 항상 유효**

### test29
![Dataset test_29](assets/test_29.png)

### test28
![Dataset test_28](assets/test_28.png)

### test27
![Dataset test_27](assets/test_27.png)

### test26
![Dataset test_26](assets/test_26.png)
---

# Model Training Summary

각 데이터셋으로 학습한 모델들을 아래 표로 정리했습니다.  
정량적인 수치 평가 대신 **학습 경향성과 실제 추론 시 로봇의 움직임 변화**를 중심으로 분석했습니다.

## 학습 모델 비교

| 모델 | 데이터셋 | 정책 | 총 프레임 수 | 배치 사이즈 | 학습 스텝 수 | 에포크 |
|------|----------|--------|--------------|---------------|----------------|--------|
| smolvla_test29 | test_29 | SmolVLA | 3721 | 16 | 20000 | 86 |
| smolvla_test28 | test_28 | SmolVLA | 7486 | 16 | 20000 | 43 |
| smolvla_test27 | test_27 | SmolVLA | 3726 | 8 | 50000 | 108 |
| smolvla_test26-1 | test_26 | SmolVLA | 3750 | 8 | 200000 | 428 |
| smolvla_test26 | test_26 | SmolVLA | 3750 | 4 | 50000 | 53 |
| act_test26-1 | test_26 | ACT | 3750 | 8 | 50000 | 106 |
| act_test26 | test_26 | ACT | 3750 | 8 | 100000 | 212 |
| diffusion_test26 | test_26 | Diffusion | 3750 | 8 | 50000 | 106 |

## Weights & Biases 학습 로그

### test29
![Train test_29](assets/train_test29.png)

### test28
![Train test_28](assets/train_test28.png)

---

# Training & Inference Process

## 데이터 수집 예시

```bash
python -m lerobot.scripts.lerobot_record \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM1 \
    --robot.id=my_awesome_follower_arm \
    --robot.cameras="{side: {type: opencv, index_or_path: 6, width: 640, height: 480, fps: 5, warmup_s: 3}, \
                      top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 5, warmup_s: 3},
                      wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 5, warmup_s: 3}}" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM0 \
    --teleop.id=my_awesome_leader_arm \
    --dataset.repo_id=${HF_USER}/so101_test29 \
    --dataset.fps=5 \
    --dataset.num_episodes=50 \
    --dataset.episode_time_s=15 \
    --dataset.reset_time_s=5 \
    --dataset.single_task="Pick up the doll and place it into the basket" \
    --display_data=true \
    --play_sounds=true
```

## 모델 학습 예시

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
## 모델 추론 예시

```bash
python -m lerobot.scripts.lerobot_record \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM1 \
    --robot.id=my_awesome_follower_arm \
    --robot.cameras="{side: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 5, warmup_s: 3}, \
                      top: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 5, warmup_s: 3},
                      wrist: {type: opencv, index_or_path: 6, width: 640, height: 480, fps: 5, warmup_s: 3}}" \
    --dataset.repo_id=${HF_USER}/eval_smolvla_so101_test29 \
    --dataset.fps=5 \
    --dataset.num_episodes=1 \
    --dataset.episode_time_s=300 \
    --dataset.reset_time_s=0 \
    --dataset.single_task="Pick up the doll and place it into the basket" \
    --display_data=true \
    --play_sounds=true \
    --policy.path=${HF_USER}/smolvla_so101_test29 \
    --policy.device=cuda \
    --dataset.reset_time_s=0

```

## 추론 평가 (정성적 평가 중심)

본 프로젝트는 정량적 메트릭 기반 평가 대신,
실 로봇의 움직임을 관찰하며 다음과 같은 요소를 분석하는 방식으로 진행하였습니다.

    물체 접근 경로의 안정성

    데이터셋 구성에 따른 로봇 행동 차이

    pick 동작의 일관성

    basket 위치를 향한 이동 정확도

    카메라 시야 조건 변화(top/wrist)에서의 정책 추론 성능

## 실험 결과 (Qualitative Observations)
### 데이터셋별 정책 특성 및 경향
1) test_29

    wrist_up + side_right + top_middle (3뷰)

    가장 안정적으로 pick & place 수행

    파지 실패시 재시도 동작이 없음

    시야 확보가 잘 되어 pick & place 성공 비율이 높음

2) test_28

    에피소드 수 100으로 데이터가 풍부

    에피소드 수에 비해 확연한 성능 향상은 보이지 않음

    실패시 재시도 에피소드를 넣어서 재시도 동작을 함

3) test_27

    전반적으로 물체의 위치를 잘못 파악함

    플레이스 동작도 정확도가 낮음

4) test_26

    바닥 배경이 흰색이고 로봇도 흰색이어서 인식에 영향이 있는 것 같음

    전반적으로 성능이 나오지 않음

    모델과 학습 스텝을 바꿔가며 학습을 시켜 본 결과 SmolVLA 가 조금 우수

## Insights & Lessons Learned

### 카메라 구성의 중요성

특히 wrist_up 뷰는 pick 과정에 시야확보에 도움을 주며
side_right는 성능 향상에 도움을 줌.

### 배경의 중요성

흰색 배경보다 검정 배경이 모델 안정성이 높음.

### 데이터셋의 일관성

에피소드 수보다 데이터셋 일관성이 성능에 더 큰 영향을 미침.

### 정책 모델 차이

    SmolVLA: 가장 안정적인 행동

    ACT: 긴시간 추론에서 이상 행동을 보임

    Diffusion: 성능이 가장 낮음

## Video Demos

### SmolVLA_test29
![Demo GIF](assets/smolvla_test29.gif)

### SmolVLA_test28
![Demo GIF](assets/smolvla_test28.gif)


## Conclusion

본 프로젝트에서는
데이터셋 수집 → 모델 학습 → 실 로봇 평가까지 전 과정을 반복하며
다양한 조건에서 로봇 조작 정책의 성능을 비교·관찰했습니다.


    멀티뷰 카메라 구성

    바닥 배경 색상

    wrist 카메라 방향

    데이터셋 크기

    정책 모델의 종류

    데이터셋 구성

여러 요소가 복합적으로 로봇 동작의 품질에 영향을 미친다는 것을 확인했습니다.

이번 기록은 향후 multi-modal robot learning 연구 및
강건한 로봇 정책 구축을 위한 중요한 기반이 될 것입니다.
