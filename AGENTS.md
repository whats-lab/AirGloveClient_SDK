# AirGloveClient_SDK

Spine 앱에서 AirGlove 손 추적(손당 OpenXR 관절 26개)을 받고 손가락 햅틱을 보내는 외부 배포용 클라이언트 SDK. Python·C/C++·C#(.NET) 바인딩을 제공한다. 네이티브 라이브러리는 `AirGloveClient_Core`(내부 레포)에서 빌드되어 이 레포의 `native/`와 패키지에 들어온다.

## 빌드·테스트·실행

```bash
python3 tools/sync_native.py --check                    # native/ 와 패키지 안 바이너리가 같은지 확인 (CI와 동일)
uv build --out-dir dist python                          # Python 패키지(airgloveclient_sdk) 빌드
dotnet pack csharp/AirGloveClient -c Release -o dist    # NuGet 패키지(WhatsLab.AirGloveClient) 빌드
```

예제는 `examples/python`, `examples/csharp`, `examples/isaaccapture`에 있다. API 전체는 `docs/api.md`.

## 디렉터리 구조

- `python/airgloveclient_sdk/`: Python 바인딩 (`_lib/<플랫폼>/`에 네이티브 라이브러리 동봉)
- `csharp/`: C# 바인딩
- `include/airglove_client.h`, `native/<플랫폼>/`: C ABI 헤더와 네이티브 라이브러리
- `docs/`: API·손 데이터 문서
- `tools/sync_native.py`: `native/`의 바이너리를 각 패키지로 복사·검사

## 하지 말 것

- main에 직접 push하지 않는다. 모든 변경은 PR로 올린다.
- `native/`와 `python/airgloveclient_sdk/_lib/`의 바이너리를 직접 고치지 않는다. `AirGloveClient_Core` 릴리스가 올린다.
- C 네이티브 라이브러리 이름(`libairglove_client`, `airglove_client.h`)은 C ABI 이름이라 바꾸지 않는다.

## 배포

`v*` 태그를 push하면 `python.yml`·`csharp.yml`이 Python 패키지와 NuGet 패키지를 빌드해 같은 이름의 GitHub 릴리스에 올린다.
