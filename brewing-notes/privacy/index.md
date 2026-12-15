---
layout: page
title: 브루잉노트 개인정보처리방침
---

## 한국어

- 앱 이름: 브루잉노트 (영문 Brewing Notes)
- 패키지 이름: com.tttstudio.pournotes
- 운영자: TTT.Studio
- 시행일: 2026-12-15

이 방침은 안드로이드 앱 「브루잉노트」(이하 「앱」)가 어떤 정보를 어디에 두고, 어떤 외부 서비스가 무엇을 처리하는지 설명합니다.

### 1. 앱이 기기 안에 저장하는 것

앱은 아래 정보를 사용자의 기기 안, 앱 전용 저장 공간에 저장합니다. 운영체제의 자동 백업은 2절에 따로 적습니다.

- 원두 정보 (사용자가 입력한 원두와 로스팅 날짜 등)
- 레시피 (푸어 스텝 · 붓는 패턴 포함)
- 그라인더와 마지막에 적용한 클릭수
- 마지막으로 내보내기한 시점

앱은 이 브루잉 데이터를 운영자의 서버나 다른 서버로 보내지 않습니다. 앱에는 운영자의 서버가 없고, 회원 가입이나 계정도 없습니다.

앱은 켜질 때와 다시 화면에 돌아올 때 운영자의 공개 사이트(`hyogeunpark.github.io`)에서 최소 판 번호 파일 하나를 읽어, 업데이트가 꼭 필요한지 확인합니다. 이때 사이트를 운영하는 GitHub 가 기기의 IP 주소 같은 일반 접속 정보를 받을 수 있습니다. 앱은 이 확인에서 브루잉 데이터나 개인정보를 보내지 않습니다.

### 2. 운영체제의 자동 백업

앱이 브루잉 데이터를 서버로 보내지 않는 것과 별개로, 운영체제(안드로이드)의 자동 백업이 앱 데이터를 백업합니다. 그 백업은 앱이 아니라 구글이 처리하며, 앱은 백업본에 접근하지 않습니다.

- 기본값: 이 앱은 자동 백업을 끄지 않았으므로 안드로이드 기본값대로 자동 백업에 참여합니다.
- 대상: 앱 전용 저장 공간의 데이터(1절의 정보가 들어 있는 파일 포함). 캐시는 빠집니다.
- 전송처와 주기: 기기에서 백업을 켜 두면, 거의 매일 밤(지난 백업에서 24시간이 지나고 기기가 쉬고 있으며 Wi-Fi 에 연결돼 있을 때) 사용자 본인 구글 드라이브의 비공개 폴더에 백업합니다. 앱당 25MB 까지이고 가장 최근 백업 하나만 남습니다.
- 암호화: 안드로이드 9 이상 기기에서는 기기의 PIN · 패턴 · 비밀번호로 종단 간 암호화됩니다.
- 되살리기: 앱을 다시 설치하거나 새 기기를 설정할 때 이 백업에서 데이터가 되살아날 수 있습니다. 기기 간 직접 전송(기기 이전)으로도 옮겨질 수 있습니다.

### 3. 사용자가 직접 하는 백업 (내보내기 · 가져오기)

설정 화면의 「내보내기」는 브루잉 데이터를 JSON 파일 하나로 만들어, 사용자가 안드로이드 저장 창에서 고른 자리에 저장합니다. 「가져오기」는 사용자가 고른 파일을 읽어 옵니다. 파일을 어디에 두고 누구와 나눌지는 사용자가 정하며, 앱이 그 파일을 다른 곳으로 보내지 않습니다. 이 기능은 무료입니다.

### 4. 광고 (구글 AdMob)

설정 화면을 열면 배너 광고 하나를 요청하며, 불러온 경우 표시합니다. 앱의 다른 화면에는 광고가 없습니다. 광고는 구글 AdMob 이 제공합니다.

- 광고 기능은 설정 화면을 처음 열 때 준비되고, 그때 배너 하나를 요청합니다. 5절의 후원을 해도 광고는 그대로입니다.
- AdMob(Google Mobile Ads SDK)이 자동으로 모아 구글과 공유하는 정보: IP 주소(기기의 대략적인 위치를 추정하는 데 쓰일 수 있음) · 앱 안 상호작용(앱 실행 · 탭 · 동영상 시청) · 진단 정보(앱 실행 시간 · 멈춤 비율 · 에너지 사용) · 기기 또는 기타 ID(안드로이드 광고 ID · 앱 세트 ID · 기기에 로그인된 계정 관련 ID)
- 목적: 광고 · 분석 · 사기 방지
- 이 정보는 전송 중에 TLS 로 암호화됩니다.
- 보관 기간은 구글이 정합니다. AdMob 개발자 문서에는 보관 기간이 적혀 있지 않습니다. 구글이 파트너 앱의 정보를 쓰는 방식은 [구글 안내](https://policies.google.com/technologies/partner-sites)를 따릅니다.
- 광고 동의 절차: 앱은 광고 동의창을 띄우지 않습니다. 그래서 동의창이 필요한 유럽 경제 지역(EEA) · 영국 · 스위스에는 앱을 출시하지 않습니다.

### 5. 결제 — 후원 (구글 플레이)

설정 화면에 후원 「개발자에게 커피 한 잔」이 있습니다. 여러 번 할 수 있는 결제이며, 후원해도 열리는 기능이나 혜택은 없고 4절의 광고도 그대로입니다. 결제와 구매 기록은 구글 플레이 결제 서비스가 처리하며, 앱은 카드 정보 등 결제 정보를 받지 않습니다. 앱은 후원했다는 사실도 횟수도 기기에 저장하지 않습니다.

앱을 켤 때 앱은 구글 플레이 결제에 구매 기록을 한 번 요청합니다. 아직 마무리되지 않은 후원 결제(예: 앱이 꺼진 동안 승인된 결제)가 있으면 다시 후원할 수 있도록 그 결제를 마무리(소비 처리)합니다.

### 6. 아동

앱은 아동을 대상으로 하지 않습니다.

### 7. 정보를 지우는 법

- 앱을 삭제하면 기기 안에 저장된 브루잉 데이터 · 마지막 내보내기 시점이 함께 지워집니다. 사용자가 직접 내보낸 백업 파일은 사용자가 둔 자리에 남으므로 직접 지워야 합니다. 2절의 운영체제 자동 백업은 앱 삭제와 별개입니다.
- 운영체제 자동 백업의 삭제: 기기에서 백업을 끄면 백업이 지워집니다. 백업을 만들고 관리하고 지우는 일은 모바일 기기에서 합니다. 기기를 57일 동안 쓰지 않으면 (사진 · 동영상을 뺀) 백업 데이터도 지워집니다.
- 광고 ID 재설정 · 삭제: 기기의 설정 → 개인정보 보호(Privacy) → 광고(Ads)에서 「Reset Advertising ID」(재설정) 또는 「Delete Advertising ID」(삭제)를 고릅니다. 광고 ID 를 지워도 앱마다 따로 가진 설정이 있을 수 있습니다. (메뉴 이름은 구글 영문 안내의 이름이며, 기기와 언어에 따라 다르게 보일 수 있습니다.)
- 구글 계정의 광고 개인화는 My Ad Center 에서, 구글 서비스 활동 기록은 My Activity 에서 보고 관리할 수 있습니다.
- 구매 기록은 구글 플레이가 보관합니다. 주문 내역은 Play 스토어 앱에서 오른쪽 위 프로필 아이콘 → 「Payments & subscriptions」 → 「Budget & history」에서, 또는 payments.google.com 의 「Activity」에서 볼 수 있습니다(메뉴 이름은 구글 영문 안내의 이름입니다). 구매하면 구매에 쓴 구글 계정으로 주문 정보가 담긴 확인 메일이 갑니다.

### 8. 법정 기재 항목

- 처리 목적: 4절
- 처리 및 보유 기간: 운영자는 개인정보를 받지 않으므로 보유하지 않습니다. 기기 안에 저장된 데이터는 앱을 삭제할 때까지 남습니다(운영체제 자동 백업은 2절 · 7절). AdMob 의 보관 기간은 구글이 정합니다. AdMob 개발자 문서에는 보관 기간이 적혀 있지 않습니다. 구글이 파트너 앱의 정보를 쓰는 방식은 [구글 안내](https://policies.google.com/technologies/partner-sites)를 따릅니다.
- 제3자 제공: 4절 (AdMob 이 모은 정보를 구글과 공유)
- 파기: 7절
- 처리 위탁: 운영자는 개인정보를 받지 않으므로 처리를 맡기는 곳이 없습니다. 광고와 결제는 4절 · 5절의 구글 서비스가 직접 처리합니다.
- 민감정보 · 가명정보: 처리하지 않습니다.
- 정보주체와 법정대리인의 권리와 그 행사 방법: 운영자 쪽에 보관된 정보가 없습니다. 기기 안의 정보는 7절대로 직접 지웁니다. 구글이 처리하는 정보는 7절의 구글 도구를 씁니다. 문의는 10절로 합니다. 법정대리인에 관해서는 6절(앱은 아동을 대상으로 하지 않음)을 봅니다.
- 개인정보 보호책임자: TTT.Studio · ttt.studio.support@gmail.com
- 자동 수집 장치와 그 거부: 4절의 광고 ID · 7절의 광고 ID 재설정 · 삭제.

### 9. 바뀌는 경우

이 방침이 바뀌면 이 페이지에 새 시행일과 함께 올립니다.

### 10. 문의

TTT.Studio — ttt.studio.support@gmail.com

---

## English

- App name: Brewing Notes (Korean: 브루잉노트)
- Package name: com.tttstudio.pournotes
- Operator: TTT.Studio
- Effective date: 2026-12-15

This policy explains what information the Android app "Brewing Notes" (the "App") keeps, where it keeps it, and which outside services handle what.

### 1. What the App stores on your device

The App stores the following on your device, in the App's private storage. Automatic backup by the operating system is described separately in section 2.

- Beans (the beans you enter, including roast dates)
- Recipes (including pour steps and pour patterns)
- Grinders and the last click setting you used
- When you last exported a backup

The App does not send this brewing data to the operator's servers or any other server. The App has no server of its own, and there is no sign-up or account.

When the App starts and whenever it returns to the screen, it reads a single minimum-version file from the operator's public site (`hyogeunpark.github.io`) to check whether an update is required. GitHub, which hosts the site, may receive general connection information such as your device's IP address. The App does not send any brewing data or personal information in this check.

### 2. Automatic backup by the operating system

Separately from the App not sending brewing data to any server, Android's Auto Backup backs up app data. That backup is handled by Google, not by the App, and the App does not access the backup.

- Default: The App does not turn Auto Backup off, so it takes part in Auto Backup as Android does by default.
- What is backed up: data in the App's private storage (including the files that hold the information in section 1). Cache is excluded.
- Where and how often: If backup is turned on for your device, Android backs up the data roughly every night (when at least 24 hours have passed since the last backup, the device is idle, and it is connected to Wi-Fi) to a private folder in your own Google Drive. The limit is 25 MB per app, and only the most recent backup is kept.
- Encryption: On devices running Android 9 or higher, the backup is end-to-end encrypted using the device's PIN, pattern, or password.
- Restore: Data may be restored from this backup when you reinstall the App or set up a new device. It may also be moved by a direct device-to-device transfer.

### 3. Backups you make yourself (Export / Import)

"Export" in Settings writes your brewing data to a single JSON file and saves it to the location you choose in the Android save dialog. "Import" reads a file you choose. You decide where the file is kept and with whom it is shared; the App does not send that file anywhere. This feature is free.

### 4. Ads (Google AdMob)

Opening the Settings screen requests one banner ad, which is shown only if it loads. There are no ads on other screens. Ads are provided by Google AdMob.

- The ad feature is first set up when you first open Settings, and one banner is requested at that time. Ads stay the same even if you make a tip (section 5).
- Data that AdMob (Google Mobile Ads SDK) automatically collects and shares with Google: IP address (which may be used to estimate the general location of the device) · in-app interactions (app launches, taps, video views) · diagnostics (app launch time, hang rate, energy usage) · device or other IDs (Android advertising ID, app set ID, and IDs related to the account signed in on the device)
- Purposes: advertising, analytics, and fraud prevention
- This data is encrypted in transit using TLS.
- The retention period is set by Google. The AdMob developer documentation does not state a retention period. How Google uses information from partner apps is as described in [Google's explanation](https://policies.google.com/technologies/partner-sites).
- Ad consent: The App does not show an ad consent form. For this reason, the App is not released in the European Economic Area (EEA), the United Kingdom, or Switzerland, where a consent form is required.

### 5. Payments — Tips (Google Play)

The Settings screen offers a tip, "개발자에게 커피 한 잔" ("a coffee for the developer"). You can tip more than once. A tip does not unlock any feature or benefit, and the ads in section 4 stay the same. Payment and purchase records are handled by Google Play Billing; the App does not receive card or other payment details. The App does not store on your device whether you have tipped or how many times.

When you open the App, it asks Google Play Billing once for your purchase records. If a tip payment has not been finished yet (for example, a payment approved while the App was closed), the App finishes it (consumes it) so that you can tip again.

### 6. Children

The App is not directed at children.

### 7. How to delete your information

- Uninstalling the App deletes the brewing data and the last-export time stored on your device. Backup files you exported yourself stay where you saved them, so you need to delete them yourself. The operating system's automatic backup in section 2 is separate from uninstalling.
- Deleting the operating system's automatic backup: If you turn off backup on your device, your backups are deleted. Backups are made, managed, and deleted from a mobile device. If you don't use your device for 57 days, the backed-up data (except photos or videos) is also erased.
- Resetting or deleting your advertising ID: On your device, go to Settings → Privacy → Ads and choose "Reset Advertising ID" or "Delete Advertising ID". Even if the advertising ID is deleted, apps may have their own settings. (Menu names may differ by device.)
- You can review and control ad personalization for your Google Account in My Ad Center, and your Google activity history in My Activity.
- Purchase records are kept by Google Play. You can see your order history in the Play Store app (profile icon at the top right → "Payments & subscriptions" → "Budget & history") or under "Activity" on payments.google.com. When you make a purchase, Google sends a confirmation email with your order information to the Google Account used for the purchase.

### 8. Required disclosures

- Purposes of processing: section 4
- Processing and retention period: The operator does not receive personal information, so it keeps none. Data stored on your device remains until you uninstall the App (for the operating system's automatic backup, see sections 2 and 7). The retention period for AdMob data is set by Google. The AdMob developer documentation does not state a retention period. How Google uses information from partner apps is as described in [Google's explanation](https://policies.google.com/technologies/partner-sites).
- Provision to third parties: section 4 (AdMob shares the data it collects with Google)
- Destruction: section 7
- Entrusting of processing: The operator does not receive personal information, so there is no one it entrusts with processing. Ads and payments are handled directly by the Google services in sections 4 and 5.
- Sensitive information and pseudonymized information: not processed.
- Rights of users and legal representatives, and how to exercise them: No information is kept on the operator's side. You delete the information on your device yourself as described in section 7. For information handled by Google, use the Google tools in section 7. For questions, see section 10. For legal representatives, see section 6 (the App is not directed at children).
- Person responsible for privacy: TTT.Studio · ttt.studio.support@gmail.com
- Automatic collection tools and how to refuse them: the advertising ID in section 4 · resetting or deleting the advertising ID in section 7.

### 9. Changes

If this policy changes, the new version will be posted on this page with a new effective date.

### 10. Contact

TTT.Studio — ttt.studio.support@gmail.com
