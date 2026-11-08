# Backlog — things noticed while working

A living list of problems and "could be written better" spots found during
day-to-day work. `AUDIT.md` is a dated snapshot and is not edited; this file is
the opposite — add to it whenever something is noticed, and mark items done
when they are fixed.

Rules:

- One entry per problem. Give it the next `B` number; numbers are never reused.
- If it overlaps an audit finding, say which (`F14`) instead of repeating it.
- When fixed, move it to **Done** with the commit hash — or the commit subject
  when the fix and the Done entry are in the same commit (a commit cannot
  contain its own hash: the hash is computed from the content). Don't delete
  it — the history of what went wrong is part of the learning.
- When an audit fix lands, update its row in **Audit status**.

Severity uses the audit's scale: CRITICAL · HIGH · MEDIUM · LOW.

Order of work (agreed 2026-09-10): audit findings first, most severe first;
backlog items at the end — unless one touches the same code as the audit fix
in progress, in which case it goes into that fix.

---

## Audit status

Tracks the findings in `AUDIT.md`. The audit's header names commit `7fbcd5f`;
the F4 history rewrite renamed it to **`15f88c3`**, so use that in git
commands (`git log 15f88c3..HEAD`).

Status last checked 2026-09-10 against the code. "Open" on a finding no
commit mentions means nothing has changed it, not that its code was re-read.

| ID | Severity | Finding | Status | Fixed by | What's left |
|---|---|---|---|---|---|
| F1 | CRITICAL | No authentication on any endpoint | Done | `f6e2b77`, `b251ea5`, `fe82165`, `26cf001`, `13942a2`, `1831b5d`, `456bb76`, `c2ba0a8`, `1f19a2e`, `95d9164`, `feat(backend): restrict the full leave list to supervisors` | Accepted limits: a role change takes effect when the user's token expires (up to 8h); tokens cannot be revoked early. The app talks HTTP, not HTTPS (B14) |
| F2 | CRITICAL | Passwords stored and compared in plaintext | Done | `f0aa251` | Local test users must be re-registered |
| F3 | CRITICAL | Password returned in API responses | Done | `a97a5b0`, `c39d4c8` | |
| F4 | CRITICAL | DB credentials committed to git | Done, one step left | `1b885a6`, `fc2af8c`, `2a1a455` | Owner: check the password wasn't reused elsewhere (`F4-REMEDIATION.md`) |
| F5 | CRITICAL | Anyone can register as SUPERVISOR | Done | `a97a5b0` | |
| F6 | HIGH | Entities bound from request bodies | Done | `a97a5b0`, `c39d4c8`, `d48a52e` | |
| F7 | HIGH | Leave-request filter is cosmetic | Done | `95d9164`, `feat(backend): restrict the full leave list to supervisors` | |
| F8 | HIGH | `ddl-auto=update` is the only schema management | Done | `4cd3b82`, `feat(backend): let Hibernate validate the schema, not change it` | The developer's local DB had drifted (`shifts.user_id` nullable; fresh DBs have `NOT NULL`); fixed by hand before baselining it at V1. Every schema change is now a new `V<n>__*.sql` file (F13's rename, F15's longer text limit, B25) |
| F9 | HIGH | No pagination | Done | `6049f24`, `feat: page the message, leave, shift and user lists` | Every list is a `PageResponse` with a fixed server-side sort and at most 100 rows, except the two shift calendars (`GET /shifts`, `/users/{id}/schedule`), which need a date range of at most 366 days instead (decided 2026-09-22: a calendar needs every shift of its month). Since B26 (2026-10-24) the app reaches every page: the staff list reads all of them, every other list scrolls through them |
| F10 | MEDIUM | N+1 queries on list endpoints | Done | `80af758`, `perf(backend): load shift, leave and news users in the list query` | Measured before the fix: an inbox of 3 messages from 3 senders took 5 statements; now every list page is 1 (`QueryCountIntegrationTest`). Single-item endpoints still load their users lazily after the query, and a list query without `@EntityGraph` would quietly bring the N+1 back (B28). Since B28 closed, a forgotten one throws `LazyInitializationException` instead, and the single-item loads join their users too |
| F11 | MEDIUM | Writes without a transaction boundary | Done | `fix(backend): run each service write in one transaction`, `fix(backend): lock the employee while checking shift overlaps` | Step 11a, 2026-10-01: every service method that writes (15) has Spring's `@Transactional`; the repositories' `jakarta` ones are gone, so the boundary is only on the service (B6 closed with it). `TransactionBoundaryIntegrationTest` records the transactions each call starts: before, 2-3 per write (derived queries like the overlap check ran in none); now exactly one. Not fixed by this, despite the audit's "why it matters": two edits of the same row still overwrite each other (B45), and the overlap check raced (B30). **Step 11b**, 2026-10-03: closed B30 - `createShift` and `updateShift` lock the employee's row and run at READ COMMITTED |
| F12 | MEDIUM | `deleteUser` cascades by hand | Done | `db74c1f`, `refactor(backend): stop deleting a user's rows by hand` | Done in two steps on 2026-10-04. **12a:** V5 gives every foreign key to `users` an `ON DELETE` rule: shifts, leave requests and messages (both ways) `CASCADE`; news posts `SET NULL`, kept with no author (decided 2026-10-04), which closed B7. `@OnDelete` on each `@ManyToOne` states the rule in the entity. **12b:** `deleteUser` only deletes the user; the four `deleteBy...` methods and three repositories are gone from `UserService`. `UserDeletionIntegrationTest` (not `@Transactional`, so the DELETE really reaches MySQL) checks the outcome, and fails if a foreign key to `users` has no delete rule - the audit's "next entity" risk. The audit was wrong on one point, measured before the fix: `@Modifying` does nothing on a *derived* delete, which ran 1 SELECT + 1 DELETE per row (3 shifts: 4 statements), through the persistence context, not as a bulk delete. Deleting a user also deletes the messages they sent to others: kept on purpose, for GDPR (B47, decided 2026-11-03) |
| F13 | LOW | No indexes; misspelled column | Done | `5ceb207`, `perf(backend): index each list query's filter and sort` | Column renamed by V2. V3 indexes every list query except the unfiltered leave list; checked with EXPLAIN on seeded data, not by a test (on small tables MySQL rightly prefers a full scan). The chat still sorts its own rows, since it reads two ranges (7→8, 8→7) |
| F14 | HIGH | Every exception becomes a 404 | Done | `071e61f`, `0449aaa`, `e5f9e0a`, `d06629a` | B1 and B2 closed with it |
| F15 | MEDIUM | No input validation | Done | `a97a5b0`, `c39d4c8`, `d48a52e`, `140a27c`, `a3ad93f`, `feat(backend): cap free-text fields at the column length` | Overnight shifts are allowed (decided 2026-09-18): only equal start and end is rejected. Free text is capped at 255 characters to match the `VARCHAR(255)` columns; a longer limit needs a migration first (F8) |
| F16 | MEDIUM | Inconsistent API shapes | Done | `e5f9e0a`, `2a73052`, `11b5cc6`, `85ab045`, `738dfb2`, `e40f307`, `feat(backend)!: remove the old leave list path` | Done by F14: `ResponseEntity<?>` is gone from all handlers but one, `DELETE /users/{id}` answers 404 not 500, login is no longer Greek. The rest done 2026-10-05/06 in six steps: **16a** every delete answers 204 the same way (B21, done) · **16b** `login`, the last `ResponseEntity<?>` (missed when this row was first written), now throws `InvalidCredentialsException` and `ApiExceptionHandler` answers the 401 with the same body as before (done) · **16c** base paths (B12, done) · **16d1–3** lists that belong to one user live at `/users/{userId}/<resource>`: `GET /shifts/users/{id}` moves, `/leaves/users/{id}/leaves` is added at the new path, the app switches, the old path goes. 16d1 done: the shift history moved with no alias (no client called it; the old path answers 404), and `getLeavesByUser` answers on both leave paths through one `@GetMapping` with two paths, which keeps the installed app working. 16d2 done: `ApiService.getMyLeaveRequests` asks for `/users/{id}/leaves`, so no app code uses the old path; it must not ship to phones before a backend with 16d1 is running. 16d3 done: the old leave path is removed and answers 404, like the old shift path (410 Gone and a redirect were not chosen: both keep code for a route nobody calls). Removed straight after 16d2 on the assumption that no phone runs an app from before it - true for this project, which has no installed users; with a store app the old path would stay until the server's access logs show no requests for it. Controllers with nested routes are mapped at `/api/v1` and spell out each method's full path. Out of scope, logged: B48, B49, B50, B22 |
| F17 | LOW | Broken URL in a dead client method | Done | `refactor(frontend): hand the services the user they need` | `getMyShifts` deleted in F24 step 24c1. Re-found 2026-09-24 and logged as B37 before this row was checked, so B37 is the same problem |
| F18 | MEDIUM | `UserService` mixes constructor and field injection | Done | `ee2af05` | |
| F19 | LOW | DTOs split across two packages | Done | `c39d4c8` | |
| F20 | LOW | Dead code, unused imports, debug artifact | Done | `a97a5b0`, `c39d4c8`, `feat(frontend): move account creation to the supervisor's employee list`, `refactor(frontend): delete code nothing calls` | The last step (2026-10-07) deleted the profile screen's `_buildStatColumn` and also `ApiService.findUserByEmail`, which the audit missed: nothing in `lib/` or `test/` called it, and the analyzer cannot say so because `unused_element` only covers private members. The backend's `GET /users/search` stays; it is supervisor-only and tested. A sweep of the backend found no `printStackTrace`, `System.out` or unused imports left. `flutter analyze` went from 35 to 34 issues |
| F21 | HIGH | Flutter test suite does not compile | Done | `5c6ae2e` | |
| F22 | HIGH | No endpoint tests | Done | `a97a5b0`, `c39d4c8`, `88ff852`, `d48a52e`, `071e61f`, `e5f9e0a`, `d06629a`, `a3ad93f`, `cd8acb5`, `f5e9bff`, `96b936c`, `de5a17b`, `2339f49`, `test(backend): cover every leave endpoint` | Finished 2026-10-07 in five steps, one controller each (22a news, 22b messages, 22c users, 22d shifts, 22e leaves; 21 tests). Recounted first: the "14 of 32" written here had not been updated since F9, F14 and F16 added tests. 28 of the 32 endpoints had a test, but several only one that the wrong caller is refused. Now every endpoint has a test that it works (status, the main body fields, no `password` wherever a user is embedded) and a 403 test for each `@PreAuthorize`. Each controller has one 404 test, plus `/users/search`, whose 404 the controller throws itself (decided 2026-10-07: `ApiExceptionHandler` is shared and the service is mocked, so a 404 per endpoint would test the same handler again). Every new test was seen to fail: the code it guards was broken in a copy of `backend/` and the test went red. The taken-email test on `POST /users` pins today's 400; fixing B20 changes it to 409 on purpose. Left: creating a shift does not check that the body's fields reach the service (updating does, since 22d), so a dropped setter in `ShiftController.toShift` is caught on update only. Suite: 207 tests, all green |
| F23 | MEDIUM | Tests ran against the developer's MySQL | Done | `5e04e5a` | |
| F24 | MEDIUM | Session is a mutable global | Done | `refactor(frontend): keep the session in a Riverpod provider`, `refactor(frontend): read the session through ref in every screen`, `refactor(frontend): hand the services the user they need`, `refactor(frontend): build the network layer from providers`, `feat(frontend): stay logged in across app restarts` | Done in five steps on 2026-09-24 (24a, 24b, 24c1, 24c2, 24d). The user and token live together in `authProvider` as one immutable `AuthSession`, changed only through `AuthNotifier`; screens read it with `ref`, services are handed what they need, and the network layer is built by `api_providers.dart`. The static `Session` is deleted. The login is kept in `flutter_secure_storage` and restored at startup unless expired. Each of the audit's four points: the force-unwraps are gone (B16), the login survives a restart, screens rebuild on change (no empty `setState`), and both logouts clear the session (Home's did before this work; how they navigate differs, B38). Riverpod adopted, closing B15 |
| F25 | MEDIUM | `BuildContext` across async gaps | Done | `94bdb9b`, `fix(frontend): tell a dialog's context from its screen's` | Real since F1 step 3b: a rejected token removes every screen and dialog, possibly mid-request. Done in two steps (2026-09-28/29). **25a:** a screen's own `setState`, `context` and `ref` after an `await` are guarded by `mounted`, on the error path (`catch`, `finally`) as well as the success path; Home no longer awaits routes it ignores; B34 closed with it. **25b:** every dialog builder names its context `dialogContext` (an unused outer one is `_`), so `context` always means the screen: the dialog is closed only if `dialogContext.mounted`, the screen is touched only if `mounted`. Confirmation dialogs close before their request. Deleting an employee pops the details screen with `true` and the list shows "deleted". `flutter analyze` now reports no `use_build_context_synchronously`, but it never sees `setState`, `setDialogState` or `ref` after an `await`, so a clean run is not proof |
| F26 | MEDIUM | Debug `print`s ship in the app | Done | `fix(frontend): keep debug output out of the device log` | Checked 2026-10-01: 11 `print`s, not the audit's 10 (line numbers had moved). The six traces are deleted, including the inbox response body. The five in `catch` blocks that swallow their error (`getInbox`, `getSent`, `markAsRead`, the chat and login screens) became `developer.log` with a `name` and `error:`, which only reaches a debugger and so is silent in release. `api_service_test.dart` fails if `ApiService` prints anything, on success or without a network. The swallowed errors themselves are B44 |
| F27 | LOW | Hard-coded backend base URL | Done | `feat(frontend): choose the backend address at build time` | `ApiService.baseUrl` now comes from `--dart-define=API_BASE_URL=...`, defaulting to the emulator's `http://10.0.2.2:8080/api/v1`, so `flutter run` works unchanged. `frontend/README.md` lists the command for the emulator, iOS simulator and a physical phone. Still plain HTTP (B14) |
| F28 | LOW | Chat polls every 3 s | Done | `feat(backend): mark a whole chat read in one request`, `fix(frontend): mark a chat read with one request`, `perf(frontend): poll the chat every 5 s, one load at a time` | Done in three steps (2026-10-13). **28a:** `PUT /api/v1/messages/chat/{otherUserId}/read` marks every unread message the other person sent to the caller with one JPQL `UPDATE` and answers 204; the receiver comes from the token, so it needs no `@PreAuthorize`. Covered by V3's `idx_messages_chat`, so no migration. **28b:** the chat shows the messages, then sends that one request only if something to the caller is unread (closes B27). **28c:** the chat polls every 5 s instead of 3; a load never starts while one is on its way, and one asked for meanwhile (after sending) runs right after; an `AppLifecycleListener` stops the timer `onHide` and reloads `onShow` (not `onPause`: desktop and web never reach paused). The audit's "only messages after the last known id" was not done: F9 already caps a load at 50 messages. Still polling, not push (B55) |
| F29 | LOW | `fromJson` assumes every field is present | Done | `fix(frontend): show news posts that have no author` | Checked every model against the response records and the V1 columns on 2026-09-25: the only field the server can send as `null` that a model required was `NewsItem.author` (`author_id` is `DEFAULT NULL`). It is now `User?`, and the news list shows "Από: Άγνωστος". The unused and broken `NewsItem.toJson` is deleted. The rest of the audit's text was already out of date: `User.fromJson` no longer reads a password (F3), and a message's `sender`/`receiver` are `NOT NULL`. The raw `Σφάλμα: ${snapshot.error}` the audit mentions is still shown by three screens (B41, fixed 2026-11-03) |
| F30 | LOW | No shift-overlap constraint | Done | `feat(backend): refuse overlapping shifts for the same employee` | Rule decided 2026-09-23: an employee's shifts may not overlap, counting overnight shifts into the next day; a shift ending when the next starts is allowed. Checked in `ShiftService` on create and update, answered with 409 (`ConflictException`). Not enforced by the database, so two requests at the same moment can both pass (B30). Shifts during approved leave are refused since B31 step 31a, with their own problem type so the app can tell the two 409s apart. The app's assign dialog shows its own Greek text for the 409 since `feat(frontend): show why a shift could not be assigned` |

Totals: 30 done · 0 partial · 0 open.

---

## Open

**B9 · LOW · Future milestone: several companies in one app** — found 2026-09-14
Where: the whole data model; nothing records which company a user, shift,
leave request, message or news item belongs to.
Why it matters: agreed on 2026-09-14 to build for one company for now. Offering
the app to many companies means a `Company` table, a `company_id` on every
table, and a company filter on every query. Missing that filter in one place
leaks one company's data to another.
Fix idea: do it after F1 and F7, when identity and ownership checks exist; the
JWT can then carry the company id.

**B10 · LOW · Future milestone: invite employees instead of setting their password** — found 2026-09-14
Where: account creation (after F1 step 5, only supervisors create accounts and
choose the starting password).
Why it matters: real shift apps send the employee an invitation link and let
them choose their own password, so the supervisor never knows it.
Relates to: B8.
Fix idea: a one-time, expiring invitation token stored server-side; the
employee sets a password with it. Needs an email or SMS sender, which is a new
dependency.

**B14 · MEDIUM · The app talks to the API over plain HTTP, and now sends a token** — found 2026-09-14
Where: `ApiService.baseUrl` is `http://10.0.2.2:8080/api/v1`.
Why it matters: since F1 step 3 every request carries `Authorization: Bearer …`.
Over plain HTTP anyone on the same network can read that header and use the
token as that user until it expires (8h). The login request already sent the
password this way. Harmless between the emulator and the developer's own PC;
not acceptable on any real network.
Relates to: F27 (hard-coded backend base URL) — fix both together.
Fix idea: serve the backend over HTTPS (or behind a reverse proxy that does),
and make the base URL configurable per build so production can only be
`https://`.
Since F27: the base URL is configurable per build (`API_BASE_URL`).
Since `feat(frontend): refuse plain HTTP in release builds`: `main()` calls
`checkApiAddress`, which throws on startup when a release build's address is
not `https://` (debug and profile builds may still use `http://`).
Left: HTTPS on the backend itself. Wait for a hosting target: TLS normally
ends at a reverse proxy or the host, with a Let's Encrypt certificate. A
self-signed certificate in Spring would push the app towards
`badCertificateCallback: (...) => true`, which switches the protection off.
**Blocked on hosting** (decided 2026-10-16): the repo still has no server,
domain or deploy config, so nothing is left to code. Do it before the backend
is reachable from any network other than the developer's own, whether or not
the app is in a store: hosted for a few test users, or a phone on shared Wi-Fi.
The release check does not cover that last case, since debug builds may use
`http://`. Expected backend work then: `server.address=127.0.0.1` so only the
proxy reaches port 8080, `server.forward-headers-strategy` so Spring sees the
original `https`, and HSTS.
Same problem one hop further: `spring.datasource.url` in
`application.properties` has `useSSL=false`, so the MySQL password and data
travel unencrypted. Harmless while MySQL is on `localhost`; turn TLS on
(`sslMode=REQUIRED` or stricter) when the database runs on another machine.

**B83 · LOW · `{messageId}` matches any word, so `/messages/chat` is "a message called chat"** — found 2026-11-03
Where: `MessageController` - `@DeleteMapping("/{messageId}")` and
`@PutMapping("/{messageId}/read")`; the same shape in the other controllers
is unchecked.
Why it matters: Spring matches the path before it converts `messageId` to an
`Integer`. `GET /messages/chat` (the route B48 removed) therefore answers
405 "method not allowed" with `Allow: DELETE`, telling the client the path
exists; a `DELETE /messages/chat` gets as far as the conversion and fails
there with a 400. Harmless, but a removed or mistyped path should be 404,
and a fixed word like `chat` or `conversations` should never be readable as
an id.
Relates to: B48 (`MessageControllerTest.theOldChatPathIsGone` pins the 405
and names this entry), F16 (URL shapes).
Fix idea: restrict the variable to digits, `@DeleteMapping("/{messageId:\\d+}")`
(and the `PUT`), so a word matches no route and the answer is 404; then
change that test to expect 404. Check the other controllers' `{id}`
variables the same way.
Checked 2026-11-08: every `{id}` variable in all five controllers has the
shape (17 mappings), e.g. `GET /users/me` answers 400. Doing in two steps
from 2026-11-08: 83a messages, which this entry and its test name; 83b the
other four (users, news, shifts, leaves).
**83a done** (`fix(backend): answer 404 for a word in place of a message id (B83)`):
`MessageController`'s four id variables are `\\d+` (the Java string for the
regex `\d+`), `{otherUserId}` included so the controller has one rule; the
class comment says why. Nothing else changed: with no route matched, Spring
throws `NoResourceFoundException`, which `ResponseEntityExceptionHandler`
(our `ApiExceptionHandler`'s parent) already answers 404 as a ProblemDetail.
Decided: not a 404 for `MethodArgumentTypeMismatchException` in the
handler. That turns the 400 into 404 but leaves `GET /messages/chat` at 405,
because the method is matched before the id is converted.
Left as is: an id too long for an `Integer` (`99999999999`) is digits, so it
still matches and still fails conversion with 400 - a malformed id, not a
missing route. A negative id was a 404 from the service and is now a 404
with no route; the client sees no difference.
Tests (`MessageControllerTest`): `theOldChatPathIsGone` expects 404 and its
comment says why it was 405; new `aWordInPlaceOfAMessageIdIsNotFound`
(`DELETE /messages/chat`, `PUT /messages/chat/read`) and
`aWordInPlaceOfTheOtherPersonIsNotFound` (`GET /messages/chat/abc`,
`PUT /messages/chat/abc/read`). All three fail on the old code (400, 400,
405). Backend suite: 317 passing.

**B85 · LOW · A message to a colleague deleted meanwhile says "try again" for ever** — found 2026-11-03
Where: `ApiService.sendMessage` returns `bool` (`statusCode == 201`);
`chat_screen.dart` `_send` shows "Το μήνυμα δεν στάλθηκε. Δοκιμάστε ξανά."
for every `false`.
Why it matters: if the colleague's account was deleted while the chat is
open, the server answers 404 (`findUserById` throws
`ResourceNotFoundException`), and every retry is another 404 - the shape B80
fixed for deletes. Noted in B54 and B80, given its own entry when B80 was
closed (2026-11-07): a different method, and a different screen answer
(the typed text is kept; there is no list to reload).
Relates to: B80, B54, B41.
Fix idea: an enum result (`sent` / `recipientGone` / `failed`), as B80 did;
on `recipientGone` say the colleague no longer exists and stop offering to
send, or leave the chat.

**B86 · LOW · A calendar month that fails to load looks like a month with no shifts** — found 2026-11-08
Where: `shifts_screen.dart` `_loadShifts`: its `catch (e)` only sets
`_isLoading = false`. `_showAssignShiftDialog`'s `catch` around
`getAllEmployees` says so to the user (B34) but logs nothing either.
Why it matters: B44's problem in the calendar. A supervisor sees nobody
working that month, and an employee sees no shifts of their own - they may
miss one. Nothing says it failed, nothing offers a retry, and the error is
not logged (B79's problem). B41 gave the lists `LoadErrorView` and missed the
calendar, which is not a list.
Relates to: B44, B41, B79, B84 (found while fixing it).
Fix idea: keep the error in state; while it is set, show `LoadErrorView`
with `onRetry: _loadShifts` where the day's shifts go (the calendar itself
can stay, so the month can still be changed), and `developer.log` it in the
`catch`. Log in `_showAssignShiftDialog`'s `catch` too, or as its own step.

**B87 · LOW · A failure after the dialog closed says "not saved" twice** — found 2026-11-08
Where: `AssignShiftDialog` and `AddLeaveDialog` hand their in-dialog text to
`onFailed`, and the screen puts its own sentence in front (B75): "Η βάρδια
δεν αποθηκεύτηκε. Η αποθήκευση απέτυχε. Δοκιμάστε ξανά." and "Η αίτηση
αδείας δεν υποβλήθηκε. Η αποθήκευση απέτυχε. Δοκιμάστε ξανά." Only for
`failed`; a refusal reads well ("... δεν αποθηκεύτηκε. Ο υπάλληλος έχει
ήδη βάρδια ...").
Why it matters: wording only - the user is told the right thing, in a
clumsy way.
Relates to: B75, B84 (its 84b and 84c tests pin the doubled text, so a fix
changes them).
Fix idea: for `failed`, have the dialog pass "Δοκιμάστε ξανά." alone, or
pass the result to `onFailed` and let the screen word it. One dialog per
change set.

**B88 · LOW · Approving a leave request twice tells the supervisor someone else answered** — found 2026-11-08
Where: `leave_requests_screen.dart`: the approve and reject `IconButton`s
call `_updateStatus` and stay enabled while its PUT is on its way; the list
changes only after the reply and its reload.
Why it matters: a double tap sends two PUTs. The first approves; the server
refuses the second with 409 (B63), and the screen says "Η αίτηση έχει ήδη
απαντηθεί." - the supervisor reads it as another supervisor's answer, which
it was not. Nothing is stored twice: the server's lock and status check hold.
Checked 2026-11-08 with a throwaway widget test (held PUT, two taps): 2 PUTs
sent, and the 409 text shown.
Relates to: B43 (the same lock for deletes), B32 (for Save buttons), B63,
B84 (found while fixing it).
Fix idea: B43's `_deletingId` pattern - an `_answeringId` set before the
await and cleared in a `finally`, every approve/reject button off while it
is set, a spinner on the one in flight.

**B89 · LOW · The new employee's password is shown as it is typed** — found 2026-11-08
Where: `register_screen.dart`: the "Κωδικός" `TextField` has no
`obscureText`. Also there: `_register` is `void ... async`, not
`Future<void>`.
Why it matters: anyone near the supervisor's screen can read the password.
It may be meant - the supervisor has to pass it on - but the change-password
dialog hides every password field, and nothing says which is intended. A
`void` async method cannot be awaited by a caller or a test, and an error it
does not catch is lost (B84 step 84g added the `catch` that matters today).
Relates to: B84 (found while fixing it), B8 (the dialog's fields).
Fix idea: decide first (owner): hide it like the dialog, or hide it with a
"show" eye button so the supervisor can check what they typed. Then make
`_register` `Future<void>`. One change each.

**B90 · LOW · No demo data for screenshots or for trying paging by hand** — found 2026-11-08
Where: the backend has no way to fill a database except by hand; only
`FirstSupervisorSeeder` creates anything.
Why it matters: screenshots for GitHub need a company that looks in use, and
no list can be seen paging until it holds more than one page (news 20; leaves,
chat, inbox and sent 50; staff 100, B26). Integration tests check paging; this
is for seeing it.
Decided (owner, 2026-11-08): a separate `employee_shift_demo` database, and two
tiers - a small realistic set for screenshots, and a bulk set for paging.
Plan, one change each:
- **90a** `demo` profile pointing at `employee_shift_demo`; the run profiles
  move to the plugin's `spring-boot.run.profiles` property so the command line
  can add `demo`. No seeder yet.
- **90b** `DemoDataSeeder` (`@Profile("demo")`): the screenshot set, created
  through the services so every rule applies; skips when already seeded.
- **90c** spread the seeded message and news times over days. `@PrePersist`
  stamps them "now" and the columns are `updatable = false`, so this needs a
  plain SQL `UPDATE`; it must keep their server-zone convention (B71).
- **90d** refuse to seed unless `SELECT DATABASE()` is the configured demo
  database.
- **90e** the bulk set behind a `demo-bulk` profile, every list past its page
  size, with its own "already seeded" check.
Not doing: a Flyway migration (it would reach every database) or a fake-data
library (hand-written name lists are enough).
**90a done** (`build(backend): run against a separate demo database (B90)`):
`-Dspring-boot.run.profiles=local,demo` reads `application-demo.properties`,
which only replaces the datasource URL; plain `spring-boot:run` is unchanged.

**B45 · MEDIUM · Two edits of the same row overwrite each other without warning** — found 2026-10-01
Where: `ShiftService.updateShift`, `NewsItemService.updateNewsItem`,
`LeaveRequestService.updateLeaveRequest`, `UserService.updateUser`; no entity
has a `@Version` column.
Why it matters: supervisor A opens a shift's edit dialog, supervisor B opens
the same one, A saves, then B saves - B's old copy replaces A's change and
nobody is told. This is the scenario the audit gave for F11, but a
transaction cannot prevent it: the two edits are separate HTTP requests,
minutes apart, and even two overlapping transactions both read without a
lock under MySQL's REPEATABLE READ, so the last write wins. Approving and
rejecting the same leave request at once ended the same way, until B63:
a leave request can now be answered only once, and its row is locked
while it is answered. The other three are still open.
Relates to: F11 (the audit expected `@Transactional` to fix this).
Fix idea: optimistic locking. A `version` column (new migration) mapped with
`@Version`, sent in each response DTO and back in each update request; the
service compares it with the stored one, and a stale one becomes a 409 the
app explains ("someone else changed this - reload"). Checking `@Version` only
inside the server would cover overlapping requests, not the dialog case.

**B46 · LOW · Registering the same email twice at the same moment answers 500** — found 2026-10-01
Where: `UserService.registerUser` checks `findByEmail`, then saves.
Why it matters: two requests with the same new email can both pass the
check (the read takes no lock, F11's transaction or not). The unique key on
`users.email` then refuses the second insert, which is good - the data stays
right - but `DataIntegrityViolationException` has no handler, so the caller
gets a 500 instead of the 400 "User already exists" it gets otherwise. Needs
two supervisors adding the same employee at the same instant, so rare.
Relates to: F11, F14 (the error handler), B20 (whether that 400 should be a 409).
Fix idea: catch `DataIntegrityViolationException` around the save in
`registerUser` (and the email change in `updateUser`) and throw the
same exception as the normal duplicate check (a `ConflictException` since
B20 step 20a). `saveAndFlush` is needed there,
or the insert only reaches the database at commit, after the catch.

**B55 · LOW · The chat asks the server for news instead of being told** — found 2026-10-13
Where: `chat_screen.dart` reloads the chat every 5 s while it is open and
visible (F28 step 28c).
Why it matters: a new message takes up to 5 s to appear, and an open chat
with nothing new still sends 12 requests a minute. Fine for a small team;
it grows with every user who leaves a chat open. Nothing tells a user about
a message while the chat is closed, apart from the inbox when they open it.
Relates to: F28 (which made the polling cheaper but kept it), F9.
Fix idea: push instead of poll. A WebSocket (Spring's STOMP support and a
Dart STOMP client) for an open chat, and Firebase Cloud Messaging for a
notification when the app is closed. Both are new dependencies on both
sides, so decide first.

**B57 · LOW · A request record's `toString()` prints its password** — found 2026-10-14
Where: `LoginRequest`, `RegisterRequest`, `ChangePasswordRequest`. A record
generates `toString()` from every field, so it gives e.g.
`ChangePasswordRequest[currentPassword=secret123, newPassword=...]`.
Why it matters: nothing logs these today. But one `log.info("{}", request)`
added while debugging, or a library that logs request objects, would write
plaintext passwords to the log, which more people can read than the
database.
Fix idea: override `toString()` in those three records to mask the
password fields, and add one test that the masked text does not contain
the password.

**B58 · LOW · Error answers carry no code the app can act on** — found 2026-10-14
Where: every error body is a ProblemDetail with `"type":"about:blank"`. Two
different 400s can only be told apart by their English `detail` text:
`ApiService.changePassword` compares it with `"Current password is
incorrect"` to tell a wrong current password from a refused new one (B8).
Why it matters: `detail` is written for a person to read. Rewording it on
the server silently changes what the app shows - here it falls back to the
general "not accepted" message, but a future comparison may not fail as
gently. The backend's `UserControllerTest` pins the text, which only makes
the coupling visible. Same smell as comparing Greek labels (B53).
Relates to: F14, B2, B20.
Fix idea: RFC 9457 gives ProblemDetail a `type` URI for exactly this, e.g.
`ProblemDetail.setType(URI.create("urn:problem:wrong-current-password"))`
in `ApiExceptionHandler`, and the app switches on `type`. One type per error
the app must react to, not one per exception.

**B59 · LOW · One machine can still try one password against every account** — found 2026-10-16
Where: `LoginAttemptService` (B56) counts failures per account only.
Why it matters: "password spraying" - trying `1234` against each email once
- never reaches 5 failures on any one account. With a small staff and a
4-character minimum, a few common passwords against every colleague is a
realistic attack.
Relates to: B56, B14.
Fix idea: a second, much higher limit per IP address. Two traps: every
employee on the office Wi-Fi shares one public IP, so the limit must allow
a whole office's typos; and behind the reverse proxy B14 expects, every
request comes from `127.0.0.1` until `server.forward-headers-strategy` is
set, and trusting `X-Forwarded-For` without a proxy lets a client pick its
own IP. Best done together with B14's hosting. A longer minimum password
length would help as much, but locks no one out.

**B60 · LOW · Failed-login counters are never removed** — found 2026-10-16
Where: `LoginAttemptService.failures` (B56) keeps one entry per account or
unknown email that failed, until the server restarts. `LoginRequest.email`
has no maximum length either.
Why it matters: a script that tries a new random email each time - or one
huge email - makes the map grow without end. Each request costs it ~100 ms
of BCrypt, so this is slow, not urgent.
Relates to: B56.
Fix idea: cap `LoginRequest.email` at `FieldLimits.TEXT`, like
`RegisterRequest`; and remove expired entries now and then, e.g. a
`@Scheduled` method (Spring's own, needs `@EnableScheduling`, no new
dependency) that drops entries whose last failure is over 15 minutes old.

**B61 · LOW · The Flutter app still describes itself as "A new Flutter project"** — found 2026-10-17
Where: `frontend/README.md` starts with the template heading
`employee_shift_management_ui` / "A new Flutter project." and ends with the
template's "Getting Started" links; `frontend/pubspec.yaml` has
`description: "A new Flutter project."`.
Why it matters: the root `README.md` links to `frontend/README.md` for the
backend-address commands, so GitHub visitors land on template text that says
nothing about this app. Leftover boilerplate makes a project look unfinished.
Fix idea: give `frontend/README.md` a real title and one line on what it is,
keep the "Pointing the app at the backend" section, delete "Getting Started".
Change the `pubspec.yaml` description to match. Docs only, no code change.

**B62 · LOW · A user's role is a free-text `String`, not an enum** — found 2026-10-17
Where: `User.role` is a `String` with the comment `//("EMPLOYEE,SUPERVISOR)`;
`UserService` writes `"EMPLOYEE"` / `"SUPERVISOR"` and
`existsByRole("SUPERVISOR")` as string literals; on the app side,
`auth_session.dart` compares `role.toUpperCase() == 'SUPERVISOR'`.
`LeaveStatus` and `NewsType` are already enums, so this one is the odd one out.
Why it matters: a typo like `"SUPERVISER"` compiles, and the user then fails
every `hasRole('SUPERVISOR')` check without any error. The database column
accepts any text too. Clients cannot set the role (`RegisterRequest` and
`UpdateUserRequest` have no role field), so today only our own code can get it
wrong.
Relates to: B53 (comparing labels instead of values).
Fix idea: a `Role` enum with `@Enumerated(EnumType.STRING)` on `User.role`, so
the stored values stay `EMPLOYEE` / `SUPERVISOR` and no data migration is
needed. The JWT `role` claim must still carry the plain name
(`role.name()`), which `JwtConfig` turns into `ROLE_SUPERVISOR`. Optionally a
Flyway migration adding a `CHECK (role IN ('EMPLOYEE','SUPERVISOR'))`.

**B64 · LOW · `mvnw test` in the terminal runs on JDK 25, not the JDK 21 the project targets** — found 2026-10-19
Where: `JAVA_HOME` is `C:\Program Files\Java\jdk-25`, so the Maven wrapper
builds and tests on Java 25. IntelliJ's backend project uses `ms-21`
(`backend/.idea/misc.xml`), and the README asks for JDK 21. Nothing in the
build checks which JDK it is running on.
Why it matters: `<java.version>21</java.version>` makes the compiler use
`--release 21`, so the code cannot call Java 22+ APIs and the jar runs on 21.
But the tests run on a different JVM than the one the app is meant for, so a
behaviour change between 21 and 25 (garbage collector, default settings,
library code that checks the Java version) would pass here and show up only on
21. It also means the IDE and the terminal can disagree about the same test.
Relates to: B3 (found while checking its test output).
Fix idea: two parts, either one helps.
- On this machine: point `JAVA_HOME` at a JDK 21 that is already installed
  (`~/.jdks/temurin-21.0.8` or `ms-21.0.9`), then open a new terminal and
  check `./mvnw -v`.
- In the build: `maven-enforcer-plugin` with a `requireJavaVersion` rule of
  `[21,22)`, so a wrong JDK fails the build at once with a clear message,
  on any machine. The Boot parent manages its version, so it is not a new
  dependency. Do the first part before it, or the build stops working here.
  Maven toolchains (pick the JDK per project in `~/.m2/toolchains.xml`) is the
  heavier alternative, worth it only with several JDK versions in use.

**B66 · LOW · A user can send a message to themselves** — found 2026-10-19
Where: `MessageService.sendMessage` never compares `receiverId` with the
sender's id (which comes from the token).
Why it matters: whether it should be allowed is a product decision nobody has
made, so today it works by accident. The message is in both the inbox and
sent, so before B18's fix the list showed it twice. Nothing in the app offers
it, but the API accepts it.
Relates to: B18 (found while fixing it).
Fix idea: decide first. If it is not allowed, `sendMessage` rejects equal ids
with a 400, with a service test. If it is allowed ("notes to self"), say so in
a comment; the list's grouping test already covers it.

**B68 · LOW · A blank position is sent to the server, and its 400 is blamed on the times** — found 2026-10-21
Where: `shifts_screen.dart` `_showAssignShiftDialog`: Save is enabled as soon
as an employee is picked, whatever the position field holds.
Why it matters: an empty position goes to the server, which answers 400
(`@NotBlank`, `ShiftRequest`), and until B24's fix the dialog then said
"check the times (HH:mm)" - wrong field. The text now names both possible
causes, but the app could tell the supervisor before sending, as the leave
dialog does for its reason (B19). The same holds for equal start and end times,
the other 400 left.
Relates to: B24 (found while fixing it), B19, F15.
Fix idea: check in the dialog before sending - position not blank and at most
`FieldLimits.TEXT` characters, end not equal to start (overnight shifts are
allowed, so not "end after start") - and give each its own message.

**B69 · LOW · Reading a list page by page can skip a row that moves** — found 2026-10-21
Where: every paged list is read by offset (`?page=N` = skip N × size rows).
Since B26 step 26a `ApiService.getAllEmployees` reads all its pages in a row;
since 26b1 the leave screen has a "load more", and 26b2-d add one to the
other lists.
Why it matters: a row deleted between two requests moves everyone after it up
one place, so the first row of the next page is never sent: the staff picker
can miss one person until it is opened again. An added row does the opposite
and sends one twice; the staff list drops that by id, but a "load more" that
only appends would show it twice. Needs a change in the exact seconds between
two requests, so rare with a few hundred people. The staff list and the leave
screen drop a repeat by id.
Relates to: B26, F9.
Fix idea: keyset paging - ask for "the next 100 after (name, id) of the last
one I have" instead of "page N" - which no change can shift. That is a backend
change to every list endpoint; for "load more", dropping repeats by id on the
client is the cheap half.
Since B26 step 26d the chat pages by offset too, and there overlaps are
routine: every message that arrives while the user scrolls up pushes one
row of each older page onto the next. Dropping repeats by id handles that,
and the app cannot delete messages, so nothing is skipped today; a cursor
(`?before=<id>`) would make the overlap disappear rather than be cleaned up.

**B70 · LOW · Answering a leave request on an older page jumps back to the first** — found 2026-10-21
Where: `leave_requests_screen.dart` `_updateStatus`, which calls `_reload()`
after an approve or reject.
Why it matters: since B26 step 26b1 a supervisor can load older requests.
Answering one there reloads from page 0, so the pages loaded after it are
dropped and the list is back at its top; to answer the next old request they
must load those pages again.
Relates to: B26, B42, B63.
Fix idea: after a 200, replace that one row with the request the server sends
back (`PUT .../status` answers with it) instead of reloading. Keep the full
reload after a 409 or 404 - there the list is out of date, which is what B63
needs to show.

**B71 · LOW · Message and news times use the server's time zone** — found 2026-10-25
Where: `Message.onCreate` and `NewsItem.onCreate` call `LocalDateTime.now()`,
which reads the clock in the JVM's default zone; `TimeConfig` says the app
works in UTC "so a stored Instant never depends on the server's time zone".
Why it matters: the columns store a wall-clock time with no zone. Moving the
server to another zone, or a daylight-saving change, makes new messages and
posts jump an hour (or repeat one) next to older rows, and both lists sort on
these columns. The app cannot tell which zone a stored time was in.
Relates to: B29, B25, B56.
Fix idea: decide what the columns mean first. Either stamp them in UTC
(`LocalDateTime.now(ZoneOffset.UTC)`, plus a migration converting existing
rows) and have the app convert to local time for display, or store an
`Instant` (the JSON then ends in `Z`). Either way the app changes with it:
today it shows these times exactly as they arrive.

**B72 · LOW · No request to the server ever times out** — found 2026-10-30
Where: `api_service.dart` and `auth_client.dart`: no `.timeout(...)` on any
call, and package `http` waits forever by default.
Why it matters: a server that accepts the connection and never answers (or a
phone that loses its network mid-request) leaves a spinner turning forever:
the screen loaders, and since B32 the Save / Submit buttons of the assign and
leave dialogs. Those dialogs keep Cancel on for exactly this reason.
Relates to: B32.
Fix idea: one timeout in `AuthClient.send` (every request passes through it).
A `TimeoutException` is thrown like any network failure, so the callers'
existing `catch` blocks already turn it into their "failed" message.
Pick the length with care: a POST that timed out may still have been saved.

**B76 · LOW · A reply during a dialog's closing animation can close the screen behind it** — found 2026-11-01
Where: `if (mounted) Navigator.pop(context)` after the await in
`widgets/add_leave_dialog.dart` `_submit`, `assign_shift_dialog.dart`
`_save`, `add_news_dialog.dart` `_post` and `edit_profile_dialog.dart`
`_save`; `if (!mounted) return;` before `Navigator.pop(context, true)` in
`change_password_dialog.dart` `_submit`. The refusal branches of the leave
and assign dialogs check `mounted` the same way (B75).
Why it matters: `mounted` does not mean "still on screen". A tap outside or
back takes the dialog's route off the navigator at once, but its State stays
mounted for the 150 ms fade-out (`showDialog`'s `transitionDuration`). The
SDK's `navigator.dart` counts a route that is `popping` as no longer
present, and `pop` removes the last present route. So if the reply lands in
that window:
- on success, the dialog's `Navigator.pop` removes the screen underneath
  (Leave Requests, Shifts, News or Profile), and the user is dropped on Home
  with no reason given. What was sent was saved, so nothing is lost.
- on a leave or shift refusal, the error is drawn into the fading dialog
  instead of going to `onFailed`, so B75's silence comes back in that window.
The confirm dialogs in `news_screen.dart`, `shifts_screen.dart` and
`employee_details_screen.dart` pop before their await, so they are not
affected (F25).
Relates to: F25, B75 (found while fixing it), B35.
Fix idea: ask the route, not the State: `ModalRoute.of(context)?.isActive`
is false from the moment the route is popped. Not `isCurrent`: a date or
time picker opened over the dialog would make it false while the dialog is
still there. One dialog per change set. A widget test can reach the window
by closing the dialog and completing the reply with a `pump()` shorter than
150 ms in between.

---

## Done

**B4 · LOW · No record of which audit findings are closed** — found 2026-09-10
Fixed by: the **Audit status** table above, in commit
`docs(backlog): add the audit status table (B4)`.

**B1 · MEDIUM · Validation messages never reach the client** — found 2026-09-10
Where: every endpoint with `@Valid`. The DTOs carried messages like
`"Email is required"`, but with no `@ControllerAdvice` and Spring Boot's
`server.error.include-binding-errors=never`, the app got a bare 400 and could
not tell the user which field was wrong.
Fixed by: `071e61f`, with F14. `ApiExceptionHandler.handleMethodArgumentNotValid`
adds an `errors` property to the ProblemDetail body - field name to message.

**B2 · LOW · Error bodies mix Greek and English** — found 2026-09-10
Where: `UserController.login` returned `"Λάθος email ή password"` while every
other error string was English, so the UI's language depended on which error
happened.
Fixed by: `e5f9e0a`, with F14. The server answers `"Invalid email or password"`;
the app was already choosing its own Greek text from the 401 status
(`login_screen.dart`), so nothing changed for the user. The rule settled here:
the server sends a status and English detail, the client owns the wording.

**B17 · MEDIUM · Logging out from the dashboard kept the user and the token** — found 2026-09-15
Where: `HomeScreen`'s logout button only called `Navigator.pop`, and
`LoginScreen` opened the dashboard with `Navigator.push`.
Why it mattered: the app showed the login page while `Session` still held the
user and a valid token, so anyone picking up the phone was still "logged in"
to the API. The phone's back button did the same from the dashboard. Only the
profile screen's logout cleared the session (since F1 step 3).
Relates to: F1, F24.
Fixed by: `fix(frontend): clear the session when logging out from the dashboard`.
The button now calls `Session.clear()` and goes to `/login` removing every
screen; login replaces itself with the dashboard (`pushReplacement`), so back
cannot reach the login page while logged in.

**B23 · MEDIUM · The leave date picker stops at 1 January 2027** — found 2026-09-18
Where: `leave_requests_screen.dart:166`, `showDateRangePicker(lastDate: DateTime(2027))`.
Why it matters: a hard-coded year that expires on its own. From now on no one can
request leave past New Year's Eve, and from 1 January 2027 `firstDate` (today) is
after `lastDate`, which is an assertion error - the leave dialog stops working
altogether. `news_screen.dart:169` has the same pattern with 2030.
Relates to: F27 (hard-coded values in the client).
Fix idea: make it relative, e.g. `DateTime.now().add(const Duration(days: 365))`.
Fixed by: `fix(frontend): let date pickers reach a year ahead, not a fixed year`.
Both pickers now end at `latestPickableDate(DateTime.now())` (`lib/utils/date_limits.dart`),
one year from today. Today is a parameter so `date_limits_test.dart` can
check 1 January 2027 directly.

**B25 · LOW · `NewsItem.createdAt` is set twice and its column is nullable** — found 2026-09-19
Where: `NewsItem.java` initialises `createdAt` in the field *and* again in
`@PrePersist onCreate()`; V1 has `created_at datetime(6) DEFAULT NULL`, while
every other timestamp column is `NOT NULL`.
Why it matters: the field initialiser is dead weight (`@PrePersist` always
overwrites it), and a nullable column lets a row with no creation time in
through any path that skips JPA, e.g. a hand-written SQL insert. The news list
sorts on this column.
Relates to: F8 (the fix is now a migration, not an entity edit alone).
Fix idea: drop the field initialiser, add `@Column(nullable = false)`, and a
`V__` migration that backfills any nulls then sets the column `NOT NULL`.
Fixed by: `fix(backend): require a creation time on every news item`.
Migration V4 backfills NULLs with 1970-01-01 (the feed is newest first, so
`NOW()` would have floated old posts to the top) and makes the column
`NOT NULL`. `createdAt` also became `updatable = false`, so no save can
rewrite it. `NewsItemSchemaIntegrationTest` inserts a NULL with plain SQL and
expects MySQL to refuse it - Hibernate's `validate` does not check nullability,
so the entity annotation alone would have proven nothing.

**B16 · LOW · Screens assume `Session.currentUser` is never null** — found 2026-09-14
Where: `Session.currentUser!` in `chat_screen.dart:42` and in several
`ApiService` methods (`postNews`, `submitLeaveRequest`, `getMyShifts`,
`getChatHistory`, `sendMessage`).
Why it mattered: since F1 step 3b the session can be cleared while a request is
still running (the chat polls every 3 s). Code that resumes after its `await`
then hits `!` on null and throws. Today a surrounding `try/catch` swallows it in
most places, so nothing visible happens, but that is luck, not design.
Relates to: F24 (session is a mutable global), F25 (async gaps).
Fix idea: read the user once before the `await` and use that local value, or
stop when it is null. Better, once F1 step 7 lands, the server takes identity
from the token and the client stops sending its own id at all.
Fixed by: `refactor(frontend): read the session through ref in every screen`
(screens, F24 step 24b) and `refactor(frontend): hand the services the user
they need` (`ApiService`, step 24c1). Screens read `authProvider` once before
their first `await`; `ApiService` no longer reads the session at all - callers
pass the user id. Tested in `messages_list_screen_test.dart`.

**B37 · LOW · `getMyShifts` calls a URL the backend does not have** — found 2026-09-24
Where: `api_service.dart` `getMyShifts` requests `/shifts/user/{id}`; the
backend route is `/shifts/users/{id}` (`ShiftController`).
Why it mattered: every call would answer 404. Nothing calls the method today
(the shifts screen uses the schedule endpoint), so it is dead code that looks
usable - the next person to call it gets a confusing failure.
Relates to: F24 - the method also reads `Session.currentUser!`.
Fixed by: `refactor(frontend): hand the services the user they need` (F24
step 24c1) - the method is deleted.
Duplicate of F17, noticed at F24's close-out: the audit already had this, and
the entry should have been a note on F17's row instead (see the Rules above).

**B15 · LOW · CLAUDE.md says the app uses Riverpod; it does not** — found 2026-09-14
Where: `CLAUDE.md` lists "Flutter 3.x, Dart, Riverpod"; `frontend/pubspec.yaml`
has no Riverpod package. State lives in the static `Session` class (F24).
Why it mattered: the project instructions describe a different app than the
code. A reader, or an assistant, following them will look for providers that do
not exist, or add Riverpod code that does not fit.
Relates to: F24 (session is a mutable global).
Fixed by: F24 (decided 2026-09-24: Riverpod is the plan). `flutter_riverpod`
was added in `refactor(frontend): keep the session in a Riverpod provider`, and
by `feat(frontend): stay logged in across app restarts` all app state goes
through providers, so `CLAUDE.md`'s "Flutter 3.x, Dart, Riverpod" is true
without changing it.

**B34 · LOW · The assign dialog never opens if the staff list fails to load** — found 2026-09-23
Where: `shifts_screen.dart` `_showAssignShiftDialog` started with
`await _apiService.getAllEmployees()`, which throws on any error, inside an
`async void` method nobody awaits.
Why it mattered: the exception was unhandled (it only reached the debug log),
and the long-press just did nothing.
Relates to: F25 (the same method then used `context` after that `await`).
Fixed by: `fix(frontend): stop screens using their state after they close`,
with F25 step 25a. A failed load now shows "Δεν ήταν δυνατή η φόρτωση των
υπαλλήλων. Δοκιμάστε ξανά." and no dialog opens; `shifts_screen_test.dart`
covers it.

**B6 · LOW · Two different `@Transactional` annotations in use** — found 2026-09-11
Where: `UserService.java` and the three repositories with `deleteBy...`
methods imported `jakarta.transaction.Transactional` (the Java EE / JTA one);
the tests use Spring's `org.springframework.transaction.annotation.Transactional`.
Why it mattered: Spring honours both, but only its own has `readOnly`,
`rollbackFor` and `propagation`, and two annotations with the same name make
readers wonder whether they behave differently. Beginners often pick whichever
the IDE auto-imports first.
Fixed by: `fix(backend): run each service write in one transaction`, with F11.
Spring's annotation is the only one left; `src/main` no longer mentions
`jakarta.transaction`. The repositories lost theirs instead of switching it:
the transaction belongs to the service that calls them.

**B30 · LOW · Two shift requests at the same moment could both pass the overlap check** — found 2026-09-23
Where: `ShiftService.rejectOverlaps` read the employee's nearby shifts, then
`createShift` / `updateShift` saved - two separate steps with nothing between
them to stop a second request. After F11 step 11a both ran in one
transaction, which alone did not help: a plain `SELECT` takes no lock.
Why it mattered: two supervisors (or one double tap) assigning overlapping
shifts to the same employee at the same instant both passed the check and
both saved - the rule F30 added broke exactly when it mattered.
Fixed by: `fix(backend): lock the employee while checking shift overlaps`,
F11 step 11b. Both methods first call `UserService.findLockedUserById`
(`SELECT ... FOR UPDATE` on the employee's row, `PESSIMISTIC_WRITE`), so
shift writes for one employee run one after another; other employees are not
affected. They also run at READ COMMITTED: under MySQL's default REPEATABLE
READ, `updateShift`'s overlap check read the snapshot its `findById` took
before the wait, and still missed the shift committed meanwhile. That was
seen, not just reasoned: with the lock but without READ COMMITTED,
`ShiftConcurrencyIntegrationTest` failed. The test replays the race with two
threads and asks MySQL (`information_schema.PROCESSLIST`) which statement the
second request is stuck in; without the lock, it was stuck at its own
`INSERT`/`UPDATE` (the foreign-key check waits for the lock too), after its
overlap check had passed. `ShiftServiceTest` checks the call order (lock,
then overlap query) without a database.
Side effect, accepted: while a shift write holds the lock (milliseconds),
other writes that reference that employee - a message, a leave request -
wait for it, because their foreign-key check needs the same row. A request
waiting longer than MySQL's `innodb_lock_wait_timeout` (50 s) would get a
500; unreachable while these transactions stay this short.
Not chosen: the `UNIQUE (user_id, date, start_time)` index. It catches only
identical shifts, not overlapping ones.

**B7 · MEDIUM · `deleteUser` forgets news items, so deleting an author fails** — found 2026-09-13
Where: `UserService.deleteUser` clears `messages`, `leaves_requests` and
`shifts` before deleting the user, but not `news_items`, whose `author` column
is a foreign key to `users`.
Why it matters: deleting a user who ever posted news hits a foreign-key
constraint error. `UserController.deleteUser` catches `RuntimeException` and
answers 500, so the client is told "server error" for what is really "this user
still has news items". Employees cannot post news today, so only supervisors
trigger it, which is why it has gone unnoticed.
Relates to: F12 (deleteUser cascades by hand across repositories) — this is the
fifth repository it forgot; F14 (every exception becomes a 404/500).
Fix idea: decide what should happen to a departed author's news (reassign,
keep with a null author, or delete) and enforce it in one place. Database-level
`ON DELETE` rules or JPA cascades would remove the hand-written list entirely.
Since F29: the app shows a post with a null author as "Από: Άγνωστος"
instead of failing the whole news list, so "keep with a null author" is now
safe for the client.
Fixed by: `db74c1f`, with F12 step 12a. Decided 2026-10-04: keep the post with
no author. V5 gives `news_items.author_id` the rule `ON DELETE SET NULL`, so
MySQL detaches the posts when their author is deleted.
`UserDeletionIntegrationTest.deletingAnAuthorKeepsTheirNewsWithNoAuthor`
reproduced the foreign-key error before the fix.

**B21 · LOW · `DELETE /messages/{id}` returns a string where every other delete returns 204** — found 2026-09-16
Where: `MessageController.deleteMessage` returned `ResponseEntity.ok("Message
deleted successfully")`; `/users/{id}`, `/shifts/{id}` and `/news/{id}` all
returned 204 with no body.
Why it mattered: the client needed a special case for this one route, and the
string was user-facing copy in English sitting in a controller - the same
thing B2 fixed for login. The Flutter app has no `deleteMessage`, so nothing
read the string.
Relates to: F16 (it is one of that finding's bullets).
Fixed by: `fix(backend): answer 204 when a message is deleted`, F16 step 16a.
All four deletes now return `ResponseEntity<Void>` built with
`ResponseEntity.noContent().build()`; before, two spellings of the same 204
were in use. None of the four had a test for a successful delete (shift
delete had no test at all): each now has one that checks the 204, the empty
body and the service call. Run against the code before the fix, only the
message test failed (`Status expected:<204> but was:<200>`).
Not chosen: `@ResponseStatus(HttpStatus.NO_CONTENT)` on a `void` method. It
works, but every other handler returns `ResponseEntity`, and two styles side by
side is the inconsistency F16 is about.

**B12 · LOW · Controller base paths are written three different ways** — found 2026-09-14
Where: `UserController` mapped `"api/v1/users"` (no leading slash),
`ShiftController` mapped `"/api/v1/"` (trailing slash, with method paths also
starting with `/`), the others `"/api/v1/<resource>"`.
Why it mattered: Spring joins the class and method paths and tidies the
slashes, so every URL worked - but the next controller or `SecurityConfig`
rule copies whichever spelling it sees first.
Relates to: F16 (one of that finding's bullets).
Fixed by: `refactor(backend): write every controller's base path the same way`,
F16 step 16c. Every class path now starts with `/` and does not end with one;
`ShiftController` is mapped at `/api/v1`, because it serves both `/shifts/...`
and `/users/{userId}/...`, and each method writes its full path (decided
2026-10-05, D3). No URL changed, so the existing tests passed before and after
the edit and do not prove it: a test that checks the spelling by reflection was
offered and declined. It holds by review.
Not chosen: a separate controller for the user-scoped shift routes, mapped at
`/api/v1/users/{userId}`. Every class path would then name one resource, but
shifts would be split across two classes.

**B27 · MEDIUM · The chat marks messages read one HTTP request at a time, every 3 s** — found 2026-09-19
Where: `chat_screen.dart` `_loadMessages()` loops over the history and calls
`markAsRead` once per unread message it received, awaiting each.
Why it matters: opening a chat with 50 unread messages sends 50 sequential
PUTs before the screen updates; with the 3 s poll (F28) a slow round can
overlap the next one and send the same PUTs again.
Relates to: F28, F9 (once paged, only the loaded page gets marked).
Fix idea: one endpoint, e.g. `PUT /messages/chat/{otherUserId}/read`, that
marks the whole conversation read in a single UPDATE.
Fixed by: `feat(backend): mark a whole chat read in one request` and
`fix(frontend): mark a chat read with one request`, F28 steps 28a and 28b.
`PUT /api/v1/messages/chat/{otherUserId}/read` marks the whole conversation
read in one `UPDATE`. The chat shows the messages first, then sends that one
request only if a message to the caller is still unread, so an idle open chat
sends none. `ApiService.markAsRead` is deleted; `markChatAsRead` throws on
failure instead of hiding it. The backend's single-message
`PUT /messages/{id}/read` stays, unused by the app.

**B8 · MEDIUM · Nobody can change their own password** — found 2026-09-14
Where: `UserController` has no password endpoint; `UpdateUserRequest` carries
only name, email and phone.
Why it matters: the first supervisor keeps the password from
`application-local.properties` forever, and once supervisors create accounts
(F1 step 5) every employee keeps the password a supervisor typed for them.
Someone else knowing your password defeats the point of logging in.
Relates to: F1.
Fix idea: `PUT /api/v1/users/me/password` taking the current and the new
password, checked with `PasswordEncoder.matches`. Needs F1 step 7 (identity
from the token) so a user can only change their own.
Fixed by: `dc8e187` (step 8a, backend) and
`feat(frontend): let a user change their password from the profile` (step
8b, app), 2026-10-14.
**8a:** `PUT /api/v1/users/me/password` with `ChangePasswordRequest`
(`currentPassword`, `newPassword`), answering 204. The user comes from the
token, so no `@PreAuthorize`. A wrong current password is
`WrongPasswordException` → 400 `"Current password is incorrect"`,
deliberately not 401: the app logs out on a 401 to a request that carried a
token. `newPassword` follows registration's rules (4 characters minimum, at
most 72 bytes - the byte check is now one `checkPasswordLength` shared with
registration, still an `IllegalStateException` until B20); `currentPassword`
is only required, like login.
**8b:** a "Αλλαγή κωδικού" button on the profile opens
`widgets/change_password_dialog.dart`: current password, new, and new again
(there is no "forgot password", so a typo must not lock anyone out). The
dialog checks the server's rules first, so a mistake is shown at its field
and nothing is sent; the save button is disabled while the request runs. A
refusal keeps the dialog open with the reason; success closes it and the
profile shows a snackbar. `ApiService.changePassword` returns a
`ChangePasswordResult` and tells a wrong current password from other 400s by
the `detail` text (B58).
Left: tokens issued before the change stay valid until they expire (F1's
accepted limit), so a new password does not lock out someone who already
holds a token. Nothing limited guesses at the current password until B56b.

**B56 · MEDIUM · Nothing limits how many passwords can be tried** — found 2026-10-14
Where: `POST /users/login`, and since B8 `PUT /users/me/password`, which
also checks a password.
Why it matters: a script can try passwords against one email as fast as
the server answers. BCrypt slows each try to about 100 ms, but that still
allows hundreds of thousands of guesses a day, and passwords here can be
as short as 4 characters. The password-change endpoint needs a valid
token, so it only matters to someone who already has one, e.g. from a
phone left unlocked.
Relates to: F1, B8.
Fix idea: count failed attempts per email (and per IP) and refuse with
429 Too Many Requests for a while after, say, 5 in a row. An in-memory
counter is enough for one server; a library like Bucket4j would be a new
dependency, so decide first. Lock for a short time rather than for good,
or anyone can lock a colleague out on purpose.
Plan (decided 2026-10-16): no new dependency; 5 failures in a row lock for
15 minutes. Three steps: **56a** login, **56b** password change, **56c** the
app explains a 429.
Since `feat(backend): lock an account for 15 minutes after 5 wrong passwords`
(56a): `LoginAttemptService` counts each login attempt as a failure *before*
BCrypt runs, inside a `synchronized` method, and `succeeded()` takes it
back - so 200 requests sent at once get 5 guesses, not 200. Failures count
"in a row" while each is less than 15 minutes after the last. A locked
account answers 429 with `Retry-After` (seconds, rounded up, at least 1),
even for the right password, and a refused try does not extend the lock.
Counted per user id, not per typed email: the `utf8mb4_0900_ai_ci`
collation finds `Nikos@x.gr` and `nïkos@x.gr` as the same user (checked on
MySQL 8.0.44), so a key on the typed text would give every spelling 5 new
tries. Unknown emails are counted too, by their lower-cased text, so a 429
does not mean "registered". Accepted: once a real account is locked, a
*differently spelled* email for it also answers 429, while a new spelling
of an unknown email answers 401 - telling the two apart costs 5 guesses and
locks the account. Anyone can lock a colleague out for 15 minutes on
purpose. Counters are lost on restart and not shared between servers. Not
per IP (B59); old counters are never removed (B60). The app shows
"Σφάλμα συστήματος: 429" until 56c.
Since `feat(backend): lock password changes after 5 wrong current passwords`
(56b): `changePassword` uses the same rule under its own key,
`password-change-user:<id>`, so a stolen token's guessing cannot lock the
real user out of logging in, and a locked login does not stop the user
changing the password. The count is cleared as soon as the current password
is proven right, before the new one is checked: a too-long new password is
not a guess. The in-memory count is not rolled back with the transaction
when `WrongPasswordException` undoes the change - which is the point. The
app shows its general "failed" message for this 429 until 56c.
Fixed by: `1dfe1c3` (56a), `b5255d1` (56b) and
`feat(frontend): explain a locked login or password change` (56c),
2026-10-17.
**56c:** `ApiService.retryAfter` reads the `retry-after` header (the http
package lower-cases names) with `int.tryParse`, so a missing header, a date
form or a value under 1 gives `null` instead of an exception that would end
in "cannot reach the server". The login screen shows "Πολλές αποτυχημένες
προσπάθειες. Δοκιμάστε ξανά σε N λεπτά." - minutes rounded up, since
`Duration.inMinutes` rounds down and 59 s would read "0" - or "αργότερα"
without a usable header. It never says "account": unknown emails are locked
too. `ChangePasswordResult.tooManyAttempts` gives the dialog the same
sentence without a wait; a record carrying the Duration was the alternative,
not worth changing every caller for a user who can still use the app. A 429
is not a 401, so `AuthClient` logs no one out.
Left: B59 (per IP), B60 (old counters).

**B19 · MEDIUM · A leave request with no reason silently fails** — found 2026-09-15
Where: `leave_requests_screen.dart` labels the field "Λόγος (Προαιρετικά" —
optional, and missing its closing bracket — but `CreateLeaveRequest.reason` is
`@NotBlank` on the server. `ApiService.submitLeaveRequest` never looks at the
response.
Why it matters: an employee who leaves the reason empty gets a 400 they never
see. The dialog closes as if the request was filed, and nothing was saved — they
may simply not show up for work believing their leave is pending.
Relates to: B1 (validation messages never reach the client), F15.
Fix idea: decide whether a reason is required. Then make the label and the
server agree, and have `submitLeaveRequest` check the status and tell the user
when it failed.
Fixed by: `fix(frontend): say when a leave request was not filed`, 2026-10-17.
Decided: the reason stays **required** - the supervisor decides by it, and
the server already said so. Making it optional (privacy: reasons are health
and family information) would have changed the server too; not chosen.
The label is now "Λόγος" with `maxLength: 255` (`FieldLimits.TEXT`), and
Submit stays disabled until the reason has something besides spaces (`trim()`:
`@NotBlank` refuses spaces only). `submitLeaveRequest` returns a
`SubmitLeaveResult` - the same shape as `AssignShiftResult` - and the dialog
closes only on `created`; otherwise it stays open with a Greek message.
Left: the dialog can still be submitted twice (B32), and approve / reject
still ignores its status (B42).

**B42 · LOW · A failed approve or reject looks like it worked** — found 2026-09-26
Where: `api_service.dart` `updateLeaveStatus` sends the `PUT` and never looks
at the status code; `leave_requests_screen.dart` `_updateStatus` then reloads
the list as if it had worked.
Why it matters: a 403 or 500 raises nothing, so the error snackbar in
`_updateStatus` only ever shows for a network failure. The supervisor taps
"approve", sees no message, and has to notice that the status did not change.
Relates to: B19 (`submitLeaveRequest` ignores its status code the same way).
Fix idea: throw when the status is not 200, as `getAllShifts` does, and let
`_updateStatus`'s existing `catch` show it (in Greek, not the raw exception:
B41).
Fixed by: `fix(frontend): say when approving or rejecting leave failed`, 2026-10-18.
Decided: an enum result, `UpdateLeaveStatusResult`, not the fix idea's
"throw on non-200". It is what `submitLeaveRequest` (B19) next to it already
does, and the screen needs to tell "already answered" and "gone" (reload the
list) apart from "failed" (try again), which an exception would only carry as
text. 200 reloads the list; 409 (B63) and 404 show a Greek snackbar and
reload, since the list on screen is out of date; anything else shows "Η
αλλαγή απέτυχε. Δοκιμάστε ξανά." and leaves the list as it is. The raw
`Σφάλμα: $e` snackbar is gone from this screen.

**B63 · MEDIUM · A leave request can be answered again, or set back to pending** — found 2026-10-18
Where: `LeaveRequestService.updateLeaveRequest` set whatever status it was
sent, at any time; `PUT /leaves/{id}/status` took any `LeaveStatus`,
`PENDING` included.
Why it matters: the rule "a request is answered once" lived only in the app,
which hides the buttons once a request is decided. A direct API call could
approve a rejected request, or quietly put an approved one back to pending.
Two supervisors answering at the same moment could both see `PENDING`, and
the last write won (B45).
Relates to: B42 (found while fixing it), B45 (the same-moment case), F30 /
B30 (the same lock pattern for shifts).
Fixed by: `fix(backend): answer a leave request only once`, 2026-10-18.
- The endpoint's parameter is a new `LeaveDecision` enum (`APPROVED`,
  `REJECTED`), so `?status=PENDING` cannot be bound and Spring answers 400 by
  itself. The URL and the app's request do not change.
- The service throws `ConflictException` (409) unless the stored status is
  `PENDING`. Sending the same answer twice is a 409 too.
- The row is read with `findLockedById` (`SELECT ... FOR UPDATE`), as
  `UserRepository` does for shifts, so a second answer waits for the first
  and then sees it.
Not tested: that the lock really blocks. `LeaveRequestServiceTest` checks the
locking lookup is the one used; `ShiftConcurrencyIntegrationTest` already
proves the same `@Lock` blocks on MySQL.

**B3 · LOW · Mockito attaches itself at runtime, which future JDKs will block** — found 2026-09-10
Where: every `mvnw test` run printed "Mockito is currently self-attaching to
enable the inline-mock-maker. This will no longer work in future releases of
the JDK.", followed by the JDK's own "A Java agent has been loaded
dynamically".
Why it mattered: the JDK is phasing out agents that attach to a running JVM
(JEP 451). Once it blocks them, every test that mocks breaks at once.
Fixed by: `build(backend): load Mockito as a Java agent in tests`, 2026-10-19.
`pom.xml` runs `maven-dependency-plugin`'s `properties` goal, which exposes the
jar path as `${org.mockito:mockito-core:jar}`, and Surefire's `argLine` passes
it as `-javaagent:`. Both plugin versions come from the Boot parent, so no new
dependency. Same 263 tests before and after, all passing; both warnings gone.
Notes:
- No `@{argLine}` prefix, unlike Mockito's docs: nothing else (e.g. JaCoCo)
  sets `argLine` yet, and an undefined `@{argLine}` reaches the JVM as literal
  text. Add it back alongside JaCoCo.
- Still printed, and harmless: "Sharing is only supported for boot loader
  classes because bootstrap classpath has been appended". The inline mock maker
  adds a class to the bootstrap classpath, so the JVM turns off class-data
  sharing for app classes (slightly slower startup). It was there before too.
- Found while checking: the local `mvnw test` runs on JDK 25, not 21. The code
  is compiled with `--release 21`, so this works, but the tests do not run on
  the JDK the project targets.

**B5 · LOW · No `.gitattributes`, so line endings depend on each machine's git settings** — found 2026-09-10
Where: the repo root had no `.gitattributes`. On this machine git converts
line endings only because the Git for Windows installer set
`core.autocrlf=true` system-wide, which prints `LF will be replaced by CRLF` on
every commit of a new file.
Why it mattered: the repo was clean (all 252 text files stored as LF on
2026-10-19; 170 when found), but only thanks to that one machine setting. A
contributor with a different setting could commit CRLF files, and then every
line shows up as changed in the diff.
Fixed by: `build: decide line endings in a root .gitattributes`, 2026-10-19.
`* text=auto eol=lf` stores and checks out text files with LF on every OS;
`*.cmd`/`*.bat` are CRLF, since `cmd.exe` can misread labels in LF files;
`*.png`/`*.ico` are `binary`. Exceptions come after the catch-all because the
last matching line wins. `git add --renormalize .` staged no file changes, so
only the rules changed, not the content.
Notes:
- The entry was half right: `backend/.gitattributes` (generated by Spring
  Initializr) already pinned `/mvnw` to LF and `*.cmd` to CRLF, so `mvnw` was
  never at risk. It is deleted; the root file covers both rules, and one file
  is one place to look. A leading `/` anchors to the file's own folder, so
  `/mvnw` would not have worked if copied to the root as is.
- Attributes apply only when git writes a file. Files checked out before this
  commit keep the ending they have on disk (on this machine, 99 were CRLF and
  `mvnw.cmd` was LF despite its rule). Git compares them after converting, so
  `git status` stays clean. `git rm -r --cached -q .` then `git reset --hard`,
  on a clean tree only, rewrites them.

**B11 · LOW · `registerNewEmployee` also creates supervisors** — found 2026-09-14
Where: `UserService.createFirstSupervisorIfNone` reused `registerNewEmployee`,
which kept any role already set.
Why it mattered: the name says "employee", so a reader assumes the role is
always EMPLOYEE. The only thing stopping a client from choosing its role was
that `UserController.toNewUser` left it unset - a comment, not a check.
Fixed by: `refactor(backend): make every account creation state its role`,
2026-10-19. `registerNewEmployee(User)` became `registerUser(User, String role)`:
the role is a required parameter and always overwrites the user's, and the
"empty means EMPLOYEE" default is gone. `UserController` passes `"EMPLOYEE"`,
`createFirstSupervisorIfNone` passes `"SUPERVISOR"`. New test
`registerUserUsesTheRoleItIsGivenNotTheOneTheUserCarries`;
`registrationIgnoresAClientSuppliedRole` now also checks the controller passes
`"EMPLOYEE"` while the body says `"SUPERVISOR"`.
Notes:
- Not done: forcing EMPLOYEE in a public method and hiding the supervisor path
  in a private one. No public method could then create a supervisor, but the
  tests that need supervisors would have to hash passwords themselves; the
  endpoint is already supervisor-only (`@PreAuthorize`).
- The role is still a `String`, so `"SUPERVISER"` compiles (B62). The enum
  there now changes this parameter's type and nothing else in the call sites'
  shape.

**B13 · MEDIUM · Tests read the developer's `application-local.properties`** — found 2026-09-14
Where: `application.properties` imported `optional:file:./application-local.properties`,
and Maven runs the tests from `backend/`, so every `@SpringBootTest` loaded the
developer's personal settings.
Why it mattered: a test's result depended on whose machine ran it. It already
happened: once the local file had `app.first-supervisor.*`, the seeder created a
real supervisor at test startup, outside any transaction, and
`UserServiceTest.createsTheFirstSupervisorWhenNoneExists` failed on that machine
only. The stopgap, `TestProperties` overriding the JWT secret and blanking the
seeder, covered only those two settings.
Relates to: F23 (tests used to run against the developer's MySQL).
Fixed by: `fix(backend): read application-local.properties only under the local profile`,
2026-10-19. The `spring.config.import` line is deleted. Spring Boot loads
`application-<profile>.properties` from the working directory by itself, so
the file is read only while the `local` profile is active. `pom.xml` gives
`spring-boot:run` that profile; `mvnw test` and `java -jar` do not get it.
`JwtConfig`'s "secret is not set" error now asks whether `local` is active,
and the README and the `.example` file say how to turn it on in an IDE or for
a jar. New test `EmployeeShiftManagementApplicationTests.doesNotLoadTheDevelopersLocalSettings`
fails if the profile is active in a test or any property source comes from
the file; it was red on the owner's machine before the fix.
Notes:
- Not done: keeping the import inside a `#---` document with
  `spring.config.activate.on-profile=local`. It would have kept the
  `./backend/` path for running from the repo root, but with `local` active
  Spring also finds the file by name, so it would load twice.
- Running from the repo root no longer finds the file: an IDE run
  configuration needs `backend/` as its working directory as well as the
  profile.
- The new test can only fail on a machine that has the file. It does not
  create one, since it would be writing next to the developer's real one.
- `TestProperties` keeps both constants: the JWT secret is now the only one
  the tests have, and blanking the seeder still guards against
  `app.first-supervisor.*` set as environment variables. A
  `SPRING_PROFILES_ACTIVE=local` environment variable would bring the leak
  back; the new test fails with a message naming it.

**B18 · LOW · The messages list shows your own name for conversations you started** — found 2026-09-15
Where: `messages_list_screen.dart` shows `msg.senderName` for every row, and on
tap builds the chat partner as `User(name: msg.senderName, role: "EMPLOYEE")`.
Why it matters: for a message you sent, the sender is you, so the row and the
chat screen's title show your own name instead of the person you wrote to. The
role is hard-coded, so a supervisor you chat with is labelled an employee.
Messages also appear once per message, not once per conversation.
Relates to: F16 (inconsistent API shapes) — the message response has sender
and receiver, but the client only reads the sender's name.
Fix idea: pick the other person (`senderId == me ? receiver : sender`) for both
name and id, take the role from the response instead of hard-coding it, and
group rows by that person.
Since F9: the list merges page 0 of the inbox with page 0 of sent (50 each),
so a conversation older than both pages is missing. Grouping on the phone
cannot fix that; a server endpoint that returns the latest message per
conversation can.

Fixed by: `fix(frontend): list messages by conversation, named after the other person`,
2026-10-19. `Message` keeps both people as `User` (`sender`, `receiver`)
instead of only the sender's name; `senderId`/`receiverId` are getters on
them, and `otherPerson(myId)` decides who a message is with. The list screen
sorts newest first, keeps the first message per other person's id, and opens
the chat with that `User` - real role, email and phone - instead of one built
by hand. The unread dot looks at the newest message only, and only when the
other person sent it: replying happens in the chat, which marks it read (F28).
Five new tests in `messages_list_screen_test.dart`, all red before the fix.
Notes:
- Not done: the "Since F9" part. Grouping on the phone cannot find a
  conversation older than page 0 of both lists; that is B65 now.
- The fakes in `chat_screen_test.dart` and `api_service_test.dart` sent only
  `{id, name}` for each person. They now send the full `UserResponse`, as the
  server does, since `User.fromJson` needs email and role.
- A message that fails to parse makes `getInbox`/`getSent` return an empty
  list (their `catch`), so a broken response shows "no messages", not an
  error.

**B20 · LOW · "Email already taken" answers 400 where 409 Conflict belongs** — found 2026-09-16
Where: `UserService.registerUser` and `updateUser` throw
`IllegalStateException`; `ApiExceptionHandler` maps that type to 400.
Why it matters: 400 says "your request was malformed", but the request was
perfectly well formed - it lost a race with an email that already exists. 409
is the code a client can act on differently (offer to log in instead of
re-typing the form). Mapping a JDK exception type to a status is also loose:
any `IllegalStateException` from a library would be reported as the caller's
fault.
Relates to: F14 (decided during it, deliberately out of scope), F16.
Fix idea: a `DuplicateEmailException` mapped to 409, and move the BCrypt
72-byte limit into validation (F15) rather than an `IllegalStateException`.
Then `IllegalStateException` can be dropped from the advice entirely and fall
into the 500 catch-all, where it belongs. Since F30 a general
`ConflictException` → 409 exists; it can be used here instead of a new type.
Not with `@Size(max = 72)` (corrected 2026-09-18): `@Size` counts characters,
BCrypt counts UTF-8 bytes, and a Greek letter is two bytes - a 50-letter Greek
password passes `@Size` at 100 bytes. It needs a small custom constraint that
counts bytes, like `@ValidLeaveDates` does for its rule.
Also (found 2026-10-07, F22): the 400 sends the exception's message to the
client as `detail`. A library's `IllegalStateException` would put its internal
text on the phone, which is the leak `handleAnythingElse` exists to prevent.
Same fix.
Plan (decided 2026-10-20): two steps. **20a** a taken email is a
`ConflictException`; **20b** a `@MaxBytes` constraint on the two new-password
fields replaces `checkPasswordLength`, and the `IllegalStateException`
handler is deleted.
Since `fix(backend): answer 409 when an email is already taken` (20a):
`registerUser` and `updateUser` throw `ConflictException`, so `POST /users`
and `PUT /users/{id}` answer 409 with the same `detail` text as before. The
controller test that F22 pinned at 400 now expects 409, and `PUT /users/{id}`
has a 409 test of its own. The app needed no change: `registerUser` and
`updateUser` in `api_service.dart` treat any status but success as failure,
so they still show their general error, not "this email is taken" (that needs
the app to read the 409, ideally with a code from B58).

Fixed by: `fix(backend): answer 409 when an email is already taken` (`766e688`)
and `fix(backend): check BCrypt's byte limit during validation`, 2026-10-20.
**20b:** `@MaxBytes` (`validation/MaxBytes.java` and its validator) counts
UTF-8 bytes and sits on `RegisterRequest.password` and
`ChangePasswordRequest.newPassword`, with the limit in
`FieldLimits.PASSWORD_BYTES` (moved from `UserService.MAX_PASSWORD_BYTES`,
since an annotation needs a constant and a DTO should not depend on a
service). Too long is now a validation 400 that names the field, e.g.
`errors.newPassword: "New password must be at most 72 bytes"`, and the
service is never called. `checkPasswordLength` and the
`IllegalStateException` handler are deleted, so an `IllegalStateException`
that escapes is a 500 with "Something went wrong" and its text only in the
log (pinned by a controller test).
Notes:
- No check is left in the service: Spring Security 7's `BCryptPasswordEncoder`
  throws `IllegalArgumentException` itself for more than 72 bytes (checked on
  spring-security-crypto 7.0.0) and never stores a cut-short hash. That covers
  the one caller without a request, the first-supervisor seed: a seed password
  that is too long stops startup. Login is unaffected: `matches` with a
  too-long password just answers false, so a 401.
- The three service tests that expected the old `IllegalStateException` now
  expect the encoder's `IllegalArgumentException`; what they check (refused,
  nothing stored, not counted as a guess) is unchanged.
- The app needed no change: it already checks 72 bytes in the dialog, and any
  400 that is not a wrong current password is `invalid`. The fake 400 in
  `api_service_test.dart` now has the body the server really sends.
- Not done: the app still cannot say "this email is taken" (see above).

**B67 · LOW · Changing only the capitals of your own email says it is taken** — found 2026-10-20
Where: `UserService.updateUser` decides whether the email changed with
`String.equals`, which is case-sensitive, then asks `findByEmail` whether
anyone uses the new one.
Why it matters: the `utf8mb4_0900_ai_ci` collation ignores case and accents
(see B56), so `findByEmail("Nikos@x.gr")` finds the user whose email is
`nikos@x.gr` - the caller themselves. They are told their own email is
"already taken by another user", with a 409 since B20 step 20a.
Relates to: B20 (found while planning it), B46, B56.
Fix idea: compare ids, not text: refuse only if the user `findByEmail`
returns is a different user. A service test that changes only the case of
the caller's own email, run against the database (a mock cannot show the
collation).

Fixed by: `fix(backend): let a user change the capitals of their own email`,
2026-10-20. `updateUser` no longer compares the email text at all: it asks
`findByEmail` who owns the new email and refuses only if that is a different
user, comparing ids with `equals`. The database alone now decides which
emails are "the same", accents included. New test
`changingOnlyTheCapitalsOfYourOwnEmailIsNotATakenEmail` runs on the MySQL
container (red before: "Email Case@Example.com is already taken by another
user"); `testUpdateUserWithExistingEmail` still covers a different user's
email.
Notes:
- The chat that found this first suggested `found.getId() != id`. Wrong:
  the ids are `Integer` objects, so `!=` compares
  references, which only works because Java caches -128..127. From id 128 on,
  every user would have been told their own email is taken.
- `findByEmail` now runs on every profile save, not only when the text
  changed: one indexed lookup on a rare action.
- Not done: two users saving the same new email at once can both pass the
  check (B46).

**B22 · LOW · "Not found" messages are worded four different ways** — found 2026-09-16
Where: the `ResourceNotFoundException` messages - `"User not found"`,
`"News item not found"`, `"Message not found"`, `"Shift not found with id 3"`,
`"Leave Request Not Found with Id: 3"`.
Why it matters: since F14 these are the `detail` field of the error body, so
they are part of the API, not internal text. Three casings, two formats, and
only some include the id.
Relates to: F14.
Fix idea: settle on one shape - `"<Resource> not found: <id>"` - and apply it
at all eight throw sites (ten by the time it was fixed). Cosmetic, so it was
kept out of the F14 commits to leave those mechanical.

Fixed by: `fix(backend): word every "not found" the same way`, 2026-10-20.
`ResourceNotFoundException` now takes `(resource, id)` and builds
`"<Resource> not found: <id>"` itself; its free-text constructor is gone, so
the compiler pointed at all ten throw sites and a new one cannot pick its own
wording. `/users/search` passes the email it was asked for: `"User not found:
nobody@example.com"` (supervisor-only, and it is the caller's own input).
The `detail` of every 404 changed, e.g. `"Leave Request Not Found with Id: 3"`
is now `"Leave request not found: 3"`; the app reads no 404 text, so nothing
changed for it.
Tests: new `ResourceNotFoundExceptionTest` pins the format;
`LeaveRequestServiceTest.aMissingRequestIsNotFound` and
`UserServiceTest.testDeleteUser` now also check the message at a real site.
All four went red with the format broken. The five controller tests build
their stub exception with the new constructor and expect the new text - they
mock the service, so they never saw the server's real wording. Suite: 276
tests, all green.

**B24 · MEDIUM · Assigning a shift with a mistyped time fails without a word** — found 2026-09-18
Where: `shifts_screen.dart:190-212`. Start and end are free-text fields labelled
"HH:mm"; `ApiService.assignShift` returns `false` on any non-2xx and the dialog
does nothing with it.
Why it matters: "8:00" or "8.00" does not parse as a `LocalTime`, so the server
answers 400 and the supervisor sees the dialog just sit there, with no hint
which field is wrong. The same will apply to the shift-time rule F15 adds,
and to F30's overlap rule (409).
Half fixed by `feat(frontend): show why a shift could not be assigned`: `assignShift` returns an
`AssignShiftResult` and the dialog stays open with a Greek message for 409,
400 and anything else. The server's English `detail` is deliberately not
shown - B2's rule, the app owns the wording (corrected 2026-09-23; an earlier
note here said to show it as it is). Left: the free-text time fields.
Relates to: B1 (the server now sends field errors), B19 (same silent-failure
pattern for leave), F15.
Fix idea: use `showTimePicker` so a malformed time cannot be typed.

Fixed by: `fix(frontend): pick shift times instead of typing them`, 2026-10-21.
Start and end are `ListTile`s that open `showTimePicker` (the news deadline's
pattern), held as `TimeOfDay` and turned into `"HH:mm"` only when the `Shift`
is built, by a `padLeft` helper - not `TimeOfDay.format()`, which follows the
locale ("7:05 AM") and would reproduce the 400. The picker is forced to a
24-hour clock through `MediaQuery.alwaysUse24HourFormat`; the app has no Greek
localization, so the device locale would otherwise decide. The 400 text no
longer mentions the format: what is left is equal times or a missing / too
long position (B68). `Shift.startTime` stays a `String` - it is the wire
format, and changing the model was a separate refactor.
Tests: four in `shifts_screen_test.dart` - tapping the time opens a picker, a
picked 7:05 is sent as `"07:05"`, cancelling keeps the old time, and no AM/PM
is shown. All four went red on the free-text fields. Frontend suite: 120
tests, all green.

**B26 · LOW · Paged lists show only their first page** — found 2026-09-19
Where: every paged list in `ApiService` asks for page 0 only - news 20,
leaves 50, chat / inbox / sent 50, staff 100 - and nothing asks for page 1.
Why it matters: older items are still on the server but unreachable from the
app. Intended for now - F9 is about the server not sending everything - but a
user will notice once a list outgrows its page. The staff list matters most:
it feeds the assign-shift and chat pickers, so employee 101 cannot be picked.
Relates to: F9, B69.
Fix idea: a "load more" at the end of the list (or infinite scroll with a
`ScrollController`) that fetches `page + 1` while `page < totalPages - 1` and
appends.
Progress: split into four steps on 2026-10-21, one list shape each.
**26a done** (`fix(frontend): read every page of the staff list`):
`getAllEmployees` reads page after page, 100 at a time, until the server's
`totalPages`, so both pickers see everyone and its callers did not change. A
picker cannot use "load more", which is why this list reads them all. All or
nothing: a failed page fails the list. Kept by id, so someone pushed onto the
next page by an addition is listed once; a deletion can still skip someone
(B69). A "type a name" search was not chosen: it needs a new endpoint, and a
few hundred people load cheaply. The employee-list screen tests now answer
with the real page shape, `totalPages` included. 26b was split in two, since
the news tabs filter one list on the phone and need their own decision.
**26b1 done** (`feat(frontend): load older leave requests`): both leave
methods take a `page` and return a `ListPage<T>` (`models/page_model.dart`,
generic so news and messages can reuse it), with `hasMore`. The leave screen
keeps the rows in fields instead of a `FutureBuilder`, which would show its
spinner again for every page, and ends the list with "Φόρτωση παλαιότερων"
while there is more: a button, not infinite scroll, which needs a scroll
listener and fires many times. Every reload (filing, answering) starts again
from page 0 and drops a page still on its way through a counter that each
reload raises; a second tap while a page loads does nothing; a failed page
keeps the rows and says so in a SnackBar; repeats are dropped by id (B69). A
reload now keeps the old rows on screen until the new ones arrive, instead
of the spinner. Answering a request on page 2 brings the list back to page 0
(B70). **26b2** news: each tab will be its own list from the server
(decided 2026-10-21) - "Όλα" from `/news`, the others from
`/news/type/{type}` - instead of all four filtering one list on the phone,
where the Goals tab could say "no entries" while older goals were on page 2.
That needs the leave screen's paging four times on one screen, so first
**26b2a done** (`refactor(frontend): move the leave list's paging into a
class`): the fields, `reload` and `loadMore` moved into `PagedList<T>`
(`state/paged_list.dart`), a `ChangeNotifier` the screen draws with a
`ListenableBuilder` and disposes in its new `dispose()`. The screen keeps
which endpoint to call (F7) and the SnackBar; `loadMore` answers false for a
failed page, since a class with no `context` cannot show one. The 16 leave
screen tests passed unchanged, which is what shows the refactor kept the
behaviour; `paged_list_test.dart` tests the class alone, and each of its six
guards was removed once to see a test fail. Not chosen: a `PagedListView`
widget (leave and news rows differ, and reloading from outside needs a
`GlobalKey`), a Riverpod `AsyncNotifier` family (much more to learn at once),
a mixin on `State` (one per class, and news needs four). **26b2b done**
(`feat(frontend): page each news tab on its own`): `getNews` takes an
optional `type` and asks `/news/type/{type}` for it, returning a `ListPage`.
The news screen builds its `TabBar` and four `PagedList`s from one list of
tabs (records), loads all four on opening (4 requests of 20; loading a tab
when first shown needs a `TabController` listener, not chosen), and reloads
all four after a post or a delete, since a post is in "all" and in its type's
tab. The one `FutureBuilder` over the whole `TabBarView` is gone: each tab
has its own spinner, error, empty text and "load more", so with no news at
all every tab says so on its own. Each tab's `ListView` has a
`PageStorageKey`, since a `TabBarView` destroys the tabs it is not showing
and the scroll offset was lost. That key made every `ExpansionTile` crash
(`type 'double' is not a subtype of type 'bool?'`): a tile saves whether it
is open under the nearest `PageStorageKey` above it, which was now the
list's, so it read the scroll offset. Each tile now has its own key, found
by the scroll test before it shipped. Decided 2026-10-22: **every paged list
scrolls** - the next page loads when the list's last row is built, as message
apps do - instead of a button; leaves and news switch in 26c3. The server
stays paged either way. **26c**, the messages screen, shows conversations (one
row per person) built on the phone from page 0 of inbox and of sent; paging
both on the phone is wrong at the edges (a newer message with someone may sit
in the list not loaded that far yet, and a page can add no new person), so
the server groups them. **26c1 done** (`feat(backend): list a user's
conversations a page at a time`): `GET /api/v1/messages/conversations` is the
caller's newest message with each person, whoever sent it, newest
conversation first; the user comes from the token only (B48), so no
`@PreAuthorize`. One JPQL query, `m.id in (select max(m2.id) ... group by
<the other person>)`: the highest id, not the latest timestamp, since ids
never tie. A planned hand-written `countQuery` was dropped: removed once, the
paging test still passed, so Spring's derived count already counts
conversations, and a copy of the query would have to be kept in step.
`ConversationsIntegrationTest` (MySQL) covers the grouping, the order, a
message to yourself, other people's chats and paging; grouping by the sender
alone fails two of its tests. One statement per page
(`QueryCountIntegrationTest`). The inbox and sent endpoints stay.
**26c2 done** (`feat(frontend): scroll through every conversation`): the
messages screen reads `getConversations` (20 a page) through one `PagedList`
of `(other, latest)` rows, kept apart by the other person's id; the grouping
and sorting it did itself are gone, and so are `getInbox` and `getSent`
(B44's two silent `[]`s with them). New shared `PagedListFooter`
(`widgets/paged_list_footer.dart`), the last row while there is more: being
built means the user scrolled near the end, so it loads the next page after
the frame (`addPostFrameCallback`; loading during build is an error, which
a test shows by failing three times when the call is made directly). This
also loads on when the first page is too short to scroll, where a scroll
listener would never fire. After a failed page it shows "Δοκιμάστε ξανά" and
never loads by itself, or a failing server would be asked every frame:
`PagedList` gained `loadMoreFailed` for that, and `loadMore` now does nothing
after `dispose`, since an after-frame call can come once the screen closed.
A failed first load shows a fixed Greek text, not the raw error (B41); an
empty list says "Δεν υπάρχουν μηνύματα." instead of showing nothing. Two
screen tests changed meaning: picking each conversation's newest message and
one row for a note to yourself are the server's rules now
(`ConversationsIntegrationTest`), so here they check the server's order and
the row's name; the B16 test expects one request instead of two.
**26c3 done** (`feat(frontend): scroll leaves and news like the messages`):
the leave and news lists end with `PagedListFooter` instead of their
"Φόρτωση παλαιότερων" button, so all three paged lists behave the same. Their
SnackBar on a failed page went with it - the footer says so in the list, and
both at once said it twice - and with it the only reason `loadMore` returned a
`bool`; it is `Future<void>` now, and `loadMoreFailed` is how to tell. The
screens' tests now give a first page taller than the 600 px test screen
wherever they check that something is not loaded yet, since a short page's
footer loads the next one at once. The screen test for a double tap went with
the button; `paged_list_test.dart` still covers the guard. One news test's
fake answered page 1 with page 0 again: with a button nothing noticed, with
the footer in view it asked for ever. A real server answers the page asked
for, so `PagedList` does not guard against that. **26d done**
(`feat(frontend): scroll up through older chat messages`): the chat polls
page 0 every 5 s, and replacing the list with it - as it did - would drop any
older page 5 s after it was loaded. `PagedList.refresh()` fetches page 0 and
puts it in front, keeping the older pages: fresh copies replace the ones
shown (so a message being read shows), `_page` stays, `hasMore` follows the
new total, and it does not raise the generation, so it never cancels an
older page on its way; a failure with rows on screen changes nothing, with
nothing loaded it is the error. It returns the page it fetched, and the chat
checks only that page for unread messages: an unread message on an older
page stays unread in the list for good, and checking the list would send a
read request every 5 s (B27). `getChatHistory` takes a `page`, stays newest
first instead of being turned around, and throws on failure (closing B44).
The chat's list was already `reverse: true`, so `items[index]` puts the
newest at the bottom and the footer at the top, where older pages load;
pages overlap by one row per message that arrived since, and repeats are
dropped by id (offset paging kept, not a cursor - B69). No spinner on the
first load, as before; a failed first load says so, a failed poll keeps the
chat. A new message while scrolled up moves the view up by one bubble, as
it already did: left as it is (decided 2026-10-24).

Fixed by, 2026-10-21 to 2026-10-24, in eight steps: 26a `fafe5bf`, 26b1
`720b135`, 26b2a `da0a1b5`, 26b2b `a13970b`, 26c1 `41b583a`, 26c2 `c735165`,
26c3 `a8b8107`, 26d `feat(frontend): scroll up through older chat messages`.
Every paged list in the app now reaches every page: the staff list reads all
of them, and the leave, news, conversation and chat lists scroll through
them with one shared `PagedList` and `PagedListFooter`. Not fixed by this:
offset pages can skip a row deleted mid-way (B69), and answering a leave
request reloads from page 0 (B70). Frontend suite: 179 tests, all green.

**B44 · LOW · A failed inbox, sent list or chat load looks like an empty one** — found 2026-10-01
Where: `api_service.dart` `getInbox` and `getSent` catch every error and
return `[]`, and also return `[]` for any status other than 200.
(`markAsRead`, which caught every error and never looked at the status, was
replaced in F28 step 28b by `markChatAsRead`, which throws.)
`chat_screen.dart` `_loadMessages` catches every error and shows nothing.
Why it matters: the user sees "no messages" when the network or the server
failed, and has no reason to retry. The chat polls every 5 s (F28), so it
fails silently over and over. Since F26 the only trace is a
`developer.log`, which only a developer with a debugger attached sees.
Relates to: F26 (the logs these catch blocks were left with), B42 and B19
(the same ignored-status pattern), B41 (how to show the error once it is
raised).
Fix idea: throw on failure as `getAllShifts` does, and let each screen show
a short Greek message with a retry, as B41 describes.
Progress: since B26 step 26c2 (2026-10-24) the messages list no longer uses
`getInbox` or `getSent`, which are deleted from the app. It reads
`getConversations`, which throws, and the screen says "Δεν ήταν δυνατή η
φόρτωση των μηνυμάτων." instead of looking empty. Left: the chat
(`getChatHistory` still returns `[]` for any status but 200, and
`_loadMessages` still catches everything).

Fixed by: `c735165` (B26 step 26c2) and
`feat(frontend): scroll up through older chat messages` (26d), 2026-10-24.
`getInbox` and `getSent` are deleted; `getConversations` and `getChatHistory`
throw on failure. The messages list and the chat say "Δεν ήταν δυνατή η
φόρτωση των μηνυμάτων." when their first load fails, instead of looking
empty. A failed poll in an open chat stays quiet on purpose: the messages on
screen are still right, and the next poll, 5 s later, is the retry. A failed
read receipt is still only logged; the messages are shown either way.

**B65 · LOW · The messages list misses conversations older than page 0** — found 2026-10-19
Where: `MessagesListScreen._loadInbox` merges page 0 of the inbox with page 0
of sent (50 messages each, F9) and groups them by person on the phone (B18).
Why it matters: a conversation whose newest message is older than the 50th
message in both lists does not appear at all, so a chat the user still has is
missing from the list. It is also two requests and up to 100 messages to show
a list that needs one message per person.
Relates to: B18 (split out of its "Since F9" paragraph when its display part
was fixed), B48 (a new endpoint would decide the URL shape B48 asks about), F9.
Fix idea: a server endpoint that returns one row per conversation - the other
person and the latest message - paged like every other list. In SQL that is a
"latest row per group" query (a window function, or a join on `MAX(id)` per
pair). Then the app calls it instead of inbox + sent and stops grouping.

Fixed by: `41b583a` (B26 step 26c1, `GET /api/v1/messages/conversations`,
the `MAX(id)` per other person this entry suggested) and `c735165` (26c2, the
app calls it instead of inbox + sent and no longer groups). This entry was
still open while 26c was planned from B18's note and B26, so neither step's
commit names it; closed 2026-10-24.

**B28 · LOW · Open Session In View was on, so a forgotten `@EntityGraph` failed silently** — found 2026-09-22
Where: `application.properties` does not set `spring.jpa.open-in-view`, so
Spring Boot's default `true` applies (it logs a warning about it at startup).
Why it matters: since F10 the user associations are `LAZY`. With the session
held open until the JSON is written, a list query that forgets its
`@EntityGraph` still works - it just goes back to one query per user, and no
test or error says so. The single-item endpoints already rely on it: after
`PUT /messages/{id}/read`, building the response loads sender and receiver in
two extra queries (a fixed cost, not N+1).
Relates to: F10.
Fix idea: `spring.jpa.open-in-view=false`, then fix whatever throws
`LazyInitializationException` - an `@EntityGraph` on `findById` where a
response needs the user, or building the DTO inside the service.
Fixed by: `fix(backend): turn off open session in view`, 2026-10-25.
`spring.jpa.open-in-view=false`, and Spring Boot's startup warning is gone.
Turning it off broke four endpoints, measured with the new
`LazyLoadingIntegrationTest` before the fix (`LazyInitializationException` on
each): `PUT /messages/{id}/read`, `GET` and `PUT /news/{id}`, and
`PUT /leaves/{id}/status`. `MessageRepository.findById` and
`NewsItemRepository.findById` are now declared with an `@EntityGraph`, and
`LeaveRequestRepository.findLockedById` has one too. Hibernate writes its lock
as `for update of <leave alias>`, read from the SQL log, so the joined `users`
row is not locked (`ShiftService` locks that row). Each of the four now runs
one SELECT instead of three or two. `PUT /shifts/{id}` already worked:
`findLockedUserById` loads the same user into the same session, and Hibernate
fills the shift's lazy user with it. The test covers it, so moving that lock
would be caught. The test is not `@Transactional`, because a test transaction
would keep the session open the same way OSIV did, and it checks that no
`OpenEntityManagerInViewInterceptor` bean exists. The same commit fixed two
stale comments: `LeaveRequestResponse`'s Javadoc still said F7 was open, and
`MessageRepository` had typos. Suite: 289 tests, all green.

**B29 · LOW · `Message.timestamp` is set when the object is built, not when it is saved** — found 2026-09-22
Where: `Message.java` initialises `timestamp = LocalDateTime.now()` in the
field and has no `@PrePersist`, unlike `NewsItem.createdAt` (fixed in B25).
Why it matters: harmless today because `sendMessage` saves right away, but the
time is taken when `new Message()` runs, and nothing stops a later save from
changing it. Two entities, two patterns for the same job.
Relates to: B25.
Fix idea: the same as B25 - stamp it in `@PrePersist` and mark the column
`updatable = false`. The column is already `NOT NULL`, so no migration.
Fixed by: `fix(backend): stamp a message's time when it is saved`, 2026-10-25.
The field initialiser is gone; `@PrePersist onCreate()` sets the time and the
column is `updatable = false`, as on `NewsItem.createdAt`. No migration (V1
already has `NOT NULL`). `MessageTimestampIntegrationTest` checks both rules
against MySQL and failed on the old code: the save stored a 1999 time set by
hand, and a later save overwrote it. The "later save" was real: `markAsRead`
saves the message again. `ConversationsIntegrationTest` used to set each
message's time by hand, one minute apart; the save now overwrites that, so the
helper no longer sets it. Its order still holds when two saves share a
microsecond, because "newest" is the highest id and the page sorts by id after
time. The comment in `MessageRepository` that pointed at B29 is updated.
Left: B71 (both entities use the server's time zone). Suite: 291 tests, all
green.

**B31 · LOW · A shift can be assigned during the employee's approved leave** — found 2026-09-23
Where: `ShiftService.createShift` / `updateShift` check only other shifts
(F30), not `leaves_requests`.
Why it matters: the supervisor can put someone on the rota on a day they were
already given off, and nothing says so. Whether that should be refused, only
warned about, or allowed (e.g. the employee agreed to come in) is a business
decision, which is why F30 left it out.
Relates to: F30.
Fix idea: decide the rule first. If "refuse", look up the employee's
`APPROVED` leave covering the shift's date and throw `ConflictException`, like
the overlap check. The reverse also exists: approving leave over days that
already have shifts.
Decided 2026-10-25:
- A shift on a day of the employee's leave is refused (409).
- Only `APPROVED` leave counts. A `PENDING` request is still only a request,
  and blocking on it would let an employee lock days just by asking.
- A shift belongs to the date it is filed under. A Mon 22:00-06:00 shift is
  refused by leave on Monday, not by leave starting on Tuesday, though it
  ends then. (The overlap check, F30, still uses real times.)
- Approving leave is always allowed, and removes that employee's shifts on
  the leave days, by the same date rule.
Steps, one change set each:
- **31a** (backend) refuse the shift. Done:
  `feat(backend): refuse a shift on a day of approved leave`.
  `ShiftService.rejectLeaveDays` runs in `createShift` and `updateShift` after
  the employee lock, before the overlap check, using
  `LeaveRequestRepository.existsCovering`. `ShiftService` uses the leave
  repository, not `LeaveRequestService`: in 31c that service needs
  `ShiftService`, and two services that each need the other cannot be built
  (a circular dependency). The 409 carries
  `"type":"urn:shift-manager:problem:employee-on-leave"` (`ProblemTypes`).
  RFC 9457 made `type` the field for telling problems apart, so no custom
  property was invented. Other 409s send no `type`, which is how Spring writes
  about:blank; `ApiExceptionHandler`'s Javadoc wrongly showed one and is
  fixed. `ShiftLeaveIntegrationTest` covers the rule against MySQL; its four
  "refused" tests failed before the check existed. The `ShiftServiceTest`
  lock-order tests and the `ShiftControllerTest` type test were each seen to
  fail on code broken on purpose. Suite: 303 tests, all green.
- **31b** (frontend) the assign dialog says "on leave" instead of "already
  has a shift". Done: `feat(frontend): say when a shift falls on approved leave`.
  `ApiService.assignShift` answers `AssignShiftResult.onLeave` for a 409 whose
  `type` is the on-leave one; any other 409 is still `overlaps`. The type is
  read by `_problemType`, which returns null for a body that is not a JSON
  object instead of throwing: otherwise a proxy's HTML 409 would have reached
  the method's `catch` and shown "save failed" for a real refusal (seen in a
  test with the `try` removed). The app keeps a copy of the type string, so
  `ShiftControllerTest` spells it out rather than using the constant.
  `flutter test`: 183 passing; `flutter analyze`: 32 issues before and after.
- **31c** (backend) approving leave removes the shifts on its days. Done:
  `feat(backend): remove an employee's shifts when their leave is approved`.
  `LeaveRequestService.updateLeaveRequest` locks the leave row, then the
  employee (the lock `ShiftService` takes), then calls
  `ShiftService.removeShiftsDuring`, one bulk `DELETE` that answers its row
  count (a derived delete would go row by row, F12). Always that lock order,
  and `ShiftService` never locks a leave row, so the two cannot deadlock.
  `PUT /leaves/{id}/status` answers `LeaveDecisionResponse`: the request's
  fields where they were, plus `removedShifts` (0 for a rejection), so a
  reader of the old body, like B70's fix, still works. Tests:
  `LeaveApprovalIntegrationTest` (which shifts go), two races in
  `ShiftConcurrencyIntegrationTest`, and the lock order in
  `LeaveRequestServiceTest`. With the employee lock removed on purpose, both
  races failed: `createShift` got as far as its INSERT, its leave check
  having read PENDING. With the removal skipped, four tests failed. Approving
  cannot be undone (B63), so neither can the removal. Suite: 311 tests, all
  green.
- **31d** (frontend) after an approval that removed shifts, the app tells the
  supervisor how many, from `removedShifts`. Done:
  `feat(frontend): say how many shifts an approved leave removed`.
  `ApiService.updateLeaveStatus` returns a Dart record,
  `({UpdateLeaveStatusResult result, int removedShifts})`: the first record
  in `lib/`, chosen over a class for two values because it compares by
  field. `_removedShifts` never throws (the answer is already stored, so a
  body it cannot read means 0, not "failed"; a test with it rethrowing got
  `failed`). The leave screen says "Αφαιρέθηκε 1 βάρδια" or "Αφαιρέθηκαν N
  βάρδιες", and nothing when none were removed. Plurals by a plain `if`;
  `Intl.plural` would need `package:intl`, a new dependency, for one message.
  `flutter test`: 188 passing; `flutter analyze`: 32 issues before and after.
Fixed by: `6399ff1` (31a), `c35e662` (31b), `0f1f49f` (31c) and
`feat(frontend): say how many shifts an approved leave removed` (31d),
2026-10-25.

**B32 · LOW · The assign-shift Save button can be pressed again while saving** — found 2026-09-23
Where: `shifts_screen.dart` `_showAssignShiftDialog`; the button stays enabled
during `await _apiService.assignShift(...)`.
Why it matters: a double tap sends two POSTs. Since F30 the second one usually
gets a 409 and the supervisor may see "overlaps" for a shift that was in fact
saved by the first tap; if both arrive at the same instant, both are saved
(B30). A classic beginner pitfall in any form that submits over the network.
Seen again in B19 (2026-10-17): the leave dialog in `leave_requests_screen.dart`
`_showAddLeaveDialog` does the same with `submitLeaveRequest`, and a double tap
files the same leave twice - leave has no overlap check to refuse the second.
Relates to: B30, F30, B19.
Fix idea: a `saving` flag in the dialog state; `onPressed: null` and a small
spinner while it is true.
Fixed by: `fix(frontend): stop a double tap from sending a form twice`,
2026-10-30.
Decided: the fix idea as written, in both dialogs. A `bool saving` sits next
to `saveError`, outside the `StatefulBuilder`'s builder (inside it, every
rebuild would reset it). It is set before the `await` (after it, the second
tap is already through) and back to `false` in the same `setDialogState` as
the error, so a refused save can be fixed and sent again; a saved one closes
the dialog, so there is nothing to reset. In the leave dialog it is set after
`if (me == null) return;`, which would otherwise leave Submit off for good.
Cancel stays on while saving: no request has a timeout (B72), so a hung one
would otherwise trap the user in the dialog; F25's `dialogContext.mounted`
checks already cover a reply that lands after it closed. The other fields
stay on too: their values were read before the `await`. The two spinners are
written out in each screen, not shared from `lib/widgets`, for two uses.
Tests: three per dialog in `shifts_screen_test.dart` and
`leave_requests_screen_test.dart` (a held reply via a `Completer`): a double
tap sends one POST, the button is off and spins, and a refused save turns it
back on. Against the old code the first two failed in both files (two POSTs,
no spinner); the third passed, as it should - it guards against a flag that
is never reset. `flutter test`: 194 passing; `flutter analyze`: 32 issues
before and after.

**B33 · LOW · Deleting a shift fails without a word** — found 2026-09-23
Where: `shifts_screen.dart` `_confirmDelete`: `if (success) { ... }` with no
`else`; `ApiService.deleteShift` returns `bool`.
Why it matters: the same silent-failure pattern B24 had for assigning - the
shift simply stays on the calendar and nobody says why.
Relates to: B24, B19.
Fix idea: the same shape as `assignShift` since B24: show a message on
failure.
Fixed by: `fix(frontend): say when deleting a shift failed`, 2026-10-30.
Decided: an enum result, `DeleteShiftResult { deleted, notFound, failed }`,
not the fix idea's `bool` plus an `else`, for B42's reason: a 404 (already
deleted, e.g. by another supervisor) needs a reload, a failure a retry, and a
`bool` cannot tell them apart - a 404 would have said "try again" for a
shift that is gone, and kept showing it. Every outcome now shows a snackbar:
204 "Η βάρδια διαγράφηκε" and a reload, as before; 404 "Η βάρδια είχε ήδη
διαγραφεί." and a reload; anything else "Η διαγραφή απέτυχε. Δοκιμάστε
ξανά." and the calendar as it was. Throwing, as `deleteUser` and
`deleteNews` do, was not used: their callers show the raw exception (B41).
In the same commit, `Navigator.of(dialogContext, rootNavigator: true).pop()`
became `Navigator.pop(dialogContext)` like every other dialog; `showDialog`
already uses the root navigator, so nothing changes but the reading.
Tests: a `deleting a shift` group in `shifts_screen_test.dart`, one per
outcome, checking the message and whether the month was loaded again.
Against the old code the 404 and 500 tests failed (no message) and the 204
one passed. Test pitfall met on the way: `http.Response(String)` encodes
its body as Latin-1 unless a charset is given, so a Greek position in the
fake reply made the fake itself throw; the test uses ASCII. `flutter test`:
197 passing; `flutter analyze`: 32 issues before and after.

**B35 · LOW · The assign dialog's text controllers are never disposed** — found 2026-09-23
Where: `shifts_screen.dart` `_showAssignShiftDialog` creates a
`TextEditingController` as a local variable for every dialog it opens (three
until B24's fix turned the two time fields into pickers; the position one is
left). Seen
again in F25 step 25b (2026-09-29): the news post (`_showAddNewsDialog`), leave
(`_showAddLeaveDialog`) and profile (`_showEditDialog`) dialogs do the same.
Why it matters: a controller holds listeners until `dispose()` is called;
each opened dialog leaks three. Small here, but the habit leaks real
resources elsewhere (animation controllers, streams). The local names also
start with `_`, which the analyzer flags - `_` means "private to the
library", and a local variable is already private.
Fix idea: move the dialog into its own `StatefulWidget` that creates the
controllers in `initState` and disposes them in `dispose`.
Model (2026-10-14): the change-password dialog (B8),
`widgets/change_password_dialog.dart`, was built this way from the start -
its own `State` with `dispose()`, `mounted` and `context`, popping with
`true` for the screen to show the message. The four dialogs above are
unchanged.
Note (2026-10-21): the assign dialog's `startTime` / `endTime` (`TimeOfDay`,
B24) live next to `selectedEmployee`, outside the `StatefulBuilder`; they move
into that `State` together.
Progress (2026-10-30), one dialog per change set: profile → news → leave →
assign.
- **Profile done:** `widgets/edit_profile_dialog.dart`. Unlike the
  change-password dialog it does not pop with its result: a saved user goes
  to an `onSaved` callback, called before the dialog checks its own
  `mounted`, so a save that finishes after a tap outside still reaches the
  session (F25). Pinned by three new tests in `profile_screen_test.dart`,
  written first and passing against the old code. `flutter test`: 200
  passing; `flutter analyze`: 32 issues before, 29 after.
- **Profile, follow-up:** that first step only showed a failed save's
  message while the dialog was open; the old code showed it on the screen,
  so a tap outside followed by a failure went unreported. An `onFailed`
  callback gives it back to the screen, as `onSaved` does for success. The
  test "a save that fails after the dialog was closed still says so" failed
  before this and passes after. The other dialogs report both outcomes this
  way. `flutter test`: 201 passing; `flutter analyze`: 29.
- **News done:** `widgets/add_news_dialog.dart`, with `onPosted` and
  `onFailed`. `selectedType` / `selectedDeadline` became fields of the
  `State` and `setDialogState` became `setState`. The author is now read when
  the dialog opens, not when Post is tapped; an expired login closes the
  dialog with every screen, so no other moment is possible. Three new tests in
  `news_screen_test.dart`, passing before and after. `flutter test`: 204
  passing; `flutter analyze`: 29 issues before, 26 after.
- **Leave done:** `widgets/add_leave_dialog.dart`, with `onFiled` only: a
  refusal is shown inside the dialog, as before, so it needs no callback.
  `selectedRange`, `saveError` and `saving` became fields of the `State`, and
  `_submitErrorText` moved with the dialog, the only thing that used it. The
  employee is read when the dialog opens, as on news. Two new tests in
  `leave_requests_screen_test.dart` pin a request answered after a tap
  outside: filed still reloads the list, refused breaks nothing. Both passed
  before and after. `flutter test`: 206 passing; `flutter analyze`: 26
  issues before, 25 after.
- **Assign done:** `widgets/assign_shift_dialog.dart`, with `onSaved` only:
  like leave, a refusal is shown inside the dialog. `selectedEmployee`,
  `startTime` / `endTime`, `saveError` and `saving` became fields of the
  `State`; `_pickTime`, `_hhmm` and `_assignErrorText` moved with it, the
  only thing that used them. The staff list is still loaded by the screen,
  so B34's message comes before any dialog opens. Three new tests in
  `shifts_screen_test.dart` (a shift answered after a tap outside: saved
  still reloads the calendar, refused breaks nothing; the typed position is
  sent), passing before and after. `flutter test`: 209 passing;
  `flutter analyze`: 25 issues before, 24 after, with no
  `no_leading_underscores_for_local_identifiers` left.
Fixed by: `24985dc`, `8145e0e`, `cb1ead8`, `feab2be` and
`refactor(frontend): give the assign-shift dialog its own State`,
2026-10-30. Left open from the work: B73, B74, B75.

**B73 · LOW · The profile and news dialogs can be submitted again while sending** — found 2026-10-30
Where: `widgets/edit_profile_dialog.dart` `_save` and
`widgets/add_news_dialog.dart` `_post`. B32 added a `saving` flag to the
assign and leave dialogs and `ChangePasswordDialog` had one from the start
(B43); these two have none.
Why it matters: on the profile a double tap sends two `PUT /users/{id}` with
the same values, so nothing is corrupted, but the success message shows
twice. On the news dialog it is worse: two `POST /news`, so the same
announcement is published twice and every employee sees it twice. On a slow
network neither button gives any sign the tap was taken.
Relates to: B32, B43, B35 (found while moving these dialogs into their own
State).
Fix idea: a `_saving` field in each `State`, set before the await and cleared
on failure, with the button's `onPressed` null while it is true - as
`ChangePasswordDialog` does. One dialog per change set; news first, since it
is the one that duplicates data.
Progress (2026-10-30):
- **News done:** `_saving` in `_AddNewsDialogState`, set before the await
  and cleared after `onFailed` when the dialog is still open; Post shows a
  small spinner while it is true, as the leave and assign dialogs do (B32),
  rather than only turning grey as `ChangePasswordDialog` does - a grey
  button is easy to miss on a slow network. A "while it is being sent" group
  in `news_screen_test.dart`: "a double tap posts once" and "Post is off and
  shows a spinner" failed before and pass after; "a failed post turns Post
  back on" passed before too, and guards against the flag staying on.
  `flutter test`: 212 passing; `flutter analyze`: 24 before and after.
- **Profile done:** the same `_saving` and spinner in
  `_EditProfileDialogState`, cleared after `onFailed` when the dialog is
  still open. A "while it is being saved" group in `profile_screen_test.dart`:
  "a double tap saves once" and "Save is off and shows a spinner" failed
  before and pass after; "a failed save turns Save back on" passed before
  too. `flutter test`: 215 passing; `flutter analyze`: 24 before and after.
Fixed by: `b6dc2f8` and
`fix(frontend): stop a double tap from saving a profile twice`, 2026-10-30.
Every dialog that sends something now turns its button off while it waits.

**B74 · LOW · A news post keeps the target or deadline of a type it no longer has** — found 2026-10-30
Where: `widgets/add_news_dialog.dart`. Switching the type only hides the
target field (GOAL) or the deadline row (TASK); `_targetController` and
`_selectedDeadline` keep their values, and `_post` sends both whatever the
type. `CreateNewsRequest` accepts any combination.
Why it matters: choose GOAL, type 50, switch to TASK and post - the server
stores a task with `targetValue` 50. The app shows the target only on goals,
so it stays hidden, but it is wrong data, and any other client or a later
screen would show it.
Relates to: B35 (found while moving the dialog).
Fix idea: send `targetValue` only for GOAL and `deadline` only for TASK in
`_post` (keeping what was typed, in case the user switches back). The server
should refuse the mismatch too, with a 400 and a test - a separate,
backend change.
Plan (2026-10-31), three change sets, the app first so the server's new rule
never refuses what today's app sends: **74a** the dialog, **74b**
`CreateNewsRequest` (a class-level `@ValidNewsFields`, like
`@ValidShiftTimes`), **74c** `PUT /news/{id}` (`UpdateNewsRequest` has no
type, so the service checks the stored one; the app does not call it).
Decided the same day: a GOAL does not have to have a target, nor a TASK a
deadline - B74 only forbids the wrong pairing.
- **74a done:** `_post` sends `deadline` only for TASK and `targetValue`
  only for GOAL; the controller and `_selectedDeadline` keep their values.
  A "switching the type" group in `news_screen_test.dart`: a goal switched
  to a task, and a task switched to a goal, failed before (the 50 and the
  date were sent) and pass after; "switching back to goal keeps the typed
  target" passed before too, and guards against clearing the field instead.
  `flutter test`: 218 passing; `flutter analyze`: 24 before and after.
- **74b done:** `validation/ValidNewsFields` + `ValidNewsFieldsValidator` on
  `CreateNewsRequest`. Unlike `ValidShiftTimesValidator` it can report two
  violations, one per field that does not belong, each with its own message
  ("Only a task can have a deadline", "Only a goal can have a target value"),
  so an announcement with both is told about both at once. Four
  `@WebMvcTest` tests in `NewsItemControllerTest`: a task with a target, a
  goal with a deadline, and an announcement with both failed before (the
  request reached the service) and pass after; a goal with its target and a
  task with its deadline passed before too, and guard against a rule that is
  too strict. `mvnw test`: 315 passing, four of them new.
- 74c in two change sets: the rule moves to one place first (74c1), then
  `updateNewsItem` uses it through a new `FieldValidationException`, a 400
  with the same `errors` body as `@Valid` (74c2). Not
  `ResponseStatusException`: no `errors` map, and an HTTP status inside the
  service. Not a check in the controller: business logic belongs in services.
- **74c1 done:** `validation/NewsFieldRules.mismatches(type, deadline,
  targetValue)` returns field to message for each extra that does not fit,
  in field order. `ValidNewsFieldsValidator` turns each entry into a
  violation instead of holding the rule itself. A refactor: the four 74b
  tests pass unchanged. `NewsFieldRulesTest`, plain JUnit, six tests. `mvnw
  test`: 321 passing.
- **74c2 done:** `exception/FieldValidationException` (field to message)
  and `ApiExceptionHandler.handleFieldValidation`, a 400 with
  "Validation failed" and the `errors` map, as for `@Valid`. 400 and not
  `ConflictException`'s 409: a news item's type never changes, so the edit
  is wrong for that item at any time. `updateNewsItem` checks
  `NewsFieldRules` against the stored type right after `findById`, before
  any setter. Tests: two refusals in `NewsItemServiceTest` (nothing saved,
  the stored item untouched) and `anEditTheServiceRefusesIsABadRequestNamingTheField`
  in `NewsItemControllerTest` failed before (no exception; a 500) and pass
  after; `editingATasksDeadlineIsSaved` passed before too. `mvnw test`: 325
  passing.
Fixed by: `492fb82`, `2d2d09e`, `c47c2e9` and
`fix(backend): refuse an edit that gives a news item the wrong extra`,
2026-10-31.

**B75 · LOW · A leave request or shift refused after its dialog closed is never reported** — found 2026-10-30
Where: `widgets/add_leave_dialog.dart` `_submit` and
`widgets/assign_shift_dialog.dart` `_save` (`else if (mounted)`). Both show a refusal
only inside the dialog. A tap outside or the back button closes it while the
request is on its way; the refusal then goes nowhere.
Why it matters: the user closed the dialog after tapping Submit, so they
likely think it went through. For leave that is B19's risk again - an
employee may not show up for work believing their leave is pending - only
rarer, since it takes a closed dialog and a refusal. The test "a request
refused after its dialog was closed breaks nothing" pins today's silence.
Relates to: B19, B35 (found while moving the leave dialog), F25.
Fix idea: an `onFailed` callback the screen turns into a snackbar when the
dialog is gone, as the profile and news dialogs do; or keep the dialog from
closing while it sends (`barrierDismissible: false` plus a `PopScope`), at
the cost of the Cancel B72 relies on. That test then changes on purpose.
Plan (2026-11-01): the `onFailed` callback, one dialog per change set, leave
first. It carries the text the dialog already writes (`_submitErrorText`,
`_assignErrorText`), so the wording stays in one place, and it is called
only when the dialog is gone: an open dialog shows the refusal inline and
stays open for a fix, and a snackbar behind it would say the same thing
twice. News and profile call `onFailed` every time because they have no
inline error. Not the `PopScope` idea: with no timeout yet (B72), Cancel is
the only way out of a request that never gets an answer.
- **Leave done:** `AddLeaveDialog.onFailed`, called in `_submit` when the
  refusal comes after `mounted` is false; `leave_requests_screen.dart`
  shows "Η αίτηση αδείας δεν υποβλήθηκε. " plus the dialog's text, because
  the dialog that gave the text context is gone. The test "a request refused
  after its dialog was closed breaks nothing" became "...still says so" and
  checks the snackbar text for a 400. It failed before and passes after.
  "A refused request keeps the dialog open and says why" now also checks
  that no snackbar is shown. `flutter test`: 218 passing; `flutter analyze`:
  24 before and after.
- **Assign done:** the same in `AssignShiftDialog._save` and
  `shifts_screen.dart`, with "Η βάρδια δεν αποθηκεύτηκε. " in front of the
  dialog's text. The test "a shift refused after its dialog was closed breaks
  nothing" became "...still says so" and checks the snackbar text for an
  overlap 409. It failed before and passes after. "An overlapping shift
  keeps the dialog open and says why" now also checks that no snackbar is
  shown. `flutter test`: 218 passing; `flutter analyze`: 24 before and
  after.
Fixed by: `ed89f03` and
`fix(frontend): report a shift refused after its dialog closed`,
2026-11-01. Found while doing it: B76.

**B36 · LOW · `assignShift` formats the date by hand next to `_isoDate`** — found 2026-09-23
Where: `api_service.dart` `assignShift` sends
`shift.date.toIso8601String().split('T')[0]`; `_isoDate()` in the same class
exists for exactly this.
Why it matters: both give `YYYY-MM-DD` today, but two ways of writing the same
format drift apart when one is changed.
Fix idea: use `_isoDate(shift.date)`.
Done: `assignShift` sends `_isoDate(shift.date)`, and `_isoDate`'s comment
names it as the one place a day's format is written. A refactor: the new
test "assigning a shift sends its day as YYYY-MM-DD" (2026-03-05, so both
zero pads show) passed before and after; with the pads removed on purpose
it failed (`2026-3-5`). `flutter test`: 219 passing; `flutter analyze`: 24
before and after. Found while doing it: B77.
Fixed by: `1ffbbcd`, 2026-11-01.

**B77 · LOW · A leave request sends its days as full timestamps** — found 2026-11-01
Where: `api_service.dart` `submitLeaveRequest` sends `startDate` and
`endDate` with `toIso8601String()`, e.g. `"2026-10-01T00:00:00.000"`. The
backend's `CreateLeaveRequest` fields are `LocalDate`s - a day, no time.
Why it matters: it works today only because Jackson's `LocalDate` reader
drops a time part after the `T`; the contract says a day and the app sends
something else. It is also B36's problem again: `_isoDate` is the one place
the `YYYY-MM-DD` format should be written, and this bypasses it.
Relates to: B36 (found while fixing it).
Fix idea: `_isoDate(leave.startDate)` and `_isoDate(leave.endDate)`. Unlike
B36 this changes what goes over the network, so a test pinning
`"startDate": "2026-10-01"` fails before and passes after. Not the news
`deadline`: that one is a `LocalDateTime`, so the full timestamp is right.
Done: `submitLeaveRequest` sends `_isoDate(leave.startDate)` and
`_isoDate(leave.endDate)`, and `_isoDate`'s comment lists the leave days.
Checked in Jackson 3.0.2's `LocalDateDeserializer`: a string with a `T` at
index 10 is parsed as a date-time only when the property is lenient (the
default); in strict mode it is refused. So one leniency switch would have
turned every leave request into a 400. The backend tests in
`LeaveRequestControllerTest` all send `"2026-10-01"`, which is why none of
them noticed. The new test "filing leave sends its days as YYYY-MM-DD"
failed before (`2026-03-05T00:00:00.000`) and passes after. `flutter test`:
220 passing; `flutter analyze`: 24 before and after. No backend change.
Fixed by: `fix(frontend): send a leave request's days as YYYY-MM-DD (B77)`,
2026-11-01.

**B38 · LOW · The two logout buttons return to login in two different ways** — found 2026-09-24
Where: `home_screen.dart` goes to the named route
`pushNamedAndRemoveUntil('/login', ...)`; `profile_screen.dart` builds the page
itself, `pushAndRemoveUntil(MaterialPageRoute(builder: (_) => LoginScreen()), ...)`.
Why it matters: both work today, but a change to how the login screen is
opened (e.g. passing it an argument) has to be made twice, and the profile
screen imports `LoginScreen` only for this.
Fix idea: use the named route in both. Better, one `logOut` helper that clears
the session and navigates, used by both buttons and by `handleRejectedToken`.
Done: there were three copies, not two - `session_expiry.dart` had the
dashboard's line too. `utils/navigation.dart` now has
`extension ReturnToLogin on NavigatorState` with `returnToLogin()`, the
`'/login'` route plus removing every other screen. Both buttons call
`Navigator.of(context).returnToLogin()`, `handleRejectedToken` calls
`navigatorKey.currentState?.returnToLogin()`, and the profile screen no
longer imports `LoginScreen`. Navigation only, not the fix idea's helper
that also logs out: the buttons call `logOut()`, an expired token calls
`logOutIfCurrent(token)`, which may decide not to (the late-401 race), and
shows a snackbar; one helper for both would need flags. An extension and not
a plain function, so session expiry keeps its `?.`. Named routes are no
longer Flutter's advice for most apps (deep links, the web's forward
button); this app uses neither, and `'/login'` already exists so the network
layer need not import a screen. The new test "logging out from the profile
clears the session and all screens" failed before only on its last check,
the route's name (`null`: a hand-built `MaterialPageRoute`), and passes
after; the dashboard logout and session expiry tests pass unchanged.
`flutter test`: 221 passing; `flutter analyze`: 24 before and after.
Fixed by: `refactor(frontend): return to login one way from every logout (B38)`,
2026-11-01.

**B39 · LOW · The Android build pins Kotlin 1.8.22, which Flutter will soon stop supporting** — found 2026-09-24
Where: `frontend/android/settings.gradle.kts` -
`id("org.jetbrains.kotlin.android") version "1.8.22"`. Every Android build
prints "Flutter support for your project's Kotlin version (1.8.22) will soon be
dropped. Please upgrade your Kotlin version to a version of at least 2.1.0".
Why it matters: nothing breaks today, but a future Flutter upgrade will refuse
to build the Android app until this is raised - at the worst moment, mixed in
with whatever else that upgrade changes.
Fix idea: raise the plugin version to a current 2.x in its own commit and check
`flutter build apk` still passes. Only build config, no new dependency.
Done: raised to 2.2.20. Flutter 3.38.7's `DependencyVersionChecker.kt` warns
below 2.1.0 and refuses to build below 1.8.10, so 1.8.22 was close to the hard
limit. 2.2.20 and not the minimum 2.1.0: it is what this SDK puts in new
projects (`templateKotlinGradlePluginVersion` in `gradle_utils.dart`), so it
is the combination Flutter tests, and the warning floor rises over time.
Kotlin 2.2.20 supports Gradle 7.6.3-8.14 and AGP 7.3.1-8.11.1, so our Gradle
8.10.2 and AGP 8.7.0 stay as they are; raising them too would be three tool
changes in one commit. Kotlin 2.x compiles with the new K2 compiler; our only
Kotlin file is `MainActivity.kt`. `flutter build apk --debug` passed before
(with the warning) and after (without it). Done together with B78, building
after each change so a failure would point at one of them. `flutter test`:
221 passing; `flutter analyze`: 24 before and after.
Fixed by: `build(android): raise Kotlin to 2.2.20 and Java to 17 (B39, B78)`,
2026-11-03.

**B78 · LOW · The Android app compiles for Java 11 while Flutter's template uses 17** — found 2026-11-03
Where: `frontend/android/app/build.gradle.kts` - `compileOptions` sets
`sourceCompatibility`/`targetCompatibility` to `JavaVersion.VERSION_11` and
`kotlinOptions` sets `jvmTarget` to 11. Flutter 3.38.7's app template sets all
three to 17. Noticed while fixing B39.
Why it matters: nothing breaks today. But the JDK that runs Gradle must
already be 17 or newer (Flutter's checker and AGP 8 both require it), so the
11 is a leftover from the template the project was created with, not a real
constraint. The further `android/` drifts from the current template, the
harder each Flutter upgrade is to compare against it.
Fix idea: set all three to 17 in the same change. They must match: if the
Java and Kotlin compilers target different JVM versions, Gradle stops with
"Inconsistent JVM-target compatibility".
Done: all three set to `JavaVersion.VERSION_17`. Only `MainActivity.kt` and
the generated `GeneratedPluginRegistrant.java` are compiled with it. The Dart
code is not affected. `flutter build apk --debug` passed after the change.
Fixed by: `build(android): raise Kotlin to 2.2.20 and Java to 17 (B39, B78)`,
2026-11-03.

**B40 · LOW · `LeaveRequestResponse`'s comment still describes F7 as open** — found 2026-09-25
Where: the Javadoc on `LeaveRequestResponse.java` says the response "still
carries every employee's leave to every caller - that is F7, and it needs the
authenticated principal from F1 to fix properly".
Why it matters: F7 was closed on 2026-09-16 (F1 step 7d): employees only get
their own requests, and the full list is supervisor-only. A comment that states
old behaviour as current misleads the next reader into "fixing" something that
is already fixed, or into trusting the wrong picture of who sees leave reasons.
Fix idea: keep the first sentence (leave reasons are health and family
information) and replace the F7 part with where the rule is now enforced.
Done in two parts. The stale F7 text was already replaced on 2026-10-25 in
`aa86682` (`fix(backend): turn off open session in view`, B28), which touched
the file for another reason and did not close this entry. That rewrite said
"the endpoints decide", but not which ones. Checked against the code: the two
list endpoints for everyone's requests and the status change are
`hasRole('SUPERVISOR')`, `/users/{userId}/leaves` is your own or a
supervisor's, and `createLeave` has no `@PreAuthorize` but always files for
the caller. The comment now names `LeaveRequestController` and both
mechanisms, so the next reader knows where to look and that the record itself
filters nothing. Comment only; `mvnw compile` passes, no tests needed.
Fixed by: `docs(backend): say where the leave privacy rule is enforced (B40)`,
2026-11-03.

**B41 · LOW · Three screens show raw Dart exceptions to the user** — found 2026-09-25
Where: `employee_list_screen.dart`, `leave_requests_screen.dart` and
`news_screen.dart` show `Text("Σφάλμα: ${snapshot.error}")` when loading fails.
Snackbars do the same with `Text("Σφάλμα: $e")` (seen in F25 step 25b): news
post and delete, and employee delete. (Leave approve/reject was on this list
too; B42 replaced its exception with fixed Greek texts on 2026-10-18.) Since B35
(2026-10-30) the news post's snackbar is in the `onFailed` that
`_showAddNewsDialog` hands to `AddNewsDialog`; `postNews` wraps its own
exception again, so the text reads `Exception: Σφάλμα: Exception: Αποτυχία
δημιουργίας: 400`.
Why it matters: the user sees the exception's text, e.g. `Exception: Σφάλμα
σύνδεσης: ` followed by the underlying Dart error in English: developer
detail, and no hint of what to do. F29 removed the most likely cause on the
news screen (a null author), but any network failure still shows this.
Relates to: F29 (the audit's example), F26 (the same failures are also
`print`ed).
Fix idea: show a short Greek message and a "retry" button, and keep the
technical detail for the debug log.
Done in three steps on 2026-11-03, one concept each: 41a the three
failed-load screens, 41b the snackbars (UI), 41c the service that wrapped
every error in another (service layer, its own commit by rule 2).
**41a done** (`fix(frontend): offer a retry when a list fails to load (B41)`):
the three screens show `LoadErrorView` (`widgets/load_error_view.dart`):
"Δεν ήταν δυνατή η φόρτωση." and "Δοκιμάστε ξανά", the same words as
`PagedListFooter` when a later page fails. The error itself goes to
`developer.log` where it is caught, as F26 did: in `PagedList.reload`, and in
the employee list's new `_loadEmployees` (logs, then `rethrow`s to the
`FutureBuilder`; not in `builder`, which would log on every rebuild). Its
retry is a new future, which puts the `FutureBuilder` back to its spinner.
`PagedList.reload` now goes back to `loading` when it starts after an error:
it kept what was on screen until the page came, and after a failure that is
the error, so a retry on a slow network looked like it did nothing. Not
chosen: the error text small under the message (still developer detail), a
spinner inside `LoadErrorView` (it would need state `PagedList` already has).
Tests: "a list/tab that fails to load says so in Greek and can be tried
again" in the three screen tests, "a reload after a failure is loading again
until the page arrives" in `paged_list_test.dart`; all four fail on the old
code, and the leave test's spinner check fails with only `PagedList` old.
`flutter test`: 225 passing.
**41b done** (`fix(frontend): say in Greek that a post or delete failed (B41)`):
news post "Η ανάρτηση δεν δημοσιεύτηκε. Δοκιμάστε ξανά.", news and employee
delete "Η διαγραφή απέτυχε. Δοκιμάστε ξανά." (the shifts screen's words,
B33). Each `catch` logs the error with `developer.log` before its `mounted`
check. `AddNewsDialog.onFailed` is a `VoidCallback` now, as in
`EditProfileDialog`: the dialog logs, and the screen gets only "it failed",
so it cannot show the error by accident. Tests: "a failed delete says so in
Greek and keeps the post" (news), "a failed delete says so in Greek and stays
on the details screen" (employee list); "a post that fails after its dialog
was closed still says so" now expects the exact sentence and no "Exception"
instead of any text containing "Σφάλμα" - stricter, the word is gone. All
three fail on the old code.
**41c done** (`refactor(frontend): let service errors through unwrapped (B41)`):
`getAllEmployees`, `deleteUser`, `getNews`, `postNews` and `deleteNews` no
longer `catch (e) { throw Exception("...: $e"); }`. That turned every error
into text: the caller could not tell a lost network from a refusal, the stack
trace started at the catch, and each layer added an "Exception: ". Their own
"refused" exceptions stay; `getNews`'s now names the status, as the other
four did. Every caller catches everything (`catch (e)`, `FutureBuilder`,
`PagedList`), checked before the change, so nothing new escapes. Not chosen:
a typed exception (`ApiException(statusCode)`): no caller needs the status
yet, and those that do use an enum result (B80). Tests: "a failure reaches
the caller as it happened" in `api_service_test.dart`, two per method (no
network throws the `ClientException` itself; a 500 has one "Exception: ");
all ten fail on the old code. `flutter test`: 237 passing.
Left as their own entries: B79, B80, B81.
Fixed by: `fix(frontend): offer a retry when a list fails to load (B41)`
(`c11faae`), `fix(frontend): say in Greek that a post or delete failed (B41)`,
`refactor(frontend): let service errors through unwrapped (B41)`, 2026-11-03.

**B43 · LOW · A delete can be started twice** — found 2026-09-29
Where: `employee_details_screen.dart`, `news_screen.dart` and
`shifts_screen.dart` close their confirmation dialog before the delete request
(F25), and nothing is disabled or shown while it runs.
Why it matters: on a slow network the supervisor can press delete and confirm
again. The second request finds nothing and fails, so an error snackbar appears
although the delete worked.
Relates to: F25 (why the dialog closes first).
Fix idea: a "deleting" flag in the screen's state that disables the button and
shows a small progress indicator until the reply arrives.
Model (2026-10-14): the change-password dialog (B8) disables its save
button with a `_saving` flag while the request runs, and a widget test taps
it twice to check only one request goes out.
Fixed by: `fix(frontend): stop a delete from being started twice (B43)`,
2026-11-03. One commit for the three screens, at the owner's request (rule 2
would have split it). The news and shifts screens keep `int? _deletingId`:
null when no delete is on its way, else the row being deleted. While it is
set every delete button is off (`onPressed: null`), so one delete at a time,
and that row's button shows the dialogs' 16 px spinner. It is set before the
`await`, so the next frame already shows it. News clears it in a `finally`
(after success and failure); shifts clears it after the `await`, because
`deleteShift` never throws (B33). The employee details screen became a
`ConsumerStatefulWidget` to hold a `bool _deleting`; it stays true after a
successful delete, since the screen is then on its way out.
Not chosen: a `Set<int>` of rows being deleted (two deletes at once is rare,
and more state to keep right); a provider (only this screen cares, so it is
ephemeral state).
Checked and dropped: a guard at the top of the confirm handler against a
double tap on the dialog's button. Flutter already stops that: on a route
change the Navigator absorbs every further pointer for the rest of the frame
(`NavigatorState._cancelActivePointers`), and from the next frame a closing
route ignores taps (`_ModalScopeState._shouldIgnoreFocusRequest`). A test
that tapped confirm twice passed without the guard, so it proved nothing.
Tests, three per screen (news, shifts, employee list): the buttons are off
and the row spins while the reply is held (a `Completer`); the question
cannot be opened again until the reply arrives; a failed delete turns the
buttons back on. The first two fail on the old code (6 of 9); the third
passes there, since nothing was ever turned off, and guards the reset.
`flutter test`: 246 passing. `flutter analyze`: 24 issues before and after.

**B47 · LOW · Deleting a user also deletes the messages they sent to others** — found 2026-10-04
Where: V5's `ON DELETE CASCADE` on `messages.sender_id` and `receiver_id`.
Why it seemed to matter: when an employee leaves, every message they ever
sent disappears from their colleagues' inboxes and chats too, and so do the
messages colleagues sent them. This is what the hand-written `deleteUser` did
before F12 as well; F12 only moved the rule into the schema. Whether it is
wrong was a product decision: a conversation's history may matter to the
person still here.
Relates to: F12, B7 (news posts are kept with no author instead).
Closed with no code change: `docs: close B47 — messages are deleted with
their user on purpose`. Decided 2026-11-03: messages keep being deleted with
either user, on purpose, for GDPR. A message is personal data of the person
who wrote it, and "a colleague might want to read it again" is a weak reason
to keep it once they have left: data minimisation and storage limitation
(Art. 5(1)(c), (e)), and the right to erasure (Art. 17). The messages
colleagues sent them go too: half a conversation is not much use.
`Message.java` and `UserDeletionIntegrationTest` (which already checks the
messages are deleted) now point here, so nobody "fixes" it later. V5's
comment gives only the technical reason (the columns are `NOT NULL`) and is
left as it is: Flyway checks every applied migration's checksum at startup,
so editing an applied file stops the app on every database that ran it.
Not chosen:
- `ON DELETE SET NULL`, the fix idea first written here. It does not keep the
  history readable, which was its point. `findLatestPerConversation` groups by
  the other person's id, so every departed colleague would fall into one
  `NULL` group, shown as one row; that row could not be opened, since the chat
  endpoint needs the other person's id; a message whose two users are both
  deleted (or one sent to oneself) would belong to nobody, and MySQL forbids a
  `CHECK` on a column with an `ON DELETE` rule, so only `deleteUser` could
  clean it up. It would also have needed null checks in `MessageService`
  (`markAsRead`, `deleteMessage`) and a nullable sender and receiver in the app.
- Soft delete (a `users.deleted_at` column; the user stays, marked as gone).
  Keeps the chat working, but keeps the departed person's messages too, which
  is what this decision is against. It is a sizeable feature as well: login
  and every request must refuse a departed user, whose token the server
  never checks against the database.
Left, not part of this: the right to erasure has exceptions. Art. 17(3)(b)
allows keeping data a law requires, and labour and tax law usually require
an employer to keep shift (working-time) records for years. V5 deletes a
departed user's shifts with them, which a real company would probably have
to change. Not logged as its own entry while the project does not go to
production.

**B48 · LOW · Message lists put the caller's own id in the URL** — found 2026-10-05
Where: `MessageController` - `GET /messages/inbox/{userId}`,
`/messages/sent/{userId}`, `/messages/unread/{userId}`, and
`/messages/chat?user1Id=&user2Id=`.
Why it matters: since F1 step 7 the only id `@PreAuthorize` accepts there is
the caller's own (for the chat, one of the two), so the id in the URL says
nothing the token does not - it is one more thing a client can get wrong and
the server has to reject. It is also a third URL shape next to
`/users/{userId}/<resource>` (F16) and the token-only `POST /messages`.
Relates to: F16 (found while planning it, not one of its bullets), B18 (a
conversation-list endpoint would change these routes anyway).
Fix idea: decide between `/messages/inbox` (identity from the token only, like
`POST /messages`) and `/users/{userId}/inbox` (the F16 rule). Either is an
expand-then-contract change, since the app calls inbox, sent and chat.
Since B26 step 26c1 (2026-10-22) there is one more data point: the new
`GET /messages/conversations` takes the user from the token only, and from
26c2 the app no longer calls inbox or sent.
Decided 2026-11-03: token only, as `/messages/chat/{otherUserId}`, matching
`PUT /messages/chat/{otherUserId}/read`, `/conversations` and `POST
/messages`. The F16 rule (`/users/{userId}/...`) is for lists a supervisor
may read for someone else; messages are private even from supervisors, so
the id could only ever be the caller's own. Four steps, expand then contract:
48a remove inbox, sent and unread (no caller); 48b add the new chat route;
48c the app switches; 48d the old chat route goes.
Progress: 48a and 48b in one commit at the owner's request (rule 2 would
have split them), `feat(backend)!: drop the unused message lists and read a
chat by the other person only (B48)`, 2026-11-03.
- 48a: `GET /messages/inbox/{userId}`, `/sent/{userId}` and
  `/unread/{userId}` are gone and answer 404, with their `MessageService`
  methods and the three derived queries in `MessageRepository`. Their tests
  went with them, not to make anything pass: the controller tests for each
  route (8), the three statement counts in `QueryCountIntegrationTest`, and
  `SecurityIntegrationTest.aRealTokenOpensOnlyItsOwnInbox`, whose point (the
  token's subject is what `@PreAuthorize` compares with) the schedule test
  next to it already proves; its comment moved there. The password checks
  moved to the new chat test. V3's indexes stay: `idx_messages_receiver_timestamp`
  is the only index MySQL can use for the `receiver_id` foreign key, so it
  cannot be dropped without another, and the conversations query filters on
  `sender_id` or `receiver_id`. V3's comments still name the old lists and
  stay as they are: an applied migration is never edited (Flyway checksum).
- 48b: `GET /messages/chat/{otherUserId}` reads the caller's chat with one
  person; the caller comes from the token, so no `@PreAuthorize`. The old
  `GET /messages/chat?user1Id=&user2Id=` still answers, for the app.
  `SecurityIntegrationTest.aRealTokenReadsOnlyItsOwnChatWithSomeone`: Alice
  messages Bob, then Carol asks for her chat with Bob through the same URL
  and gets an empty page. `MessageControllerTest` checks the service gets the
  token's id and the page, a request with no token is 401, and the three old
  lists are 404. All of them fail on the code before, where the route did not
  exist (or, for the 404 test, the lists did). Backend suite: 318 passing.
Fixed by: the commit above, then 48c and 48d in one commit at the owner's
request, `feat!: read a chat by the other person only, everywhere (B48)`,
2026-11-03.
- 48c: `ApiService.getChatHistory(otherUserId, {page})` lost its
  `currentUserId` and asks for `/messages/chat/{otherUserId}`; the chat
  screen passes only the person it shows. `api_service_test` checks the path
  and that the query holds only `page` and `size`; the fake servers in
  `chat_screen_test` and `messages_list_screen_test` now answer only the new
  path, so a screen still asking the old one would get the fake's 404.
- 48d: `GET /messages/chat?user1Id=&user2Id=` is gone, with its two
  controller tests (one read, one refusal of someone else's chat: there is no
  someone else to name any more, which `aRealTokenReadsOnlyItsOwnChatWithSomeone`
  covers). `MessageController` no longer uses `@PreAuthorize` at all. Removed
  straight after 48c on the same assumption as F16 16d3: no phone runs an
  app from before it.
  `theOldChatPathIsGone` expects 405, not the 404 the plan said: `/messages/chat`
  still matches `DELETE /messages/{messageId}`, as a message whose id is
  "chat", so Spring answers that the path exists but not for GET. Seen when
  the test first ran; logged as B83.
- The note in `MessageController.getConversations` that names B48 was left:
  it is still true (no id in the URL, so no `@PreAuthorize`).
- Not changed: `MessageService.getChatHistory(user1Id, user2Id, ...)` keeps
  its neutral names. The query is the same both ways round, and renaming the
  service's parameters is a second layer for no change in behaviour.
Backend suite: 317 passing. `flutter test`: 246 passing. `flutter analyze`:
24 issues before and after.

**B49 · LOW · List filters are written three different ways** — found 2026-10-05
Where: path segments (`/news/type/{type}`, `/news/author/{authorId}`), a
`/filter` sub-path with query parameters (`/leaves/filter?status=&userId=`),
and query parameters on the collection itself (`/shifts?start=&end=`).
Why it matters: a client has to learn each resource's way of narrowing a list,
and path-segment filters cannot be combined (news by type *and* author would
need a third route). It also sets the pattern for the next filter someone adds.
Relates to: F16 (found while planning it, not one of its bullets).
Fix idea: query parameters on the collection everywhere (`/news?type=`,
`/leaves?status=&userId=`), each optional. The app calls none of the three
filter routes (checked 2026-10-05), so they can move without
expand-then-contract.
Out of date since B26: the app's news filter calls `/news/type/{type}`
(`ApiService.getNews`), so that one needs expand-then-contract. Re-checked
2026-11-03: `/news/author/{authorId}` and `/leaves/filter` still have no
caller.
Decided 2026-11-03: a filter is an optional query parameter on the
collection; written into `CLAUDE.md`'s Conventions, so the next filter
follows it. News type moves to `/news?type=`; the author and leave filters
are removed, not moved (no caller; YAGNI, as B48 did with the inbox). A
future "pending leave only" is `/leaves?status=`, and one user's by status
`/users/{userId}/leaves?status=` (the F16 rule), never `/leaves?userId=`.
Once a list has two optional filters, Spring Data JPA `Specification`s
combine them instead of one query method per combination. One commit per
step: 49a the backend accepts `?type=`, 49b the app asks for it, 49c the
three old routes go.
Progress: 49a, `feat(backend): filter the news list by an optional type
parameter (B49)`, 2026-11-03. `GET /news` takes `@RequestParam(required =
false) NewsType type` and calls `getNewsByType` when it is set, else
`getAllNews`; `/news/type/{type}` still answers, for the app. The choice
stays in the controller: it picks which service method a request means,
which is routing, like `filterLeaves`. Not chosen: one service method
`getNews(type, pageable)`, which would change the service and its query
counts in the same step (rule 2). New tests in `NewsItemControllerTest`:
`?type=ANNOUNCEMENT` calls the type filter with the page; `?type=` is every
post (Spring turns "" into a null enum - pinned so it is decided, not an
accident); `PARTY` and `goal` are 400 (enum names are case-sensitive). Run
against the controller before this step, the first and third failed (500:
the parameter was ignored, so the unstubbed `getAllNews` ran); the second
passed there too, since it pins what both do.
`CLAUDE.md` gained the rule in the same commit.
Progress: 49b, `feat(frontend): ask for one type of news with ?type= (B49)`,
2026-11-03. `ApiService.getNews(type:)` asks for `/news?type=GOAL&page=..`;
with no type, no `type` parameter at all (the server would read an empty
one as "all" too, but leaving it out is what "no filter" means). The query
is still built as a string, like the rest of `ApiService`; safe here since
a type is an enum name, but a value a user types would need encoding
(`Uri.replace(queryParameters:)`). Tests: `api_service_test` checks the path
and the query for one type, and that no type sends no `type`;
`news_screen_test`'s fake server names a list by its path plus `?type=`, so
a tab asking the old path no longer matches any list. Run against the
`api_service.dart` before this step, 6 failed (the type test and 5 tab
tests); the no-type test passed there too, since that request did not
change. `flutter test`: 247 passing; `flutter analyze`: 24 issues before and
after. From here no app code calls `/news/type/{type}`; it must not reach
phones before a backend with 49a runs.
Fixed by: 49c, `feat(backend)!: remove the path and /filter list filters
(B49)`, 2026-11-03. Removed straight after 49b on the same assumption as
F16 16d3 and B48 48d: no phone runs an app from before it.
- Gone, each answering 404 (checked by a test, not assumed - see B83):
  `GET /news/type/{type}`, `/news/author/{authorId}`, `/leaves/filter`.
  With them `NewsItemService.getNewsItemsByAuthor`,
  `LeaveRequestService.getLeavesByStatus` and `getLeavesByUserAndStatus`,
  and the repository queries `findByAuthorId`, `findByStatus`,
  `findByUserIdAndStatus`.
- Tests removed with the code they tested: the type, unknown-type and
  author tests in `NewsItemControllerTest` (the first two now live on
  `/news?type=`, from 49a); the three `/leaves/filter` tests in
  `LeaveRequestControllerTest`; the by-status and by-author statement counts
  in `QueryCountIntegrationTest`, whose note about `getLeavesByUserAndStatus`
  went too. New: `theOldNewsFilterPathsAreGone`, `theStatusFilterPathIsGone`.
- Changed, not weakened: `NewsPagingIntegrationTest` paged through the
  author's list to see only its own three posts; it now pages through the
  whole feed (`getAllNews`), which holds only those three, since every other
  test rolls back or deletes its rows. It checks the same thing (valid sort
  properties, clean pages) on the list the app uses.
  `TransactionBoundaryIntegrationTest` cleaned up with `findByAuthorId`;
  keeping that query for a test alone would be test-only code in
  production, so it deletes with plain SQL through `JdbcTemplate`, as
  `UserDeletionIntegrationTest` does. Not the plan's "remember the ids": its
  create test makes the post inside the measured call, where the id is out
  of reach.
- Backend suite: 314 passing.
Left, not worth its own entry: V3's `idx_leaves_status_start` (`status`,
`start_date`) has no query now (`existsCovering` filters by `user_id`
first, which `idx_leaves_user_start` serves). An unused index only costs
on writes and disk; dropping it is a V6 migration, best done when a
migration is needed anyway, or reused if `/leaves?status=` arrives.
`idx_news_author_created` stays: it is the index the `author_id` foreign key
uses.

**B50 · LOW · A failed login's 401 has no `WWW-Authenticate` header** — found 2026-10-05
Where: `POST /users/login` with a wrong email or password. Every other 401
comes from Spring Security's entry point, which sends the header
(`SecurityIntegrationTest.anUnauthorizedAnswerCarriesTheStandardErrorBody`
checks it); the login's comes from `ApiExceptionHandler`, which does not.
Why it matters: RFC 9110 requires the header on every 401 - it tells the
client how to authenticate. Nothing breaks today (the app only reads the
status), but it is one more way the login answer differs from the rest.
Relates to: F16 (found in step 16b, which kept the response unchanged on
purpose because it was a refactor).
Fix idea: set the header in `handleInvalidCredentials` (a `ResponseEntity`
with `WWW-Authenticate: Bearer`), or decide that a failed login is not a 401
at all - some APIs answer 400, since the request carried no credentials the
header could describe. Either is a contract change, with its own test.
Fixed by: `fix(backend): say how to authenticate on a failed login (B50)`,
2026-11-03. Decided: keep the 401 and add the header.
- `handleInvalidCredentials` returns a `ResponseEntity<ProblemDetail>` with
  `WWW-Authenticate: Bearer`, the same way `handleTooManyAttempts` sends
  `Retry-After` (B56); a bare `ProblemDetail` cannot carry a header. The body
  is unchanged, `instance` included. `Bearer` with no parameters is what
  `BearerTokenAuthenticationEntryPoint` sends for a missing token, so every
  401 in the API now names the same scheme. No `error="invalid_token"`
  (RFC 6750 §3): that describes a bad token, and a login sends none.
- Not chosen: 400, as OAuth's token endpoint answers a wrong password
  (`invalid_grant`, RFC 6749 §5.2). Defensible, but `login_screen.dart`
  reads the 401, so it would need three expand-then-contract steps for a
  status the app already relies on. Also not chosen: making
  `InvalidCredentialsException` an `ErrorResponseException` that carries
  its own headers - no other exception here works that way. The app is
  unchanged: `auth_client.dart` only logs out on a 401 to a request that
  sent a token, and a login sends none.
- Test: `UserControllerTest.theFailedLoginBody()` also checks the header, so
  both failed-login tests pin it. Run against the handler before this fix,
  those two failed (`expected:<Bearer> but was:<null>`) and the other 43
  passed.
- `SecurityIntegrationTest`'s note that `ApiExceptionHandler` never sees a
  401 was out of date since F16 step 16b - which is how B50 came about. It
  now names the failed login as the one 401 that handler answers.
- Backend suite: 314 passing (no new tests; an existing helper checks more).

**B51 · LOW · `flutter analyze` reports 35 issues that nobody tracks as a whole** — found 2026-10-06
Where: counted during F16 step 16d2, the same 35 before and after it. Ten
`no_leading_underscores_for_local_identifiers` are B35's dialog variables and
the one `unused_element` was `_buildStatColumn`, deleted with F20 on
2026-10-07, leaving 34. B35 (done 2026-10-30) removed the ten, leaving 24. Not tracked anywhere else: every screen's constructor has no `key` parameter
(`use_key_in_widget_constructors`, 10) and two could be `const`; nine
`createState` methods return a private `_...State` type in a public API
(`library_private_types_in_public_api`); `child` is not the last argument
twice (`leave_requests_screen.dart:96`, `news_screen.dart:70`); and
`leave_requests_screen.dart:122` calls `withOpacity`, deprecated in favour of
`withValues`.
Why it matters: each is small, but 35 standing warnings teach everyone to
ignore the analyzer, so a real new one (like F25's
`use_build_context_synchronously`) is easy to miss among them. The deprecated
call stops compiling when Flutter removes it.
Fix idea: one screen at a time, or one rule at a time; most are mechanical
(`super.key`, `const`, `State<X>` as the return type). Aim for a clean
`flutter analyze` so a new issue stands out.
Fixed by: four commits, one lint rule each, 2026-11-06. `flutter analyze`
now says "No issues found!" (24 before; the line numbers above had drifted -
the two FABs were at `leave_requests_screen.dart:121` and
`news_screen.dart:101`, `withOpacity` at `:147`).
- **51a** `3415b2f` `refactor(frontend): replace deprecated withOpacity with
  withValues (B51)` - `.withOpacity(0.2)` → `.withValues(alpha: 0.2)`. Since
  Flutter 3.27 colour channels are doubles (wide gamut); `withOpacity` rounds
  alpha to 8 bits. Not chosen: `withAlpha(51)`, the same rounding behind a
  magic number.
- **51b** `f65519d` `style(frontend): put child last in the two add buttons
  (B51)` - `sort_child_properties_last`, argument order only.
- **51c** `a07eb40` `refactor(frontend): let every screen take a key (B51)` -
  `super.key` on ten screens (`HomeScreen` and `NewsScreen` got a constructor
  for it), and `ChatScreen` and `EmployeeDetailsScreen` became `const`. Super
  parameters, like `ShiftsScreen` and every dialog already had; not the old
  `{Key? key}) : super(key: key)`.
- **51d** `refactor(frontend): return ConsumerState from every screen's
  createState (B51)` - nine `_XState createState()` now return
  `ConsumerState<X>`, as `EmployeeDetailsScreen` already did. The fix idea's
  `State<X>` was wrong for these: a Riverpod `ConsumerStatefulWidget`'s
  `createState()` must return a `ConsumerState`, so `State<X>` does not
  compile. Not chosen: a public `XState` class (exposes the internals) or
  `// ignore:` (hides the warning).
- No new tests: no step changes behaviour. Frontend suite: 247 passing after
  51c and after 51d; the leave and news screen tests passed after 51a and 51b.
Left, not worth its own entry: `prefer_const_constructors` is not in
`flutter_lints`, so callers still write `HomeScreen()`, `NewsScreen()` and
`Icon(Icons.add)` without `const`, and nothing says so. Turning that rule on
(and `flutter analyze --fatal-infos` as a pre-commit or CI gate, so warnings
cannot pile up again) is a decision for later, not a bug.

**B52 · LOW · Every employee can read every colleague's email and phone number** — found 2026-10-07
Where: `UserController.getAllUsers` and `getUserById` have no
`@PreAuthorize`, and `UserResponse` carries `email` and `phoneNumber`. The app
shows this on purpose: Home opens `EmployeeListScreen` for everyone, and
`EmployeeDetailsScreen` shows the phone number; only the add and delete
buttons are supervisor-only.
Why it seemed to matter: a phone number and a private email are personal
data, and one employee's token reads the whole staff list's in one request
(`?size=100`). That may be exactly what a small company wants (a staff
directory), but nobody had decided it; F1 step 7 decided who reads leave,
shifts and messages, not profiles.
Relates to: F1 step 7, B53. Found while writing F22's profile test, which
reads your own profile so it does not quietly approve the current rule.
Closed with no code change: `5bc9f58` `test(backend): pin that employees may
read colleague's contact details (B52)`. Decided 2026-11-07: the staff list is a
company directory - every logged-in user sees every colleague's name, role,
email and phone. One company (B9), whose staff already work side by side,
and employees need the list anyway: it is where a chat starts (list →
details → `ChatScreen`), so supervisor-only was never an option.
Two `UserControllerTest` tests pin it, so changing the rule fails a test
instead of happening by accident: `anEmployeeCanReadAColleaguesContactDetails`
(`GET /users/9` with employee 7's token) and
`anEmployeeCanListEveryonesContactDetails`. Both were checked to fail (403)
with `@PreAuthorize("hasRole('SUPERVISOR')")` added to the two endpoints.
`youCanReadYourOwnProfileWithoutThePassword`'s comment, which called this an
open question, now points to them.
Not chosen: data minimisation (GDPR Art. 5(1)(c)) - employees get only id,
name and role, and email and phone go to supervisors and the person
themselves. Considered as `null` in the same `UserResponse` (one JSON shape;
but `EmployeeDetailsScreen` shows `null` as "Δεν έχει καταχωρηθεί", which
would be untrue, and the Dart `User.email` is non-nullable) or a separate
`ColleagueResponse` (one URL answering two shapes). Revisit if the company
asks for it or the app ever serves several companies (B9).
The side note first written here was already settled when B52 closed: both
misleadingly named methods were deleted, not renamed -
`MessageService.getSendMessages` with the unused message lists (B48,
`e7bdb7f`) and `NewsItemController.getNewsAuthorById` with the author filter
(B49, `1f7e2bd`).

**B82 · LOW · The employee details screen spells "Emaill"** — found 2026-11-03
Where: `employee_details_screen.dart`, the first `ListTile`'s title.
Why it matters: a typo every supervisor sees on every employee. The same
screen's constructor also has no `key` and is not `const`
(`use_key_in_widget_constructors`, `prefer_const_constructors_in_immutables`
in `flutter analyze`), unlike `ShiftsScreen`.
Relates to: B43 (found while making this screen stateful).
Fix idea: "Email"; `const EmployeeDetailsScreen({super.key, required
this.user})`, and `const` where it is built if the analyzer then asks.
Fixed by: `c35bb17` `fix(frontend): correct the Email label on the employee
details screen`, 2026-11-07 - the label, written by the owner. The `key` and
`const` half was already done by B51's `a07eb40` (51c).

**B53 · LOW · Home decides where a menu card goes by comparing its Greek label** — found 2026-10-07
Where: `home_screen.dart`, `_buildMenuCard` - `if(title == "Υπάλληλοι")`,
`if(title == "Νέα")` and so on, one `if` per card.
Why it matters: the label is shown text, not an identifier. Fixing a typo in
it, or translating it, makes the card do nothing when tapped, with no error
from the analyzer or at runtime. No card checks the role either; today none
needs to (employees reach the staff list on purpose, B52), but a future
supervisor-only card would have nowhere to say so.
Fix idea: pass the destination with the card (a `WidgetBuilder` or the screen
itself) instead of matching the title, so each card says where it goes.
Found while checking B52.
Fixed by: `refactor(frontend): give each dashboard card the screen it opens
(B53)`, 2026-11-07. `_buildMenuCard` takes a `Widget destination`, each of
the six calls passes its screen (`const NewsScreen()` and so on), and the six
`if (title == ...)` became one `Navigator.push`. The title is now only the
text on the card. A card without a screen, or with a screen that does not
exist, no longer compiles. Before, a mismatch made a card silently do
nothing.
Not chosen: a `WidgetBuilder` (builds the screen only on tap; these screens
are `const` and cheap to create, so a plain `Widget` reads simpler); named
routes (`'/news'` is a string again); an `enum` with a `switch` (checked for
every case, but more code than six cards need).
The role half is settled: B52 closed as "the staff list is a directory for
everyone", so no card needs a role check today. A future supervisor-only card
can now take its own condition next to its destination.
Test: `home_screen_test.dart`, one test per card, taps it and expects its
screen. It passes on the old code too (the six labels matched); it is a guard,
not a red test. Checked that it fails when a card is given the wrong screen
(Νέα → `ProfileScreen`). The default 800x600 test window shows only a row and
a half of cards and the grid does not build the rest, so the test uses an
800x1400 window. Frontend suite: 253 passing (247 + 6).

**B54 · LOW · A message that fails to send is lost without a word** — found 2026-10-13
Where: `chat_screen.dart` `_send()` clears the text field before calling
`sendMessage`, and does nothing when it returns `false`.
Why it matters: on a network or server error the typed message disappears and
nothing says it was not sent, so the user believes it was.
Relates to: B44 (the same silent failure on loading), F28 (same screen).
Fix idea: clear the field only after a successful send; on failure keep the
text and show a short Greek snackbar.
Found while planning F28.
Fixed by: `fix(frontend): keep a chat message that failed to send (B54)`,
2026-11-07. The fix idea, plus what it uncovered:
- Two failures, not one. A refusal (500, 400...) makes `sendMessage` return
  `false`; no network makes the request throw, and `void _send() async` let
  that out uncaught - a void async function cannot be awaited, so its error
  reaches nobody. `_send` is now a `Future<void>`, and one `try/catch` turns
  both into the snackbar "Το μήνυμα δεν στάλθηκε. Δοκιμάστε ξανά.", worded
  like the delete failures.
- A guard the fix needed. Clearing the field first stopped a double tap only
  by accident (the second tap found it empty). With the text kept, a
  `_sending` flag turns the send button off, as B43's `_saving` does in the
  dialogs; an early `return` covers a tap before the next frame redraws the
  button. Cleared in `finally`, like `_loading`, so a failure cannot leave the
  button off.
- On success the field is cleared only if it still holds the sent text, so
  anything typed while the message was on its way stays.
- The send colour moved from the `Icon` to the `IconButton`: an `Icon`'s own
  colour wins, so the button did not grey out while off.
Not chosen: `sendMessage` throwing instead of returning `bool` (B41's style;
a second layer in the same change, and one `catch` covers both anyway);
optimistic "not sent, tap to retry" bubbles (a pending message merged into
`PagedList`, much bigger); a `readOnly` field while sending (blocks typing
for every send, even fast ones).
Tests: `chat_screen_test.dart`, `group('sending')`, five. "A refused send"
and "no network" fail on the old code (the field was empty; an uncaught
`ClientException`). "A second tap sends nothing" and "text typed while
sending is not wiped" pass there - the early clear did both by accident - and
guard the fix: each was checked to fail with its guard removed (no
`_sending`; an unconditional clear). Frontend suite: 258 passing (253 + 5).
`flutter analyze`: no issues.
Left as it is: if the colleague was deleted while the chat is open, the server
answers 404 (`findUserById` throws `ResourceNotFoundException`) and the
snackbar says "try again", which will never work - the same shape as B80 for
deletes. Rare, and it fits B80's fix when that is done.

**B79 · LOW · A later page that fails leaves nothing in the debug log** — found 2026-11-03
Where: `PagedList.loadMore` and `PagedList.refresh` (`state/paged_list.dart`)
catch their error and keep only a flag; `reload` logs it since B41 step 41a.
Why it matters: the user is told (the footer's "Δοκιμάστε ξανά", the chat's
next poll), but whoever debugs a list that stops growing has no error to
look at. `refresh` runs every 5 s in a chat, so logging there needs care not
to repeat the same error on every poll.
Relates to: B41, F26.
Fix idea: `developer.log(..., error: e, stackTrace: st)` in `loadMore`'s
catch; in `refresh`, only when it sets `_error` (nothing on screen yet).
Fixed by: `fix(frontend): log a list page that fails to load (B79)`,
2026-11-07. Both catches now take `(e, stackTrace)` and log with
`developer.log` (name `PagedList`) like `reload`, after the "dropped" check,
so a page nobody waits for any more is not logged.
- `loadMore` logs every failure: it cannot repeat by itself, since the footer
  then waits for "Δοκιμάστε ξανά" (26c2). One line per try.
- `refresh` logs only the first failure of a streak (edge-triggered): a new
  `_refreshFailing` flag is set on a failure and cleared on a success, so a
  server down for a minute gives one line, not twelve, and a new outage after
  a recovery gives a new one.
Not chosen: the fix idea's "only when it sets `_error`". After the first
failure `_error` stays set, so it would still log on every poll; and a chat
with messages on screen whose polls fail would log nothing - the very "list
that stops growing" this entry is about.
Tests: none for the log line itself. `developer.log` goes to the debugger
connection, not through `print` or a `Zone`, so a test cannot see it; it
would take a `log` function passed to `PagedList` only for tests, and
`reload`'s log (B41) is untested for the same reason. The behaviour around
it is pinned by the existing `paged_list_test.dart` tests ("a failed later
page says so and keeps the rows", "a failed refresh with rows on screen
changes nothing and says nothing", "... with nothing loaded yet is an
error"), which still pass. Frontend suite: 258 passing. `flutter analyze`: no
issues.

**B80 · LOW · Deleting a news post or employee that is already gone says "try again" for ever** — found 2026-11-03
Where: `ApiService.deleteNews` and `deleteUser` throw on every status but
200/204; `news_screen.dart` and `employee_details_screen.dart` show "Η
διαγραφή απέτυχε. Δοκιμάστε ξανά." and do not reload.
Why it matters: if another supervisor deleted it first, the server answers
404. The post or employee stays on screen, and every retry is another 404.
B33 solved the same thing for shifts.
Relates to: B33 (`DeleteShiftResult`), B43 (a delete started twice ended
here too, until B43 was fixed), B41. The chat has the same shape since B54:
a message to a colleague deleted meanwhile is a 404 that says "try again".
Fix idea: a `deleted` / `notFound` / `failed` enum result like
`DeleteShiftResult`; on `notFound` say it was already deleted and reload.
Doing in three steps from 2026-11-07, one concept each: 80a one enum for
every delete, 80b news, 80c employees.
**80a done** (`refactor(frontend): rename DeleteShiftResult to DeleteResult (B80)`):
a rename only, in `api_service.dart` and `shifts_screen.dart`. News and
users need the same three outcomes, and three identical enums could drift
apart. Its doc comment now speaks of any delete, and `deleted` is "200 or
204", as every delete method accepts both. No test names the enum; the
shift tests pass unchanged (258).
**80b done** (`fix(frontend): say when a news post was already deleted (B80)`):
`deleteNews` returns a `DeleteResult` from the status (a new private
`_deleteResultOf`, which 80c reuses): 200/204 `deleted`, 404 `notFound`,
anything else `failed`. The news screen says "Η ανάρτηση είχε ήδη
διαγραφεί." and reloads every tab on `notFound`, as on `deleted`; on
`failed` it keeps the post and says "try again". Its texts are one switch
with no `default`, `_deleteResultText`, as on the shifts screen.
Decided: no network is still thrown, not turned into `failed` as
`deleteShift` does. Only the app can log that error (the screen's `catch`
does, B41); a 500 the server logs itself. That leaves `deleteShift`
swallowing it: B84. `deleteShift` keeps its own status switch until then,
so this step does not change shifts.
Tests: `api_service_test.dart` group 'what a delete answered' (204 and 200,
404, 500 and 403) and 'deleteNews deletes that post'. B41's "refused by the
server says so once" no longer runs for `deleteNews`, on purpose: a 500 is
now a result, not an exception, and the new group checks that result; its
"without a network throws the network error itself" still runs.
`news_screen_test.dart`: "a post already deleted says so and leaves the
list" fails on the old code; "a delete without a network says it failed and
keeps the post" passes there too (the old `catch` took everything) and
guards the `catch` the screen still needs. Frontend suite: 261 passing.
**80c done** (`fix(frontend): say when an employee was already deleted (B80)`):
`deleteUser` returns a `DeleteResult` through `_deleteResultOf`, and lets no
network through, as `deleteNews`. On `deleted` or `notFound` the details
screen pops with the result itself, not `true`; the list pushes it as
`Navigator.push<DeleteResult>`, reloads, and says "Ο υπάλληλος διαγράφηκε
επιτυχώς" or "Ο υπάλληλος είχε ήδη διαγραφεί." from a switch with no
`default`. An untyped `push` returns `dynamic`, so `deleted == true` would
have compiled whatever was popped; the type and the enum say it instead of
a comment. On `failed` - a refusal, or no network caught and logged - the
details screen stays and says "try again"; the two paths share a new
`_deleteFailed()`, so their words and the button turning back on cannot
drift apart.
Tests: `api_service_test.dart` 'what a delete answered' now runs for
`deleteUser` too, plus 'deleteUser deletes that employee'; B41's "refused
by the server says so once" no longer runs for it, as for `deleteNews`.
`employee_list_screen_test.dart`: "an employee already deleted: back on the
list, which reloads and says so" fails on the old code; "a delete without a
network says it failed and stays on the details screen" passes there too
and guards the `catch`. Frontend suite: 264 passing (261 + 4 new, - 1 B41
case). `flutter analyze`: no issues.
Fixed by: `57bcc12` (80a), `246cabe` (80b) and
`fix(frontend): say when an employee was already deleted (B80)` (80c),
2026-11-07. The chat's 404 is its own entry: B85.

**B81 · LOW · `PagedListFooter` repeats `LoadErrorView`** — found 2026-11-03
Where: `widgets/paged_list_footer.dart` builds its own "Δεν ήταν δυνατή η
φόρτωση." text and "Δοκιμάστε ξανά" button; `widgets/load_error_view.dart`
(B41) is the same two widgets.
Why it matters: the wording is meant to be one (B41 chose it to match), and
two copies drift apart when one is changed.
Fix idea: the footer returns `Padding(..., child: LoadErrorView(onRetry:
list.loadMore))`; its widget tests should pass unchanged.
Done that way: the footer keeps its 12 px padding and the comment on why a
failure waits for a tap. `LoadErrorView`'s `Center` shrinks to its child in
a list row (no height limit there), so the row looks as before. Its doc
comments now say the footer uses it, and `onRetry` names `loadMore`.
Not chosen: shared string constants with two layouts - the button or the
spacing could still drift; sharing the widget keeps all of it one.
Tests: the three footer tests pass unchanged; they find the button by its
text, so they could not tell a copy from the shared widget. "after a failure
it offers to try again" now also expects one `LoadErrorView`, which fails on
the old footer. Frontend suite: 264 passing. `flutter analyze`: no issues.
Fixed by: `refactor(frontend): reuse LoadErrorView in the list footer (B81)`,
2026-11-08.

**B84 · LOW · `deleteShift` swallows a network error without a log** — found 2026-11-07
Where: `ApiService.deleteShift` ends in `catch (e) { return DeleteResult.failed; }`.
`changePassword`, `updateLeaveStatus` and the other enum-result methods have
the same shape (unchecked one by one).
Why it matters: the supervisor is told it failed, but the error itself is
gone, so whoever debugs a delete that never works has nothing to look at -
the B79 problem in the service layer. Since B80 step 80b `deleteNews` lets
a thrown error through to the screen, which logs it; `deleteShift` shares
its `DeleteResult` but not that behaviour, so the two now disagree.
Relates to: B80, B79, B41 (step 41c let service errors through), F26.
Fix idea: the same as `deleteNews`: map the status with `_deleteResultOf`
and let a thrown error through; the shifts screen catches it, logs it with
`developer.log`, and says "failed" (it has no `try` since B33). Then look at
the other enum-result methods.
Checked 2026-11-08: seven methods catch no network and drop it -
`deleteShift`, `assignShift`, `submitLeaveRequest`, `updateLeaveStatus`,
`changePassword`, `updateUser` (returns null) and `registerUser` (returns
false). Each has its own caller, so one per step: 84a `deleteShift`, then
84b-84g the other six in that order.
Watch in 84e: `changePassword`'s `catch` also takes the `FormatException` of a
400 whose body is not JSON, so dropping it would throw that too - map it to
`invalid` first. The request carries both passwords (F26): log the error
only, as the screens do, never the request.
**84a done** (`fix(frontend): log a shift delete that never reached the server (B84)`):
`deleteShift` is `deleteNews`'s shape: `_deleteResultOf` for the status, no
`try`, so no network is thrown as it happened. `_confirmDelete` in the shifts
screen gains the news screen's `try`/`catch`/`finally`: the `catch` logs
with `developer.log` (before the `mounted` check) and says "failed", and the
`finally` turns the delete buttons back on (B43) - without it a thrown error
would leave them off until the screen closed. `DeleteResult.failed`'s doc
no longer names `deleteShift` as the exception.
Not chosen: log inside the service and keep returning `failed`. One file
instead of two, but B41 settled that the service lets errors through and the
caller reports them; a service that logs some would bring the disagreement
back.
Tests: `api_service_test.dart` - `deleteShift` joins 'what a delete
answered' (204/200/404/500/403), 'deleteShift deletes that shift', and 'a
failure reaches the caller as it happened', whose "deleteShift without a
network throws the network error itself" fails on the old service.
`shifts_screen_test.dart` - "a delete without a network says it failed and
keeps the shift" (snackbar, no reload, shift listed, button on again). It
passes on the old code, which returned `failed`, and fails with the new
service and the old screen: it guards the `catch`/`finally`. The log line is
untested, as in B79. Frontend suite: 268 passing. `flutter analyze`: no
issues.
**84b done** (`fix(frontend): log a shift assignment that never reached the server (B84)`):
`assignShift` has no `try`; its status switch stays (the 409 split is its
own). Nothing else in it throws: `_problemType` catches its own
`FormatException`. `AssignShiftDialog._save` wraps only the call: the `catch`
logs and sets `result = failed`, and the existing three branches (created,
open dialog, closed dialog - B75) run unchanged. Not chosen: a `catch` with
its own `setState`/`onFailed`, a copy of the open-or-closed branching that
B75 showed is easy to get wrong. No `finally` needed, unlike 84a: the
branches already turn `_saving` off.
Pitfall met: `result` cannot be a `final` set in both `try` and `catch` - Dart
cannot tell the `catch` runs only when the `try` did not assign it, and does
not compile it. The screen's `final List<User> employees` works because its
`catch` returns.
Tests: "assigning a shift without a network is a failure, not a crash" in
`api_service_test.dart` expected `failed`, the behaviour this step removes.
Replaced, not weakened: `assignShift` joins 'a failure reaches the caller as
it happened' (expects the `ClientException` itself; fails on the old
service), and "not a crash" moved to the dialog, now its job:
`shifts_screen_test.dart` "a shift that never reached the server keeps the
dialog open and says it failed" and "... after its dialog was closed still
says so". Both pass on the old code and fail with the new service and the
old dialog. Frontend suite: 270 passing. `flutter analyze`: no issues.
**84c done** (`fix(frontend): log a leave request that never reached the server (B84)`):
84b's shape for `submitLeaveRequest` and `AddLeaveDialog._submit`: no `try`
in the service (nothing else in it throws - `jsonEncode` of strings,
`_isoDate`), and the dialog's `catch` logs and sets `result = failed` for the
existing three branches. Tests as in 84b: "filing leave without a network is
a failure, not a crash" replaced by `submitLeaveRequest` in 'a failure
reaches the caller as it happened' (fails on the old service: it returned
`failed`), and `leave_requests_screen_test.dart` "a request that never
reached the server keeps the dialog open and says it failed" and "... after
its dialog was closed still says so" (pass on the old code, fail with the
new service and the old dialog: uncaught `ClientException`). Frontend suite:
272 passing. `flutter analyze`: no issues.
**84d done** (`fix(frontend): log a leave answer that never reached the server (B84)`):
`updateLeaveStatus` has no `try` (`_removedShifts` catches its own
`FormatException`). Its caller is the screen, `LeaveRequestsScreen._updateStatus`,
and the answer is a record: the `catch` logs (before the `mounted` check) and
sets `answer = (result: failed, removedShifts: 0)`, then `final (:result,
:removedShifts) = answer;` and the code after it runs unchanged - `failed`
already says "try again" and does not reload. No `finally`: the screen has no
lock (B88). Not chosen: a `catch` with its own snackbar, a second copy of the
"failed" text. Tests: "answering leave without a network is a failure, not a
crash" replaced by `updateLeaveStatus` in 'a failure reaches the caller as it
happened' (fails on the old service); `leave_requests_screen_test.dart` "an
answer that never reached the server says so and keeps the list"
(`approveAnswered` takes a null status for no network; passes on the old
code, fails with the new service and the old screen: uncaught
`ClientException`). Frontend suite: 273 passing. `flutter analyze`: no issues.
**84e done** (`fix(frontend): log a password change that never reached the server (B84)`):
The trap: `changePassword`'s 400 branch read the body with
`(jsonDecode(body) as Map)['detail']`, which throws on non-JSON
(`FormatException`) and on JSON that is not an object (a failed cast), and
the method's `catch` turned both into `failed` - by accident, not by
decision. `_problemType` (B31) already read a body without throwing, so it
became `_problemField(response, field)`, used for `'type'` (409, as before)
and `'detail'` (400). An unreadable 400 is now `invalid`, as the enum and
`_wrongCurrentPasswordDetail`'s comment promise ("falls back to `invalid`") -
the one change a user can see in B84: "Ο νέος κωδικός δεν έγινε δεκτός."
instead of "Η αλλαγή απέτυχε. Δοκιμάστε ξανά.". Then the `try` went, and
`ChangePasswordDialog._save` got 84b's `catch`: it logs only the error,
never the request with both passwords (F26), and sets `result = failed`.
Not chosen: a second reader `_problemDetail` beside `_problemType` - two
twins that drift apart (B81's problem); or keeping `failed` for an
unreadable 400 - an accident made into the rule.
Tests (`api_service_test.dart`): 'a password change reports why the server
refused it' gains a 400 with an HTML body and one with a JSON list, both
`invalid` (fail on the old service: `failed`); "a password change without a
network is a failure, not a crash" replaced by `changePassword` in 'a
failure reaches the caller as it happened' (fails on the old service);
'nothing is printed to the device log / when there is no network' now
expects the throw, and still checks that nothing is printed. 'a refused
shift' (three 409 cases, non-JSON included) passes unchanged through the
shared reader. `profile_screen_test.dart`: "a password change that never
reached the server keeps the dialog open and says it failed" (passes on the
old code, fails with the new service and the old dialog: uncaught
`ClientException`). Frontend suite: 274 passing. `flutter analyze`: no issues.
**84f and 84g done together** (`fix(frontend): log a profile save or new account that never reached the server (B84)`),
at the owner's request - the same concept, the last two sites:
`updateUser` (returns `User?`) and `registerUser` (returns `bool`) have no
`try`. `EditProfileDialog._save` and `RegisterScreen._register` got 84b's
`catch`: log, then `saved = null` / `success = false`, and the existing code
runs unchanged. `RegisterScreen` logs only the error, never the request
with the new password (F26).
Decided: `updateUser`'s `try` also covered `User.fromJson` on a 200, so a
200 the app could not read came back as null - the server had stored the
profile and the app said "failed", with no trace. Now that error is thrown
too and the dialog logs it (the user still reads "failed"). Not chosen: a
narrow `catch` around the parse returning null, which would keep hiding an
app-server mismatch.
Tests: neither method had a service test and `RegisterScreen` had no test
file. `api_service_test.dart`: 'updateUser answers null when refused',
'updateUser returns the user as the server stored it', 'registerUser says
whether the server took it' (201/200 true; 400, 409, 500 false) - these pin
the refusal half and pass on the old code; "updateUser with a 200 it cannot
read lets the error through" and both methods in 'a failure reaches the
caller as it happened' fail on the old service (it returned). New
`profile_screen_test.dart` "a save that never reached the server says it
failed and turns Save back on" and new file `register_screen_test.dart` "an
account that never reached the server says it failed and keeps the form":
pass on the old code, fail with the new service and the old dialog / screen
(uncaught `ClientException`). Frontend suite: 282 passing. `flutter
analyze`: no issues. Found on the way: B89.
Closed: no `ApiService` request method catches an error any more; every
refusal is a value, and no network is thrown for the caller to log. The only
`catch`es left are the body readers `_problemField` and `_removedShifts`,
which turn a malformed body into "not said" on purpose (B31, B84 step 84e).
Fixed by: `e69880e` (84a), `ba4ad2c` (84b), `e471349` (84c), `ef7e712`
(84d), `d63b226` (84e) and
`fix(frontend): log a profile save or new account that never reached the server (B84)`
(84f/84g), 2026-11-08.
