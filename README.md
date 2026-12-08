# 정승한 | Seung Han Jung

정승한의 연구 포트폴리오 사이트입니다. AI 에이전트를 활용한 CFD 격자 연구 데모, 학회 발표, 스터디 자료를 공개합니다.

**https://seunghanjung.github.io/**

---

## 다른 계정 / 다른 Claude 에서 수정하기

사이트의 모든 파일은 이 저장소에 있고, 빌드 과정이 없습니다. GitHub 에 쓰기 권한만 있으면 어느 PC, 어느 Claude 계정에서든 수정할 수 있습니다.

### 1. 권한

- `seunghanJung` GitHub 계정으로 로그인하거나,
- 다른 GitHub 계정이면 저장소 **Settings → Collaborators** 에서 초대받아 쓰기 권한을 받습니다.
- 웹의 Claude Code(claude.ai/code)를 쓸 때는 그 Claude 계정에 GitHub 를 연결하고 이 저장소 접근을 허용합니다.

### 2. 받아서 고치고 올리기

```powershell
gh auth login
gh repo clone seunghanJung/seunghanJung.github.io
cd seunghanJung.github.io
```

이 PC 에 git 이름·이메일이 설정돼 있지 않으면 커밋이 거절됩니다. 저장소 안에서만 설정합니다.

```powershell
git config user.name "Seung Han Jung"
git config user.email "jshan0407@gmail.com"
```

로컬에서 보기 (브라우저에서 http://localhost:8000):

```powershell
python -m http.server 8000
```

올리기:

```powershell
git add -A
git commit -m "무엇을 바꿨는지"
git push
```

`main` 에 push 하면 GitHub Pages 가 1~2 분 뒤 반영합니다. 진행 상황은 `gh run list -L 1` 또는 저장소의 Actions 탭. 이전 화면이 보이면 Ctrl+Shift+R.

### 3. Claude 에게 맡길 때

"seunghanJung/seunghanJung.github.io 저장소를 클론하고 README 부터 읽어줘" 로 시작하면 됩니다. 아래 **지켜야 할 것** 과 **알려진 문제** 를 먼저 보게 하세요.

### 지켜야 할 것

- **IDEA LAB 소속 표기를 넣지 않습니다.** 2026-12 에 연구실을 나와 로고·문구를 모두 뺐습니다 (2026-12-07). 새 자료를 올릴 때도 확인할 것. 예외: `talks/` 의 KSME 발표 PDF 는 학회 게시용 원본을 그대로 올리기로 함 (로고·한양대 메일 포함).
- **연락 이메일은 `jshan0407@gmail.com`** (About · 푸터 두 곳).
- 본문 16 px 기준 (글자 작게 하지 말 것). 긴 한국어 문단에는 `word-break: keep-all` + `text-wrap: pretty`.

### 알려진 문제 (아직 안 고침)

- **모바일에서 첫 화면 배경 영상이 안 나옴.** `index.html` 의 히어로 인라인 스크립트에서 `v.dataset.src720` 이 `undefined` 를 돌려줌 (`data-src-720` 처럼 하이픈 뒤가 숫자면 dataset 키가 `src-720` 그대로 남음). 속성 이름을 `data-src720` 으로 바꾸거나 `v.dataset['src-720']` 로 고치면 됨. 화면 폭 900 px 미만에서만 생김.
- 데스크톱은 47 MB 1080p 배경 영상을 `preload="auto"` 로 바로 받음. 첫 로딩이 무거움.
- `og:` 메타 태그가 없어 메신저에 링크를 붙여도 미리보기 이미지가 안 뜸.

---

## 파일 지도

| 경로 | 내용 |
| --- | --- |
| `index.html` | 사이트 전체. 스타일·스크립트 인라인, 빌드 불필요 |
| `public/demos/` | 배경 영상(1080p·720p·포스터), Research 01·02 녹화 영상과 포스터 |
| `public/talks/` | 발표 표지 이미지 |
| `public/seunghan-jung.jpg` | 프로필 사진 (900×1200) |
| `public/favicon.svg` | 파비콘 |
| `talks/` | 학회 발표 PDF |
| `study/` | 스터디 PDF 6건 |
| `.nojekyll` | GitHub Pages 의 Jekyll 처리를 끔 |
| `app/`, `worker/`, `db/`, `examples/`, `build/`, `drizzle/`, `tests/`, `package.json` 등 | 예전 Vite/Cloudflare Workers 실험 코드. **공개 사이트와 무관** |

관련 저장소: 인터랙티브 데모 https://github.com/seunghanJung/amr-remeshing-agent-demo (→ https://seunghanjung.github.io/amr-remeshing-agent-demo/)

## 페이지 구성

1. 검정 헤더: 텍스트 워드마크 "정승한 Seung Han Jung" + Home | Demo | Talks | Study | About me. 보고 있는 섹션에 밑줄 (맨 아래 스크립트의 `ids` 배열과 `data-nav` 를 같이 고칠 것)
2. 첫 화면: **배경 영상** `public/demos/mesh_gen_hero_1080p.mp4` (1920×1080 CRF 17, 47 MB) 이 기본이고, 화면 폭 900 px 미만·데이터 절약 모드에서는 인라인 스크립트가 `mesh_gen_hero_720p.mp4` (7.6 MB) 로 바꾸려 함 (위 알려진 문제 참고). 내용: ONERA M6 위에 격자 생성 → AMR refine → 표면 Cp → 충격파, 46 s. 포스터 `mesh_gen_hero_poster.jpg`
3. 파이프라인 띠: 배경 영상의 현재 시각에 맞춰 01 Initial mesh / 02 AMR refinement / 03 Surface Cp / 04 Shock wave 가 켜짐 (`timeupdate`, `data-from/data-to` 초 단위. 영상을 바꾸면 같이 고칠 것)
4. 관심 분야 한 줄 (AI Engineering · CFD · Aerodynamic Design)
5. Research 01 (남색, `#demo`): AMR-based CFD Remeshing Agent. 녹화 영상 두 편 (`.media-stack`): `amr-agent-board.mp4` (세 수준 사이클 보드, 27 s) · `amr-agent-3d.mp4` (3D 날개 표면 격자, 19 s). ezCam 녹화를 ffmpeg 로 1600 px·무음·CRF 23 으로 줄인 것. 보드 영상·포스터 왼쪽 위의 연구실 로고는 ffmpeg `drawbox` (0,0,238×43, #F0F6F9) 로 가림. 파란 버튼 → 인터랙티브 데모
6. Research 02 (연회색): SALOME Meshing Agent, `salome-meshing-agent.mp4`
7. Talks (`#talks`): 발표 카드. KSME 2026 구두발표 `talks/2026_KSME_CFD_Meshing_Agent.pdf` (게시용 원본, 35장, 6.1 MB) + 표지 `public/talks/2026_ksme_cover.jpg` (PDF 1쪽을 1280×720 으로 렌더). 새 발표는 `<article class="talk">` 를 복사해 추가. Research 01·02 에 "KSME 2026 talk ↓" 링크
8. Study Materials (`#study`): 줄 목록 6건 (`study/*.pdf`, 새 창). 다운로드 버튼 없이 `PDF ↗` 하나만
9. About me (`#about`): 사진 카드 + 소속(Hanyang University ERICA, Mechanical Engineering)·이메일
10. 검정 푸터: 이름 + 저작권 + 이메일

## 영상 규칙

- 모든 영상은 `autoplay muted loop playsinline` + IntersectionObserver (보일 때만 재생). 브라우저는 음소거 자동재생만 허용.
- 데모 녹화 영상은 해상도가 달라 `.feature-media video` 에 인라인 `style="aspect-ratio: W / H"` 를 줌 (1600/726, 1600/750, 1910/898). 안 주면 위아래 검은 띠.
- 배경 영상은 `object-fit: cover; object-position: 62% 50%` 로 오른쪽 날개가 보이게 자름.
- 영상 원본과 렌더링 스크립트는 GitHub 에 없고 원래 PC 에만 있음: 녹화 원본 `C:\Users\user\Document\ezCam\AMR agent 최종1·2.mp4`, 배경 영상 `C:\ARM_su2_project\v2\results\mesh_gen_video\` (render_mesh_gen_video.py → blend_frames.py → encode_mesh_gen_video.sh). 사이트에 올라간 mp4 를 그대로 쓰는 수정은 어디서든 가능.

## 색상

| 변수 | 값 | 용도 |
| --- | --- | --- |
| `--black` | `#0b0d10` | 헤더·푸터 |
| `--navy` | `#0f213d` | Research 01 블록, 사진 캡션 |
| `--blue` | `#0f52ba` | 포인트 (버튼, 섹션 번호, 링크) |
| `--mist` / `--line` | `#f3f5f8` / `#e1e6ec` | 연회색 블록과 구분선 |
| `--gold` | `#f0c14b` | 사진 캡션 포인트 선 |

## 변경 기록

- 2026-11-09 개편 (검정 헤더, 배경 영상, 파이프라인 띠, 연구 블록)
- 2026-11-23 Research 01 녹화 영상 두 편으로 교체
- 2026-12-07 IDEA LAB 소속 표기 전부 제거 (로고 이미지, 문구, `index.prev.html`, `og.png` 삭제, 영상·PDF 표지 로고 가림, 스터디 PDF 파일명 변경), 이메일 gmail 로 변경
- 2026-12-08 Talks 섹션 추가 (KSME 2026 구두발표), 모바일 메뉴 한 줄로
