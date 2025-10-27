# 🖐️ MediaPipe Hand Detector

이 프로젝트는 **MediaPipe**와 **OpenCV**를 활용하여 **손 랜드마크(손가락 관절)**를 실시간으로 감지하고 시각화하는 예제입니다.  
웹캠 혹은 동영상 파일을 입력으로 받아 손의 움직임을 추적합니다.

---

## 🚀 주요 기능

- 실시간 손 감지 및 추적  
- 최대 2개의 손 인식  
- 손 랜드마크(21개 포인트) 및 연결선 표시  
- 웹캠 또는 영상 파일 입력 지원  

---

## 🧰 설치 방법

### 1. Python 환경 준비

Python 3.8 이상이 설치되어 있어야 합니다.  
(가상환경 사용을 권장합니다.)

```bash
python -m venv venv
source venv/bin/activate     # macOS / Linux
venv\Scripts\activate        # Windows
