# Pages-Sandbox

HTML 웹 배포 테스트 저장소

## 사용 방법

https://xcixpkim.github.io/Pages-Sandbox/

1. 위 페이지의 "파일명" 드롭다운에서 HTML 파일을 선택합니다.
2. `https://xcixpkim.github.io/Pages-Sandbox/{파일명}` 형태로 URL이 완성됩니다.
3. "열기"로 새 탭에서 바로 확인하거나, "URL 복사"로 링크를 복사합니다.

새 HTML 파일을 업로드하면 별도 설정 없이 배포 후 드롭다운에 자동으로 추가됩니다.

## 동작 방식

`index.html`은 GitHub Pages의 Jekyll 빌드를 이용합니다. 배포할 때 저장소의 모든 `*.html` 파일(하위 폴더 포함)이 드롭다운 항목으로 만들어지므로, 외부 API나 GitHub Actions가 필요 없고 목록과 실제 배포 URL이 항상 일치합니다. `index.html`과 `404.html`은 목록에서 제외됩니다.

## 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 파일명 드롭다운으로 배포 링크를 만들고 여는 페이지 |
| `README.md` | 이 문서 |
| 그 외 `*.html` | 배포 테스트용 개별 페이지 |

## 참고

- Settings, Pages에서 `main` 브랜치, `/ (root)`로 배포되어 있어야 합니다.
- 저장소에 `.nojekyll` 파일이 있으면 Jekyll이 꺼져 드롭다운이 비게 되므로 삭제해야 합니다.
- 새 파일을 올린 직후에는 배포 반영에 1~2분이 걸립니다.
