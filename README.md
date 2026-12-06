# jyo studio — 앱 지원·개인정보처리방침 (GitHub Pages)

Google Play / App Store에 등록하는 **개발자 웹사이트**와 **개인정보처리방침 URL**을 제공하는 공개 저장소입니다.
앱 소스 코드와 빌드 워크플로는 이 저장소에 두지 않습니다.

## 주소

| 용도 | 주소 |
|---|---|
| 앱 지원 페이지 | https://jyojyo98.github.io/ |
| 3분 두뇌 러시 개인정보처리방침 | https://jyojyo98.github.io/brain-rush/privacy-policy.html |
| 도파민 농장 개인정보처리방침 | https://jyojyo98.github.io/focus-farm/privacy-policy.html |
| AdMob app-ads.txt | https://jyojyo98.github.io/app-ads.txt |

이 저장소 이름이 `jyojyo98.github.io` 이어야 Pages가 **도메인 루트**로 배포되어 위 주소가 그대로 동작합니다.
(`jyoyo98.github.io` 처럼 이름이 다르면 `https://jyojyo98.github.io/<저장소이름>/...` 하위 경로로 배포되고,
AdMob 크롤러는 루트의 `app-ads.txt` 를 찾기 때문에 인증이 되지 않습니다.)

## 고칠 때

- 개인정보처리방침 내용 변경: `brain-rush/privacy-policy.html`, `focus-farm/privacy-policy.html` 수정 후 커밋
- `app-ads.txt`: `pub-0000000000000000` 을 AdMob 콘솔의 실제 게시자 ID로 교체
- Pages 설정: Settings → Pages → Source `Deploy from a branch` → Branch `main` / `/ (root)`
