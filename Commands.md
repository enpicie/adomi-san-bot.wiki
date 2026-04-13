# Command Reference

A complete reference for every Adomi-san slash command.

Use `/help`, `/help-event`, `/help-register`, `/help-check-in`, `/help-startgg`, `/help-league`, or `/help-schedule` in your server for a quick in-Discord summary of each group.

---

## Setup Commands

Configure Adomi-san for your server. Most require the **Manage Server** Discord permission or the configured organizer role.

| Command | Required params | Optional params | Description |
| --- | --- | --- | --- |
| `/setup-server` | `organizer_role`, `notification_channel` | `ping_organizers` | Initial server setup. Sets the organizer role (required for privileged commands) and a notification channel. Run this once per server. |
| `/set-organizer-role` | `organizer_role` | — | Change the role designated as the organizer role. |
| `/set-default-participant-role` | `participant_role` | — | Set a server-wide default role assigned to participants when they check in. Individual events can override this. |
| `/setup-notifications` | `channel` | `ping_organizers` | Set the channel for automated bot notifications (e.g. event cleanup alerts). Enable `ping_organizers` to also ping the organizer role on each notification. |
| `/setup-event-reminders` | `announcement_channel` | `announcement_role`, `remind_by_default` | Configure the default channel and role for event reminder announcements sent 24h before an event. Set `remind_by_default` to True to enable reminders on all new events automatically. |
| `/event-view` | `event_name` | — | View all settings, toggle states, and participant counts for an event. |
| `/show-event-roles` | `event_name` | — | Show the organizer and participant roles configured for an event. |

---

## Event Commands

Create and manage events. These commands are organizer-only.

| Command | Required params | Optional params | Description |
| --- | --- | --- | --- |
| `/event-create` | `event_name`, `event_location`, `start_time`, `end_time`, `timezone` | `event_description`, `participant_role` | Create a new event manually. Time format: `YYYY-MM-DD HH:MM` (24-hour). |
| `/event-update` | `event_name` | `new_name`, `event_location`, `start_time`, `end_time`, `timezone`, `event_description`, `participant_role` | Update an existing event's details. Only provided fields are changed. Note: `timezone` is required if changing `start_time` or `end_time`. |
| `/event-configure-reminder` | `event_name`, `send_reminder` | `announcement_role`, `announcement_channel` | Configure the reminder for a specific event. Set `send_reminder` to True to send a reminder announcement 24h before this event. Overrides server defaults for `announcement_role` and `announcement_channel` if provided. |
| `/event-delete` | `event_name` | — | Delete an event and remove all its data. |
| `/event-list` | — | — | List all active events for this server. |
| `/event-create-startgg` | `event_link`, `end_time`, `timezone` | `participant_role` | Create a new event and automatically import registered participants from a start.gg Tournament Event. Example link: `start.gg/tournament/my-tournament/event/bracket-name`. |
| `/event-update-startgg` | `event_name`, `event_link`, `end_time`, `timezone` | `participant_role` | Link an existing event to a start.gg Tournament Event and refresh its participant data. |
| `/event-refresh-startgg` | `event_name` | — | Re-sync the registered participant list from the linked start.gg event. Use this if new entrants have signed up since the event was created. |

---

## Registration Commands

Track who is signed up for an event before it begins.

| Command | Permission | Required params | Optional params | Description |
| --- | --- | --- | --- | --- |
| `/register` | Any user | `event_name` | `user` | Register yourself for an event. Organizers can pass a `user` to register someone else instead. |
| `/register-remove` | Organizer | `event_name`, `user` | — | Remove a user from the registered list. |
| `/register-list` | Organizer | `event_name` | — | Show all users currently registered for an event. |
| `/register-clear` | Organizer | `event_name` | — | Clear the entire registered list for an event. |
| `/register-toggle` | Organizer | `event_name`, `state` | — | Open or close registration. `state`: **Start** or **End**. |

---

## Check-in Commands

Confirm attendance on event day. Checking in assigns the participant role if one is configured.

| Command | Permission | Required params | Optional params | Description |
| --- | --- | --- | --- | --- |
| `/check-in` | Any user | `event_name` | — | Check yourself in for an event. Assigns the participant role if one is set. |
| `/check-in-list` | Organizer | `event_name` | — | Show all users currently checked in for an event. |
| `/check-in-list-absent` | Organizer | `event_name` | `ping_users` | Show registered users who have not checked in. Set `ping_users` to True to ping them directly. |
| `/check-in-remove` | Organizer | `event_name`, `user` | — | Remove a specific user from the check-in list and queue removal of the participant role if one is set. |
| `/check-in-clear` | Organizer | `event_name` | — | Clear the entire check-in list and remove the participant role from all checked-in users. |
| `/check-in-toggle` | Organizer | `event_name`, `state` | — | Open or close check-in. `state`: **Start** or **End**. |

---

## Announcement Commands

Send event announcements to chat. Organizer-only.

| Command | Required params | Optional params | Description |
| --- | --- | --- | --- |
| `/announce-event` | `announce_type`, `ping_participants` | — | Send a start or end announcement for the current event. `announce_type`: **start** or **end**. Set `ping_participants` to True to ping the participant role in the announcement. |
| `/set-event-message` | `announce_type` | `message_text` | Set the custom text for a start or end announcement. `announce_type`: **start** or **end**. Leave `message_text` blank to reset to default. |

---

## Schedule Commands

Manage a tracked schedule message listing upcoming events. Organizer-only.

| Command | Required params | Optional params | Description |
| --- | --- | --- | --- |
| `/schedule-post` | — | `channel`, `title`, `create_new_post` | Post or update the tracked schedule message. `channel` is required when creating a new post. `title` sets the header text (default: `Upcoming Events`). Set `create_new_post` to True to force a new message even if one is already tracked. |
| `/schedule-update` | — | `new_title` | Refresh the tracked schedule message with current event data. Optionally change the header text. |
| `/schedule-plan-event` | `name`, `start_time`, `timezone` | `event_link` | Add a planned event placeholder to the schedule before the Discord event is created. `name` must match the name used in `/event-create` for it to be automatically removed once the event is created. |
| `/schedule-plan-remove` | `plan_name` | — | Remove a planned event placeholder from the schedule. |
| `/schedule-clear-past` | — | — | Clear all past events from the schedule and refresh the message. |

---

## start.gg Integration Commands

Link a start.gg organizer account and report set results directly to brackets. Score reporting requires a connected start.gg account.

| Command | Permission | Required params | Optional params | Description |
| --- | --- | --- | --- | --- |
| `/startgg-connect` | Organizer | — | — | Link a start.gg organizer account to this server via OAuth. Required before score reporting can be used. The authorization link expires after 10 minutes. |
| `/startgg-report-score` | Any user | `event_name`, `winner`, `loser`, `score` | — | Report the result of a start.gg bracket set. `score` format: `<winner games>-<loser games>` (e.g. `2-1`, winner score first), or `dq` to mark the loss as a DQ. |
| `/startgg-notify-unlinked` | Organizer | `event_name` | — | List start.gg participants for an event who have not linked their Discord account on start.gg. |

> **Note:** Score reporting requires participants to have their Discord account linked on their start.gg profile. Use `/startgg-notify-unlinked` to identify anyone who needs to do this. If participants link after the event was imported, use `/event-refresh-startgg` to re-sync.

---

## League Commands

Create and manage ongoing leagues tracked via Google Sheets.

### Setup

| Command | Permission | Required params | Optional params | Description |
| --- | --- | --- | --- | --- |
| `/league-create` | Organizer | `league_name`, `league_id`, `google_sheets_link` | `active_participant_role` | Create a new league. `league_id` is a unique identifier (max 4 characters, e.g. `MBAA`). After creating, share the Google Sheet with the bot's service account (shown in the command response), then run `/league-setup`. |
| `/league-setup` | Any user | `league_name` | — | Initialize the Participants sheet in the league's linked Google Sheet. |
| `/league-update` | Organizer | `league_name` | `new_name`, `google_sheets_link`, `active_participant_role` | Update an existing league's details. Only provided fields are changed. |
| `/league-delete` | Organizer | `league_name` | — | Delete a league record. |

### Viewing

| Command | Permission | Required params | Description |
| --- | --- | --- | --- |
| `/league-list` | Organizer | — | List all leagues for this server. |
| `/league-view` | Organizer | `league_name` | View details of a league including participant count, Google Sheet link, and join state. |

### Participation

| Command | Permission | Required params | Optional params | Description |
| --- | --- | --- | --- | --- |
| `/league-join` | Any user | `league_name` | — | Join a league — adds you to the Participants sheet with a QUEUED status. Join must be open via `/league-join-toggle`. |
| `/league-join-toggle` | Organizer | `league_name`, `state` | — | Open or close joining for a league. `state`: **Start** or **End**. |
| `/league-deactivate` | Any user / Organizer | `league_name` | `dnf`, `player` | Mark yourself as inactive in a league's Participants sheet. Set `dnf` to True to mark as DNF instead of Inactive. Organizers can pass `player` to deactivate another user. |
| `/league-sync-participants` | Any user | `league_name` | — | Sync active participants from the league's Google Sheet and assign or remove the active participant role accordingly. |

### Score Reporting

| Command | Permission | Required params | Description |
| --- | --- | --- | --- |
| `/league-report-score` | Any user | `league_name`, `winner`, `loser`, `score` | Report the result of a league match and update the score sheet. `score` format: `<winner games>-<loser games>` (e.g. `3-2`, winner score first). |
| `/league-report-toggle` | Organizer | `league_name`, `state` | Toggle whether score reporting is enabled for a league. `state`: **Start** or **End**. |

---

## Help Commands

| Command | Description |
| --- | --- |
| `/help` | General overview of how Adomi-san works. |
| `/help-event` | Lists all event management commands. |
| `/help-register` | Lists all registration commands. |
| `/help-check-in` | Lists all check-in commands. |
| `/help-startgg` | Lists all start.gg integration commands. |
| `/help-league` | Lists all league management commands. |
| `/help-schedule` | Lists all schedule commands. |

---

## Automatic Event Cleanup

Adomi-san automatically detects when a Discord scheduled event ends or is cancelled. When that happens, she will:

1. Remove the participant role from all attendees
2. Delete the event's data from the server
3. Post a notification to the configured notifications channel
