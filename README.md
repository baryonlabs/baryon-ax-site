# Baryon AX 소개 사이트

공식 주소는 https://baryon-ax.baryon.ai/ 입니다. GitHub Pages가 기본 브랜치의 루트에서 정적 파일을 게시합니다.

영문 소개와 슬라임 지원 및 개인정보 처리방침 경로를 유지합니다. 이전 오픈소스 소개 URL에는 서비스 소개로 연결되는 안내 페이지를 제공합니다.
공식 Baryon AX 서비스 소개 사이트

## 수정과 게시

이 저장소가 공개 사이트의 원본입니다. 슬라임 개인정보 처리방침(`slime/privacy/`)과 지원(`slime/support/`)도 여기서 고칩니다. 비공개 저장소 baryon-ax에서는 자동으로 동기화하지 않습니다.

- 문구를 고칠 때는 PR을 엽니다. `main`에 머지하면 게시됩니다.
- `slime/public/`은 일반인용 공개판 슬라임의 개인정보 처리방침·이용약관·지원(한국어, `en/` 영어)입니다. 오너·회사 서버용 `slime/privacy/`, `slime/support/`와 별개이며, 공개 전까지 홈에서 링크하지 않고 `noindex`, 사이트맵에서 뺍니다. 문구 사본과 스토어 양식 답변은 baryon-ax `docs/appstore/public/`에 있습니다.
- 빌드 단계는 없습니다. 루트의 정적 파일(HTML, `style.css`, `404.html`, `robots.txt`, `sitemap.xml`)을 그대로 내보냅니다.

## Cloudflare Pages로 옮기기

지금은 GitHub Pages가 `main`의 루트를 게시하고, `baryon.ai` 영역(Cloudflare DNS)의 `baryon-ax` 레코드는 `CNAME baryonlabs.github.io`(DNS only)입니다. 아래 순서로 옮기면 끊김 없이 바꾸고, 바로 되돌릴 수 있습니다.

### 1. Pages 프로젝트 만들기

1. Cloudflare 대시보드 → Workers & Pages → Create → Pages → **Connect to Git**.
2. GitHub 연결에서 `baryonlabs/baryon-ax-site`만 허용합니다. Cloudflare GitHub 앱을 조직에 설치하려면 조직 소유자 승인이 필요할 수 있습니다.
3. 설정
   - Production branch: `main`
   - Framework preset: None
   - Build command: 비워 둡니다
   - Build output directory: `/` (저장소 루트)
   - Root directory: 비워 둡니다
4. Save and Deploy. 끝나면 `https://<프로젝트>.pages.dev/`에서 확인합니다.

   ```bash
   curl -sI https://<프로젝트>.pages.dev/ | head -1
   curl -s https://<프로젝트>.pages.dev/slime/privacy/ | grep -c '알림·알람'
   curl -sI https://<프로젝트>.pages.dev/없는-주소 | head -1   # 404.html이 404로 나와야 합니다
   ```

Git 연결 대신 직접 올릴 수도 있습니다(`npx wrangler pages deploy . --project-name <프로젝트>`). 이때는 `main`에 머지해도 자동 게시되지 않습니다.

PR마다 미리보기 주소(`<브랜치>.<프로젝트>.pages.dev`)가 생깁니다. 공개 저장소라 미리보기도 누구나 볼 수 있습니다.

### 2. 도메인 옮기기 (순서 중요)

1. `pages.dev`에서 위 확인이 모두 통과한 뒤에만 진행합니다.
2. DNS를 바꾸기 전에 현재 레코드를 적어 둡니다: `baryon-ax` → `CNAME baryonlabs.github.io`, DNS only.
3. Pages 프로젝트 → Custom domains → **Set up a custom domain** → `baryon-ax.baryon.ai`. 같은 계정의 `baryon.ai` 영역이면 Cloudflare가 기존 `baryon-ax` CNAME을 `<프로젝트>.pages.dev`(Proxied)로 바꾸겠다고 묻습니다. 승인합니다.
4. 상태가 Active가 되고 인증서가 발급될 때까지 기다립니다(보통 몇 분).
5. 확인합니다.

   ```bash
   dig +short baryon-ax.baryon.ai             # Cloudflare 주소가 나와야 합니다
   curl -sI https://baryon-ax.baryon.ai/ | grep -i '^server'   # server: cloudflare
   curl -s https://baryon-ax.baryon.ai/slime/privacy/ | grep -c '알림·알람'
   ```

6. 며칠 문제없이 운영되면 GitHub 쪽을 정리합니다. 저장소 Settings → Pages에서 Custom domain을 지우고 Pages를 끕니다. 그다음 `CNAME`과 `.nojekyll` 파일을 지우는 PR을 엽니다. DNS가 아직 GitHub를 가리키는 동안에는 GitHub의 Custom domain을 지우지 않습니다. 지우면 사이트가 바로 내려갑니다.

### 되돌리기

GitHub Pages를 아직 끄지 않았다면 DNS만 되돌리면 됩니다.

1. Pages 프로젝트 → Custom domains에서 `baryon-ax.baryon.ai`를 지웁니다.
2. DNS의 `baryon-ax` 레코드를 `CNAME baryonlabs.github.io`, **DNS only**(회색 구름)로 되돌립니다. Proxied로 두면 GitHub 인증서 발급이 실패합니다.
3. `curl -sI https://baryon-ax.baryon.ai/ | grep -i '^server'`가 `GitHub.com`이면 끝입니다.

GitHub Pages를 이미 껐다면, 먼저 Settings → Pages에서 Source를 `main` / `/ (root)`로 켜고 Custom domain에 `baryon-ax.baryon.ai`를 넣습니다. DNS를 되돌린 뒤 인증서가 발급되면 Enforce HTTPS를 켭니다. 지운 `CNAME` 파일도 다시 넣습니다.
