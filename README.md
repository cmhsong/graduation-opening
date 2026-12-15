# 졸업식 오프닝 화면

빔프로젝터·대형 화면에 띄우는 졸업식 오프닝 / 식순 진행 화면입니다. 설치 없이 브라우저에서 바로 열립니다.

## 쓰는 법

| 키 | 동작 |
|---|---|
| 마우스 클릭 · → · Space · Enter · PageDown (프리젠터 리모컨) | 다음 화면 (영상 화면에서 Space는 재생·일시정지) |
| 마우스 오른쪽 버튼 · ← · PageUp | 이전 화면 |
| E | 설정 열기/닫기 |
| W | 화면 편집 (끌어서 이동, 두 번 눌러 글자 수정, 크기 조절) |
| F | 전체 화면 |
| O | 식순 전체 화면으로 |
| C | 꽃가루 |
| M | 배경 음악 재생/정지 |
| Home / End | 첫 화면 / 마지막 화면 |

화면 순서: 오프닝 → 식순 전체 → 순서별 화면(영상이 있으면 영상) → (졸업생 명단) → 축하 화면

## 설정 (E)

- **기본 정보**: 학교명, 졸업 회차, 날짜, 시간, 장소, 문구
- **식순**: 순서 추가·삭제·이동, 담당자, 순서별 영상(영상 파일 또는 유튜브 영상·재생목록·채널 주소), 여러 줄 한꺼번에 입력
- **영상·음악**: 배경 영상, 배경 음악(음악 파일 또는 유튜브 주소 — 유튜브 공식 플레이어로 재생하며 인터넷 필요)
- **화면**: 화면 비율(16:9, 4:3, 16:10, 21:9, 꽉 채우기, 직접 입력), 글꼴 크기 비율, 색 테마, 화면 편집
- **추가 기능**: 금빛 입자, 테두리, 꽃가루, 시작 카운트다운, 시계, 진행 표시줄, 다음 순서 미리 보기, 졸업생 명단
- **저장소**: 설정을 이름 붙여 여러 개 저장·불러오기·덮어쓰기·삭제, 파일로 저장·불러오기

설정은 브라우저(localStorage)에, 영상·음악 파일은 브라우저(IndexedDB)에만 저장됩니다. 어떤 내용도 서버로 전송되지 않습니다.

## 사용한 오픈소스 (`vendor/`)

| 이름 | 용도 | 라이선스 |
|---|---|---|
| [anime.js](https://github.com/juliangarnier/anime) 3.2.2 | 글자 등장 애니메이션 | MIT |
| [tsParticles](https://github.com/tsparticles/tsparticles) (slim) 4.6.0 | 금빛 입자 배경 | MIT |
| [canvas-confetti](https://github.com/catdad/canvas-confetti) 1.9.4 | 꽃가루 | ISC |
| [Noto Serif KR](https://github.com/notofonts/noto-cjk) ([Fontsource](https://github.com/fontsource/font-files)) | 한글 글꼴 | OFL-1.1 |
| [Cormorant Garamond](https://github.com/CatharsisFonts/Cormorant) (Fontsource) | 영문 글꼴 | OFL-1.1 |

모든 라이브러리와 글꼴을 저장소에 포함해, 인터넷이 끊겨도(폴더째 내려받아 `index.html`을 열어도) 동작합니다.
