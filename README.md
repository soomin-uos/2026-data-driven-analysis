# 2026-data-driven-analysis

서울시립대학교 대학원 **데이터기반공학해석** (2026-2학기, 담당 이수일 교수) 과제 연구노트입니다.
교재는 Brunton & Kutz, *Data-Driven Science and Engineering* 2/e 이며, 매 주차의 과제를 Jupyter 노트북 한 개로 정리합니다.

각 노트북은 같은 구성을 따릅니다.

1. **주차 내용 정리** — 강의노트·교재의 핵심 식과 결론 요약, 손계산 예제의 코드 검산
2. **과제 문항별 풀이** — 문제 → 코드 → 실행 결과 → 해석 순서
3. **개인 탐구문제** — 연구 데이터(정전 구동 CNT 공진기의 FRC, HBM 주기해)에 그 주의 방법을 적용
4. **AI 사용 명세** — LLM에 던진 질문 로그와, 교재와 대조해 틀렸거나 보완한 지점

> 노트북은 실행 결과(그림·표)가 저장된 상태로 올려 두었으므로 GitHub에서 바로 볼 수 있습니다.
> 렌더링이 안 되면 [nbviewer](https://nbviewer.org)에 파일 URL을 붙여 넣으세요.

---

## 주차별 과제

| 주차 | 폴더 | 주제 | 과제 내용 |
|:---:|---|---|---|
| W02 | [`Week02/`](Week02) | SVD · PCA · POD, Fourier · Wavelet (Ch.1–2) | A. 절단 SVD를 자기 사진에 적용 · B. Code 1.10 변형(잡음별 경판정 vs 누적합) · D. CNT FRC 주기응답 스냅샷 행렬의 SVD/POD, V_AC 앙상블에서 isola 탄생–소멸 시각화 |
| W04 | [`Week04/`](Week04) | 희소성 · 압축센싱 · 희소회귀 · 모델선택 (Ch.3–4) | 1. §3.5 LASSO 예제 재현(LS · LASSO CV/1-SE · de-bias · STLSQ) · 2. 배포 풀이 오류 7건 찾기 · 3. CNT 운동방정식의 희소 복원(STLSQ, CV·AIC·BIC, 외삽·잡음 실험) |
| W05 | [`Week05/`](Week05) | 동적 모드 분해 DMD (Ch.7.1–7.2, ℓ₁·CVX 보충) | 1. 원기둥 후류 DMD(r=21) 그림 5·표 재현 + CVX 설치 확인(`w05_cvx_check.m`)과 Code 3.2 ℓ₁ 풀이 비교 · 3. CNT 공진기 과도응답의 지연좌표 DMD — SVHT 랭크, 고유값→주파수·감쇠비(선형화·Hill–Floquet 대조), 외삽, 한계 |
| W06 | [`Week06/`](Week06) | Koopman 연산자 · 확장 DMD (Ch.7.4–7.5) | 1. (7.82) 계의 사전 D1–D4 eDMD(표 5·그림 11–12) · 2. 배포 풀이 오류 6건 · 3. CNT 공진기 과도응답의 eDMD — 가진 고조파·Floquet 지수 복원, 닫히지 않는 항, 여러 끌개 한계 |
| W07 | [`Week07/`](Week07) | SINDy · HAVOK (§7.3, §7.5) | 1. b02 cubic oscillator에서 DMD·eDMD·SINDy의 new IC 오차와 λ 다섯 값의 항 수 표, b03 Lorenz(Code 7.5) p.278 출력표·new IC 오차 재현, 손계산 예 1·3 검산 · 3. CNT 공진기 과도응답(W06 경우 A)에 SINDy — derivative 두 가지(중심차분/평활)×잡음 비교, library 근거(다항×고조파 vs 물리항 포함), λ sweep knee + 훈련 밖 IC 검증, W06 DMD·eDMD와 표 3 비교, x(t) 하나의 HAVOK |
| W13 | [`Week13/`](Week13) | SSM I — data에서 구하는 2D SSM (Haller §3.1, §5.1; Cenedese 2022) | 3. demo 재현(표 3·4, 그림 2·3) · 4. tcut 표 · 5. 3차/2차 제거 NMTE · 6. noise별 계수 민감도 · 7. 절차 한 쪽 정리 · 8. CNT 공진기의 Step 1–3(fixed point·d·delay embedding)과 적용 한계 |

### Week02 — SVD · POD
- `W02_SVD_POD.ipynb` — 과제 1회차 Part A
- `mongehodu.jpg` — 과제 A에서 절단 SVD를 적용한 사진
- 데이터 행렬 X: 각 연속점의 HBM 계수로 재구성한 한 주기 파형(256점) × FRC 연속점(5,445개). main 가지는 3모드, isola 가지는 6모드로 99.9 % 에너지.

### Week04 — 희소회귀
- `W04_SparseRegression.ipynb` — 과제 1회차 Part B
- 같은 HBM 데이터에서 x, ẋ, ẍ를 해석적으로 재구성하고 16개 후보항 라이브러리로 STLSQ. main 가지에서 참 모델의 6항을 계수 오차 10⁻⁸로 복원, isola 가지는 HBM 절단 잔차(1.5 %) 때문에 실패하는 이유를 분석.

### Week05 — DMD
- `W05_DMD.ipynb` — 과제 2회차 Part A
- `w05_cvx_check.m`, `w05_code32_data.mat`, `w05_cvx_result.mat` — MATLAB CVX 설치 확인과 basis pursuit 풀이(노트북이 읽어 비교)
- 원기둥 후류 데이터 `VORTALL.mat`(103 MB)은 용량 제한으로 미포함 — `dynamicslab/databook_python/DATA/`에서 받아 노트북 폴더에 두면 1(b)가 실행됨

### Week06 — Koopman · eDMD
- `W06_Koopman_eDMD.ipynb` — 과제 2회차 Part B
- `w06_solution_bugs.m` — 문제 2의 배포 풀이 원문
---

### Week07 — SINDy · HAVOK
- `W07_SINDy_HAVOK.ipynb` — 과제 3회차 Part A (문항 2 제외)
- 같은 CNT 모델의 강제 과도응답에 물리항 F = V²/(y_PI−x)^0.68을 후보로 넣은 library로 SINDy를 돌리면 7항으로 운동방정식이 계수까지 복원되고(test 오차 10⁻⁶, 훈련 밖 큰 진폭에서도 10⁻⁵), 다항 library(50열)는 전기력 급수 절단 때문에 sparse하지 않아 외삽에 실패. HAVOK은 x(t) 하나로 iΩ_d(주기해)와 Floquet 쌍 −0.084 ± 3.394i(W06과 일치)를 되찾음. 외부 데이터 불필요(식을 적분해 생성).

### Week13 — SSM I: data에서 구하는 2D SSM
- `W13_SSM.ipynb` — 과제 5회차 (따라 하기 3–6, 연구노트 7–8; 복습 문항 1·2 제외)
- 강의 demo(`demo_w13_ssm_from_data.m`)를 numpy로 옮겨 두 spring의 질량 ring-down에서 SVD + least squares 두 번으로 SSM을 맞추고 노트의 표 3·4를 재현(α −0.6235, NMTE 0.22 % vs linear 8.6 %). tcut·다항 차수·측정 noise가 결과를 어떻게 틀어뜨리는지 표로 정리(noise에는 R의 3차 계수가 먼저 흔들림). CNT 공진기에 Step 1–3을 적용: fixed point는 정전 처짐 x_eq = 0.0395(pull-in saddle 0.489), 1-DOF 모델은 d = 2 = n, 센서가 x(t) 하나라 delay embedding p = 5 필요 — 실제로 돌려 NMTE 0.15 %·softening backbone 확인. FRC·isola(forced 응답)는 14주차 Step 7–9의 몫. 외부 데이터 불필요(식을 적분해 생성).
## 실행 환경

- Python 3.10+, `numpy` · `scipy` · `pandas` · `matplotlib` (추가 패키지 없이 실행되도록 LASSO · STLSQ · k-겹 CV · AIC/BIC를 직접 구현)
- 개인 탐구문제의 원본 데이터(`result_0819/` HBM 계수 CSV)는 연구 저장소에 있어 이 저장소에는 포함하지 않았습니다. 노트북 첫 셀의 `DATA_DIR`을 바꾸면 재실행할 수 있습니다.

## 데이터 출처

개인 탐구문제의 데이터는 본인 연구(정전 구동 CNT 캔틸레버 공진기의 비선형 주파수 응답과 isola 탐색, MSD Lab)에서 BifurcationKit.jl + deflated continuation으로 계산한 HBM 주기해입니다.
