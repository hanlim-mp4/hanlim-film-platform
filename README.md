# 영상제작과 온라인 플랫폼 (GitHub Pages)

한림연예예술고등학교 영상제작과 온라인 플랫폼과 실습실 사용 대장, 출석협조 신청 웹앱을 무료 GitHub Pages에서 제공하는 정적 페이지입니다.

## 주소

- 온라인 플랫폼(홈): https://hanlim-mp4.github.io/hanlim-film-platform/
- 실습실 사용 대장: https://hanlim-mp4.github.io/hanlim-film-platform/lab/
- 출석협조 신청: https://hanlim-mp4.github.io/hanlim-film-platform/attendance/
- 출석협조 승인/반려 처리: https://hanlim-mp4.github.io/hanlim-film-platform/attendance/decision/
- 저장소: https://github.com/hanlim-mp4/hanlim-film-platform

## 이용 안내

- 홈(온라인 플랫폼)에서 한 번 로그인하면 같은 주소의 실습실 사용 대장과 출석협조 신청에 자동으로 로그인됩니다. 실습실 신청서와 출석협조 신청서의 학번과 이름도 자동으로 채워집니다.
- 로그인하지 않은 상태로 실습실 사용 대장이나 출석협조 신청 주소를 바로 열면 본문 대신 안내 화면만 표시되며, 온라인 플랫폼에서 로그인한 뒤 이용할 수 있습니다.
- 홈의 메뉴에서 실습실 사용 대장이나 출석협조 신청을 열면 로그인이 유지된 상태로 열립니다.
- 교사 계정으로 로그인하면 온라인 플랫폼에서 승인 완료된 출석협조문을 확인할 수 있습니다.
- 휴대폰 홈 화면에 추가하면 앱처럼 열 수 있습니다.

## 구성 파일

- `index.html`: 온라인 플랫폼 홈
- `lab/index.html`: 영상제작과 실습실 사용 대장
- `attendance/index.html`: 영상제작과 출석협조 신청
- `attendance/decision/index.html`: 출석협조 승인/반려 처리(승인 요청 메일의 버튼이 여는 페이지)
- `manifest.json`, `icons/`: 홈 화면 아이콘(SCEANS 로고)
- `.nojekyll`: GitHub Pages 정적 파일 그대로 제공
- `.gitignore`: 서버 코드와 내부 패치 파일은 저장소에 올리지 않음

## 보안

- 서버 코드, 스프레드시트 ID, 비밀번호, 학생 개인정보는 이 저장소에 포함하지 않습니다.
- 모든 데이터는 Google Apps Script와 교사 전용 비공개 스프레드시트에서 처리되며, 이 저장소에는 화면 파일과 정적 아이콘만 있습니다.
