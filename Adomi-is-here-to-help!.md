# Full Command Reference

Use `/help`, `/help-event`, `/help-register`, `/help-check-in`, `/help-startgg`, or `/help-league` in your server for a quick summary of each command group.

---

## Setup Commands

These commands configure Adomi-san for your server. Most require Discord's **Manage Server** permission.

| Command                         | Description                                                                                                                                                                       |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/setup-server`                 | Initial server setup. Required: `organizer_role` — this role will be required to run privileged commands. **Only needs to be called once.**                                       |
| `/set-organizer-role`           | Change the role designated as the organizer role. Required: `organizer_role`.                                                                                                     |
| `/set-default-participant-role` | Set a server-wide default role to assign to participants when they check in. Individual events can override this. Required: `participant_role`.                                   |
| `/setup-notifications`          | Set the channel where Adomi-san posts automated notifications (e.g. event cleanup alerts). Required: `channel`. Optional: `ping_organizers` to ping the organizer role with each notification. |
| `/event-view`                   | View all settings, toggle states, and participant counts for an event. Required: `event_name`.                                                                                    |
| `/show-event-roles`             | Show the organizer and participant roles configured for an event. Required: `event_name`.                                                                                         |

---

## Event Commands

Organizer-only commands for creating and managing events.

| Command                  | Description                                                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/event-create`          | Create a new event manually. Required: `event_name`, `event_location`, `start_time`, `end_time`, `timezone`. Optional: `event_description`, `participant_role`. Time format: `YYYY-MM-DD HH:MM`. |
| `/event-update`          | Update an existing event's details. Required: `event_name`. All other fields optional — only fields you provide will be changed. Note: `timezone` is required if changing `start_time` or `end_time`. |
| `/event-delete`          | Delete an event and remove its data. Required: `event_name`.                                                                                                                                      |
| `/event-list`            | List all active events for this server.                                                                                                                                                           |
| `/event-create-startgg`  | Create a new event and automatically import registrant data from a start.gg bracket. Required: `event_link`, `end_time`, `timezone`. Optional: `participant_role`.                                |
| `/event-update-startgg`  | Link an existing event to a start.gg bracket and re-import its data. Required: `event_name`, `event_link`, `end_time`, `timezone`. Optional: `participant_role`.                                  |
| `/event-refresh-startgg` | Re-sync the registered participant list from the linked start.gg bracket. Useful if new entrants have signed up since the event was created. Required: `event_name`.                              |

---

## Registration Commands

Registration tracks who is signed up for an event before it begins.

| Command            | Permission | Description                                                                                                                    |
| ------------------ | ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `/register`        | Any user   | Register yourself for an event. Required: `event_name`. Organizers can pass a `user` option to register someone else instead. |
| `/register-remove` | Organizer  | Remove a user from the registered list for an event. Required: `event_name`, `user`.                                          |
| `/register-list`   | Organizer  | Show all users currently registered for an event. Required: `event_name`.                                                     |
| `/register-clear`  | Organizer  | Clear the entire registered list for an event. Required: `event_name`.                                                        |
| `/register-toggle` | Organizer  | Open or close registration. Required: `event_name`, `state` (**Start** or **End**).                                           |

---

## Check-in Commands

Check-in is used on event day to confirm attendance. Checking in assigns the participant role (if one is configured).

| Command                 | Permission | Description                                                                                                                                                            |
| ----------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/check-in`             | Any user   | Check yourself in for an event. Assigns the participant role if one is set. Required: `event_name`.                                                                    |
| `/check-in-list`        | Organizer  | Show all users currently checked in for an event. Required: `event_name`.                                                                                              |
| `/check-in-list-absent` | Organizer  | Show registered users who have **not** checked in, and highlight any check-ins from unregistered users. Required: `event_name`. Optional: `ping_users` (True/False) to ping absent registered users. |
| `/check-in-clear`       | Organizer  | Clear the check-in list and remove the participant role from all checked-in users. Required: `event_name`.                                                             |
| `/check-in-toggle`      | Organizer  | Open or close check-in. Required: `event_name`, `state` (**Start** or **End**).                                                                                       |

---

## Announcement Commands

Organizer-only commands for sending event announcements to chat.

| Command              | Description                                                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/announce-event`    | Send a start or end announcement for an event. Required: `announce_type` (**start** or **end**), `ping_participants` (**True** or **False**). Set `ping_participants` to **True** to ping users with the participant role. |
| `/set-event-message` | Set the custom text for a start or end announcement. Required: `announce_type` (**start** or **end**). Optional: `message_text`.                    |

---

## start.gg Integration Commands

Commands for linking a start.gg organizer account and reporting set results directly to start.gg brackets. Score reporting requires a connected start.gg account (see `/startgg-connect`).

| Command                    | Permission | Description                                                                                                                                          |
| -------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/startgg-connect`         | Organizer  | Link a start.gg organizer account to this server via OAuth. Required for score reporting. The authorization link expires after 10 minutes.           |
| `/startgg-report-score`    | Any user   | Report the result of a start.gg bracket set. Required: `event_name`, `winner` (user), `loser` (user), `score` (e.g. `2-1`, winner score first).     |
| `/startgg-notify-unlinked` | Organizer  | List start.gg participants for an event who have not linked their Discord account on start.gg. Required: `event_name`.                               |

> **Note:** Score reporting requires that participants have their Discord account linked on their start.gg profile. Use `/startgg-notify-unlinked` to identify anyone who needs to do this. If participants link after the event was imported, use `/event-refresh-startgg` to re-sync.

---

## League Commands

Commands for creating and managing ongoing leagues tracked via Google Sheets. Leagues are separate from events and support participant tracking, score reporting, and role assignment.

### Setup

| Command          | Permission | Description                                                                                                                                     |
| ---------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `/league-create` | Organizer  | Create a new league. Required: `league_name`, `league_id` (max 4 characters, used as unique identifier), `google_sheets_link`. Optional: `active_participant_role`. After creating, share the Google Sheet with the bot's service account, then run `/league-setup`. |
| `/league-setup`  | Any user   | Initialize the Participants sheet in the league's linked Google Sheet. Required: `league_name`.                                                 |
| `/league-update` | Organizer  | Update an existing league's details. Required: `league_name`. Optional: `new_name`, `google_sheets_link`, `active_participant_role`.            |
| `/league-delete` | Organizer  | Delete a league record. Required: `league_name`.                                                                                                |

### Viewing

| Command         | Permission | Description                                                                                              |
| --------------- | ---------- | -------------------------------------------------------------------------------------------------------- |
| `/league-list`  | Organizer  | List all leagues for this server.                                                                        |
| `/league-view`  | Organizer  | View details of a league including participant count, Google Sheet link, and join state. Required: `league_name`. |

### Participation

| Command                     | Permission           | Description                                                                                                                                                  |
| --------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/league-join`              | Any user             | Join a league — adds you to the league's Participants sheet. Required: `league_name`. Join must be enabled via `/league-join-toggle`.                         |
| `/league-join-toggle`       | Organizer            | Open or close joining for a league. Required: `league_name`, `state` (**Start** or **End**).                                                                 |
| `/league-deactivate`        | Any user / Organizer | Mark yourself as inactive (or DNF) in a league's Participants sheet. Required: `league_name`. Optional: `dnf` (True to mark as DNF instead of Inactive), `player` (Organizer only — deactivate another player). |
| `/league-sync-participants` | Any user             | Sync active participants from the league's Google Sheet and assign/remove the active participant role accordingly. Required: `league_name`.                   |

### Score Reporting

| Command                | Permission | Description                                                                                                                                 |
| ---------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `/league-report-score` | Any user   | Report the result of a league match and update the score sheet. Required: `league_name`, `winner` (user), `loser` (user), `score` (e.g. `3-2`, winner score first). |

---

## Help Commands

| Command           | Description                                     |
| ----------------- | ----------------------------------------------- |
| `/help`           | General overview of how Adomi-san works.         |
| `/help-event`     | Lists all event management commands.             |
| `/help-register`  | Lists all registration commands.                 |
| `/help-check-in`  | Lists all check-in commands.                     |
| `/help-startgg`   | Lists all start.gg integration commands.         |
| `/help-league`    | Lists all league management commands.            |

---

## Automatic Event Cleanup

Adomi-san automatically detects when a Discord scheduled event has ended or been cancelled. When that happens, she will:

1. Remove the participant role from all attendees
2. Delete the event's data from the server
3. Post a notification to the configured notifications channel
