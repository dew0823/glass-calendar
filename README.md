# Glass Calendar · 글라스 캘린더 · グラスカレンダー · 玻璃日历

A translucent desktop calendar widget for Windows 10/11, with events, reminders and public holidays for 21 countries and regions.

[English](#english) | [한국어](#한국어) | [日本語](#日本語) | [简体中文](#简体中文) | [**Download**](../../releases) | [Changelog · 수정 사항](CHANGELOG.md)

![Glass Calendar in English](images/en.png)

## English

**Glass Calendar** is a monthly calendar that sits on your Windows desktop, behind your other windows. Click a day, type an event, and you're done.

> This is a **beta** (0.2.1). Please share problems and ideas in [Issues](../../issues).

- **Events:** colors and daily, weekly, monthly or yearly repeats. Type `15:00 Dentist` and the time is picked up for you
- **Reminders:** Windows notifications from on time to one day before, while the calendar is running
- **Public holidays:** 21 countries and regions through 2035, including the US, UK, Canada, Australia, Japan, China and Korea. Some future dates are estimates; state and regional holidays are not included
- **Languages:** English, Korean, Japanese and Simplified Chinese
- **Looks:** three themes, adjustable transparency and text size
- **Private:** events stay on your PC. No account, no network access

| Events | Settings |
|---|---|
| ![Events](images/en-event.png) | ![Settings](images/en-settings.png) |

**Install:** download `GlassCalendar-Setup-0.2.1.exe` from [Releases](../../releases) and run it. It is for 64-bit Windows 10/11 (tested on Windows 11) and needs no administrator rights. The installer is not code-signed yet, so SmartScreen may show a warning. If the file came from this page, choose **More info → Run anyway**.

**Update:** just run the new installer over the old version. Your events and settings are kept. See the [changelog](CHANGELOG.md).

The app follows your Windows language on first run; you can change it in Settings. Translations have not been reviewed by native speakers yet, so corrections are welcome.

Free for personal use. Resale and modified redistribution are not allowed. See [LICENSE](LICENSE.txt).

---

## 한국어
바탕화면에 떠 있는 유리 느낌 달력이에요. 날짜를 눌러 일정을 적으면 끝이고, 다른 창을 가리지 않아요.

![다크 유리 테마](images/dark.png)

> 지금은 **테스트 버전**(0.2.1)이에요. 써 보고 불편한 점이나 바라는 점을 [Issues](../../issues)에 남겨 주세요.

### 이런 게 돼요

- **바탕화면 달력:** 늘 다른 창 뒤에 머물러요. 크기와 위치를 바꾸고 고정할 수 있어요.
- **일정:** `15:00 치과`처럼 쓰면 시간을 알아서 나눠요. 색과 반복(매일·매주·매월·매년)도 정할 수 있어요.
- **알림:** 정각, 10분 전, 30분 전, 1시간 전, 하루 전에 윈도우 알림으로 알려 줘요. 캘린더가 켜져 있어야 해요.
- **나라별 공휴일:** 한국, 미국, 일본, 중국 등 21개 나라의 전국 공휴일을 2035년까지 표시해요. 임시공휴일처럼 새로 정해지는 날은 업데이트로 넣을 예정이고, 일부 나라의 앞날 날짜는 예상이라 바뀔 수 있어요.
- **언어:** 한국어, 영어, 일본어, 중국어(간체) 중에 고를 수 있어요.
- **꾸미기:** 테마 세 가지, 투명도, 글자 크기, 한 주의 시작 요일을 고를 수 있어요.
- **백업:** 일정을 고친 날마다 자동으로 백업하고, 최근 14개를 보관해요. 내보내기와 불러오기도 돼요.

| 화이트 유리 | 세피아 |
|---|---|
| ![화이트 유리 테마](images/white.png) | ![세피아 테마](images/sepia.png) |

| 일정 | 설정 |
|---|---|
| ![일정 창](images/event.png) | ![설정 창](images/settings.png) |

### 설치

1. [Releases](../../releases)에서 `GlassCalendar-Setup-0.2.1.exe`를 내려받아 실행하세요.
2. "Windows의 PC 보호" 창이 뜰 수 있어요. 아직 유료 서명을 하지 않은 프로그램이라 나오는 안내예요. 이 페이지에서 받은 파일이 맞다면 **추가 정보 → 실행**을 누르세요.
3. 처음 켜지면 언어, 공휴일 나라, 테마를 고르고 **시작하기**를 누르세요.

64비트 윈도우 10·11용이고, 윈도우 11에서 확인했어요. 관리자 권한은 필요 없어요.

내려받은 파일이 원본인지 확인하고 싶다면 SHA-256 값을 비교해 보세요.

```
06ae7f2a989e77df50bfa08cb17d9142e9706802b021d042a0fcb9677ecb965c
```

### 업데이트

새 설치 파일을 받아서 그대로 실행하세요. 기존 버전을 지우지 않아도 되고, 일정과 설정은 그대로 남아요. 바뀐 점은 [수정 사항](CHANGELOG.md)에서 볼 수 있어요.

### 사용법

- **일정 추가:** 날짜 칸을 누르세요.
- **달 넘기기:** 위쪽 화살표를 누르거나 달력 위에서 마우스 휠을 굴리세요.
- **옮기기:** 위쪽 제목 부분을 끌어 옮기고, 가장자리를 끌어 크기를 바꾸세요. 다 맞췄으면 **고정**을 누르세요.
- **숨기기·종료:** 작업 표시줄 오른쪽의 달력 아이콘을 오른쪽 클릭하세요.

### 내 일정은 어디에 저장되나요?

이 PC의 `%APPDATA%\GlassCalendar` 폴더에만 저장돼요. 인터넷으로 아무것도 보내지 않고, 회원 가입도 없어요.

삭제는 **윈도우 설정 → 앱**에서 할 수 있어요. 이때 일정을 남길지 함께 지울지 물어봐요.

### 사용 조건

개인은 무료로 쓸 수 있어요. 팔거나, 고쳐서 다시 배포하는 것은 안 돼요. 자세한 내용은 [LICENSE](LICENSE.txt)를, 함께 쓰인 공개 소프트웨어는 [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.txt)를 봐 주세요.

---

## 日本語

**グラスカレンダー**は、Windows のデスクトップに置ける半透明のカレンダーです。いつもほかのウィンドウの後ろにあり、作業のじゃまをしません。

![日本語のグラスカレンダー](images/ja.png)

- 日付をクリックして予定を追加。色分け、繰り返し（毎日・毎週・毎月・毎年）、Windows の通知に対応
- 日本を含む 21 の国と地域の祝日を 2035 年まで表示（将来の日付には予測が含まれます）
- 日本語・英語・韓国語・中国語（簡体字）に対応
- 3 種類のテーマ、透明度と文字サイズの調整
- 予定はこの PC だけに保存されます。アカウント登録もインターネット接続も不要です

| 予定 | 設定 |
|---|---|
| ![予定](images/ja-event.png) | ![設定](images/ja-settings.png) |

**インストール:** [Releases](../../releases) から `GlassCalendar-Setup-0.2.1.exe` をダウンロードして実行してください。64 ビット版 Windows 10/11 用です（Windows 11 で確認済み）。まだコード署名がないため、警告が表示されることがあります。更新するときは、新しいインストーラーをそのまま実行してください。予定と設定は残ります（[更新履歴](CHANGELOG.md)）。

ベータ版です。不具合やご要望、不自然な翻訳は [Issues](../../issues) でお知らせください。個人利用は無料です。販売や、改変したものの再配布はできません（[LICENSE](LICENSE.txt)）。

---

## 简体中文

**玻璃日历**是一款放在 Windows 桌面上的半透明日历。它始终位于其他窗口后面，不会妨碍您的工作。

![简体中文版玻璃日历](images/zh.png)

- 点击日期即可添加日程，支持颜色、重复（每天、每周、每月、每年）和 Windows 通知提醒
- 显示包括中国在内的 21 个国家和地区的公共假日，直至 2035 年（部分未来日期为预估）
- 支持简体中文、英语、韩语和日语
- 三种主题，可调节透明度和文字大小
- 日程仅保存在您的电脑上，无需注册账号，也不会联网

| 日程 | 设置 |
|---|---|
| ![日程](images/zh-event.png) | ![设置](images/zh-settings.png) |

**安装：** 从 [Releases](../../releases) 下载 `GlassCalendar-Setup-0.2.1.exe` 并运行。适用于 64 位 Windows 10/11（已在 Windows 11 上测试）。安装程序尚未进行代码签名，因此可能会出现安全提示。更新时直接运行新的安装程序即可，日程和设置会保留（[更新日志](CHANGELOG.md)）。

目前为测试版。如有问题、建议或翻译错误，请在 [Issues](../../issues) 中告诉我们。个人使用免费，禁止出售或修改后再分发（[LICENSE](LICENSE.txt)）。
