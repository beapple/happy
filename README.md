# 해피 종합계산기 — 배포 패키지 (올인원)

계산기 html은 **로직만** 담고, 펫 데이터·탑승 데이터·이미지는 이 폴더에서 **fetch**로 불러온다.
이 폴더(`happy_dist`) 전체가 GitHub 레포(`seowoo1227/happy_dist`)이고 GitHub Pages로 서비스된다.

> 이 폴더는 독립 워크스페이스 **`C:\happy_calc`** 의 일부다.
> - `happy_dist/` (이 폴더, git·배포) · `tools/` (스크립트) · `data/` (베이스라인 `_happy_pets.json`)

## 폴더 구성
| 파일 | 설명 |
|---|---|
| `index.html` | 계산기 (= 해피종합계산기.html 과 동일본). 폴더 URL 루트에서 자동으로 열림 |
| `해피종합계산기.html` | index.html 과 동일(이름만 다름) |
| `petData.json` | **운영자 오류 정정이 모두 반영된 최종 펫 데이터** (약 1212마리) |
| `ride.json` | 탑승 데이터 (RIDE_CHARS, RIDE_PET_CHARS) |
| `version.json` | 업데이트 알림용 버전 (`{"version":숫자,"message":"..."}`) |
| `pet-images/` | 펫 이미지 gif (약 1210개) |

계산기는 로드 시 같은 폴더의 `petData.json` + `ride.json` 을 fetch → UI 렌더. (같은 출처라 CORS 문제 없음)

## 다음 패치(새 펫 추가) — 원클릭
게시판이 신규펫을 맨 앞(최신순)에 올리므로, 아는 펫 나오기 직전까지만 긁어 **신규만** 추가한다.
운영자가 기존펫을 재분류/개명해도 이미지로 식별해 자동으로 걸러진다(예외 검수 없음).

1. `C:\happy_calc\tools\_happy_patch.py` 상단 `COOKIE` 를 홈페이지에서 딴 새 PHPSESSID 로 교체
2. 실행:
   ```
   cd C:\happy_calc\tools
   python _happy_patch.py          # 신규 확인 → 데이터/이미지/빌드/버전업 자동
   python _happy_patch.py --dry    # 신규 목록만 미리보기(변경 안 함)
   ```
3. 배포: `cd C:\happy_calc\happy_dist && git add -A && git commit -m "펫 추가" && git push`
   → GitHub Pages 자동 반영.

### 이미지 없이 데이터만 올라온 신규펫
운영자가 이미지 추가가 늦어 데이터만 있는 펫은 원클릭 패치가 못 잡는다(식별키=이미지).
→ `C:\happy_calc\tools\_happy_add_imageless.py` 로 이름 지정해 추가한다.
   ```
   # 상단 COOKIE / TARGETS(펫 이름) 지정 후
   python _happy_add_imageless.py            # 검색·데이터 확인만
   python _happy_add_imageless.py --apply    # data/_happy_pets.json 에 추가
   python _happy_build.py                     # petData.json 재생성
   ```
   이미지 필드는 빈 값이라 계산기가 **"이미지 준비중" placeholder** 로 렌더한다.
   나중에 이미지가 생기면 `pet-images/` 에 넣고 해당 펫 `img` 를 채운 뒤 재빌드.

## 운영자 오류 정정은 코드가 아니라 빌드에서
운영자 표기 오류/카테고리/탑승 지정 등은 `C:\happy_calc\tools\_happy_build.py` 안에 정정 로직으로 있고,
실행하면 **정정이 반영된 petData.json/ride.json** 이 나온다. (예전처럼 html에 하드코딩하지 않음)

## 로컬 테스트 (중요)
`file://` 로 직접 열면 fetch가 CORS로 막힌다. **반드시 로컬 서버로** 열 것:
```
cd C:\happy_calc\happy_dist
python -m http.server 8899
```
브라우저에서 `http://localhost:8899/` 접속.
