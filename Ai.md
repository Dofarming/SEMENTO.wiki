## :small_blue_diamond: AI 모델 설명

### 개요
![10만8천개로그생성](https://github.com/user-attachments/assets/7a93cdd9-2852-4ba6-bfd2-76695f2d7969)
시뮬레이터를 통해 생성한 로그 데이터입니다. 쏟아지는 데이터 속에서 정체가 발생했는지 판단하는 것은 쉬운 작업이 아니었기에 정체를 탐지하는 AI 모델을 사용하게 되었습니다. 로그 자체가 시계열 데이터이기 때문에 시계열 분석 모델인 LSTM과 이상 탐지에 유용한 Auto-Encoder 모델을 응용한 LSTM-AE 모델을 사용하였습니다. 

또한 신입사원이 “왜” 정체가 발생했는지를 파악하는 것 또한 어려우며 원인 파악 정확도도 낮았습니다. 그렇기에 로그를 기반으로 정체 발생 원인 별로 이동 패턴을 분석하기 위해 로그 데이터를 3D로 구성하였습니다. 이후 Convolution Neural Network 모델을 통해 Classificiation을 진행함으로써 원인 분석 모델을 개발하였습니다.

<br>

### 정체 탐지 모델 (LSTM-AE) 설명

![1-이상탐지설명](https://github.com/user-attachments/assets/485164a0-d6bb-48fe-a480-1ac06504d86a)

LSTM-AE는 LSTM 셀을 사용한 Auto Encoder입니다. 시계열 데이터의 특성을 잘 포착하기 위해 LSTM을 사용하여 시퀀스 정보를 인코딩하고 디코딩합니다. 이번 프로젝트에서는 3000만 건의 정상 주행 데이터를 학습한 이상 탐지 모델이 사용되었습니다.

- **LSTM 인코더**: 입력 시퀀스를 받아 고정된 크기의 잠재 벡터로 인코딩합니다.
- **LSTM 디코더**: 잠재 벡터를 받아 원래 시퀀스 형태로 디코딩합니다.

<br>

### LSTM-AE의 작동 원리
![2-LSTMAE작동원리](https://github.com/user-attachments/assets/e2ff9cb7-6026-4e31-bfbc-24c25738e0b5)
- **LSTM 인코더**: 입력 시퀀스를 잠재 벡터 'z'로 인코딩합니다.
- **잠재 벡터 'z'**: 입력 시퀀스의 중요한 특징을 담고 있는 고정된 크기의 벡터입니다.
- **LSTM 디코더**: 'z' 벡터를 받아 입력 시퀀스를 재구성합니다.

LSTM-AE 모델은 시계열 데이터의 특성을 효과적으로 학습하고, 중요한 패턴을 추출하는 데 매우 유용한 도구입니다. 이를 통해 다양한 시계열 분석 문제를 해결할 수 있습니다.

<br>

### 정체 원인 분석 (Convolution Neural Network) 설명
![3-3가지원인](https://github.com/user-attachments/assets/bd8c6d89-bc77-4153-aaa3-05f59f2c000c)
OHT의 정체 원인은 다음과 같이 3가지로 정의하였습니다. 

- **설비 에러**: OHT에게 반도체 핵심 소재인 웨이퍼를 전달하거나 OHT로부터 웨이퍼를 가져가는 설비에서 발생하는 에러
- **OHT 에러**: OHT 자체에서 발생하는 에러
- **명령 쏠림**: 명령 스케쥴링으로 인해 정체가 발생하는 경우입니다.

3가지 원인에 따라 OHT의 이동 패턴이 달라지는 점을 파악하기 위해 Classification 기법을 선택하였으며, 다량의 로그들을 이동의 흐름을 포함한 3D 데이터로 구성하였습니다.

<br>

![4-CNN구조](https://github.com/user-attachments/assets/0fa7788e-a630-41a5-a471-86fc0ace1cd3)
CNN(Convolutional Neural Network)은 이미지 및 비주얼 데이터를 처리하는 데 특히 효과적인 심층 신경망의 한 유형입니다. 주로 이미지 인식, 객체 탐지, 얼굴 인식, 영상 분석 등에 널리 사용됩니다. 이번 프로젝트에서는 로그 데이터를 3D Matrix 형태로 정형화 하였기 때문에 이를 분석하기 위해 CNN이 사용되었습니다.

<br>

### CNN의 작동 원리

1. **입력 이미지**: 원본 Matrix를 CNN의 입력으로 사용합니다.
2. **컨볼루션 레이어**: 필터를 사용하여 데이터의 국소적 특징을 추출합니다. 여러 컨볼루션 레이어가 쌓이면서 복잡한 특징을 점진적으로 추출합니다.
3. **풀링 레이어**: 특징 맵의 크기를 줄이고 중요한 특징을 강조합니다.
4. **플래트닝**: 최종 특징 맵을 1차원 벡터로 변환합니다.
5. **완전 연결된 층**: 플래트닝된 벡터를 입력 받아 최종 분류 결과를 출력합니다.

<br>

### 학습 결과 - OHT 정체 탐지 AI
![5-이상탐지성능](https://github.com/user-attachments/assets/f1c8900d-23b1-402e-8e5e-7816788ab1af)
![6-이상탐지그래프](https://github.com/user-attachments/assets/e36dc8fa-5ce1-4e7a-9649-9aff92b825b1)

### 학습 결과 - OHT 정체 원인 분석 AI
![7-cnn성능](https://github.com/user-attachments/assets/4f6111cf-73cd-4bae-9730-4d2fa37b2514)
![8-cnn그래프](https://github.com/user-attachments/assets/30f9eda9-87fb-4dae-9684-4b3cab9ff265)

</br>