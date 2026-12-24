# 담아 · DamaCapture

**캡처한 화면에 이메일이나 얼굴이 들어갔나요?** 담아는 공유하기 전에 PC에서 민감 정보를 찾아 가릴 수 있는 광고 없는 오픈소스 Windows 캡처 도구입니다.

**[최신 버전 다운로드](https://github.com/nimdalkr/damacapture/releases/latest)** · [v1.1.0 ZIP 바로 받기](https://github.com/nimdalkr/damacapture/releases/download/v1.1.0/DamaCapture-1.1.0-win-x64.zip) · [제품 소개](https://fiveovertwo.xyz/ko/products#dama)

Windows 10 1809 이상 · x64 · 압축을 풀고 `DamaCapture.exe` 실행

![담아 편집기에서 예시 이메일을 감지하고 QR 코드 링크를 표시한 화면](https://github.com/nimdalkr/damacapture/releases/download/v1.1.0/dama-01-sensitive.png)

## 이런 작업에 써보세요

- **보내기 전 민감 정보 가리기** — 얼굴, 이메일, 전화번호, 카드번호, API 키를 PC에서 감지합니다. 직접 모자이크, 블러, 완전 가리기도 할 수 있습니다.
- **복사할 수 없는 화면에서 글자 꺼내기** — Windows 내장 OCR로 읽은 글자를 이미지 위에서 드래그해 복사합니다. 글자 캡처 단축키로 편집창을 거치지 않고 클립보드에 넣을 수도 있습니다. [OCR 화면 보기](https://github.com/nimdalkr/damacapture/releases/download/v1.1.0/dama-02-ocr-ai.png)
- **같은 화면 반복 캡처하기** — 영역·창·전체 화면·스크롤 캡처를 지원합니다. 이전 영역 다시 캡처는 앱을 다시 켜도 마지막 영역을 기억합니다.
- **캡처 편집해서 바로 넘기기** — 화살표, 텍스트, 도형, 치수를 넣고 결과물을 메신저나 문서로 드래그할 수 있습니다. 화면에 고정한 이미지는 클릭이 통과하게 할 수 있고, 캡처 속 QR 코드는 PC에서 읽어 링크를 표시합니다.
- **자주 쓰는 작업 자동화하기** — 지정 폴더에 바로 저장하고 같은 캡처에서 가리기를 적용하면 저장된 파일도 갱신합니다. Windows 시작 시 트레이 실행, PrtSc 등 전역 단축키, 오래된 기록 정리, 밝은·어두운 테마를 지원합니다. ChatGPT·Claude·Gemini에 붙여넣을 내용도 복사할 수 있습니다.

## 처음 써보기

1. [최신 릴리스](https://github.com/nimdalkr/damacapture/releases/latest)의 Assets에서 `DamaCapture-버전-win-x64.zip`을 받습니다.
2. 압축을 풀고 `DamaCapture.exe`를 실행합니다.
3. **새 캡처**를 눌러 영역을 고르고, 편집창에서 필요한 부분을 가린 뒤 **복사** 또는 **저장**을 누릅니다.

릴리스 노트에서 변경 내역과 ZIP의 SHA-256을 확인할 수 있습니다. 오류나 개선 의견은 [GitHub Issues](https://github.com/nimdalkr/damacapture/issues)에 남겨 주세요. 담아가 작업에 도움이 됐다면 GitHub에서 스타로 응원해 주세요.

## English

DamaCapture is an ad-free, open-source Windows screenshot editor. It can detect sensitive details such as faces and email addresses on your PC, extract selectable text with Windows OCR, and capture scrolling content or your last selected region. [Download the latest release](https://github.com/nimdalkr/damacapture/releases/latest), unzip it, and run `DamaCapture.exe`. Requires Windows 10 version 1809 or later, x64.

## 빌드

.NET 10 SDK가 필요합니다.

```powershell
dotnet build -c Release
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o dist
```

자체 검증은 `dotnet bin\Release\net10.0-windows10.0.19041.0\DamaCapture.dll --self-test`를 실행하고 같은 폴더의 `self-test-result.json`을 확인합니다.

## 라이선스

Copyright (C) 2026 Five Over Two

[GPL-3.0](LICENSE). 외부 구성요소는 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)를 보세요.

담아·FOT 이름과 마크, ChatGPT·Claude·Gemini 이름은 각 소유자의 상표이며 GPL-3.0 적용 대상이 아닙니다.
