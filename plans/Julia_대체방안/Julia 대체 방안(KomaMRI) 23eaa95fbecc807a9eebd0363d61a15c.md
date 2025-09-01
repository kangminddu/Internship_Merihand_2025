# Julia 대체 방안(KomaMRI)

# 라이센스 제한되지 않는 오픈소스

1. scanhub-mri-bloch-simulator
    1. 라이센스 = BSD3
    2. 상업용 프로젝트에 적합하고, Unity나 Python 기반 시스템으로 통합하는데 문제가 없는 오픈소스
    3. Bloch equation 기반
    4. multi-pool, relaxation heterogeneity 같은 고급 기능은 없음
    5. 고성능 시뮬레이션에는 적합 X (NumPy 기반 + 고급 기능 부족) → 커스터마이징 필요
2. TurboBloch(MIT) → 제일 추천하지만 python + unity 연동을 위한 wrapper 작업 별도로 해야됨
    1. C++ 기반 Bloch 방정식 시뮬레이터로, MATLAB MEX 래퍼도 제공하며, pTx(병렬 전송) 시뮬레이션도 지원.
    2. python 바인딩은 없지만 확장성 높음
    3. 성능은 6개중 top
    4. 하지만 unity연동 할때는 힘듬
3. namalkanti/bloch-simulator-python (Brian’s MATLAB MEX Bloch 시뮬레이터와 동일)
    1. 스탠포드 대학의 Brian Hargreaves 교수가 만든 MATLAB MEX Bloch 시뮬레이터 기반 
    2. 이를 python에서 사용할 수 있게 만든 버전
    3. 심볼명 bloch를 통해 import bloch 형태로 사용할 수 있고, 내부적으로 C 기반 확장을 사용해 성능도 확보
    4. python 3.7 기준의 개발
    5. 추천 X (macOS, Linux 동작 확인 보고 있지만, Windows 테스트 X)
4. BMCTool (Bloch-McConnell 시뮬)
    1. 특징 : Python 기반 Bloch-McConnell 모델(pools 교환) 시뮬레이터. Pulseq seq 및 YAML config 사용
    2. 라이선스 : MIT
    3. 적합도 : multi-pool, 교환 모델이 필요한 경우 유용
    4. 성능 6개중 2등
    5. unity 연동할 때 힘듬
5. Sycomore
    1. 라이선스 : CeCILL-B (BSD 유사, 상업적 활용 가능)
    2. 특징 : C++ 기반 + Python 바인딩 제공, EPG/EPG-I 모델 포함
    3. 장점 : Python 통합 용이, 상업적 사용 가능, Bloch 기반 신호 시뮬레이션 안정적
    4. 한계 : MRI 이미지 생성 기능 없음 (신호 계산까지만 제공)

| **대안** | **설명** | **성능** |
| --- | --- | --- |
| **TurboBloch** | C++ 기반 고성능, pTx, MATLAB 지원 | 매우 좋음 (CPU) |
| **BMCTool** | multi-pool 교환 모델, NumPy 기반 | 중간 |
| **sycomore** | xtensor 기반 C++, Python 바인딩 가능 | 좋음 (설정 복잡) |

## 최종 : 현재 단계에서는 sycomore을 사용하는게 최적으로 보임

- MRI 시뮬레이터 같은 경우는 특히 전완근 모델일 경우에는 voxel 이 많아 CPU 병렬 또는 GPU가 필요할 수 있음 → 그러기 위해서는 C++ 이나 Julia 가 최적
- 그런 이유에서 (코드 통합 + 연산 속도) 측면에서 sycomore이 젤 낫다고 판단
- 요약
    - **“시뮬레이터 코어는 C++로 고성능 구현되어 있고, Python 바인딩으로 쉽게 외부 시스템과 연결할 수 있도록 한 구조”**
- sycomore 구성 요약
    
    
    | **구성 요소** | **설명** |
    | --- | --- |
    | **C++ Core** | sycomore::Simulator, BlochSimulator, Species, Pulse 등 고성능 MRI 시뮬레이션 클래스 제공 |
    | **Python 바인딩** | pybind11 기반으로 C++ API 대부분을 Python에서 사용 가능하도록 래핑 |
    | **의존성** | xtensor, xtensor-python, Boost, HDF5 등 |
    | **특징** | Spin dynamics, relaxation, gradient 등 Bloch 모델 핵심 기능 구현 |
    | **라이선스** | **CeCILL-B** → LGPL 유사, **상업용 사용도 허용** (단, 원본 공개 필요 없음) |
- 장점
    - C++ 수준의 성능 확보
    - Python에서 쉽게 import 가능 ( ex. import sycomore)
    - 커스터마이징 가능
    - MRI 코어만 빠르게 계산하고 나머지는 Python으로 통합 가능