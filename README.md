# Retro Factory 공식 최소 기능 웹사이트

Google Play Console, Apple App Store, Google AdMob 연동을 위해 필요한 최소 기능만 포함한 정적 웹사이트입니다.

## 포함된 파일
- `index.html`: 스튜디오 소개, 고객지원 이메일, 사업자 정보 푸터
- `privacy.html`: 한/영 개인정보처리방침
- `terms.html`: 한/영 이용약관
- `app-ads.txt`: Google AdMob `app-ads.txt` 인증용 템플릿

## 배포 전 수정할 항목
1. 고객지원 이메일(`retrofactoryadmin@gmail.com`)은 반영 완료되었습니다.
2. 사업자등록 및 통신판매업 신고가 완료되면 `index.html` 하단(`<footer>`)의 사업자등록번호, 통신판매업 신고번호, 사업장 소재지를 채우세요.
3. Google AdMob 계정 생성 후 `app-ads.txt`에 AdMob에서 발급한 게시자 ID 줄을 입력하고 `#` 주석을 제거하세요.

## 무료 배포 추천 (유지비 0원)
- **GitHub Pages**:
  1. GitHub에 `retrofactory.github.io` (또는 원하는 저장소)를 생성하고 이 폴더의 파일들을 업로드합니다.
  2. `Settings > Pages`에서 `main` 브랜치 루트(`/`)를 배포 소스로 지정합니다.
  3. 배포된 주소(예: `https://<username>.github.io/`)를 Google Play Console과 App Store의 **개발자 웹사이트**란에 동일하게 입력하면 AdMob이 `/app-ads.txt`를 자동으로 인식합니다.
- **커스텀 도메인 사용 시**: Cloudflare Pages 또는 GitHub Pages에 개인 도메인(예: `retrofactory.kr` / `retrofactory.games`)을 연결할 수 있습니다.
