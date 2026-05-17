# 🚁 Phenomics-AirSim-Research

> **AirSim & Unreal Engine 5 기반 가상 물류 환경 농산물 충격 파손 감지 및 디지털 페노믹스 분석 연구**

---

## 📌 연구 개요 (Research Overview)
본 연구 프로젝트는 **Digital Botany and Phenomics** 과정의 일환으로 기획된 학술 연구 과제 공간입니다.  
실제 유통(Cold-Chain) 차량의 물리적인 충격 및 도로 상태 시나리오를 Unreal Engine 5 가상 공간에 매핑하고, **Microsoft AirSim 드론 및 자율주행 모빌리티 시뮬레이터**를 활용해 가상 박스 낙하/충격에 의한 손상 정도를 컴퓨터 비전(Canny Edge, GLCM 텍스처 분석 등) 및 물리 가속 센싱 데이터로 측정하여 품질 평가지표를 예측 설계합니다.

---

## 🔬 핵심 연구 목표 (Key Research Goals)
1. **가상 센서 연동**: AirSim 내 탑재된 관성측정장치(IMU), 가속도 센서, 카메라 스트림을 이용해 물류 이송 로봇의 실시간 흔들림 및 낙하 가속도 측정.
2. **에지 AI 물류 손상 예측**: 카메라 영상 처리(Canny, GLCM) 및 Deep Learning 모델을 융합하여 외부 물류 박스 크랙/훼손 상태를 정밀 픽셀 수준에서 예측하는 알고리즘 검증.
3. **디지털 Twin 연계**: 가상 시뮬레이션 센서 이벤트와 실제 물리 유통망 실측 데이터의 갭(Sim-to-Real) 극복 분석.

---

## 📂 폴더 구조 (Folder Structure)
* `scripts/` : AirSim API Python 클라이언트 연동 스크립트 모음 (드론 자율 비행, 가상 센서 패킷 수집, 카메라 프레임 실시간 저장).
* `README.md` : 본 페노믹스 융합 연구의 로드맵과 이론적 수확 후 관리 품질 기준 가이드라인.

---

## 🛠️ 연구 구동 가이드 (Quick Start)

### 1. AirSim API 클라이언트 라이브러리 설치
```bash
pip install airsim numpy opencv-python
```

### 2. Unreal Engine 가상 물류 맵 실행
* Unreal Engine 5 상에서 AirSim 플러그인이 결합된 물류 저장고 및 배송 도로 맵 프로젝트를 로드하고 Play를 클릭합니다.

### 3. 센서 수집 및 드론 제어 스크립트 실행
```bash
cd scripts
python airsim_sensor_logger.py
```

---

## 🎓 학술 정보
* **연구 주제**: Edge AI 기반 실시간 물류 상자 훼손 감지 및 디지털 페노믹스 연계 모델
* **소속**: 전북대학교 농업기계공학과 / 석사과정 한성민
* 📧 **Contact**: `yuyu6243@gmail.com`
