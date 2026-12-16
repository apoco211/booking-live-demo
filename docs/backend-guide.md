# 실동작 QR 예약 데모 — 백엔드 연동 가이드

`booking-live-demo.html`을 로컬 시뮬레이션에서 실제 운영 구조로 바꾸는 방법입니다.
Google Apps Script 웹앱 하나가 서버 역할을 하고, Google 시트가 데이터베이스,
텔레그램 봇과 지메일이 사장님 알림 채널이 됩니다.

## 1. 구조 요약

```
손님 폰 (QR → booking-live-demo.html)
        │  HTTPS (GET 조회 / POST 예약)
        ▼
Google Apps Script 웹앱 (Code.gs)
        ├── Google 시트          ← 예약 데이터 저장
        ├── 텔레그램 봇          ← 사장님 폰 즉시 알림
        └── 지메일 (MailApp)     ← 사장님 메일 알림
사장님 폰 (?admin=1) ── 같은 웹앱으로 확정·취소·마감 잠금
```

**월 0원인 이유**

- 정적 HTML은 GitHub Pages 같은 무료 정적 호스팅에 올리면 서버 비용이 없습니다.
- Apps Script 웹앱, Google 시트, 텔레그램 봇 API, 지메일 발송은 모두 무료 등급 안에서
  동작합니다. 소규모 매장 규모에서는 아래 6번의 한도에 닿지 않습니다.
- 별도 서버·데이터베이스를 임대하지 않으므로 고정비가 생기지 않습니다.

**실비가 나가는 것과의 구분**

| 항목 | 이 구조 | 비용이 생기는 경우 |
| --- | --- | --- |
| 서버·DB | Apps Script + 시트 (무료) | 트래픽이 커져 전용 서버로 옮길 때 |
| 사장님 알림 | 텔레그램·지메일 (무료) | 문자(SMS)·카카오 알림톡은 건당 과금 |
| 도메인 | 기본 주소 사용 시 0원 | 자체 도메인을 연결하면 연 단위 등록비 |
| 결제 | 이 데모 범위 밖 | PG 연동 시 수수료 별도 |

즉 "서버 유지비 0원"은 무료 등급 한도 안에서 0원이라는 뜻이며, 한도를 넘거나
문자·알림톡·도메인 같은 별도 서비스를 붙이면 그만큼 비용이 생깁니다.

## 2. 시트 준비

1. Google 드라이브에서 새 스프레드시트를 만들고 이름을 정합니다(예: `카페 온기 예약`).
2. 시트 탭 이름을 `예약`으로 바꿉니다. 아래 `Code.gs`의 `SHEET_NAME`과 같아야 합니다.
3. 첫 행에 아래 열 제목을 순서대로 넣습니다. 코드가 이 순서를 기준으로 읽고 씁니다.

| 열 | 제목 | 내용 |
| --- | --- | --- |
| A | 예약ID | `온기-1218-1430-1` 형식 |
| B | 접수시각 | 예약이 들어온 시각 |
| C | 날짜 | `2026-12-18` |
| D | 시간 | `14:30` |
| E | 인원 | 숫자 |
| F | 이름 | 손님 이름 |
| G | 연락처 | 손님 연락처 |
| H | 요청사항 | 선택 입력 |
| I | 상태 | 신청 / 확정 / 취소 / 노쇼 |
| J | 처리시각 | 상태가 마지막으로 바뀐 시각 |
| K | 메모 | 사장님 메모용(선택) |

4. 마감 잠금 기록용으로 `잠금` 탭을 하나 더 만듭니다. 열은 `날짜 | 시간 | 사유` 세 개입니다.
   잠긴 시간대는 행이 존재하고, 해제하면 행이 삭제됩니다.
5. 정원·영업시간·기본 마감 시간대는 코드 상수 또는 Script Properties로 관리합니다.
   - 코드 상수: `SEATS_PER_SLOT`(시간대 정원), `OPEN_TIME`, `CLOSE_TIME`,
     `SLOT_MINUTES`, `CLOSED_SLOTS`(기본 브레이크).
   - 매장마다 자주 바꾸는 값은 Script Properties에 같은 이름으로 넣어 두면
     코드 수정 없이 바꿀 수 있습니다(아래 코드는 속성이 있으면 그 값을 우선합니다).

## 3. `Code.gs` 전체 코드

Apps Script 편집기에 그대로 붙여넣는 코드입니다. 맨 위 `SPREADSHEET_ID`만
자기 시트 ID로 바꾸면 됩니다. 시트 ID는 시트 주소의 `/d/`와 `/edit` 사이 문자열입니다.

```javascript
/**
 * 카페 온기 예약 백엔드 (Google Apps Script 웹앱)
 * - doGet:  ping / day / adminDay
 * - doPost: reserve / status / slotLock
 * - 동시 예약 방지는 LockService가 담당한다.
 */

// ===== 상수 =====
const SPREADSHEET_ID = '여기에_스프레드시트_ID';   // 시트 주소 /d/ 와 /edit 사이
const SHEET_NAME = '예약';
const LOCK_SHEET_NAME = '잠금';
const BUSINESS_NAME = '카페 온기';

// Script Properties 키 이름
const PROP = {
  TELEGRAM_TOKEN: 'TELEGRAM_TOKEN',
  TELEGRAM_CHAT_ID: 'TELEGRAM_CHAT_ID',
  ADMIN_EMAIL: 'ADMIN_EMAIL',
  ADMIN_KEY: 'ADMIN_KEY',
  SEATS_PER_SLOT: 'SEATS_PER_SLOT',
  CLOSED_SLOTS: 'CLOSED_SLOTS'   // 예: "15:00" 또는 "15:00,16:00"
};

// 기본값 (Script Properties에 값이 있으면 그쪽을 우선)
const DEFAULTS = {
  SEATS_PER_SLOT: 8,
  OPEN_TIME: '11:00',
  CLOSE_TIME: '21:00',
  SLOT_MINUTES: 60,
  CLOSED_SLOTS: ['15:00']
};

function prop(key) {
  return PropertiesService.getScriptProperties().getProperty(key);
}
function seatsPerSlot() {
  const v = Number(prop(PROP.SEATS_PER_SLOT));
  return v > 0 ? v : DEFAULTS.SEATS_PER_SLOT;
}
function closedSlots() {
  const v = prop(PROP.CLOSED_SLOTS);
  if (v === null || v === undefined) return DEFAULTS.CLOSED_SLOTS;
  return v.split(',').map(s => s.trim()).filter(Boolean);
}

// ===== 응답 헬퍼 =====
function jsonOut(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
function ok(data) { return jsonOut({ ok: true, data: data || {} }); }
function fail(error, message) { return jsonOut({ ok: false, error: error, message: message }); }

// ===== 시트 접근 =====
function bookSheet() {
  return SpreadsheetApp.openById(SPREADSHEET_ID).getSheetByName(SHEET_NAME);
}
function lockSheet() {
  const ss = SpreadsheetApp.openById(SPREADSHEET_ID);
  return ss.getSheetByName(LOCK_SHEET_NAME) || ss.insertSheet(LOCK_SHEET_NAME);
}
// 열 순서: 예약ID, 접수시각, 날짜, 시간, 인원, 이름, 연락처, 요청사항, 상태, 처리시각, 메모
function readReservations() {
  const values = bookSheet().getDataRange().getValues();
  const rows = [];
  for (let i = 1; i < values.length; i++) {
    const r = values[i];
    if (!r[0]) continue;
    rows.push({
      row: i + 1,
      id: String(r[0]),
      date: normalizeDate(r[2]),
      time: normalizeTime(r[3]),
      party: Number(r[4]) || 0,
      name: String(r[5] || ''),
      phone: String(r[6] || ''),
      request: String(r[7] || ''),
      status: String(r[8] || '신청')
    });
  }
  return rows;
}
function normalizeDate(v) {
  if (v instanceof Date) return Utilities.formatDate(v, Session.getScriptTimeZone(), 'yyyy-MM-dd');
  return String(v).slice(0, 10);
}
function normalizeTime(v) {
  if (v instanceof Date) return Utilities.formatDate(v, Session.getScriptTimeZone(), 'HH:mm');
  return String(v).slice(0, 5);
}
function readLocks() {
  const values = lockSheet().getDataRange().getValues();
  const locks = {};
  for (let i = 1; i < values.length; i++) {
    if (!values[i][0]) continue;
    locks[normalizeDate(values[i][0]) + '|' + normalizeTime(values[i][1])] =
      { closed: true, reason: String(values[i][2] || '마감') };
  }
  return locks;
}
function isLocked(locks, date, time) {
  if (Object.prototype.hasOwnProperty.call(locks, date + '|' + time)) return locks[date + '|' + time];
  if (closedSlots().indexOf(time) >= 0) return { closed: true, reason: '브레이크' };
  return { closed: false, reason: '' };
}
function usedSeats(rows, date, time) {
  return rows
    .filter(r => r.date === date && r.time === time && (r.status === '신청' || r.status === '확정'))
    .reduce((sum, r) => sum + r.party, 0);
}
function digits(s) { return String(s || '').replace(/\D/g, ''); }
function maskName(name) {
  const s = String(name || '').trim();
  if (s.length <= 1) return s || '-';
  if (s.length === 2) return s[0] + '*';
  return s[0] + '*' + s[s.length - 1];
}
function maskPhone(phone) {
  const d = digits(phone);
  return d.length >= 7 ? d.slice(0, 3) + '-****-' + d.slice(-4) : '010-****-****';
}
function labelDate(date) {
  const p = date.split('-').map(Number);
  const d = new Date(p[0], p[1] - 1, p[2]);
  return (p[1]) + '/' + p[2] + '(' + '일월화수목금토'[d.getDay()] + ')';
}
function publicReservation(r) {
  // 손님 화면에는 마스킹된 값만 내려간다.
  return { id: r.id, date: r.date, time: r.time, party: r.party,
           name: maskName(r.name), phone: maskPhone(r.phone),
           request: r.request, status: r.status };
}

// ===== 알림 =====
function notifyText(kindLabel, r) {
  return '[' + BUSINESS_NAME + '] ' + kindLabel + '\n' +
    labelDate(r.date) + ' ' + r.time + ' · ' + r.party + '인\n' +
    '예약번호 ' + r.id + '\n' +
    '연락처 ' + maskPhone(r.phone) + '\n' +
    '요청사항: ' + (r.request || '없음');
}
function sendTelegram(text) {
  const token = prop(PROP.TELEGRAM_TOKEN);
  const chatId = prop(PROP.TELEGRAM_CHAT_ID);
  if (!token || !chatId) return;
  try {
    // parse_mode HTML에서는 <, >, &가 태그로 해석되므로 손님 입력값을 먼저 이스케이프한다.
    const safe = String(text).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
    UrlFetchApp.fetch('https://api.telegram.org/bot' + token + '/sendMessage', {
      method: 'post',
      contentType: 'application/json',
      payload: JSON.stringify({ chat_id: chatId, text: safe, parse_mode: 'HTML' }),
      muteHttpExceptions: true
    });
  } catch (e) {
    // 알림 실패해도 예약 자체는 성공으로 처리하고 로그만 남긴다.
    Logger.log('텔레그램 전송 실패: ' + e);
  }
}
function sendAdminEmail(kindLabel, r) {
  const to = prop(PROP.ADMIN_EMAIL);
  if (!to) return;
  try {
    const subject = '[' + BUSINESS_NAME + '] ' + kindLabel + ' · ' +
      r.date.slice(5).replace('-', '/') + ' ' + r.time + ' · ' + r.party + '인';
    MailApp.sendEmail(to, subject, notifyText(kindLabel, r) +
      '\n\n이름 ' + maskName(r.name) + '\n상태 ' + r.status + '\n사장님 확인 후 확정해 주세요.');
  } catch (e) {
    Logger.log('메일 전송 실패: ' + e);
  }
}
function notifyAll(kindLabel, r) {
  sendTelegram(notifyText(kindLabel, r));
  sendAdminEmail(kindLabel, r);
}

// ===== GET =====
function doGet(e) {
  try {
    const action = (e.parameter.action || 'ping');
    if (action === 'ping') return ok({ mode: 'gas', business: BUSINESS_NAME });
    if (action === 'day' || action === 'adminDay') {
      const date = e.parameter.date;
      if (!date) return fail('BAD_REQUEST', '날짜가 필요합니다');
      const rows = readReservations().filter(r => r.date === date);
      return ok({
        date: date,
        reservations: rows.map(publicReservation),
        slotLocks: readLocks()
      });
    }
    return fail('BAD_REQUEST', '알 수 없는 요청입니다');
  } catch (err) {
    return fail('SERVER', '서버 오류가 발생했습니다: ' + err.message);
  }
}

// ===== POST =====
function doPost(e) {
  try {
    const body = JSON.parse(e.postData.contents || '{}');
    if (body.action === 'reserve') return handleReserve(body);
    if (body.action === 'status') return handleStatus(body);
    if (body.action === 'slotLock') return handleSlotLock(body);
    return fail('BAD_REQUEST', '알 수 없는 요청입니다');
  } catch (err) {
    return fail('SERVER', '서버 오류가 발생했습니다: ' + err.message);
  }
}
function checkAdmin(body) {
  const key = prop(PROP.ADMIN_KEY);
  return !!key && body.adminKey === key;
}

function handleReserve(body) {
  // 동시 예약 방지의 핵심: 검사와 저장을 잠금 안에서 한 번에 처리한다.
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const date = String(body.date || ''), time = String(body.time || '');
    const party = Number(body.party) || 0;
    const name = String(body.name || '').trim();
    const phone = String(body.phone || '').trim();
    if (!date || !time || party < 1 || name.length < 2 ||
        digits(phone).length < 10 || digits(phone).length > 11) {
      return fail('BAD_REQUEST', '입력값을 확인해 주세요');
    }
    const locks = readLocks();
    if (isLocked(locks, date, time).closed) return fail('LOCKED', '마감된 시간대입니다');

    const rows = readReservations();
    const dup = rows.some(r => r.date === date && r.time === time &&
      (r.status === '신청' || r.status === '확정') && digits(r.phone) === digits(phone));
    if (dup) return fail('DUPLICATE', '이미 같은 시간에 신청한 예약이 있습니다');

    if (party > seatsPerSlot() - usedSeats(rows, date, time)) {
      return fail('FULL', '방금 잔여석이 마감되었습니다');
    }
    const prefix = '온기-' + date.slice(5).replace('-', '') + '-' + time.replace(':', '') + '-';
    const seq = rows.filter(r => r.id.indexOf(prefix) === 0).length + 1;
    const reservation = {
      id: prefix + seq, date: date, time: time, party: party,
      name: name, phone: phone, request: String(body.request || ''), status: '신청'
    };
    bookSheet().appendRow([
      reservation.id, new Date(), date, time, party, name, phone,
      reservation.request, '신청', new Date(), ''
    ]);
    notifyAll('새 예약 신청', reservation);
    return ok({ reservation: publicReservation(reservation) });
  } finally {
    lock.releaseLock();
  }
}

function handleStatus(body) {
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const rows = readReservations();
    const target = rows.filter(r => r.id === body.id)[0];
    if (!target) return fail('NOT_FOUND', '예약을 찾을 수 없습니다');
    const status = String(body.status || '');
    if (['확정', '취소', '노쇼'].indexOf(status) < 0) return fail('BAD_REQUEST', '상태값이 올바르지 않습니다');
    // 확정·노쇼는 사장님만. 취소는 본인 연락처가 일치하면 손님도 가능하다.
    const isAdmin = checkAdmin(body);
    const isOwner = digits(body.phone) && digits(body.phone) === digits(target.phone);
    if (!isAdmin && !(status === '취소' && isOwner)) {
      return fail('UNAUTHORIZED', '권한이 없습니다');
    }
    const sheet = bookSheet();
    sheet.getRange(target.row, 9).setValue(status);        // 상태
    sheet.getRange(target.row, 10).setValue(new Date());   // 처리시각
    target.status = status;
    const label = status === '확정' ? '예약 확정' : (status === '취소' ? '예약 취소' : '노쇼 처리');
    notifyAll(label, target);
    return ok({ reservation: publicReservation(target) });
  } finally {
    lock.releaseLock();
  }
}

function handleSlotLock(body) {
  if (!checkAdmin(body)) return fail('UNAUTHORIZED', '권한이 없습니다');
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const date = String(body.date || ''), time = String(body.time || '');
    const sheet = lockSheet();
    const values = sheet.getDataRange().getValues();
    let foundRow = -1;
    for (let i = 1; i < values.length; i++) {
      if (normalizeDate(values[i][0]) === date && normalizeTime(values[i][1]) === time) { foundRow = i + 1; break; }
    }
    if (body.closed) {
      if (foundRow > 0) sheet.getRange(foundRow, 3).setValue(body.reason || '마감');
      else sheet.appendRow([date, time, body.reason || '마감']);
    } else if (foundRow > 0) {
      sheet.deleteRow(foundRow);
    }
    const label = body.closed ? '마감 잠금' : '마감 잠금 해제';
    sendTelegram('[' + BUSINESS_NAME + '] ' + label + '\n' + labelDate(date) + ' ' + time +
      ' · 사유 ' + (body.reason || '마감'));
    return ok({ date: date, time: time, closed: !!body.closed, reason: body.reason || '' });
  } finally {
    lock.releaseLock();
  }
}
```

고객에게도 메일을 보내고 싶으면 `MailApp.sendEmail`을 한 번 더 호출하면 됩니다.
다만 지메일 하루 발송 한도를 함께 쓰므로, 손님 메일은 선택 사항으로 두는 편이 안전합니다.

## 4. 배포 절차 (모바일 기준 단계별)

폰 브라우저에서도 가능하지만, 붙여넣기와 권한 승인 화면이 작으므로
가능하면 큰 화면에서 한 번만 해 두는 것을 권합니다.

1. Google 드라이브에서 스프레드시트를 만들고 2번대로 `예약`·`잠금` 탭과 열 제목을 준비합니다.
2. 시트 메뉴 **확장 프로그램 → Apps Script**를 엽니다.
3. 기본 `Code.gs` 내용을 지우고 위 코드를 붙여넣은 뒤, `SPREADSHEET_ID`를 자기 시트 ID로 바꿉니다.
4. 왼쪽 **프로젝트 설정(톱니바퀴) → 스크립트 속성**에 4개를 추가합니다.
   - `TELEGRAM_TOKEN` — 5번에서 받은 봇 토큰
   - `TELEGRAM_CHAT_ID` — 사장님 대화방 ID
   - `ADMIN_EMAIL` — 알림 받을 사장님 메일
   - `ADMIN_KEY` — 사장님 조작 검증용 긴 임의 문자열(남이 추측할 수 없게)
5. **배포 → 새 배포 → 유형: 웹앱**을 고릅니다.
   - 실행: **나**
   - 액세스 권한: **모든 사용자** (손님 폰이 로그인 없이 호출해야 하므로)
6. 배포 후 나오는 웹앱 URL을 복사합니다.
7. `booking-live-demo.html` 맨 위 `CONFIG.backend`를 이렇게 바꿉니다.

   ```js
   backend: { mode: "gas", url: "복사한_웹앱_URL", adminKey: "ADMIN_KEY와 같은 값" }
   ```

8. 처음 배포·실행 때 시트·메일·외부 호출 권한 승인 화면이 뜹니다. 본인 계정으로 승인합니다.
9. 폰에서 페이지를 열고 예약 1건을 신청합니다.
10. 텔레그램 도착, 메일 도착, 시트에 행이 생겼는지, 잔여석이 줄었는지 확인합니다.
11. 코드를 고친 뒤에는 **배포 → 배포 관리 → 수정 → 새 버전**으로 다시 배포해야 반영됩니다.
    URL은 그대로 유지됩니다.

## 5. 텔레그램 봇 만들기

1. 텔레그램에서 `@BotFather`를 검색해 대화를 엽니다.
2. `/newbot`을 보내고 봇 이름과 사용자 이름(끝이 `bot`으로 끝나야 함)을 정합니다.
3. BotFather가 주는 토큰을 복사해 Script Properties `TELEGRAM_TOKEN`에 넣습니다.
   토큰은 비밀번호와 같으므로 채팅·문서에 그대로 공유하지 않습니다.
4. 사장님 폰에서 방금 만든 봇을 검색해 대화를 열고 아무 메시지나 한 번 보냅니다.
5. 브라우저에서 아래 주소를 엽니다(토큰 부분만 교체).

   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```

6. 응답 JSON에서 `"chat":{"id": 숫자}` 부분의 숫자가 `TELEGRAM_CHAT_ID`입니다.
7. 사장님 폰에서 봇 대화방을 길게 눌러 **고정**해 두면 알림을 놓치지 않습니다.
   봇 알림음만 따로 크게 설정해 두는 것도 좋습니다.

## 6. 무료 한도

아래 수치는 Google 공식 문서 「Quotas for Google Services」를 **2026-12-17에 직접 확인한 값**입니다
(https://developers.google.com/apps-script/guides/services/quotas). 정책은 예고 없이 바뀔 수 있으니
납품 전에 같은 문서에서 한 번 더 확인하세요. 값은 사용자 1명 기준이며 매일 초기화됩니다.

| 항목 | 개인 계정(gmail.com) | Google Workspace | 비고 |
| --- | --- | --- | --- |
| 스크립트 실행 시간 | 6분 / 1회 | 6분 / 1회 | 예약 1건 처리는 보통 수 초 |
| `UrlFetchApp` 호출 | 20,000 / 일 | 100,000 / 일 | 예약 1건당 텔레그램 1회 |
| `MailApp` 메일 수신자 | 100 / 일 | 1,500 / 일 | 예약 1건당 사장님 메일 1통 |
| 트리거 총 실행 시간 | 90분 / 일 | 6시간 / 일 | 이 구조는 트리거를 쓰지 않음 |
| 동시 실행 | 사용자당 30 | 사용자당 30 | 동시 예약 폭주에도 여유 |
| `Properties` 읽기·쓰기 | 50,000 / 일 | 500,000 / 일 | 설정값 읽기 수준 |

소규모 매장(하루 예약 30건 내외)에 충분한 이유:

- 예약 1건이 만드는 호출은 시트 읽기·쓰기, 텔레그램 1회, 메일 1통이 전부입니다.
  하루 30건이면 외부 호출 약 30회, 메일 약 30통으로 개인 계정 한도(20,000회·100통)에
  크게 못 미칩니다. 메일 한도(100통)가 가장 먼저 닿는 값이므로, 하루 예약이 60건을
  넘기 시작하면 손님 메일 발송은 끄고 사장님 알림만 남기거나 Workspace로 옮기는 것이 좋습니다.
- 손님 화면 조회는 날짜별 GET이라 가볍고, 동시 접속이 몰려도 `LockService`가
  예약 쓰기만 줄 세우므로 정원 초과가 생기지 않습니다.
- 한도에 가까워지는 신호는 알림 지연·실패 로그로 먼저 보이므로, 그때 Workspace 전환이나
  전용 서버 이전을 검토하면 됩니다.

## 7. 보안·개인정보

**손님 취소 요청**: 손님 화면은 서버에서 마스킹된 연락처만 받으므로, 연결(gas) 모드에서는
페이지가 예약 직전에 입력한 원래 번호를 그 기기 localStorage(`…-my-phones`)에만 보관해
취소 요청에 함께 보냅니다. 번호가 일치할 때만 취소가 통과하고, 확정·노쇼는 `adminKey`가 있는
사장님만 가능합니다. 손님이 기기를 바꾸면 내 예약 취소가 되지 않으니, 그때는 매장에 연락하는
흐름으로 안내하세요.

- **시트 공유**: 스프레드시트는 사장님 본인 계정만 볼 수 있게 둡니다. 링크 공유를 켜지 않습니다.
- **`adminKey` 주의**: HTML 파일 안에 넣은 `adminKey`는 페이지를 여는 누구나 소스에서
  볼 수 있습니다. 데모·시연용으로는 충분하지만, 실제 납품 시에는 사장님 화면에서
  PIN을 입력받아 서버가 검증하는 방식(서버 측 PIN 발급)으로 바꾸는 것을 권장합니다.
  최소한 `adminKey`는 길고 무작위한 값으로 정하고, 유출이 의심되면 속성과 HTML을 함께 바꿉니다.
- **손님 화면 데이터**: 서버는 이름·연락처를 마스킹해서만 내려줍니다.
  원본은 시트 안에만 있습니다.
- **개인정보 보관·삭제**: 예약 목적이 끝나면 보관 기간을 정해 주기적으로 행을 삭제합니다.
  예: 방문 완료 후 일정 기간이 지난 행 삭제, 취소·노쇼 행은 통계만 남기고 연락처 삭제.
  매장 정책에 맞춰 기준을 문서로 남겨 두세요.
- **데모 데이터 비우기**: 시연이 끝나면 시트의 샘플 행과 `잠금` 탭을 비우고,
  HTML을 로컬 모드로 되돌리거나 실제 매장 정보로 교체합니다.
  텔레그램 토큰·`ADMIN_KEY`는 시연용과 운영용을 분리하는 것이 좋습니다.

## 8. 실제 납품 체크리스트 + 고객 인수 30분 절차

체크리스트 (10줄 이내):

1. 매장 상호·영업시간·정원·브레이크를 `CONFIG`와 Script Properties에 반영했는가
2. 시트 열 제목과 탭 이름이 코드와 일치하는가
3. Script Properties 4개가 운영용 값으로 들어갔는가
4. 웹앱 배포가 최신 버전이고 URL이 HTML에 들어갔는가
5. 예약 → 텔레그램·메일 도착 → 시트 기록 → 잔여석 감소를 확인했는가
6. 중복 신청·마감 잠금·취소 후 좌석 복구를 확인했는가
7. 사장님 화면 주소(`?admin=1`)와 PIN/키 관리 방법을 전달했는가
8. 개인정보 보관·삭제 기준을 매장과 합의했는가
9. QR 코드를 만들어 매장·채널에 붙일 위치를 정했는가
10. 코드·시트·봇 소유권을 고객 계정으로 넘겼는가

고객 인수 30분 절차:

- 0~10분: 손님 화면으로 예약 1건을 같이 신청하고 잔여석 변화를 확인합니다.
- 10~20분: 사장님 화면에서 확정·취소·마감 잠금을 직접 눌러 보게 합니다.
- 20~25분: 텔레그램 알림 확인과 대화방 고정을 마칩니다.
- 25~30분: 시트 위치, 개인정보 삭제 기준, 문제 생겼을 때 연락 방법을 정리합니다.

## 9. Firebase 대안

Firebase(Firestore)로도 같은 구조를 만들 수 있습니다. 다만 이 규모에서는
Apps Script를 권장합니다.

- **Firestore 보안 규칙**: 손님 쓰기를 허용하면서 정원 초과를 막으려면
  트랜잭션과 규칙을 함께 설계해야 하고, 규칙 실수가 곧 데이터 노출로 이어집니다.
  Apps Script는 서버 코드 한 곳에서 검사하므로 실수 지점이 적습니다.
- **무료 등급 제약**: Firestore 무료 등급에는 읽기·쓰기 횟수와 저장 용량 한도가 있어
  (정확한 수치는 공식 문서 확인 필요) 조회가 잦은 화면에서는 설계가 더 필요합니다.
- **푸시 알림**: Firestore만으로는 사장님 폰에 알림을 보낼 수 없어
  Cloud Functions가 필요한데, 이는 유료 요금제 전환을 요구하는 경우가 많습니다.
  Apps Script는 텔레그램·메일을 무료로 바로 보낼 수 있습니다.
- **데이터 확인**: 사장님이 시트에서 예약을 눈으로 보고 고치는 방식이
  소규모 매장 운영에는 더 익숙하고 빠릅니다.

규모가 커져 실시간 동기화·회원 로그인·결제가 필요해지면 그때 Firebase나
전용 서버로 이전을 검토하면 됩니다. 화면 코드는 `Api` 어댑터만 교체하면 되도록
분리해 두었습니다.
