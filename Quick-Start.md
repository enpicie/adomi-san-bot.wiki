# Quick Start Guide

Managing check-ins for your event is Adomi-san's core responsibility!

---

## First-Time Server Setup

These steps only need to be done once per server.

1. Create a Discord role for event organizers. Users with this role can run privileged commands. Organizers should be anyone you want to be allowed to manage events in your server.
2. Run `/setup-server` and provide that role as `organizer_role`.
3. *(Optional)* Run `/set-default-participant-role` to set a role that gets assigned to users when they check in. This can be used to ping active participants mid-event.
4. *(Optional)* Run `/setup-notifications` to configure a channel for automated event cleanup notifications.

---

## Running an Event

### Creating the Event

**Option A — Manual creation:**

Run `/event-create` and fill in the required fields: `event_name`, `event_location`, `start_time`, `end_time`, and `timezone`.

**Option B — Import from start.gg:**

Run `/event-create-startgg` with your bracket link, `end_time`, and `timezone`. Adomi-san will create the event and automatically load all registered entrants into the registration list.

> Example link: `https://www.start.gg/tournament/midweek-melting-1/event/mbaacc-double-elim`

If new entrants sign up after creation, use `/event-refresh-startgg` to re-sync.

---

### Before the Event

1. Open registration with `/register-toggle` (state: **Start**) so participants can sign up.
2. Participants run `/register` to add themselves to the list.
3. Organizers can check the list any time with `/register-list`.

---

### On Event Day

1. Close registration with `/register-toggle` (state: **End**) if desired.
2. Open check-in with `/check-in-toggle` (state: **Start**).
3. Participants run `/check-in` — this marks them as present and assigns the participant role if one is configured.
4. Use `/check-in-list-absent` (with `ping_users: True`) to ping anyone who hasn't checked in yet.
5. When check-in is over, run `/check-in-toggle` (state: **End**).

---

### Announcements

- Use `/set-event-message` to write a custom start or end announcement.
- Use `/announce-event` to send the announcement. Set `ping_participants: True` to mention everyone with the participant role.

---

### After the Event

Adomi-san automatically detects when the Discord scheduled event ends and will:
- Remove the participant role from all attendees
- Delete the event data
- Post a notification to your configured notifications channel

You can also manually clean up with `/check-in-clear`, `/register-clear`, and `/event-delete`.

---

## Running a League

Adomi-san manages leagues in partnership with [fgc-league-sheets](https://github.com/enpicie/fgc-league-sheets), a Google Sheets extension that handles the actual league automation: distributing players into groups, generating score matrices, and calculating tier promotions and demotions at the end of each rotation. The bot handles everything Discord-side — player sign-ups, score reporting, and keeping Discord roles in sync with the sheet.

> **Two systems, one workflow:** Adomi-san talks to the Google Sheet directly. The fgc-league-sheets extension runs separately within Google Sheets itself, managing rotation cycles. Organizers interact with both.

---

### First-Time League Setup

These steps only need to be done once per league.

1. Create the Google Sheet for the league. Install the [fgc-league-sheets](https://github.com/enpicie/fgc-league-sheets) extension and set it up per its documentation.
2. Share the sheet with the bot's service account. The account email is shown when you run `/league-create`.
3. Run `/league-create` with the league name, a short unique ID (max 4 characters, e.g. `MBAA`), the Google Sheets link, and optionally an `active_participant_role` to assign to active league members.
4. Run `/league-setup` to initialize the Participants sheet in the linked Google Sheet. This creates the roster the bot and the extension both read from.

---

### Each Rotation

#### Signing Up

1. Open joining with `/league-join-toggle` (state: **Start**).
2. Players run `/league-join` — this adds them to the Participants sheet with a **QUEUED** status, ready to be picked up when the next rotation starts.
3. Close joining with `/league-join-toggle` (state: **End**).

#### Starting the Rotation (in Google Sheets)

4. Open the Google Sheet and run the **Start Cycle** from the fgc-league-sheets extension. This promotes QUEUED players to ACTIVE, distributes all active players into groups by tier, and generates the score matrix for the rotation.
5. Run `/league-sync-participants` — this reads the sheet and assigns or removes the `active_participant_role` based on who is currently ACTIVE.

#### Reporting Scores

During the rotation, players report their match results in Discord:

- Run `/league-report-score` with the league name, `winner`, `loser`, and `score` (e.g. `3-2`, winner's score first). This writes the result to the score matrix in the Google Sheet.

#### Ending the Rotation (in Google Sheets)

6. Open the Google Sheet and run the **End Cycle** from the fgc-league-sheets extension. This analyzes win percentages, flags promotion and demotion candidates, and marks anyone who didn't complete their matches as inactive. Organizers can review and commit or undo the proposed changes before they take effect.
7. Run `/league-sync-participants` again to update Discord roles to match the new state of the sheet.

---

### Other League Management

| Task                                    | Command                                                                                  |
| --------------------------------------- | ---------------------------------------------------------------------------------------- |
| View league details and participant count | `/league-view`                                                                         |
| List all leagues on the server          | `/league-list`                                                                           |
| Mark yourself inactive or DNF          | `/league-deactivate` (optional: `dnf: True`)                                             |
| Deactivate another player (Organizer)  | `/league-deactivate` with `player` set                                                   |
| Update league name, sheet, or role      | `/league-update`                                                                         |
| Delete a league record                  | `/league-delete`                                                                         |

---

For details on every command, see the [Full Command Reference](Adomi-is-here-to-help!).
