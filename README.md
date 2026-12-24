# 담아

앞으로도 광고가 들어갈 일 없는 오픈소스 윈도우 캡처 프로그램.

## 주요 기능

- **캡처와 가리기**: 영역·창·전체 화면·스크롤 캡처와 이전 영역 다시 캡처, 모자이크·블러·완전 가리기와 주석(치수 표기 포함). 글자는 이미지 위에서 바로 입력하고 다시 고칩니다.
- **민감 정보 자동 감지**: 얼굴과 이메일·전화번호·카드번호·API 키를 PC 안에서 찾아 한 번에 가립니다.
- **텍스트 추출과 AI에서 편집하기**: Windows 내장 OCR로 읽은 글자를 이미지 위에서 드래그로 골라 복사하고, 글자 캡처 단축키로 화면의 글자만 바로 복사합니다. ChatGPT·Claude·Gemini에 붙여넣도록 복사할 수도 있습니다.
- **QR 코드 링크**: 캡처 속 QR 코드를 PC 안에서 읽어 옆에 말풍선으로 띄웁니다. 웹 주소면 브라우저에서 열고, 그 밖의 내용은 복사합니다.
- **폴더에 바로 저장**: 캡처하자마자 폴더에 저장하고, 그 캡처를 가리면 같은 파일도 따라 갱신해 가리기 전 이미지가 남지 않습니다.
- **바로 넘기기**: 편집 결과를 다른 앱으로 끌어다 놓고, 화면 위에 고정한 이미지는 클릭이 통과하게 둘 수 있습니다.
- **늘 켜 두기**: Windows 시작 시 트레이에서 실행, PrtSc를 포함한 전역 단축키, 오래된 기록 자동 정리, 밝은·어두운 테마.

## 지원 환경

Windows 10 1809 이상, x64

## 다운로드

[최신 GitHub 릴리스](https://github.com/nimdalkr/damacapture/releases/latest)의 Assets에서 `DamaCapture-버전-win-x64.zip`을 받으세요. 압축을 푼 뒤 `DamaCapture.exe`를 실행하면 됩니다. 변경 내역과 ZIP의 SHA-256은 릴리스 노트에 있습니다.

[Five Over Two 제품 페이지](https://fiveovertwo.xyz/ko/products#dama)에서도 내려받을 수 있습니다.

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
