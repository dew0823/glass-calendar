# 글라스 캘린더

바탕화면에 떠 있는 유리 느낌 달력이에요. 날짜를 눌러 일정을 적으면 끝이고, 다른 창을 가리지 않아요.

![다크 유리 테마](images/dark.png)

> 지금은 **테스트 버전**(0.2.0)이에요. 써 보고 불편한 점이나 바라는 점을 [Issues](../../issues)에 남겨 주세요.

## 이런 게 돼요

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

## 설치

1. [Releases](../../releases)에서 `GlassCalendar-Setup-0.2.0.exe`를 내려받아 실행하세요.
2. "Windows의 PC 보호" 창이 뜰 수 있어요. 아직 유료 서명을 하지 않은 프로그램이라 나오는 안내예요. 이 페이지에서 받은 파일이 맞다면 **추가 정보 → 실행**을 누르세요.
3. 처음 켜지면 언어, 공휴일 나라, 테마를 고르고 **시작하기**를 누르세요.

64비트 윈도우 10·11용이고, 윈도우 11에서 확인했어요. 관리자 권한은 필요 없어요.

내려받은 파일이 원본인지 확인하고 싶다면 SHA-256 값을 비교해 보세요.

```
d1c4317aaee5c6347958f8c4a61dd6a346fc9e1d431af82c9d62ae238b041a8d
```

## 사용법

- **일정 추가:** 날짜 칸을 누르세요.
- **달 넘기기:** 위쪽 화살표를 누르거나 달력 위에서 마우스 휠을 굴리세요.
- **옮기기:** 위쪽 제목 부분을 끌어 옮기고, 가장자리를 끌어 크기를 바꾸세요. 다 맞췄으면 **고정**을 누르세요.
- **숨기기·종료:** 작업 표시줄 오른쪽의 달력 아이콘을 오른쪽 클릭하세요.

## 내 일정은 어디에 저장되나요?

이 PC의 `%APPDATA%\GlassCalendar` 폴더에만 저장돼요. 인터넷으로 아무것도 보내지 않고, 회원 가입도 없어요.

삭제는 **윈도우 설정 → 앱**에서 할 수 있어요. 이때 일정을 남길지 함께 지울지 물어봐요.

## 사용 조건

개인은 무료로 쓸 수 있어요. 팔거나, 고쳐서 다시 배포하는 것은 안 돼요. 자세한 내용은 [LICENSE](LICENSE.txt)를, 함께 쓰인 공개 소프트웨어는 [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.txt)를 봐 주세요.

---

## English

**Glass Calendar** is a translucent monthly calendar that sits on your Windows desktop, behind your other windows.

![Glass Calendar in English](images/english.png)

- Click a day to add events, with colors, repeats and Windows notifications
- English, Korean, Japanese and Simplified Chinese
- National public holidays for 21 countries and regions through 2035, including the US, UK, Canada, Australia, Japan, China and Korea. Some future dates are estimates; state and regional holidays are not included
- Three themes, adjustable transparency and text size
- Events stay on your PC. No account, no network access

Download the installer from [Releases](../../releases). It is for 64-bit Windows 10/11 (tested on Windows 11). The installer is not code-signed yet, so SmartScreen may show a warning. The app follows your Windows language on first run; you can change it in Settings. Translations have not been reviewed by native speakers yet, so corrections are welcome in [Issues](../../issues).

Free for personal use. Resale and modified redistribution are not allowed. See [LICENSE](LICENSE.txt).
