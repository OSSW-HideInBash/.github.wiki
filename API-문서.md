# 🎞️ `POST /gif/inside` - 애니메이션 GIF 생성 API

업로드된 이미지와 (선택적으로) 스켈레톤 JSON을 기반으로 캐릭터 애니메이션 GIF를 생성하고, S3에 업로드된 결과 URL을 반환합니다.

---

## ✅ Endpoint

```
POST /gif/inside
```

---

## 🔒 Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `multipart/form-data` |

---

## 📝 Form Data

| 필드 이름       | 타입                                       | 필수 여부 | 설명                            |
|----------------|--------------------------------------------|-----------|---------------------------------|
| `image`        | File (`.png`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.webp`) | ✅ Yes    | 캐릭터 이미지 파일             |
| `skeleton_json`| File (`.json`)                             | ❌ No      | 사용자 정의 스켈레톤 파일       |
| `index`        | String (정수 문자열)                       | ✅ Yes     | 동작 인덱스 (예: `"0"`)         |

---

## 📤 Response

### ✔️ 성공 (200 OK)

```json
{
  "gif_url": "https://<bucket>.s3.amazonaws.com/<uuid>/video.gif"
}
```

- `gif_url`: 생성된 애니메이션 GIF의 S3 URL

---

### ⚠️ 에러 응답

| 상태 코드 | 설명                                 | 예시 응답                                       |
|-----------|--------------------------------------|------------------------------------------------|
| `400`     | 필수 항목 누락 또는 잘못된 값        | `{"error": "No image file provided"}`<br>`{"error": "Index must be an integer"}` |
| `413`     | 업로드한 파일이 16MB 초과            | `{"error": "File too large"}`                  |
| `408`     | 애니메이션 생성 시간 초과            | `{"error": "Animation generation timed out"}`  |
| `500`     | 서버 내부 에러 또는 S3 업로드 실패   | `{"error": "Animation generation failed"}`     |

---

## ⚙️ 서버 환경 변수

| 이름                   | 설명                             |
|------------------------|----------------------------------|
| `S3_BUCKET_NAME`        | 업로드 대상 S3 버킷 이름         |
| `AWS_ACCESS_KEY_ID`     | AWS 액세스 키                    |
| `AWS_SECRET_ACCESS_KEY` | AWS 비밀 키                      |
| `AWS_REGION`            | (옵션) S3 리전 (기본: `ap-southeast-2`) |

---

## 🔄 처리 흐름

1. 클라이언트가 이미지, 인덱스, (선택 시) 스켈레톤 JSON을 업로드합니다.
2. 서버는 고유 UUID 디렉토리를 생성하고 파일을 저장합니다.
3. 적절한 Python 스크립트(`image_to_animation.py` 또는 `image_to_animation_custom.py`)를 실행합니다.
4. 생성된 `video.gif`를 S3에 업로드합니다.
5. 업로드된 GIF URL을 JSON 형식으로 반환합니다.
6. 임시 파일 및 디렉토리를 정리합니다.

---

## 🧪 요청 예시 (Python `requests` 사용)

```python
import requests

url = "http://<your-server-ip>:5000/gif/inside"
files = {
    "image": open("character.png", "rb"),
    "skeleton_json": open("custom_skeleton.json", "rb")  # 생략 가능
}
data = {
    "index": "0"
}

response = requests.post(url, files=files, data=data)
print(response.json())
```

---
