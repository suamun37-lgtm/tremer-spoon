떨림 숟가락 설계 도우미 — 웹앱 파일 묶음

index.html            앱 본체 (화면과 계산)
manifest.webmanifest  앱 이름 · 아이콘 · 색 정보 (홈 화면 설치용)
sw.js                 오프라인 저장 파일 (인터넷 없이 실행)
icons/                앱 아이콘 4종

이 폴더(spoon-webapp)를 통째로 Netlify에 끌어다 놓으면 됩니다.
내용을 고친 뒤 다시 올릴 때는 sw.js 맨 위 CACHE 버전을 하나 올리세요 (spoon-app-v1 → spoon-app-v2).
자세한 순서는 '떨림 숟가락 웹앱 만들기 가이드' 문서를 보세요.
