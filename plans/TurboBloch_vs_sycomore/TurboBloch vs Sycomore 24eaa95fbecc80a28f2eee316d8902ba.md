# TurboBloch vs Sycomore

**1.  설계 철학·목적**

| **항목** | **TurboBloch** | **Sycomore** |
| --- | --- | --- |
| **개발 목적** | **풀 타임도메인(Full-waveform) Bloch 시뮬레이션** — Gradient, RF, off-resonance, pTx까지 직접 파형 기반으로 시뮬레이션 | **EPG(Extended Phase Graph)·Isochromat 모델 중심**— 시퀀스를 “이벤트 단위”(RF, gradient, free precession)로 구성해 계산 |
| **입력 형태** | RF/Gradient를 포함한 **샘플단위(Time-sampled)** 파형 (MATLAB MEX, C++ API) | 이벤트(펄스, 시간간격, gradient) 순서 지정 — Python에서 함수 호출 형태 |
| **대상 문제** | 고정밀 시퀀스 해석, 파형 최적화, pTx B1 맵 기반 계산 | EPG 분석, 기본 Bloch dynamics, 교육·모델 검증 |
| **결과물** | 시간축 전체 magnetization 벡터, coil 수신 신호(k-space 라인까지 가능) | 시점별 상태벡터(states)와 echo 값(스칼라/배열) |
1. 성능 - 병렬화

| **항목** | **TurboBloch** | **Sycomore** |
| --- | --- | --- |
| **언어** | C++ (SIMD·OpenMP 최적화), MATLAB MEX 제공 | C++(xtensor 기반) + Python 바인딩(pybind11) |
| **병렬화** | CPU 멀티코어 + SIMD, GPU 지원 없음(기본) | CPU 멀티스레드(SIMD 지원), GPU 없음 |
| **속도** | 풀 샘플 타임스텝 계산에도 빠름 — 수십만 isochromat × ms 단위 시퀀스 처리 가능 | 이벤트 기반이라 “짧은 시퀀스·EPG”는 매우 빠름, 하지만 풀 파형 시뮬엔 비효율적 |
1. 기능 지원

| **기능** | **TurboBloch** | **Sycomore** |
| --- | --- | --- |
| RF 파형 직접 적용 | ✅ (Amplitude/Phase time series 그대로) | ⚠ (단순 펄스는 지원, Arbitrary 파형은 제한적) |
| Gradient 파형 직접 적용 | ✅ | ⚠ (기본 gradient 이벤트만) |
| pTx (parallel transmit) | ✅ | ❌ |
| B0 inhomogeneity | ✅ | ✅ |
| Diffusion | ❌ | ⚠ (확장 필요) |
| Multi-pool (교환 모델) | ❌ | ❌ |
| EPG 분석 | ⚠ (Full Bloch로 구현 가능) | ✅ (Regular, Discrete EPG 구현) |
1. 개발 - 통합 측면

| **항목** | **TurboBloch** | **Sycomore** |
| --- | --- | --- |
| **Python 연동** | ❌ (직접 pybind11 등으로 바인딩해야 함) | ✅ 바로 import sycomore |
| **Unity 연동** | C++ DLL로 바로 가능, 속도 유리 | Python→C# 연결 필요(속도 희생) |
| **설치 난이도** | 중간 (CMake 빌드, 의존성 적음) | 다소 높음(xtensor 계열, Boost, pybind11 필요) |
| **라이선스** | MIT (제약 거의 없음) | CeCILL-B (LGPL 유사, 상용 사용 가능, 코드 공개 의무 없음) |
1. 정리
- **TurboBloch**
    - **장점**: 고성능, 풀 타임샘플 지원, pTx·Gradient 직접 시뮬 가능 → “진짜 시퀀스 실행기”
    - **단점**: Python 지원 없음(바인딩 필요), 교육·단순 EPG 분석에는 과함
    - **추천 상황**: 복잡한 RF/Gradient 파형까지 있는 **현실 시퀀스** 그대로 시뮬레이션, MATLAB 또는 C++ 워크플로
- **Sycomore**
    - **장점**: Python에서 바로 Bloch/EPG 모델 사용, 연구·교육·기본 시뮬에 빠름, 코드 커스터마이징 쉬움
    - **단점**: Arbitrary 파형 지원 약함, pTx 불가
    - **추천 상황**: EPG 해석, 빠른 프로토타입, Python 기반 데이터 파이프라인과 결합

---

**비유**

- **TurboBloch** = “실제 MRI 하드웨어를 그대로 복제한 엔진” (시간축 샘플 하나하나 계산)
- **Sycomore** = “간략화한 물리모델 계산기” (이벤트 단위로 물리 방정식을 빠르게 푸는 구조)

## 결론

- 현재 상업적 제약이 없는 상태에서 Python으로 직접 통합 가능한 오픈소스 MRI 시뮬레이터는 없음
- 따라서 Sycomore/TurboBloch 같은 고성능 Bloch solver를 이용해 스핀 신호를 얻고,
- python으로 k-space 적산 및 FFT를 구현하여 최종 MRI 이미지를 생성하는 방식으로 진행하는 것이 적절