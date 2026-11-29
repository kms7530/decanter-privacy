---
layout: default
title: Decanter 개인정보 처리방침 / Privacy Policy
---
# Decanter 개인정보 처리방침 / Privacy Policy

[지원 / Support](support.html)

# 한국어

## 1. 개요

Decanter 모바일 앱(iPhone·iPad, 이하 "앱")은 이용자가 **직접 연결한 본인(또는 소속 조직)의 Decanter 서버**에 접속해 문서를 읽고, 검색하고, 대화하고, 지식 그래프를 보는 클라이언트입니다. 앱에는 계정 가입·로그인, 분석, 광고, 추적 기능이 없으며, **곽민석**(이하 "개발자")은 일반 이용자를 위한 서버를 운영하지 않으며 공개 데모 서버·앱 내 데모 모드·푸시·원격 설정 서버를 제공하지 않습니다. App Store 심사 기간에는 가상 샘플 데이터로 제한한 임시 심사 서버를 운영할 수 있습니다. 일반적인 앱 이용 과정에서는 이용자의 개인정보를 수집하거나 전송받지 않습니다. 문의나 신고를 보내면 그 내용을 받습니다. 이용자의 문서·대화·검색어는 이용자가 연결한 서버로만 전송됩니다.

## 2. 처리(수집)하는 정보와 목적

앱의 일반적인 이용 과정에서 개발자가 수집하는 개인정보는 **없습니다**. 문의나 신고를 보내면 그 내용을 받습니다. 심사 서버의 예외는 3항을 참고하십시오. 다만 앱은 기능 제공을 위해 아래 정보를 **이용자의 기기 안에서** 처리하며, 이용자가 연결한 서버로 전송합니다.

| 정보 | 처리 위치 | 목적 |
|---|---|---|
| 서버 연결 정보: 연결 이름, 서버 주소(URL), 서버 식별자, 서버 인증서·암호화 키 지문 | 기기 내 앱 전용 저장 영역 | 연결 유지, 서버 신원 확인(핀닝) |
| 서버 접속 토큰(연결 시 입력한 토큰 또는 클레임 코드로 발급받은 토큰) | 기기 Keychain | 서버 인증 |
| 마지막으로 선택한 서버 이름·워크스페이스 식별자 | 기기 앱 설정 저장소 | 앱 재실행 시 이전 화면 복원 |
| 문서 내용, 검색어, 채팅 메시지, 그래프 데이터 | 이용자가 연결한 서버(앱은 화면 표시를 위해 메모리에서 처리) | 문서 열람·검색·대화·그래프 표시 |
| 기기 이름 표기("Decanter iOS") | 이용자 서버(클레임 코드로 토큰 발급 시 토큰 이름으로 전송) | 서버의 토큰 목록에서 기기 구분 |

- 앱은 연락처, 위치, 사진, 카메라, 마이크, 광고 식별자(IDFA), 기기 고유 식별자 등에 접근하지 않습니다.
- 앱이 요청하는 권한은 **로컬 네트워크**(같은 Wi-Fi·Tailscale 상의 본인 서버 접속) 하나이며, 안내 문구는 "Decanter connects to your Decanter server on your local network or over Tailscale."입니다.
- 열어 본 문서 내용은 앱이 실행되는 동안 메모리에만 보관되고(최대 20건·64MB) 디스크에 저장하지 않습니다.
- 채팅 초안·메시지·토큰은 로그로 남기거나 앱 설정 저장소에 저장하지 않도록 구현되어 있습니다.
- 앱은 서버와의 통신을 휘발성(비영속) 네트워크 세션으로 수행하며 쿠키와 HTTP 캐시를 사용하지 않습니다.

## 3. 이용자가 연결한 서버와 외부 모델 제공자

외부 모델 제공자 사용 시 앱은 이 기기에서 처음 한 번 명시적인 동의를 요청합니다. 거부하면 이 기기에서는 외부 제공자로 보내지 않습니다. 설정에서 다시 켤 때 다시 동의를 요청하며 언제든 끌 수 있습니다.

- 앱이 접속하는 서버는 **이용자(또는 이용자가 속한 조직)가 직접 운영·지정**하는 Decanter 서버입니다. 개발자는 그 서버에 접근할 수 없으며 서버 운영 주체가 아닙니다. 서버에 저장된 데이터의 처리는 해당 서버 운영자의 정책에 따릅니다. 예외적으로 임시 심사 서버는 개발자가 운영하며 가상 샘플 데이터만 사용합니다. 심사관에게는 가상 내용만 입력하도록 안내합니다. 관리자 로그인 실패 시 클라이언트 IP가 서버 표준 오류에 기록될 수 있고, 심사관이 작성한 채팅은 서버에 저장됩니다. 심사 종료 후 전용 서버 상태와 운영 로그를 삭제합니다. 심사 기간에 개발자가 운영하는 임시 심사 서버에 심사관이 입력한 내용이 저장되므로, App Store 개인정보 라벨에는 '기타 사용자 콘텐츠'(앱 기능 목적, 사용자와 연결 안 됨, 추적 안 함)를 선언합니다. 터널 제공자의 로그는 해당 제공자의 정책에 따릅니다.
- Decanter 서버는 **이용자가 자신의 서버 설정에서 외부 모델 제공자(예: OpenAI, Codex 등)를 켠 경우에 한해** 대화·문서 내용 일부를 해당 제공자에게 전송할 수 있습니다. 이는 앱이 아니라 서버가 수행하며, 켜지 않으면 전송되지 않습니다. 이 경우 해당 제공자의 개인정보 처리방침이 적용되므로 활성화 전에 확인하시기 바랍니다.
- 서버가 해외에 있거나 외부 제공자가 해외 사업자인 경우, 이는 이용자의 설정에 따른 전송이며 개발자가 이전하는 것이 아닙니다.

## 4. 보관 및 삭제

- 서버 연결 정보·토큰·마지막 선택 정보는 **이용자가 삭제하기 전까지** 기기에 보관됩니다.
- **삭제 방법**
  - 앱 설정에서 "연결 삭제(Remove connection)"를 실행하면 해당 서버의 연결 정보, **Keychain에 저장된 토큰, 마지막 선택(워크스페이스) 기록이 기기에서 삭제**됩니다. 서버에 있는 문서는 삭제되지 않으며, 나중에 다시 연결할 수 있습니다. 
  - 앱을 삭제하면 앱이 기기에 저장한 모든 데이터(연결 정보, 앱 설정 저장소)가 삭제됩니다. Keychain 항목은 iOS 동작에 따라 앱 삭제 후에도 남을 수 있으므로, 먼저 설정에서 연결을 삭제하시기를 권장합니다.
- 서버 연결 정보 파일은 iOS가 제외 설정을 하지 않는 앱 영역에 저장되므로 이용자의 iCloud 또는 기기 백업에 포함될 수 있습니다. 토큰은 기기 전용 Keychain 항목이라 다른 기기로 복원되지 않습니다.
  - 서버에 이미 저장된 문서·대화 및 서버가 발급한 토큰의 폐기는 서버 운영자(서버 관리 화면)에게 요청·수행해야 합니다.
- 문의나 신고로 보낸 정보에 관한 삭제 요청은 문의처로 연락해 주세요.

## 5. 제3자 제공·위탁·국외 이전

- 개발자는 일반적인 앱 이용 과정에서 이용자의 개인정보를 제3자에게 **제공하거나 처리를 위탁하지 않으며, 국외로 이전하지 않습니다**.
- 앱에는 제3자 분석·광고·충돌 보고 SDK가 포함되어 있지 않으며, 앱은 이용자가 연결한 서버 외의 서버와 통신하지 않습니다.
- 위 3항의 서버·외부 모델 제공자 관련 전송은 이용자의 설정에 따른 것입니다.
- 이용자가 Apple 기기 설정에서 "분석 및 개선 공유"를 허용한 경우 Apple이 충돌·사용 정보를 개발자에게 제공할 수 있으며, 이는 Apple의 정책이 적용됩니다.

## 6. 전송·저장 보안 조치

- **전송 구간**: 서버 주소는 HTTPS를 권장하며, 앱은 HTTP를 로컬 네트워크(10.x, 172.16–31.x, 192.168.x, *.local)와 Tailscale(100.x, *.ts.net) 및 localhost 주소로만 허용합니다(그 밖의 주소는 HTTPS 필요). 앱은 iOS의 App Transport Security 예외를 추가로 선언하지 않습니다. 주소에 사용자 정보·쿼리·프래그먼트가 포함되면 거부됩니다.
- **서버 신원 확인**: 처음 연결할 때 서버의 인증서 지문과 암호화 신원 키 지문을 이용자가 확인하며, 이후에는 저장된 지문과 다르면 연결을 차단합니다(인증서 핀닝). 리다이렉트는 따르지 않습니다.
- **종단간 암호화(E2EE)**: 서버가 신원 키를 제공하고 이용자가 그 지문을 확인한 연결에서 앱과 서버 사이 요청·응답을 X25519 키 교환, HKDF-SHA256, ChaCha20-Poly1305 기반 터널로 암호화합니다(평문 HTTP 구간에서도 내용 보호).
- **자격 증명 저장**: 토큰은 iOS Keychain에 기기 전용 보안 설정로 저장되어(첫 잠금 해제 후 접근 가능) iCloud 키체인 등으로 다른 기기에 동기화되지 않습니다.
- 서버 쪽 토큰은 해시로 저장되고 권한 범위(read < compute < admin)가 구분됩니다(서버 구현 기준, 서버 운영자 책임 영역).
- 위 조치에도 불구하고 인터넷상의 완전한 보안은 보장할 수 없습니다.

## 7. 아동

앱은 만 14세 미만 아동을 대상으로 하지 않으며, 개발자는 일반적인 앱 이용 과정에서 아동을 포함해 누구의 개인정보도 수집하지 않습니다.

## 8. 이용자의 권리

문의나 신고로 보낸 정보에 대한 열람·정정·삭제·처리정지를 요청할 수 있습니다. 이용자는 (a) 앱 설정에서 언제든 연결과 토큰을 삭제할 수 있고, (b) 서버에 저장된 정보에 대한 권리 행사는 해당 서버 운영자에게 요청하실 수 있으며, (c) 이 방침에 관해 개발자에게 문의하실 수 있습니다. 관련 법령(「개인정보 보호법」 등)에 따른 권리는 보장됩니다.

## 9. 자동 수집 장치

앱은 쿠키, 광고 식별자, 추적 기술을 사용하지 않습니다. 앱은 Apple의 "추적" 정의에 해당하는 데이터 연결을 하지 않습니다.

## 10. 방침 변경

방침이 변경되면 이 페이지에 시행일과 함께 게시하며, 중요한 변경은 앱 업데이트 노트 등으로 알립니다.

## 11. 문의처

지원 요청과 응답 신고는 아래 이메일로 받습니다. 앱의 지원 메뉴와 응답 신고에는 앱 버전, 기기 정보, 이용자가 선택한 내용만 포함됩니다.

- 운영자(개인정보 처리자): **곽민석**
- 이메일: **kwak@minseok.me**
- 시행일: **2026년 12월 31일**

---

# English

## 1. Overview

The Decanter mobile app for iPhone and iPad (the "App") is a client for **your own Decanter server** (or your organization's), which you connect yourself. With it you read documents, search, chat, and view the knowledge graph. The App has no account sign-up or login, no analytics, no advertising and no tracking. **Minseok Kwak** (the "Developer") does not operate a server for general users or provide a public demo server, in-app demo mode, push or remote-config service. The Developer may operate a temporary server limited to fictional sample data during App Store review. The Developer does not collect or receive general users’ personal information during ordinary use of the App, but receives support requests and reports you send. Your documents, chats and search queries go only to the server you connected.

## 2. Information processed and purposes

The Developer collects **no personal information from general users** during ordinary use of the App. The Developer receives the content of support requests and reports you send. See Section 3 for the review server exception. To work, the App processes the following **on your device** and sends content to the server you connected.

| Information | Where | Purpose |
|---|---|---|
| Connection details: connection name, server URL, server ID, server certificate / encryption-key fingerprints | App-private storage on the device  | Keep the connection; verify the server's identity (pinning) |
| Server access token (entered by you, or issued by exchanging a claim code) | Device Keychain | Authenticate to your server |
| Last selected server name and workspace IDs | Device app settings storage | Restore your place on relaunch |
| Document content, search queries, chat messages, graph data | Your connected server (the App handles them in memory to display them) | Reading, search, chat, graph |
| Device label "Decanter iOS" | Your server (sent as the token name when a claim code is exchanged) | Tell devices apart in the server's token list |

- The App does not access contacts, location, photos, camera, microphone, advertising identifier (IDFA) or device-unique identifiers.
- The only permission it requests is **Local Network** (to reach your server on the same Wi-Fi or over Tailscale). The prompt text is: "Decanter connects to your Decanter server on your local network or over Tailscale."
- Opened document content is held only in memory while the App runs (up to 20 items / 64 MB) and is not written to disk.
- Chat drafts, messages and tokens are designed not to be logged or written to app settings storage.
- Network sessions are non-persistent; the App uses no cookies and no HTTP cache.

## 3. Your connected server and external model providers

Before using an external model provider, the App asks for your explicit consent once on this device. If you decline, content from this device is not sent to external providers. If you turn it on again in Settings, the App asks for consent again; you can turn it off at any time.

- The server the App talks to is a Decanter server **that you (or your organization) operate or designate**. The Developer cannot access it and is not its operator. How data stored there is handled is governed by that operator's policies. As an exception, the Developer operates the temporary review server using fictional sample data and asks reviewers to enter fictional content only. Failed administrator logins may write the client IP to server standard error, and reviewer chat messages are stored on the server. Dedicated server state and operational logs are deleted after review. Because content that reviewers enter is stored on the temporary review server the Developer operates during review, the App Store privacy label declares "Other User Content" (for app functionality, not linked to the user, not used for tracking). Tunnel provider logs are subject to that provider’s policy.
- **Only if you turn on an external model provider (for example OpenAI or Codex) in your own server's settings**, the server may send parts of conversations or document content to that provider. The server, not the App, does this, and nothing is sent if you leave it off. That provider's privacy policy then applies, so please review it before enabling.
- If your server is located abroad or the provider is a foreign company, that transfer follows your configuration; it is not a transfer by the Developer.

## 4. Retention and deletion

- Connection details, tokens and last-selected IDs stay on the device **until you delete them**.
- **How to delete**
  - In the App's Settings, choose "Remove connection": the saved connection, its **token in the Keychain, and the last-selected workspace record are deleted from the device**. Documents on the server are untouched, and you can add the server again later. 
  - Deleting the App removes everything the App stored in its own container (connection details, app settings storage). Keychain items may survive app deletion depending on iOS behavior, so we recommend removing connections in Settings first.
  - The connection file is stored in an app area that is not excluded from backup, so it may be included in your iCloud or device backups. Tokens are device-only Keychain items and are not restored to other devices.
  - Documents and chats already on the server, and tokens issued by the server, must be removed or revoked with the server operator.
- Contact the Developer to request deletion of information sent in a support request or report.

## 5. Third-party sharing, processors, international transfers

- During ordinary use of the App, the Developer does **not share your personal information with third parties, use processors, or transfer it internationally**.
- The App contains no third-party analytics, advertising or crash-reporting SDKs, and it contacts no servers other than the one you connected.
- Transfers described in Section 3 depend on your settings.
- If you enable "Share With App Developers" / analytics in iOS settings, Apple may provide crash and usage data to the Developer under Apple's own terms.

## 6. Security measures

- **In transit**: HTTPS is recommended. The App accepts plain HTTP only for local-network ranges (10.x, 172.16–31.x, 192.168.x, *.local), Tailscale (100.x, *.ts.net) and localhost (any other address requires HTTPS). The App declares no additional App Transport Security exceptions. Addresses with user info, query or fragment are rejected.
- **Server identity**: on first connection you confirm the server's certificate and encryption-identity fingerprints; later connections are blocked if the fingerprint differs (certificate pinning). Redirects are not followed.
- **End-to-end encryption (E2EE)**: on connections where the server provides an identity key and you have confirmed its fingerprint, requests and responses go through a tunnel using X25519 key agreement, HKDF-SHA256 and ChaCha20-Poly1305, so content stays protected even over plain HTTP.
- **Credential storage**: tokens are stored in the iOS Keychain as a device-only security setting (available after first unlock) and do not sync to other devices, including through iCloud Keychain.
- Server-side, tokens are stored as hashes and have scoped permissions (read < compute < admin) (server implementation; the server operator's responsibility).
- No method of transmission over the internet is perfectly secure.

## 7. Children

The App is not directed to children under 14 (or the applicable age in your country). The Developer collects no personal information from anyone, including children, during ordinary use of the App.

## 8. Your rights

You may request access, correction, deletion or restriction of information sent in a support request or report. You can (a) remove a connection and its token in Settings at any time, (b) direct requests about data on a server to that server's operator, and (c) contact the Developer about this policy. Rights under applicable law (such as Korea's PIPA, or GDPR/CCPA where applicable) are not limited by this policy.

## 9. Automatic collection and tracking

The App uses no cookies, advertising identifiers or tracking technologies, and does not link data in a way that counts as "tracking" under Apple's definition.

## 10. Changes

Changes will be posted on this page with the effective date; material changes will also be noted in the App's update notes.

## 11. Contact

Support requests and response reports are accepted at the email address below. The App support menu and response reports include only the app version, device information, and content you select.

- Operator (data controller): **Minseok Kwak**
- Email: **kwak@minseok.me**
- Effective date: **December 31, 2026**

---

