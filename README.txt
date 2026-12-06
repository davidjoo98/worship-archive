찬양인도 아카이브 PWA 1.0 — 설치 안내

이 ZIP은 웹사이트 배포용입니다. index.html을 iPad 파일 앱에서 직접 열지 마세요.

1. https://github.com/new 에서 무료 GitHub 계정으로 로그인한 후
   Repository name: worship-archive, Public으로 새 저장소를 생성합니다.
   (Add a README를 선택하면 main 브랜치가 바로 생성됩니다.)
2. ZIP 압축을 풀고 저장소에서 Add file > Upload files를 누릅니다.
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png를
   저장소 최상단에 함께 업로드하고 Commit changes를 누릅니다.
   README.txt 및 .nojekyll은 선택 사항입니다.
3. Settings > Pages > Build and deployment에서 Source: Deploy from a branch,
   Branch: main, / (root) 선택 후 Save를 누릅니다.
4. Pages에 표시되는 실제 사이트 주소를 Safari에서 엽니다.
5. Safari 공유 > 홈 화면에 추가 (웹 앱으로 열기 옵션이 보이면 켜기).

기록은 IndexedDB에 기기별로 저장됩니다. 서버에 자동 전송되지 않습니다.
공개 저장소에는 빈 프로그램 파일만 넣으세요. 개인 묵상, 악보, 백업 파일은 업로드하지 마세요.
다른 기기로 옮기려면 백업/설정에서 JSON 백업을 내려받고 가져오세요.
웹 앱을 홈 화면에 추가하기 전후 저장소가 별도일 수 있으니 백업을 이용하세요.

첫 테스트: 인도자 비서 > 곡명 입력 > PNG 또는 JPG 악보 첨부 > 송폼 입력 > PDF 만들기 > PDF 열기/파일 저장.
PDF 원본을 추가한 경우 첫 사용 시 외부 PDF 라이브러리 로딩에 인터넷이 필요합니다.
검증: Chromium에 페이지 내용을 직접 삽입해 UI, 이미지 PDF 생성, 검색, JSON 내보내기/가져오기를 확인했습니다.
실제 HTTPS 배포, Safari/iPadOS, 영구 저장, 서비스 워커/오프라인 및 PDF 원본 병합은 실제 환경 검증이 필요합니다.
