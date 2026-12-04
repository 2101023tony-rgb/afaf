# FOLLOWER ISLAND

유튜브 구독자 수가 늘어날수록 마인크래프트풍 블록 무인도에 생존자가 추가되는 3D 웹 프로젝트입니다.

## 실행
- `index.html`을 브라우저에서 열면 수동 모드로 바로 실행됩니다.
- GitHub Pages에 배포하려면 저장소 최상위에 `index.html`을 올리고 Settings → Pages에서 배포 브랜치를 선택하세요.
- Three.js는 CDN에서 불러오므로 인터넷 연결이 필요합니다.

## YouTube 자동 연동
1. Google Cloud Console에서 프로젝트를 만듭니다.
2. YouTube Data API v3를 활성화합니다.
3. API 키를 만들고 가능하면 HTTP referrer 제한을 GitHub Pages 도메인으로 설정합니다.
4. 공개 채널의 채널 ID(UC로 시작)를 웹페이지에 입력합니다.
5. API 키와 채널 ID를 입력하고 '연동 시작'을 누릅니다.

주의:
- API 키는 브라우저에 입력되므로 비밀 서버 키처럼 취급할 수 없습니다. Google Cloud에서 YouTube Data API v3만 허용하고 HTTP referrer 제한을 설정하세요.
- YouTube 공개 API는 구독자 수를 축약/반올림할 수 있습니다. 표시 숫자가 실제 구독자 수와 정확히 일치하지 않을 수 있습니다.
- YouTube는 개별 구독자 목록/닉네임을 공개하지 않으므로 구독자 수만 자동 연동됩니다.
- API 할당량 및 공개 설정에 따라 조회가 실패할 수 있습니다.
- 데모용 수동 입력 기능도 포함되어 있습니다.
