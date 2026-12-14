<div align="center">

<img src="assets/sermon-folder-icon.png" alt="설교 기록 앱 아이콘" width="80" height="80">

# 설교 기록

설교노트를 작성하고 설교 일정과 함께 관리하는 Windows 앱입니다.

**[Windows 설치 파일 다운로드](https://github.com/Cocomong98/sermon-folder/releases/download/v0.11.7/SermonFolder-Setup.exe)** · [v0.11.7 릴리스 안내 및 MSI](https://github.com/Cocomong98/sermon-folder/releases/tag/v0.11.7)

[빠른 시작](#quick-start) · [주요 화면](#screens)

</div>

<a name="quick-start"></a>

## 빠른 시작

1. Windows 설치 파일을 실행하고 시작 메뉴에서 **설교 기록**을 엽니다.
2. 이전 원고를 불러오려면 **처음 설정**에서 **기존 원고 폴더**를 선택합니다. 설정은 나중에도 바꿀 수 있습니다.
3. **홈**에서 해당 예배의 **원고 작성**을 눌러 설교노트를 시작합니다.

![예시 데이터로 본 주간 설교 화면](assets/sermon-week-16x9.png)

주간 설교 화면에서 예배별 원고를 작성하고 진행 상태를 확인합니다.

<a name="screens"></a>

## 주요 화면

### 설교노트

![예시 데이터로 본 설교노트 목록](assets/sermon-notes-16x9.png)

제목, 성경 본문, 날짜로 기존 원고를 찾고 설교 일정에 연결합니다.

### 설교 일정

![예시 데이터로 본 설교 일정 달력](assets/sermon-schedule-16x9.png)

월간 달력에서 설교 일정을 등록하고 선택한 날의 원고를 엽니다.

<details>
<summary><strong>원고 저장 방식</strong></summary>

원고를 불러올 폴더와 새 원고를 저장할 위치는 설정에서 확인할 수 있습니다. 새 원고의 기본 저장 위치는 `%LOCALAPPDATA%\SermonFolderApp\앱 원고`입니다. 기존 원고를 불러오는 폴더와 저장 위치를 같게 쓰던 경우에도 새 원고부터 이 기본 폴더를 사용합니다.

- 한글 편집용 원고는 `2026설교\주일오전\2026-12-20 설교 제목.hwpx`처럼 저장됩니다.
- 연도 폴더와 파일명은 일정에 지정한 설교 날짜를 기준으로 정합니다. 예배 종류를 지정하지 않으면 연도 폴더 바로 아래에 저장됩니다.
- 앱 내 편집기로 작성한 원고는 같은 위치에 `2026-12-20 설교 제목 (설교 원고).txt`로 저장됩니다. 이름이 겹치면 `(2)`, `(3)`을 붙입니다.
- 설교노트의 **폴더 설정**에서 **앱 원고 보기**와 **기존 원고 보기**를 전환할 수 있습니다.

</details>

<details>
<summary><strong>설치 참고</strong></summary>

v0.11.5부터 새 정식 버전이 있으면 앱에서 안내합니다. **설정 → 업데이트 확인**으로 직접 확인할 수도 있습니다. 이전 버전을 사용 중이면 위 설치 파일로 한 번 업데이트하세요.

설치 파일은 코드 서명 전입니다. 보고된 설치 오류 `1603`은 중복 설치가 원인이었으며 해결되었습니다. 공개 이슈에는 실제 원고나 개인 경로가 담긴 로그를 첨부하지 마세요.

</details>
