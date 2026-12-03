# MailVault 설치 파일

이메일을 내 PC에 보관하고 빠르게 찾아보는 Windows 앱 **MailVault**의 설치 파일을 올려 두는 곳입니다.
(소스 코드는 비공개 저장소에서 관리합니다.)

## 내려받기

[최신 버전 받기 (Releases)](https://github.com/KOKangGov/mailvault-releases/releases/latest)

- `MailVault-Setup-버전-x64.exe` — 일반 Windows PC (Intel·AMD)
- `MailVault-Setup-버전-arm64.exe` — ARM 노트북 (Snapdragon 등)

처음 실행할 때 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요.

## 업데이트

설치한 뒤에는 앱이 켜질 때 새 버전을 확인해서 자동으로 받아 두고, 다시 시작할지 물어봅니다.
메뉴 **도움말 → 업데이트 확인**으로 바로 확인할 수도 있습니다.

## 주요 기능

- Gmail·네이버·다음·Outlook/Hotmail·회사 메일 계정 연결(IMAP) 후 자동 보관
- 오래된 메일만 보관하고, 보관이 확인된 메일은 메일 서버에서 정리(휴지통으로 이동)
- 한글 본문·첨부파일 이름 검색, 같은 메일·첨부파일 중복 저장 방지
- 메일과 첨부파일은 내 PC에만 저장 (`%APPDATA%\MailVault\data`)
- 암호화 백업: OneDrive, Google Drive 또는 외장 하드·NAS 폴더로 하루 한 번 자동 백업, 새 PC에서 그대로 복원
- 휴지통: 지운 메일·첨부파일은 30일 동안 되살릴 수 있음
- AI 기능(선택, 본인 Claude API 키): 메일·첨부파일 요약(PDF·Word·Excel·PPT·한글 HWP/HWPX·사진), 평소 말투로 찾는 AI 검색, 쓸모없는 메일·첨부파일을 골라 주는 AI 정리
