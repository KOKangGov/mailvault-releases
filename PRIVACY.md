# MailVault 개인정보 처리방침

시행일: 2026년 12월 2일

MailVault(이하 "앱")는 사용자의 이메일을 **사용자 본인의 PC에 보관하고 검색**하는 Windows 앱입니다.
앱 개발자는 사용자의 메일·계정 정보를 수집하거나 받아 보지 않으며, 이를 위한 서버도 운영하지 않습니다.

## 1. 앱이 다루는 정보와 저장 위치

| 정보 | 용도 | 저장 위치 |
|---|---|---|
| 이메일 본문·첨부파일·주소록 | 보관·검색 | 사용자 PC (앱 데이터 폴더) |
| 메일 계정 정보(서버 주소, 아이디) | 메일 가져오기 | 사용자 PC |
| 메일 비밀번호(앱 비밀번호) 또는 Microsoft 로그인 토큰 | 메일 서버 접속 | 사용자 PC, Windows 보호 키로 암호화 |
| Claude API 키 (AI 기능을 켠 경우만) | AI 요약·검색·정리 | 사용자 PC, 암호화 |
| AI가 만든 첨부파일 요약 (AI 기능을 쓴 경우만) | 같은 파일을 다시 요약하지 않기 위해 | 사용자 PC |

위 정보는 앱 개발자에게 전송되지 않습니다.

## 2. 외부로 연결되는 경우

앱은 사용자가 설정한 기능을 위해서만 아래 곳에 직접 연결합니다.

- **사용자의 메일 서버** (예: Gmail, 네이버, Outlook): 사용자가 연결한 계정의 메일을 가져오고, 사용자가 "메일함 정리"를 실행한 경우 보관이 확인된 메일을 메일 서버의 휴지통으로 옮깁니다.
- **Microsoft 로그인** (Outlook·Hotmail 계정을 연결한 경우): 메일 읽기 권한을 받기 위해 Microsoft 로그인 서비스에 연결합니다. 비밀번호는 Microsoft 화면에서만 입력되며 앱은 받지 않습니다.
- **Anthropic (Claude API)** — AI 기능을 켜고 사용자가 해당 기능을 실행한 경우에만, 사용자 본인의 API 키로 아래 내용이 Anthropic에 전송됩니다. 이용 조건은 Anthropic의 정책을 따릅니다.
  - "AI 요약"(메일): 해당 메일의 제목·보낸 사람·본문·첨부파일 이름
  - "요약"(첨부파일): 해당 첨부파일의 내용(문서에서 뽑은 글자, 또는 사진·스캔 PDF 파일 자체)과 메일 제목
  - "AI 검색": 사용자가 입력한 검색 문장 (메일 내용은 보내지 않음)
  - "AI 정리": 대상 메일의 보낸 사람 이름·주소·통수·제목(일부는 본문 앞부분), 또는 첨부파일의 이름·크기·보낸 사람·메일 제목
- **백업 위치** (백업을 켠 경우만): 사용자가 고른 OneDrive(앱 전용 폴더 'Apps/MailVault'), Google Drive(내 드라이브의 'MailVault 백업' 폴더 — MailVault가 만든 파일만 접근하는 drive.file 권한) 또는 폴더에 메일·첨부파일을 올립니다. 올리기 전에 사용자가 정한 **백업 비밀번호로 암호화**하므로 OneDrive·Google을 포함해 누구도 내용을 볼 수 없습니다. 백업 비밀번호는 사용자 PC에만 암호화해 저장됩니다.
- **업데이트 확인** (Microsoft Store 이외의 설치본): 새 버전 확인을 위해 GitHub에 연결합니다. 이때 메일이나 계정 정보는 보내지 않습니다.

앱은 광고, 사용 통계 수집, 추적 기능을 포함하지 않습니다.

## 3. 보관 기간과 삭제

- 정보는 사용자가 앱에서 지우거나 앱 데이터 폴더를 삭제할 때까지 사용자 PC에 남습니다.
- 메일 계정 연결을 끊으면 저장된 비밀번호·토큰이 함께 삭제됩니다(이미 보관한 메일은 남습니다).
- Microsoft 계정 권한은 https://account.live.com/consent/Manage 에서 언제든 철회할 수 있습니다.

## 4. 아동의 개인정보

앱은 아동을 대상으로 하지 않으며, 아동의 정보를 따로 수집하지 않습니다.

## 5. 문의

이 방침이나 앱에 대한 문의는 아래로 남겨 주세요.
https://github.com/KOKangGov/mailvault-releases/issues

## 6. 변경

방침이 바뀌면 이 페이지에 시행일과 함께 게시합니다.

---

# MailVault Privacy Policy (English summary)

MailVault stores and searches your email **locally on your own PC**. The developer does not collect, receive, or store your emails, account information, passwords, or tokens, and operates no server for this purpose.

- Emails, attachments, contacts, account settings, and credentials (encrypted with a Windows-protected key) are stored only on your PC.
- Optional backups are encrypted with your own backup password before being written to the OneDrive app folder (Apps/MailVault), the 'MailVault 백업' folder in your Google Drive (drive.file scope: the app can only see files it created), or a folder you choose.
- The app connects only to: your own mail servers (IMAP), your OneDrive app folder or Google Drive (only if you enable backup to it), Microsoft sign-in (for Outlook/Hotmail accounts), Google sign-in (only for Google Drive backup), Anthropic's Claude API (only when you enable AI and run an AI feature — summary, AI search, or AI cleanup — using your own API key; only the data needed for that feature is sent), and GitHub (update checks for non-Store builds; no personal data sent).
- No ads, analytics, or tracking.
- Data remains until you delete it in the app or remove the app data folder. Disconnecting an account deletes its stored credentials.
- Contact: https://github.com/KOKangGov/mailvault-releases/issues
