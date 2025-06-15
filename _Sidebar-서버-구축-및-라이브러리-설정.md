## 1. OpenGL 개요 및 환경 문제

- OpenGL은 2D/3D 그래픽을 그리기 위한 크로스 플랫폼, 크로스 언어 API.
- GPU 기반 고속 렌더링 가능, 게임, 시뮬레이션, CAD 등에 널리 사용됨.
- AnimatedDrawings 프로젝트는 공식적으로 macOS, Ubuntu (18.04 기준)에서만 지원.

---

## 2. 환경 문제 및 오류

- **환경**
  - AWS EC2 서버: Ubuntu 22.04 / 24.xx 버전
  - 로컬 테스트: Windows WSL Ubuntu 22.04.05 LTS

GLFWError: (65544) b'X11: The DISPLAY environment variable is missing'
AttributeError: 'NoneType' object has no attribute 'decode'
- 원인
- OpenGL 컨텍스트 생성 실패
- DISPLAY 환경 변수 미설정 (특히 X11 환경 없는 headless 환경에서 발생)
- 가상환경(`conda activate animated_drawings`)이 아닌 일반 pip 설치 시 의존성 미설치

---

## 3. 문제 원인 분석

- Ubuntu 18 이상의 버전(Ubuntu 22.04)에서도 정상 동작 가능하다는 사용자 경험 다수 존재.
- 실제 문제는 환경 변수와 OpenGL 관련 라이브러리, 특히 `libosmesa6` 등 필수 패키지 미설치 및 conda 가상환경 미사용.
- 가상환경 내에서 패키지가 설치되지 않으면 OpenGL 렌더링에 필요한 라이브러리를 못 찾음.

---

## 4. 해결 방법

- **기본 해결**
- Ubuntu 시스템 업데이트
- conda 가상환경 활성화 후 의존성 설치 (`animated_drawings` 환경 내)
- 필수 패키지 설치 예: `sudo apt install libosmesa6`
- `conda activate animated_drawings` 후 실행

- **GPU 미사용 EC2 환경(Headless) 특수 처리**
- GPU 없는 환경에서는 OpenGL 직접 사용 불가 → Mesa(OpenGL 소프트웨어 구현체)를 사용해 Headless 렌더링 수행
- `mvc_cfg.yaml` 파일에 아래 설정 추가 필요:
  ```yaml
  view:
    USE_MESA: True
  ```
- 기존 `annotations_to_animation` 함수 내 자동 생성되는 설정에는 `USE_MESA` 옵션이 빠져 있었음 → 수동 추가 필요

---

## 5. 추가 고려 사항 및 작업 흐름

- **자동 설정 파일 생성 및 실행 흐름**
- 원본 PNG 파일을 특정 디렉토리에 넣음
- `annotations_to_animation` 실행 시 해당 디렉토리에 `mvc_cfg.yaml` 및 `video.gif` 생성
- gif 파일명은 현재 모두 `video.gif`로 고정 → 필요 시 이름 변경 및 반환 기능 구현 필요

- **EC2 서버 디스크 용량 문제**
- 렌더링 시 생성되는 중간 파일 용량 고려하여 서버 용량 확장 필요

- **Headless 환경 검은 화면 문제**
- `USE_MESA: True` 옵션 미설정 시 발생
- 해당 옵션을 config에 추가하여 문제 해결 가능

---

## 6. 요약 및 권장 조치

| 문제점                    | 원인                                      | 해결책                                         |
|--------------------------|-----------------------------------------|------------------------------------------------|
| OpenGL context 생성 실패  | DISPLAY 환경 변수 없음, X11 미설치       | X 서버 설치 또는 `USE_MESA: True` 설정 추가     |
| AttributeError 'decode'  | OpenGL 버전 조회 실패 (None 반환)         | 필수 라이브러리 설치 및 conda 가상환경에서 실행 |
| 라이브러리 미설치         | pip 설치 후 의존성 누락                   | conda 환경 활성화 후 의존성 재설치              |
| Headless 검은 화면 문제   | 소프트웨어 렌더링 설정 누락               | `mvc_cfg.yaml`에 `view: USE_MESA: True` 추가    |
| GPU 미사용 EC2 환경 문제 | GPU 없고 Mesa 설정 미흡                   | Mesa 사용 설정 및 환경변수 재점검                |

---

### 참고: `annotations_to_animation` 내 config 생성 예시

```python
mvc_cfg = {
  'scene': {'ANIMATED_CHARACTERS': [animated_drawing_dict]},
  'controller': {
      'MODE': 'video_render',
      'OUTPUT_VIDEO_PATH': str(Path(char_anno_dir, 'video.gif').resolve())
  },
  'view': {
      'USE_MESA': True  # Headless 소프트웨어 렌더링 활성화
  }
}


