# Appointment Time Rules and Local Time Testing

Every appointment flow is gated by the clock. This page lists each gate and the one supported way to skip
the wait locally, so a test setup can be re-applied without missing a step.

## Time gates

All times are relative to the appointment's `scheduled_at` (start) and `ended_at` (end).

| Gate | Rule | Backend | Frontend |
| --- | --- | --- | --- |
| Booking lead time | A new or rescheduled slot must start at least 30 minutes from now | `AppointmentChangeWindow.MIN_LEAD_MINUTES` | `changeWindow.ts` `STUDENT_CHANGE_LEAD_MINUTES` |
| Student change lock | The student cannot cancel or reschedule within 30 minutes of the start or during the session | `AppointmentChangeWindow.requireStudentMayChange` | `studentChangeLock` |
| Student cancel (status, not time) | The student can cancel only a `PENDING` request; once accepted, only the advisor can cancel (the student can still reschedule) | `AppointmentChangeWindow.requireStudentMayCancel` | `changeWindow.ts` `studentMayCancel` |
| PENDING expiry | A request nobody accepted becomes `EXPIRED` at the start | `AppointmentLifecycleScheduler.expirePending` | - |
| Chat window | Chat opens 5 minutes before the start and closes 15 minutes after the end | `AppointmentChatService.CHAT_OPEN_LEAD_MINUTES`, `AppointmentLifecycleScheduler.CHAT_CLOSE_GRACE_MINUTES` | `chatWindow.ts` `CHAT_ENABLE_BEFORE_MS`, `CHAT_ENABLE_AFTER_MS` |
| End a chat early | Allowed once the chat is open and at least one human message is not an `@AI` request | `ReportReadiness` | `AppointmentActionModal` (`liveChat`) |
| Report required | `ACCEPTED` becomes `AWAITING_REPORT` at the end; the advisor is blocked until the report is filed | `AppointmentLifecycleScheduler.openReportWindow` | `PendingReportGate` |
| Chat no-show | A CHAT with no student message becomes `NO_SHOW` 15 minutes after the end | `AppointmentLifecycleScheduler.markChatNoShows` | - |
| Student rating | Opens at the start of an accepted session; closes 7 days after the end | `AppointmentFeedbackService.rate` | `ActiveSessionPane` (`feedbackUnlocked`, `canRate`) |
| Reminder | Sent once, 15 minutes before the start | `AppointmentLifecycleScheduler.remindUpcoming` | - |

The scheduler runs every 60 seconds (`faaps.appointments.lifecycle-delay-ms`), so scheduler-driven
transitions can lag by up to one minute.

## Skipping the wait locally

Do not change constants, comment out checks, or move the machine clock. The gates are checked both in Java
and in SQL (`NOW()`), so a partial change gives inconsistent results. Instead, move the appointment:

```bash
faaps-be/scripts/dev-shift-appointment.sh <preset> [appointment-id|latest]
```

| Preset | New time | Use it to test |
| --- | --- | --- |
| `soon` | starts in 2 minutes | chat open, student change lock, reminder |
| `live` | started 1 minute ago | in-session chat, typing, End session with report |
| `ended` | ended 1 minute ago | `AWAITING_REPORT` and the blocking report prompt |
| `chat-expired` | ended 16 minutes ago | CHAT no-show |
| `future` | starts in 2 hours | back to a normal upcoming booking |

The script only works against the docker-compose MySQL, keeps the appointment's duration, and clears
`reminder_sent_at`. It reads the database password inside the container, so nothing secret is printed.

Order matters:

1. Book a slot normally (at least 30 minutes ahead).
2. Accept it as the advisor. A `PENDING` appointment moved to `soon` or `live` expires on the next tick.
3. Run the preset, wait up to a minute for scheduler-driven presets, then refresh the page.

## Re-apply checklist

Run through this after pulling, resetting the database, or switching machines:

- Rebuild the backend after backend changes: `docker compose up -d --build backend`. The container runs the
  last built image, not the working tree.
- When using the Shift browser extension, reload it after rebuilding it so WebSocket (`/ws`) requests get the
  same cookie isolation as HTTP requests.
- Keep `TZ: Asia/Ho_Chi_Minh` on the backend and `connectionTimeZone=UTC` in `DB_URL`. The JDBC driver
  converts between them; changing only one of them shifts every gate by 7 hours.
- `APPOINTMENT_RESULT_UPDATE_ENABLED` in `faaps-fe/src/modules/appointment/components/action-modal/types.ts`
  must stay `true`; it gates the advisor no-show action.
