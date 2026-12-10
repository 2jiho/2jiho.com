---
title: 지금까지 해 본 일
date: 2026-12-11 00:00:00 +0900
categories: [소개]
pin: true
description: 제조·차량 현장의 비전 AI부터 3D 스캔 데이터 처리 엔진, 웹 서비스, 개인 프로젝트까지. 지금까지 해 본 일과 쌓은 경험을 모았습니다.
---

제조·차량 현장에 비전 AI를 붙이는 일로 시작해서, 3D 스캔 데이터를 3D 모델로 바꾸는 엔진과 웹 서비스, 데스크톱 도구까지 만들어 왔습니다.
지금은 AI 코딩 에이전트와 함께 개인 프로젝트를 만들고 있습니다.
분야별로 어떤 일을 해 봤는지 정리했습니다. 제목을 누르면 자세한 내용을 볼 수 있습니다.

## 경력 흐름

- **2026.05 – 현재 · 개인 프로젝트**
  브라우저에서 도는 영상 인식 웹앱, 실시간 웹앱, 데스크톱 플러그인, 홈서버 운영
- **2025.08 – 2026.04 · 3D 공간 데이터 스타트업**
  3D 스캔 데이터를 3D 모델로 바꾸는 엔진, 웹 서비스, 데스크톱 도구
- **2019.12 – 2024.01 · 비전 AI 스타트업**
  제조·차량 현장의 비전 AI, 현장 설치 시스템, GPU 서버 인프라.
  대표 바로 아래에서 여러 프로젝트를 이끌며 기술 방향을 정했습니다.

## 분야별 경험

### 컴퓨터 비전·딥러닝

데이터 수집·라벨링부터 물체 검출·이상 감지 모델의 학습과 평가까지 해 봤고, SAM2 같은 최신 분할 모델을 새 문제에 맞게 써 봤습니다.
학습 데이터가 적거나 정상 데이터밖에 없는 조건도 다뤄 봤습니다.

- [적은 데이터로 학습한 부품 핀 검출 모델](/posts/component-pin-detection/) — 제품당 학습 이미지 30장으로 정확도 99.7% 이상
- [정상 영상만으로 장비 이상 감지하기 (석사 연구)](/posts/anomaly-detection-research/)
- [SAM2로 3D 메시를 물체 단위로 나누기](/posts/mesh-object-segmentation/) — 한 단계 처리 230초 → 38초
- [브라우저에서 게임 화면을 읽는 카드 스캐너 (개인 프로젝트)](/posts/browser-card-scanner/) — 서버 없이 브라우저 안에서 인식, 테스트 2,573개

### 엣지·현장 AI 시스템

카메라·렌즈·조명·PC를 골라 현장에 설치하고, 공장 설비(PLC, 사출기)와 연동하고, 작은 AI 보드에서 모델을 실시간으로 돌려 봤습니다.
이 분야 프로젝트들은 대표 바로 아래에서 직접 이끌며 기술 방향을 정했습니다.

- [조립 라인 핀 도착 검출 비전 시스템](/posts/pin-arrival-inspection/) — 설비 통신 지연 200ms → 1ms 미만, 5세트 납품
- [사출 금형을 지키는 AI 감시 키오스크](/posts/mold-monitoring-kiosk/) — 검사 방식 설계, 현장 설치
- [스마트팩토리 이상 감지 데모와 전시](/posts/smart-factory-anomaly-demo/) — 작은 AI 보드 데모 3종, 전시회 출품
- [사고 장면을 스스로 찾아 보내는 AI 블랙박스](/posts/ai-dashcam/) — 작은 AI 보드에서 초당 1장 → 10장, 실제 차량 시험

### 3D 데이터 처리

3D 스캔 데이터(포인트클라우드)를 3D 모델(메시)로 바꾸고, 나누고, 텍스처를 입히는 엔진을 C++로 다시 짜고 최적화해 봤습니다.
큰 데이터를 메모리 한도 안에서 처리하고, 측정한 숫자로 병목을 줄였습니다.

- [포인트클라우드를 3D 메시로 바꾸는 C++ 엔진](/posts/pointcloud-mesh-engine/) — 피크 메모리 -40%, 전체 처리 시간 -21%, 13GB 데이터를 32GB 노트북에서 처리
- [SAM2로 3D 메시를 물체 단위로 나누기](/posts/mesh-object-segmentation/)
- [스캔한 공간과 가전 모델을 로봇 시뮬레이터에 올리기](/posts/scan-to-robot-simulator/) — Isaac Sim 활용 검토, 가전 모델 물리 조인트

### 웹·클라우드 서비스

로그인·결제·클라우드 처리 파이프라인을 갖춘 웹 서비스를 처음부터 만들어 공개해 봤고, 실시간 데이터를 웹에서 보여 주는 앱들을 만들어 봤습니다.

- [포인트클라우드 변환 웹 서비스](/posts/pointcloud-web-service/) — Next.js + Firebase + Cloud Run, 쓰지 않을 때 처리 비용 0
- [차량 인식 결과를 실시간 3D로 보여 주는 지도 앱](/posts/ldm-3d-visualizer/) — Three.js + WebSocket
- [항상 켜 두는 실시간 시세 전광판 (개인 프로젝트)](/posts/realtime-price-board/) — 거래소 8곳 실시간 시세, 13일 동안 44번 릴리스

### 데스크톱 앱·배포

상용 프로그램(Revit)의 플러그인, 개발자가 아닌 사람을 위한 실행 파일, 설치 파일, 자동 빌드·릴리스를 만들어 봤습니다.

- [포인트클라우드를 Revit으로 가져오는 플러그인](/posts/revit-plugin/) — MSI 설치 파일, 자동 빌드, 1.0 배포
- [비개발자용 로컬 포인트클라우드 변환 도구](/posts/local-conversion-tool/) — 실행 파일 하나, 3주 동안 6번 릴리스, 처리 시간 -47%
- [Stream Deck 플러그인 다섯 개 (개인 프로젝트)](/posts/stream-deck-plugins/) — 기기·Windows 기능 제어, 설치 파일 자동 빌드

### 인프라·운영

GPU 서버 선정·설치부터 전력·냉방·네트워크, 모니터링, 장애 복구까지 해 봤고, 클라우드 비용을 분석해 줄여 봤습니다.
집 서버는 백업과 알림, 무인 작업까지 저장소 하나로 관리하고 있습니다.

- [GPU 서버실 구축과 운영](/posts/gpu-server-farm/) — GPU 26장(서버 3대), 전원·온도 관제 대시보드
- [홈서버 운영과 사람 없이 도는 작업 (개인 프로젝트)](/posts/homeserver-ops/) — 지워지지 않는 백업, 무인 작업 생존 확인
- [클라우드와 홈 서버를 묶은 셀프호스팅 AI 서비스 (개인 프로젝트)](/posts/hybrid-cloud-selfhosting/)
- [비전 AI 스타트업에서 한 그 밖의 일](/posts/other-work-2019-2023/) — 사내 장비·IT 관리, 엣지 AI 보드 비교
- [3D 공간 데이터 스타트업에서 한 그 밖의 일](/posts/other-work-2025/) — 회사 홈페이지 이전, 클라우드 비용 정리

### 기획·문서

정부 R&D 과제 신청서·기술설명서와 인증·특허 심사용 문서를 써 봤고, 맡았던 시스템을 다른 사람이 이어받을 수 있게 문서로 넘겨 봤습니다.

- [3D 공간 데이터 스타트업에서 한 그 밖의 일](/posts/other-work-2025/) — 과제 문서, 인증·특허 문서, 인수인계 문서화

## 다뤄 본 기술

| 분야 | 기술 |
|------|------|
| 언어 | Python, C++, C#, JavaScript / TypeScript |
| AI·비전 | PyTorch, TensorRT, OpenCV, 물체 검출, SAM2, 오토인코더, 브라우저 추론(OpenCV.js, ONNX Runtime Web) |
| 3D | 포인트클라우드·메시 처리(C++), Eigen, Three.js, Isaac Sim, USD |
| 웹 | Next.js, React, Svelte, Tailwind, Flask, WebSocket, PWA, Playwright |
| 클라우드 | GCP(Cloud Run, Firebase), AWS, Oracle Cloud, Docker, Podman, Nginx, Linux |
| 엣지 | NVIDIA Jetson, 산업용 카메라·렌즈·조명, PLC 연동(UDP) |
| 데스크톱 | WPF, Revit API, Stream Deck SDK, CMake, vcpkg, Nuitka, MSI, GitHub Actions |
| 개발 방식 | AI 코딩 에이전트(Claude, Codex)와 함께 개발, 자동 테스트·자동 배포 |

## 학력

- 산업인공지능 석사 (2023, 재직 중 병행) — 정상 데이터만으로 장비 영상의 이상을 감지하는 연구
- 전자공학 학사 (2020) — 졸업작품: C++과 OpenCV로 기판 위 저항의 색 띠를 읽어 저항값을 재는 시스템
