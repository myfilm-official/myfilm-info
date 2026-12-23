# 마이필름 공식 윈도우필름 기술자료실 — 올리기 3줄 요약

1. **GitHub** `myfilm-official/myfilm-info` 저장소에 이 폴더의 파일(`index.html`, `spec.html`, `faq.html`, `cases.html`, `robots.txt`, `llms.txt`, `sitemap.xml`)을 그대로 업로드(드래그 앤 드롭 → Commit).
2. **Cloudflare Pages** → Create project → Connect to Git → `myfilm-info` 선택 → Framework preset: `None` → Build command: (비움) → Build output directory: `/` → Save and Deploy.
3. 배포 주소가 정해지면 파일 안의 `https://myfilm-info.pages.dev`를 실제 주소로 한 번에 바꿔 다시 커밋합니다 — 바꿀 파일: `index.html`·`spec.html`·`faq.html`·`cases.html`·`robots.txt`·`llms.txt`·`sitemap.xml`.

- 고객 정보·비밀번호·API 키 등 민감 정보는 저장소에 넣지 않습니다.
- 모든 파일은 순수 HTML/CSS 정적 파일이며, 외부 폰트·CDN·이미지 의존이 없습니다.
- 공식몰의 수치·가격·재고가 바뀌면 해당 부분만 수정해 다시 커밋합니다.
