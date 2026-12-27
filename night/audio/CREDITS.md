# 밤의 쉼 · 수면 소리 음원 출처와 라이선스

`night/audio/`에 들어 있는 MP3 4개의 출처·라이선스·가공 내역입니다.
라이선스는 2026-12-28(Asia/Seoul) 각 원본 페이지에서 직접 확인했으며, 네 파일 모두 **재배포·수정·상업적 이용이 모두 자유롭고 저작자 표시가 필요 없는 CC0 1.0(퍼블릭 도메인 기부)** 또는 직접 생성한 음원입니다.
(CC0이므로 표시 의무는 없지만, 출처를 투명하게 남겨 둡니다.)

## 한눈에 보기

| 파일 | 길이 | 용량 | 원본 | 제작자 | 라이선스 | 저작자 표시 |
|---|---|---|---|---|---|---|
| `rain.mp3` | 45.0초 | 540,961 B (528 KB) | Freesound #688896 "Soft rain in the countryside" | EduFigueres | CC0 1.0 | 불필요 (자발적 표기) |
| `wave.mp3` | 47.0초 | 565,103 B (552 KB) | Freesound #578524 "Calm ocean waves" | SamsterBirdies | CC0 1.0 | 불필요 (자발적 표기) |
| `wind.mp3` | 35.0초 | 420,904 B (411 KB) | Freesound #547472 "WIND - 1" | SamuelGremaud | CC0 1.0 | 불필요 (자발적 표기) |
| `brown.mp3` | 40.0초 | 481,105 B (470 KB) | 직접 생성 (ffmpeg `anoisesrc=color=brown`) | 심리상담센터 리나온 | 자체 생성 · CC0 상응 | 불필요 |

- 인코딩: 네 파일 모두 MP3 (MPEG-1 Layer III), 44.1 kHz, 스테레오, 96 kbps (libmp3lame joint stereo), ID3v2.3 태그 포함.
- 음량: 통합 음량 약 **-19.3 ~ -19.5 LUFS**, 최대 트루피크 -2.5 ~ -7.0 dBFS (수면용으로 부드러운 음량). 재생 시 앱의 음량 슬라이더 기본값 35%면 약 -28 LUFS 수준.
- 루프: 네 파일 모두 끝과 시작이 이어지도록 **등파워(quarter-sine) 크로스페이드 2.0~2.5초**로 이어 붙였고, `<audio loop>`로 반복 재생하면 매끄럽게 이어집니다.

## 1. rain.mp3 — 빗소리

- **원본**: Freesound #688896, "Soft rain in the countryside"
  - 원본 페이지: https://freesound.org/people/EduFigueres/sounds/688896/
  - 제작자: EduFigueres
  - 라이선스: Creative Commons 0 (CC0 1.0 Universal, Public Domain Dedication) — http://creativecommons.org/publicdomain/zero/1.0/
  - 원본 설명: "Soft rain in the countryside" (시골의 부드러운 빗소리, 현장 녹음)
  - 원본 길이: 88.58초, 44.1 kHz 스테레오
- **받은 파일**: Freesound가 공개 제공하는 고음질 미리듣기 MP3(`https://cdn.freesound.org/previews/688/688896_2454586-hq.mp3`, 44.1 kHz 스테레오). 원본 WAV/FLAC 내려받기는 Freesound 로그인이 필요해 미리듣기 파일을 받았고, 같은 음원·같은 CC0 라이선스입니다.
- **가공**: 36.0~83.5초 구간(47.5초) 사용 → 40 Hz 하이패스로 초저역 럼블만 덜어 냄 → 끝 2.5초를 시작 2.5초와 등파워 크로스페이드해 **45.0초 루프** 제작 → loudnorm으로 -19.5 LUFS(트루피크 -1.5 dB 목표) 정규화 → 96 kbps MP3.
  - 구간을 36초 뒤에서 시작한 이유: 원본 34~35초 부근의 저역 소음(먼 차량/바람 성분으로 보이는 80~500 Hz 순간 상승)을 피하고, 음량이 고른 후반부만 쓰기 위해서입니다.
- **결과**: 45.0초, 540,961 B, 측정 -19.3 LUFS / 트루피크 -2.5 dBFS, md5 `8a19310ba0e12b4e68798355a8899c01`

## 2. wave.mp3 — 파도소리

- **원본**: Freesound #578524, "Calm ocean waves"
  - 원본 페이지: https://freesound.org/people/SamsterBirdies/sounds/578524/
  - 제작자: SamsterBirdies
  - 라이선스: Creative Commons 0 (CC0 1.0 Universal) — http://creativecommons.org/publicdomain/zero/1.0/
  - 원본 설명: 미국 워싱턴주 Whidbey Island에서 Zoom H1n 내장 마이크로 녹음한 잔잔한 바다 파도 소리 ("Calm ocean waves" / "This sound loops.")
  - 원본 길이: 179.71초, 48 kHz 스테레오
- **받은 파일**: 고음질 미리듣기 MP3 `https://cdn.freesound.org/previews/578/578524_5487341-hq.mp3`
- **가공**: 12.0~61.5초 구간(49.5초, 파도 주기 5~8초가 고르게 담긴 대목) 사용 → 35 Hz 하이패스 → 파도가 칠 때의 큰 봉우리를 부드럽게 누르기 위해 약한 컴프레서 적용(`acompressor` threshold -27 dB, ratio 1.9, attack 60 ms, release 800 ms, knee 6) → 끝 2.5초를 시작과 등파워 크로스페이드해 **47.0초 루프** → loudnorm -19.0 LUFS 정규화 → 96 kbps MP3.
- **결과**: 47.0초, 565,103 B, 측정 -19.1 LUFS / 트루피크 -2.7 dBFS, md5 `c5ce3a02cf83248dcfc5979674064c50`
- 참고: 원본은 파도가 밀려왔다 빠지는 기복이 커서(LRA 약 13 LU) 그대로 쓰면 밤에 큰 파도 소리가 튑니다. 크로스페이드 루프 뒤 컴프레서로 기복을 약 13 LU→7 LU로 줄여 차분하게 들리도록 했습니다.

## 3. wind.mp3 — 밤바람

- **원본**: Freesound #547472, "WIND - 1"
  - 원본 페이지: https://freesound.org/people/SamuelGremaud/sounds/547472/
  - 제작자: SamuelGremaud
  - 라이선스: Creative Commons 0 (CC0 1.0 Universal) — http://creativecommons.org/publicdomain/zero/1.0/
  - 원본 설명: 프랑스 남부 보클뤼즈(Vaucluse)의 여름날 나뭇잎 사이를 지나는 바람 소리. ZOOM H4N Pro + Rycote Mini Wind Screen으로 녹음.
  - 원본 길이: 23.07초, 44.1 kHz 스테레오
- **받은 파일**: 고음질 미리듣기 MP3 `https://cdn.freesound.org/previews/547/547472_8031303-hq.mp3`
- **가공**: 페이드 인/아웃 구간을 덜어 낸 1.5~21.3초(19.8초)만 사용 → 60 Hz 하이패스 → 같은 대목을 2.0초 크로스페이드로 한 번 더 이어 37.6초로 늘린 뒤 → 다시 끝 2.0초를 시작과 크로스페이드해 **35.0초 루프** → loudnorm -19.0 LUFS 정규화 → 96 kbps MP3.
  - 소리 성격: 400~1,000 Hz에 에너지의 약 66%가 모여 있어 휘파람처럼 날카롭지 않은, 잎을 흔드는 부드러운 바람 소리입니다(측정 스펙트럼 중심 약 780 Hz, 3 kHz 이상은 2% 미만).
- **결과**: 35.0초, 420,904 B, 측정 -19.5 LUFS / 트루피크 -5.3 dBFS, md5 `50037809f58d1dfadb861c1bd174831f`

## 4. brown.mp3 — 브라운 노이즈 (직접 생성)

- **출처**: 녹음 파일이 아니라 **ffmpeg 9.0.2의 `anoisesrc=color=brown` 필터로 새로 만든 소리**입니다. 제3자 녹음·저작물을 전혀 쓰지 않았고, 만든 쪽(심리상담센터 리나온)이 권리를 가지므로 누구나 자유롭게 쓸 수 있습니다(CC0와 같은 조건으로 공개).
- **가공**: 브라운 노이즈 두 채널을 서로 다른 시드(20261228 / 20261229)로 각각 만들어 스테레오로 합침 → 30 Hz 하이패스(들리지 않는 초저역 정리) → 800 Hz 2차 로우패스 두 번(깊고 둥근 저역으로 다듬되, 휴대폰 스피커에서도 들리도록 150~400 Hz 대역을 남김) → 끝 2.5초를 시작과 크로스페이드해 **40.0초 루프** → loudnorm -19.0 LUFS 정규화 → 96 kbps MP3.
- **결과**: 40.0초, 481,105 B, 측정 -19.4 LUFS / 트루피크 -7.0 dBFS, 스펙트럼 중심 약 188 Hz, md5 `d26852f307dcf387f3f45295e11c7169`

## 라이선스 확인 기록

- 확인 시각: 2026-12-28 05:55(KST) 무렵, 각 Freesound 원본 페이지에서 라이선스 링크와 "Creative Commons 0" 표기를 직접 확인했습니다. 확인 기록 원문은 작업 폴더 `work/night-audio-src/license_evidence.txt`에 있습니다.
- CC0 1.0은 저작자가 모든 권리를 포기해 누구든 복제·수정·배포·공연·상업적 이용을 허락 없이 할 수 있는 퍼블릭 도메인 기부 선언입니다. 저작자 표시, 비상업 조건, 동일 조건 공유 조건이 없습니다.
- 사용하지 않은 음원: 유튜브·스트리밍 추출물, CC BY-NC(비상업), CC BY-ND(변경 금지), "무료 사용"이지만 재배포를 금지하는 스톡 사이트 음원.
