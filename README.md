# Raw SampleRate Detector

브라우저에서 동작하는 샘플레이트 추정/재작성 도구입니다. 업로드한 오디오의 스펙트럼을 분석하여 대역 컷오프를 찾고, 가장 근접한 표준 샘플레이트를 추정합니다. 추정값으로 고품질 리샘플링한 WAV를 다시 내려받을 수 있습니다.

## 데모
- https://samplerate.huny.dev

## 주요 기능
- 업로드한 오디오 자동 디코드(브라우저 지원 포맷)
- 스펙트로그램 표시: 컨테이너 Nyquist + 1kHz 여유(HEADROOM)로 Y축 스케일링
- 컷오프(점선) 시각화 및 라벨 표시
- 파라미터 조절: FFT 크기, Hop 비율, 에너지 롤오프 비율, 상단 노이즈 %
- 샘플레이트 추정값 표시 및 수동 지정(Override)
- OfflineAudioContext 기반 고품질 리샘플링 → WAV 다운로드
- 파형 미리보기(리샘플된 버퍼 기준)

## 사용 방법
1. 저장소를 클론하거나 ZIP으로 내려받습니다.
2. `index.html`을 브라우저에서 엽니다. (권장: 정적 서버로 열기)
   - Node.js가 있다면:
     ```bash
     npx http-server -p 5173
     # http://localhost:5173 접속
     ```
   - Python이 있다면:
     ```bash
     python -m http.server 5173
     # http://localhost:5173 접속
     ```
3. 오디오 파일을 업로드하고 파라미터를 조절하여 분석합니다.
4. 필요 시 수동 샘플레이트를 지정하고 WAV로 다운로드합니다.

## 개발 정보
- 빌드 스텝 없음. 단일 페이지(`index.html`)로 동작합니다.
- UI/아이콘: `favicon.svg` (주파수/사인파 느낌의 아이콘)
- 최신 Chromium/Edge에서 테스트 권장 (Web Audio API 사용)

## GitHub Pages 배포 (요약)
1. 이 디렉터리를 GitHub 저장소로 푸시합니다.
2. 저장소 Settings → Pages → Build and deployment에서 "Deploy from a branch" 선택
3. Branch를 `main`, 폴더는 `/root`로 설정하면 `https://<USER>.github.io/<repo>`로 배포됩니다.
4. 커스텀 도메인을 쓰려면 DNS CNAME을 설정하고, 필요 시 저장소 루트에 `CNAME` 파일을 추가하세요.

## 라이선스
- MIT License — 자세한 내용은 `LICENSE` 파일을 참고하세요.
