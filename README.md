# NESIAC 홈페이지

https://nesiac-studio.github.io 에 올라가는 NESIAC 사이트입니다. GitHub Pages로 무료 호스팅합니다.

## 파일 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 사이트 한 페이지 (디자인, 문구, 스크립트) |
| `data/projects.json` | 프로젝트 목록. 관리자 화면에서 고칩니다 |
| `admin/index.html` | 관리자 화면 (https://nesiac-studio.github.io/admin/) |
| `img/` | 로고, 메인 이미지(`img/h/`), 프로젝트 썸네일(`img/t/`) |

## 관리자 화면 사용법

1. https://nesiac-studio.github.io/admin/ 에 들어갑니다.
2. GitHub 토큰을 넣고 **연결**을 누릅니다. 토큰은 그 브라우저에만 저장됩니다.
3. **+ 새 프로젝트**를 누르고 유튜브 링크를 붙여 넣습니다. 썸네일과 영상은 자동으로 연결됩니다.
4. 제목, 광고주, 카테고리, 크레딧을 채우고 **확인**을 누릅니다.
5. 위쪽의 **사이트에 저장**을 누르면 1~2분 뒤 사이트에 반영됩니다.

- 순서: ↑ ↓ 버튼. 목록 순서대로 사이트에 나옵니다. 새 프로젝트는 맨 위에 들어갑니다.
- 메인 화면 롤링: 편집에서 "메인 화면 롤링에 넣기"를 켭니다. 고해상도 이미지가 없으면 유튜브 최대 해상도 썸네일을 씁니다.
- 숨기기: 지우지 않고 사이트에서만 감춥니다.
- `note`에 "private or deleted"라고 적힌 프로젝트는 예전 유튜브 영상이 비공개나 삭제 상태입니다. 영상을 다시 올리고 링크를 넣으면 정상으로 나옵니다.

## 토큰 만들기 (한 번만)

1. GitHub 오른쪽 위 프로필 → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**
2. Resource owner: **NESIAC-STUDIO**, Repository access: **Only select repositories** → `nesiac-studio.github.io`
3. Permissions → Repository permissions → **Contents: Read and write**
4. 만든 토큰(`github_pat_...`)을 복사해서 관리자 화면에 넣습니다.

조직 설정에서 토큰 승인을 요구하면, NESIAC-STUDIO 조직 Settings → Personal access tokens → Pending requests에서 승인합니다.

## 사이트 켜기 (처음 한 번)

저장소 **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save.
