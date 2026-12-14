# 통계학입문 실습 과제

- **이름**: 김진우
- **학번**: 2026101009

통계학입문 정규분포(과제 1) 및 단측 Z-가설검정(과제 2)의 Python / R 풀이 저장소입니다.

## 파일 구성

| 파일명 | 언어 | 주제 |
| :--- | :---: | :--- |
| `Assignment1_Python_Student.py` | Python | 과제 1 — 정규분포 (표준화, 확률, 분위수, 확률밀도 그래프) |
| `Assignment1_R_Student.R` | R | 과제 1 — 정규분포 (base R) |
| `Assignment2_Python_Student.py` | Python | 과제 2 — 왼쪽 단측 Z-가설검정 및 기각역 시각화 |
| `Assignment2_R_Student.R` | R | 과제 2 — 왼쪽 단측 Z-가설검정 및 기각역 시각화 (base R) |

---

## 과제 1. 정규분포 — $X \sim N(70, 10^2)$

### 실행 결과

| 문항 | 항목 | 계산 결과 |
| :---: | :--- | :---: |
| 1 | 평균($\mu$), 표준편차($\sigma$) | $\mu = 70,\ \sigma = 10$ |
| 2 | 85점의 Z-score | `1.5` |
| 3 | $P(X \ge 80)$ | `0.158655` (약 15.87%) |
| 4 | $P(60 \le X \le 80)$ | `0.682689` (약 68.27%) |
| 5 | 상위 5% 기준점 (95백분위수) | `86.448536` (약 86.45점) |

### 해석
85점은 평균 70점보다 표준편차의 1.5배만큼 높은 점수이며, 80점 이상을 받을 확률은 약 15.87%입니다. 평균을 중심으로 ±1 표준편차 구간인 60~80점 사이에 전체 응시자의 약 68.27%가 분포하여 정규분포의 경험적 법칙과 일치합니다. 또한 상위 5% 이내에 들기 위해서는 약 86.45점 이상을 받아야 함을 알 수 있습니다.

### 그래프 결과
| Python | R |
| :---: | :---: |
| ![Assignment 1 Python](outputs/assignment1_python.png) | ![Assignment 1 R](outputs/assignment1_r.png) |

---

## 과제 2. 단측 Z-가설검정 — 음료 용량 검정 ($\alpha = 0.05$)

- **귀무가설 ($H_0$)**: $\mu = 500$ (또는 $\mu \ge 500$, 음료의 실제 평균 용량은 500mL이다.)
- **대립가설 ($H_1$)**: $\mu < 500$ (음료의 실제 평균 용량은 500mL보다 작다.)

### 실행 결과

| 문항 | 항목 | 계산 결과 |
| :---: | :--- | :---: |
| 2 | 표준오차 ($SE = \sigma / \sqrt{n}$) | `2.0` |
| 3 | Z-검정통계량 | `-2.0` |
| 4 | 왼쪽 단측 임계값 ($z_{0.05}$) | `-1.644854` |
| 5 | p-value ($P(Z \le -2.0)$) | `0.022750` (약 2.28%) |
| 6 | 검정 결론 | **귀무가설을 기각함** ($p < 0.05$) |

### 해석
36개 음료 표본의 평균 용량이 496mL로 측정되었으며, 검정통계량 $Z = -2.0$은 임계값($-1.645$)보다 작고 p-value는 약 0.0228로 유의수준 0.05보다 작아 귀무가설을 기각합니다. 실제 평균 용량이 500mL라면 이러한 표본평균이 우연히 나올 확률은 약 2.28%에 불과하므로, 유의수준 5%에서 음료의 실제 평균 용량은 표시된 500mL보다 적다고 결론지을 수 있습니다.

### 그래프 결과
| Python | R |
| :---: | :---: |
| ![Assignment 2 Python](outputs/assignment2_python.png) | ![Assignment 2 R](outputs/assignment2_r.png) |

---

## 실행 방법

```bash
# Python
pip install numpy scipy matplotlib
python3 Assignment1_Python_Student.py
python3 Assignment2_Python_Student.py

# R (base R)
Rscript Assignment1_R_Student.R
Rscript Assignment2_R_Student.R
```
