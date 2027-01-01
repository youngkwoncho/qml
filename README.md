# qml
Quantum machine learning

고전 머신러닝·최적화와 양자 방법의 차이를 작은 수치 실험으로 비교합니다.

## 노트북

| 노트북 | 내용 |
|---|---|
| [01_maxcut.ipynb](notebooks/01_maxcut.ipynb) | Max-Cut: 평균장 경사하강, Goemans–Williamson, 담금질 기법과 QAOA 비교. 기울기 비용, 측정 잡음, 배런 플래토 포함 |
| [02_regression.ipynb](notebooks/02_regression.ipynb) | 1차원 회귀: 신경망, 푸리에 최소제곱과 변분 회로 비교. 회로와 푸리에 급수의 동등성, 측정 잡음 속 학습, 주파수 인코딩 포함 |
| [03_linear_system.ipynb](notebooks/03_linear_system.ipynb) | 선형계 Ax = b: 켤레기울기법, VQLS, HHL 비교. VQLS 비용과 잔차의 동등성, 조건수, 측정·읽기 비용, 지수 가속의 조건 포함 |

## 실행

```bash
pip install -r requirements.txt
jupyter lab notebooks/
```

양자 회로는 NumPy로 직접 시뮬레이션하므로 양자 하드웨어나 별도 양자 라이브러리가 필요 없습니다.
