# AudioStter TA (iMM-6C Pink Noise Time Alignment)

Dayton Audio **iMM-6C** USB-C 측정 마이크와 **핑크노이즈**를 이용해 차량 DSP 타임얼라이먼트(TA)와 크로스오버 위상 합산을 정밀하게 튜닝하는 오프라인 단일 파일 PWA 웹 앱입니다.

## 주요 기능

- **실시간 위상 합산 (Phase RTA):** 외부 기기에서 일반 핑크노이즈를 재생하며 `1/3 Oct` 스무딩 RTA, `Hold` 기준선 고정, 크로스오버 대역 평균 변화량(`Delta dB`) 대형 HUD로 정위상 합산(+dB) 및 역위상 Null(-dB) 검증
- **자동 TA 측정 (Auto-Trigger GCC-PHAT):**
  - 외부 기기 재생용 **3.8초 고정 시드 핑크노이즈 WAV** 다운로드 (`L`: Start 듀얼톤 `4k+6.5kHz` + 타이밍 기준 버스트 + End 듀얼톤 `3k+5kHz`, `R`: 2.0초 고정 시드 핑크노이즈)
  - 실시간 **Goertzel 듀얼톤 감지기**로 Start/End 신호 자동 인식 및 녹음 트리거
  - **GCC-PHAT 정밀 연산 (`v1.1.0`):** 48 kHz 표준 템플릿 + Lanczos-4 자동 리샘플링(44.1/48/96 kHz 호환), 3점 포물선 서브샘플 보간, 직접음 우선(First-Arrival) 반사파 가드, IR 극성(`+`/`-`) 표시 및 수동 미세 보정 슬라이더
- **가상마이크 (Simulator):** 실제 마이크 연결 없이도 가상 DSP 딜레이 시뮬레이터 및 가상 외부 기기 WAV 스트리밍으로 전체 기능 테스트 가능
- **iMM-6C 보정 & 세션 저장:** Dayton Audio 캘리브레이션(`.txt`/`.cal`) 로드, 기온 기반 음속 보정, Helix 0.02ms 스텝 변환, 측정 세션 JSON 저장/불러오기

## GitHub Pages 배포 방법

1. 이 저장소 파일(`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`)을 GitHub 리포지토리에 푸시합니다.
2. GitHub 리포지토리 **Settings → Pages → Build and deployment**에서 Branch를 `main` / `/ (root)`로 선택 후 저장합니다.
3. 발급된 `https://<아이디>.github.io/<리포지토리명>/` 주소에 안드로이드 Chrome으로 접속하면 HTTPS 환경에서 iMM-6C 마이크 권한 및 **홈 화면에 추가(PWA 설치)**를 바로 사용할 수 있습니다.
