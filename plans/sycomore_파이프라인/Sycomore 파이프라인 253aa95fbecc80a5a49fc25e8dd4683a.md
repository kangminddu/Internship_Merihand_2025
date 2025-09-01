# Sycomore 파이프라인

### 1. 표면 메시 → voxel화

- 손 외형(OBJ/STL/PLY)을 3D 격자로 rasterize
- 파이썬에서 trimmest, pyvista/VTK로 손쉽게 됨
- 결과 : label/마스크 볼륨(뼈/근육/힘줄 등 세그멘트 ID)

### 2. 물성 맵 만들기

- label별로 T1, T2, PD, (있으면 B0, B1+) 값을 할당 → 3D 맵 (T1(x,y,z), T2(x,y,z), PD…)
- 필요 시 이방성/이질성은 텍스처처럼 가중치 필드로 추가

### 3. 시퀀스 정의 & 신호 합성 (Sycomore 사용)

- 원하는 시퀀스(Spin-Echo, GRE, EPG 기반 TSE 등) 파라미터 (TE, TR, flip 등) 세팅
- 각 voxel에 대해 Sycomore로 echo 시점의 복소신호 Mxy를 계산
- 그 신호를 k-space 샘플링 규칙(카르테시안 라인, EPI, 라디얼 등)에 맞게 누적
- (코일 모델을 쓰면) coil sensitivity map 곱한 뒤 코일별 K-space 생성 → SENSE/GRAPPA로 합성

### 4. 재구성

- 카르테시안이면 IFFT(2D/3D). 비카르테시안이면 NUFFT/그리딩
- 복소영상 → magnitude/phase 저장, 윈도우/노이즈/PSF 적용 가능

### 5. 후처리/렌더링

- 슬라이스 추출, MPR/VR, 윈도우/레벨, PNG/PGM/NIfTI로 출력