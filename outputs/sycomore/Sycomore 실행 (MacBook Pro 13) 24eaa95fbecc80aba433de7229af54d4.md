# Sycomore 실행 (MacBook Pro 13)

- Apple M2칩
- 메모리 = 8GB

## sycomore 최적 환경

1. Ubuntu 20.04 또는 22.04 LTS (x86_64)
2. Python 3.10 이상 + GCC 9~11 조합
3. Docker 기반 빌드도 가장 문제 없이 동작

## Dockerfile 내용

```jsx
FROM ubuntu:22.04

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y \
    build-essential cmake git wget curl \
    libboost-all-dev libeigen3-dev libfmt-dev \
    python3-dev python3-pip python3-numpy pybind11-dev \
 && pip3 install --no-cache-dir matplotlib \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/local/src

# xtl
RUN git clone --branch 0.7.5 https://github.com/xtensor-stack/xtl.git && \
    cd xtl && mkdir build && cd build && \
    cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF && \
    make -j"$(nproc)" && make install

# xtensor
RUN git clone --branch 0.24.6 https://github.com/xtensor-stack/xtensor.git && \
    cd xtensor && mkdir build && cd build && \
    cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF && \
    make -j"$(nproc)" && make install

# xsimd
RUN git clone --branch 11.1.0 https://github.com/xtensor-stack/xsimd.git && \
    cd xsimd && mkdir build && cd build && \
    cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF && \
    make -j"$(nproc)" && make install

# xtensor-python
RUN git clone --branch 0.26.1 https://github.com/xtensor-stack/xtensor-python.git && \
    cd xtensor-python && mkdir build && cd build && \
    cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF && \
    make -j"$(nproc)" && make install

# sycomore (C++ + Python 모듈까지)
RUN git clone https://github.com/lamyj/sycomore.git && \
    cd sycomore && rm -rf tests examples && \
    mkdir build && cd build && \
    cmake .. \
      -DCMAKE_PREFIX_PATH=/usr/local \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF \
      -DBUILD_TESTING=OFF -DBUILD_EXAMPLES=OFF && \
    cmake --build . --target libsycomore -j"$(nproc)" && \
    cmake --build . --target pysycomore -j1 && \
    cmake --install . && \
    ldconfig || true

ENV LD_LIBRARY_PATH=/usr/local/lib
# ENV PYTHONPATH=/usr/local/lib/python3.10/site-packages  # 보통 불필요

RUN rm -rf /usr/local/src/*
WORKDIR /
```

## Docker 빌드 과정

![스크린샷 2025-08-13 오후 3.47.30.png](Sycomore%20%EC%8B%A4%ED%96%89%20(MacBook%20Pro%2013)%2024eaa95fbecc80aba433de7229af54d4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-08-13_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.47.30.png)

![스크린샷 2025-08-13 오후 3.47.38.png](Sycomore%20%EC%8B%A4%ED%96%89%20(MacBook%20Pro%2013)%2024eaa95fbecc80aba433de7229af54d4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-08-13_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.47.38.png)

1. **Sycomore 모듈 import**
    - import sycomore as s 로 C++ 기반 Sycomore를 Python에서 불러옴.
    - from sycomore import units as u 로 단위 변환 유틸 가져옴.
2. **물리 파라미터 설정**
    - T1 = 1.0, T2 = 0.1 (초 단위) → 종/횡 이완 시간
    - R1 = 1/T1, R2 = 1/T2 → 이완율로 변환 (Hz 단위)
    - water = s.Species(R1, R2) → 해당 T1/T2 특성을 가진 조직 모델(물) 정의
3. **EPG(Extended Phase Graph) 모델 초기화**
    - m = s.epg.Regular(water) → 기본 Regular EPG 스핀 상태 초기화
    - m.states.shape 로 현재 스핀 상태 벡터의 크기 출력 (처음엔 (1,3))
4. **RF 펄스 및 시간 경과 시뮬레이션**
    - m.apply_pulse(30*u.deg) → 30° RF 펄스 적용
    - m.apply_time_interval(10e-3*u.s) → 10ms 시간 경과 적용
5. **상태 변화 확인**
    - 다시 m.states.shape 출력 → 스핀 상태 변화 여부 확인

## 빌드하면서 오류점 → 해결

- **호스트가 ARM(M2)** 이라 AVX 등 x86 SIMD와 파이썬 바이너리 ABI 차이로 충돌 가능 → **Docker의 --platform linux/amd64 강제**로 해결.
- *xtensor 생태계(xtl/xsimd/xtensor/xtensor-python)**를 **소스 빌드 + /usr/local**에 설치하여 **헤더 경로 꼬임 해결**.
    
    (초기에 /usr/local/include/xtensor/containers/... 미탐지/버전 불일치 이슈 → 전부 동일 접두 경로에 설치해 해결)
    
- **pybind11 모듈/NumPy 헤더 감지**는 Ubuntu 22.04 기본 패키지 + python3-numpy로 해결. 별도의 PYTHONPATH 없이도 인식됨.
- **pysycomore 링크/플러그인 빌드 에러**는 LTO/잡서버 이슈를 피하려고 **j1로 파이썬 모듈만 단일 스레드 빌드**해서 해결.
- 런타임엔 /usr/local/lib가 기본 탐색에 잡히지만, 환경차를 고려해 LD_LIBRARY_PATH=/usr/local/lib를 설정해 안전장치 추가.

# sycomore 역할

1. 기본 역할
    1. Bloch 방정식 시뮬레이션
        1. MRI에서 원자핵(주로 수소)의 자화 벡터가 RF 펄스, 자기장, 이완에 의해 시간에 따라 어떻게 변화하는지 계산
        2. MRI 신호가 어떻게 감쇠(T2 decay)되고 회복(T1 recovery)하는지 재현
    2. 실험 조건별 신호 생성
        1. 입력 : 시퀀스(예: Spin Echo, Gradient Echo, CPMG 등), T1/T2 값, RF 펄스 각도, Gradient 값
        2. 출력 : 시간에 따른 복소 신호(진폭 + 위상), 혹은 k-space epdlxj
2. 구체적으로 알아내는 것
    1. sycomore을 실행하면 다음과 같은 데이터를 얻을 수 있음
        
        
        | **알아내는 항목** | **의미** |
        | --- | --- |
        | **Echo train** (에코열) | 각 반복에서 수신되는 MRI 신호의 크기·위상 |
        | **T₂ decay 곡선** | 시간 경과에 따라 신호가 얼마나 빨리 줄어드는지 |
        | **T₁ recovery 곡선** | 자화가 얼마나 빨리 원래 상태로 회복되는지 |
        | **스핀 상태 벡터** | 각 시점에서 (Mx, My, Mz) 벡터 값 |
        | **Gradient 영향** | k-space에서의 신호 위치 변화 |
        | **시퀀스 최적화 결과** | 펄스 각도, 간격, 반복 횟수 등에 따른 신호 차이 |
3. Sycomore의 장점
    - **C++ 기반 → 고속 계산**
    - **Python 바인딩 → 분석·시각화·다른 코드와 연동 쉬움**
    - **다양한 모델**
        - Regular EPG, Discrete EPG, Matrix Formalism 등
        - 다양한 MRI 시퀀스 실험 가능
    - **Spin Dynamics를 가상 실험**처럼 돌려볼 수 있음

---

1. **조직 맵(phantom) 만들기**
2. **시퀀스(FA, TE, TR, phase‑encode, readout) 정의**
3. **각 라인(ky)별 신호 합성 → k‑space 채우기**
4. **IFFT로 이미지 재구성**

Sycomore는 “스핀의 시간적 진화(이완/펄스/디페이징)”를 잘 해줘. 반면 **위치 의존 위상(=기울기에 의한 e^{-i2π k·r})은 네가 공간격자에 곱해서 합산**해야 해. 즉, “Bloch/EPG로 ‘크기와 위상’이 시간에 따라 어떻게 바뀌는가”는 Sycomore에게 맡기고, “**그걸 픽셀 좌표별로 위상 부여해서 합성(k‑space)**”은 우리가 묶는 구조다.

---

## **전체 흐름(간단 GRE 2D 예시)**

- **입력**
    - 2D 격자: (Nx, Ny) 좌표망, 각 voxel의 **PD, T1, T2** 맵(전완근이면 근육/지방/혈관 등 마스크로 값 할당)
    - 시퀀스: flip angle(FA), **TE**, **TR**, **FOV**, 매 라인별 ky 인덱스
- **각 ky 라인에 대해**
    1. Sycomore로 해당 **TE 시점의 스핀 트랜스버스 신호(복소)**를 구함
        - Species(R1=1/T1, R2=1/T2), m = s.epg.Regular(species)
        - m.apply_pulse(FA) → m.apply_time_interval(TE) → S0 = m.echo
        - 이 값은 **조직 고유의 시간적 감쇠(이완/펄스 효과)**를 반영
    2. 공간 위상 부여: 각 voxel 위치 r=(x,y)에 **phase = −2π(kx x + ky y)** 곱함
        - readout 동안 kx가 스윕되니, kx 샘플마다 phase가 달라지고 그걸 합산하면 **k‑space 라인**이 됨
    3. voxel별 signal_voxel = PD * S0 * exp(-i*2π*(kx*x + ky*y)) 합산 → kspace[ky, kx]
- 모든 ky 채우면 np.fft.ifft2(kspace) → 이미지

> EPG(Regular)로 SE/CPMG 같은 것도 가능. 위상은 동일하게 **exp(-i2πk·r)**로 얹는다.
> 

> “진짜 gradient 파형까지 시간해상도로” 하고 싶으면 isochromat/Discrete 모델이나 전용 풀‑웨이브폼 시뮬레이터(TurboBloch/JEMRIS)가 더 자연스럽다.
> 

---

## **바로 돌릴 수 있는 최소 예제 (Docker 안에서)**

전제: 이미지에 **matplotlib**가 없으면 설치 1줄만 추가해서 한 번에 실행해.

```jsx
docker run --rm --platform linux/amd64 -v "$PWD":/out sycomore:amd64 \
  bash -lc "python3 - <<'PY'
import numpy as np
import matplotlib.pyplot as plt
import sycomore as s
from sycomore import units as u

# ----- 1) 전완근 '장난감' 팬텀 (2D) -----
Nx, Ny = 128, 128
FOVx, FOVy = 0.16, 0.16  # 16 cm
x = (np.arange(Nx)-Nx/2)/Nx*FOVx
y = (np.arange(Ny)-Ny/2)/Ny*FOVy
X, Y = np.meshgrid(x, y, indexing='xy')

# 근육/지방 두 개 마스크 (원형+테두리)
R = np.sqrt(X**2 + Y**2)
muscle = R < 0.055
fat    = (R >= 0.055) & (R < 0.07)

# PD/T1/T2 맵 (초간단 값)
PD  = np.zeros((Ny, Nx), float)
T1  = np.zeros_like(PD); T2 = np.zeros_like(PD)
PD[muscle]=1.0; T1[muscle]=1.2; T2[muscle]=0.050
PD[fat]   =0.7; T1[fat]   =0.35; T2[fat]   =0.080
# 나머지는 공기(0)

# ----- 2) 시퀀스 파라미터 (GRE) -----
FA = 15*u.deg
TR = 0.02*u.s
TE = 0.008*u.s

# k-space 좌표 (균일 샘플)
kx = np.fft.fftfreq(Nx, d=FOVx/Nx)  # cycles/m 값
ky = np.fft.fftfreq(Ny, d=FOVy/Ny)
kx, ky = np.fft.fftshift(kx), np.fft.fftshift(ky)

kspace = np.zeros((Ny, Nx), dtype=np.complex128)

# ----- 3) 라인마다 신호 합성 -----
for j, kyv in enumerate(ky):
    # TE 시점의 조직별 기본 신호(S0) 계산: Sycomore로 '시간적 변화' 얻기
    # (조직 종류별로 한 번만 계산해서 매핑하는 방식으로 최적화 가능)
    S0 = np.zeros((Ny, Nx), dtype=np.complex128)
    for mask, (t1, t2, pd) in [
        (muscle, (1.2, 0.050, 1.0)),
        (fat,    (0.35, 0.080, 0.7)),
    ]:
        if not np.any(mask): continue
        R1 = (1.0/t1)*u.Hz
        R2 = (1.0/t2)*u.Hz
        sp = s.Species(R1, R2)
        m = s.epg.Regular(sp)
        m.apply_pulse(FA)
        m.apply_time_interval(TE)
        S_echo = complex(m.echo)  # 복소 스칼라
        S0[mask] = pd * S_echo

    # 해당 ky 라인의 각 kx 샘플
    phase_y = np.exp(-1j*2*np.pi*kyv*Y)   # y방향 위상
    obj_ky  = S0 * phase_y                # y위상까지 반영된 객체

    # kx 방향 합성(= x축 Fourier)
    # sum_r obj(r) * exp(-i2π kx x)
    # → 각 kx에 대해 exp(-i2π kx X)를 곱해 적분; 여기선 합산
    for i, kxv in enumerate(kx):
        phase_x = np.exp(-1j*2*np.pi*kxv*X)
        kspace[j, i] = np.sum(obj_ky * phase_x)

# ----- 4) IFFT → 복소 영상 -----
img = np.fft.ifft2(np.fft.ifftshift(kspace))
magnitude = np.abs(img)
magnitude /= magnitude.max() + 1e-12

plt.figure(figsize=(5,5))
plt.imshow(magnitude, cmap='gray', origin='lower', extent=[x[0], x[-1], y[0], y[-1]])
plt.title('Simulated GRE magnitude (toy forearm)')
plt.xlabel('x (m)'); plt.ylabel('y (m)')
plt.colorbar()
plt.tight_layout()
plt.savefig('/out/forearm_gre.png', dpi=150)
print('Saved: /out/forearm_gre.png')
PY"
```

> 만약 matplotlib이 없다고 나오면, 위 명령 앞에 pip install matplotlib -q 한 줄만 끼워 넣으면 된다:
> 

> bash -lc "pip install matplotlib -q; python3 - <<'PY' ..."
> 

---

## **포인트 정리**

- **Sycomore = 시간적 스핀 물리(이완/펄스/EPG)를 정확히** → m.echo 같은 **기본 신호 스칼라**를 얻는다.
- 공간 위상(**gradient에 따른 위치 위상**)은 **exp(-i2π k·r)** 로 **격자에 곱해서 합산**하여 **k‑space**를 채운다.
- 위 예제는 **GRE**의 “최소동작 예시”. **SE/CPMG**도 같은 방식으로 가능(단, Sycomore에서 refocusing 펄스 흐름만 바꾸면 됨).
- “진짜 gradient 파형/읽기창(ADC)까지 세밀 재현”하려면, Sycomore의 다른 모델(isochromat/Discrete) 또는 **TurboBloch/JEMRIS**처럼 파형 구동형 엔진이 더 잘 맞는다.