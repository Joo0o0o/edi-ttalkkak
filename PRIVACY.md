# EDI 딸깍 개인정보처리방침

시행일: 2026-12-21 · 대상: 크롬 확장 프로그램 **EDI 딸깍** (v0.3.0 이후. v0.3.0까지의 크롬 표시 이름은 ‘아이밸런스 EDI 차트생성기’. 첫 실행 동의 화면은 v0.3.1부터)

EDI 딸깍은 한의사 주성수가 개인적으로 만든 무료 도구입니다. 아이밸런스 공식 제품이 아닙니다. 이 문서는 확장 프로그램이 어떤 정보를 다루고, 무엇을 저장하며, 어디에도 보내지 않는다는 점을 설명합니다.

처음 실행하면 이 내용의 요약을 사이드 패널에서 먼저 보여 주고 **동의하고 시작**을 눌러야 사용할 수 있습니다. 동의하기 전에는 결과지를 읽지 않습니다.

## 1. 다루는 정보

| 정보 | 어디서 | 왜 |
|---|---|---|
| 모아레 결과지의 ‘복사하기’ 문구(검사 수치, 건강 정보) | 사용자가 **결과지에서 가져오기**를 누를 때 열려 있는 결과지 화면 | EDI 문구에 결과지 수치를 그대로 넣기 위해 |
| 사용자가 입력하거나 고른 진료 내용(수상일, 사고 내용, 통증 부위, 치료 계획 등, 건강 정보) | 사이드 패널 입력 | EDI 문구를 만들기 위해 |
| 원장님 차팅 틀(문장 틀) | 사용자가 붙여넣음 | 병원마다 다른 문체로 EDI 문구를 만들기 위해 |
| 지금 탭의 주소 | 크롬 탭 정보 | 지금 탭이 결과지 화면인지 확인하기 위해 |

## 2. 저장하는 곳

- 이 컴퓨터의 크롬 확장 저장소에 **원장님 차팅 틀**, 틀이 여러 벌일 때 **다음 차례 숫자 하나**, **동의 기록**만 저장합니다. 동의 기록은 동의했는지만 나타내는 숫자 1이며, 날짜나 다른 정보는 담지 않습니다. 크롬 계정 동기화 저장소는 쓰지 않습니다.
- 차팅 틀은 저장 후 30일이 지나면 자동으로 지워집니다.
- 결과지 문구, 진료 내용, 완성된 EDI 문구 같은 **환자 관련 입력은 저장하지 않습니다.** 사이드 패널을 닫으면 지워집니다.
- 탭 주소는 확인에만 쓰고 저장하지 않습니다.
- 클립보드에는 사용자가 **EDI 문구 복사** 또는 **AI 요청문 복사**를 누를 때만 씁니다.

## 3. 보내거나 공유하지 않습니다

- 이 확장 프로그램은 **어떤 서버와도 통신하지 않습니다.** 확장 프로그램의 보안 정책이 외부 연결을 막습니다. 개발자 서버도 없습니다.
- AI 서비스를 직접 부르지 않습니다. 차팅 틀을 만들 때 사용자가 요청문을 복사해 자신이 쓰는 AI에 직접 붙여넣습니다. 요청문에는 환자 정보가 들어가지 않습니다. 평소 쓰던 EDI 문구를 함께 붙일 때는 환자 이름, 주민번호, 차트번호, 날짜를 지우도록 화면에서 안내합니다.
- 정보를 판매하거나 제3자(광고, 데이터 중개업체 등)에게 넘기지 않습니다. 광고와 이용 통계 수집도 없습니다.

## 4. 삭제

- 확장 프로그램을 삭제하면 저장된 차팅 틀과 동의 기록도 함께 지워집니다.
- **틀 바꾸기**로 언제든 새 틀로 바꿀 수 있습니다. 틀은 저장 후 30일이 지나면 자동으로 지워집니다.

## 5. Chrome 웹 스토어 사용자 데이터 정책

이 확장 프로그램이 얻은 정보의 사용은 제한적 사용(Limited Use) 요건을 포함한 Chrome 웹 스토어 사용자 데이터 정책을 따릅니다.

## 6. 변경과 문의

- 이 방침이 바뀌면 이 문서와 [변경 이력](CHANGELOG.md)에 날짜와 함께 적습니다.
- 문의: [GitHub 이슈](https://github.com/Joo0o0o/edi-ttalkkak/issues)

---

# EDI 딸깍 Privacy Policy (English)

Effective: 2026-12-21 · Applies to the Chrome extension **EDI 딸깍** (v0.3.0 and later; shown in Chrome as "아이밸런스 EDI 차트생성기" up to v0.3.0; the first-run consent screen from v0.3.1).

EDI 딸깍 is a free tool made personally by Seongsu Joo, a Korean medicine doctor. It is not an official iBalance product.

**Notice and consent.** On first run the side panel shows a summary of this policy, and the user must click **동의하고 시작** (Agree and start) before using it. The result page is not read before consent.

**Data it handles.** The "copy" text of the moire result page that is open when the user clicks "import from result page" (exam values, health information); the clinical details the user enters or selects (health information); the clinic's charting template that the user pastes; and the address of the current tab, used only to check that it is a result page.

**Where it is kept.** The extension stores only the charting templates, one "next template" number when there are several, and a consent flag (the number 1, recording only that the user agreed; no date or other data), in Chrome's local extension storage on this computer. Templates are deleted automatically 30 days after they are saved. Result-page text, clinical details and the generated EDI text are not stored and are cleared when the side panel closes. The clipboard is written only when the user clicks the EDI text copy button or the AI request copy button.

**No transfer or sharing.** The extension does not communicate with any server; its content security policy blocks network connections. It does not call any AI service; the user copies a request text into their own AI tool. That request text contains no patient data. There is no developer server, no advertising, no analytics, and no sale or transfer of data to third parties.

**Deletion.** Removing the extension deletes the stored templates and consent flag. Templates can be replaced at any time and are deleted automatically after 30 days.

**Limited Use.** The use of information received by this extension will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements.

**Contact.** [GitHub Issues](https://github.com/Joo0o0o/edi-ttalkkak/issues)
