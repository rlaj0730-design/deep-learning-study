# 딥러닝 실습

동물 사진, 영화 리뷰, 음성 데이터를 신경망에 입력하는 과정을 기록한 수업 노트북입니다.

| 대표 실습 | 코드와 출력 |
| --- | --- |
| [동물 사진 5종 분류](https://nbviewer.org/github/rlaj0730-design/deep-learning-study/blob/main/%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EA%B8%B0%EC%B4%88/ex01_%EB%94%A5%EB%9F%AC%EB%8B%9D_%EA%B8%B0%EB%B0%98_%EC%9D%B4%EB%AF%B8%EC%A7%80_%EB%B6%84%EB%A5%98.ipynb) · [원본 코드](%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EA%B8%B0%EC%B4%88/ex01_%EB%94%A5%EB%9F%AC%EB%8B%9D_%EA%B8%B0%EB%B0%98_%EC%9D%B4%EB%AF%B8%EC%A7%80_%EB%B6%84%EB%A5%98.ipynb) | 256×256 사진에서 사전 학습된 InceptionV3로 특징 2,048개를 뽑고 분류기를 학습했습니다. 훈련 사진은 2,500장, 테스트 사진은 500장입니다. 마지막 표에서 클래스별 정밀도·재현율을 비교할 수 있습니다. |
| [퍼셉트론과 XOR](https://nbviewer.org/github/rlaj0730-design/deep-learning-study/blob/main/%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EA%B8%B0%EC%B4%88/ex02_Perceptron%EA%B3%BC_MLP.ipynb) · [원본 코드](%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EA%B8%B0%EC%B4%88/ex02_Perceptron%EA%B3%BC_MLP.ipynb) | AND·OR·NAND를 조합해서 XOR의 진리표를 만든 뒤 Keras로 같은 문제를 학습했습니다. 마지막 두 셀에는 입력이 (0, 1)일 때와 (1, 1)일 때의 예측값이 남아 있습니다. |
| [영화 리뷰와 순환 신경망](https://nbviewer.org/github/rlaj0730-design/deep-learning-study/blob/main/%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EC%9D%91%EC%9A%A9/ex02__RNN_%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0%28%EB%A6%AC%EB%B7%B0%EB%8D%B0%EC%9D%B4%ED%84%B0%29.ipynb) · [원본 코드](%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EC%9D%91%EC%9A%A9/ex02__RNN_%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0%28%EB%A6%AC%EB%B7%B0%EB%8D%B0%EC%9D%B4%ED%84%B0%29.ipynb) | 리뷰를 길이 10의 정수 시퀀스로 변환하고 RNN·LSTM·GRU를 학습했습니다. 단어 임베딩을 더한 실험에는 에포크별 훈련·검증 정확도가 있어 두 값이 언제 벌어지는지 볼 수 있습니다. |

## 수업 순서

1. [딥러닝 기초](%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EA%B8%B0%EC%B4%88/) — 머신러닝 복습, 이미지 분류, 퍼셉트론과 MLP, CNN
2. [딥러닝 응용](%EB%94%A5%EB%9F%AC%EB%8B%9D%20%EC%9D%91%EC%9A%A9/) — RNN, 리뷰 분석, Transformer, BERTopic, 미세 조정
3. [음성 실습](%EB%94%A5%EB%9F%AC%EB%8B%9D_%EC%84%9D%ED%9B%88T/) — 음성 신호 분석, 소리 분류, 한국어 음성 모델, 자동 음성 인식

폴더 안에서는 파일 번호순으로 이어집니다. 이미지·리뷰 실습을 다시 실행하려면 각 노트북 앞부분의 데이터 경로가 필요합니다.
