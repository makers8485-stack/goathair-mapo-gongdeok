# 고트헤어 마포공덕점 공식 홈페이지

서울 마포구 공덕의 1인 미용실 **고트헤어 마포공덕점(G.O.A.T Hair Mapo Gongdeok)** 공식 홈페이지입니다.
네이버·구글·ChatGPT·클로드·제미나이 같은 검색과 AI 답변에서 출처로 읽히도록, 가격·시술 설명·영업시간·오시는 길·FAQ를 **이미지가 아닌 텍스트와 표**로 작성하고 Schema.org 구조화 데이터를 넣었습니다.

- 라이브: https://makers8485-stack.github.io/goathair-mapo-gongdeok/
- 영문 안내: https://makers8485-stack.github.io/goathair-mapo-gongdeok/en/

## 페이지

| 파일 | 내용 |
|---|---|
| `index.html` | 홈 — 인기 시술 5축(여자 열펌·매직셋팅 / 남자 아이롱펌 / 컷 / 클리닉·염색 / 뿌리볼륨펌), 대표 가격, 시술 사진, 오시는 길, 예약, FAQ 9개, `HairSalon` + `FAQPage` JSON-LD |
| `price.html` | 36개 전체 시술 가격표(펌 16 · 컬러 8 · 컷 6 · 클리닉 3 · 드라이 3)와 예약·결제 규정 |
| `root-perm.html` | 뿌리볼륨펌 상세 — 지그재그 원리, 대상 모발, 시술 순서, 가격, FAQ |
| `en/index.html` | 외국인용 영문 안내 — 가격, 예약(아지비·네이버), 오시는 길 |
| `sitemap.xml`, `robots.txt` | 검색·AI 크롤러용 |

## 수정할 때

1. **가격**: `price.html`의 표와 `index.html`의 대표 가격 표, 그리고 `index.html` `<head>`의 JSON-LD `hasOfferCatalog` 가격을 함께 고칩니다.
2. **영업시간·전화·주소**: 모든 페이지 하단과 JSON-LD에 있으니 검색해서 함께 바꿉니다.
3. **사진**: `assets/img/`에 넣고 `width`/`height`와 `alt`를 반드시 채웁니다. 얼굴이 나온 사진은 고객 동의를 받은 것만 씁니다.
4. **확인 날짜**: 각 페이지 하단 "가격·시술 정보 최종 확인" 날짜를 갱신합니다.
5. **CSS 수정 시**: 모든 페이지의 `assets/css/style.css?v=6` 숫자를 올려 캐시를 갱신합니다.
6. **사진 출처 원칙(2026-12-08 확정)**: 시술 사진은 ① 네이버 플레이스·네이버예약에 실제 등록된 사진(스타일 탭·앨범)과 ② 원장이 직접 보낸 최신 촬영본만 씁니다. 개인 폴더의 옛 사진(`goathair_photos/perm07`·`perm09` 등)과 `nb10`은 쓰지 않습니다. 뿌리볼륨펌에는 전체 웨이브 사진을 쓰지 않습니다.

## 사진 출처 (2026-12-08 교체본)

| 사이트 파일 | 원본 | 시술 |
|---|---|---|
| `hero-wave.jpg` | 네이버 플레이스 스타일 ‘레이어드 루즈펌’ | 여자 디지털펌(대표 컷) |
| `card-women-perm.jpg` | 네이버 플레이스 스타일 ‘레이어드히피펌’ | 여자 열펌 |
| `card-men-perm.jpg` | 네이버 플레이스 스타일 ‘필러스 아이롱펌’ | 남자 아이롱웨이브펌 |
| `card-women-cut.jpg` | 네이버 플레이스 앨범 ‘여자컷’ 사진(nb04) | 레이어드·디자인 컷 |
| `card-clinic.jpg` | 원장 촬영 클리닉 영상 컷(2026-12-06) | 손상모 클리닉 |
| `card-root-perm.jpg` | 아지비 ‘뿌리펌’ 메뉴 사진(네이버 플레이스 앨범 nb05) | 뿌리볼륨펌 |
| `gallery-long-wave.jpg` | 원장 신규 촬영(2026-12-08 IMG_8876) | 여자 레이어드 웨이브 |
| `gallery-magic-setting.jpg` | 네이버 플레이스 스타일 ‘긴머리 레이어드 로우펌’ | 매직셋팅 |
| `gallery-bob-perm.jpg` | 네이버 플레이스 스타일 ‘러프펌’ | 단발 펌 |
| `gallery-men-perm.jpg` | 네이버 플레이스 스타일 ‘필러스 아이롱펌’ | 남자 아이롱웨이브펌 |
| `gallery-men-cut.jpg` | 네이버 플레이스 앨범 ‘남자 스타일링’ 사진(nb07) | 남자 댄디컷 |
| `gallery-women-cut.jpg` | 네이버 플레이스 앨범 ‘여자컷’ 사진(nb04) | 여자 레이어드·태슬컷 |
| `gallery-color.jpg` | 네이버 플레이스 스타일 ‘이너블리치’ | 염색 |
| `gallery-root-perm.jpg` | 아지비 ‘뿌리펌’ 메뉴 사진(네이버 플레이스 앨범 nb05) | 뿌리볼륨펌 |

제거한 사진: `hero-volume-perm.jpg`, `volume-perm-texture.jpg`(`goathair_photos/perm05` 유래), `men-wave-perm.jpg`, `men-perm-texture.jpg`(`perm20` 유래), `men-dandy-cut.jpg`, `hush-layer-cut.jpg`, `short-crop-cut.jpg`, `clinic-shine.jpg`(모두 12-08 이전 구성).

## 참고

- 36개 메뉴와 가격은 네이버예약 ‘지원 원장’ 메뉴(2026-12-06 조사) 기준입니다.
- 주소: 서울 마포구 토정로35길 1, 2층 · 전화 010-2740-8485 · 매일 10:00–20:00(예약 마감 19:30) · 연중무휴
