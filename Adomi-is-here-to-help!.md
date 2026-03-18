# Full Command Reference

Use `/help`, `/help-event`, `/help-register`, or `/help-check-in` in your server for a quick summary of each command group.

---

## Setup Commands

These commands configure Adomi-san for your server. Most require Discord's **Manage Server** permission.

| Command                         | Description                                                                                                                                                                       |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/setup-server`                 | Initial server setup. Provide an `organizer_role` — this role will be required to run privileged commands. **Only needs to be called once.**                                      |
| `/set-organizer-role`           | Change the role designated as the organizer role.                                                                                                                                 |
| `/set-default-participant-role` | Set a server-wide default role to assign to participants when they check in. Individual events can override this.                                                                 |
| `/setup-notifications`          | Set the channel where Adomi-san posts automated notifications (e.g. event cleanup alerts). Optionally enable `ping_organizers` to ping the organizer role with each notification. |
| `/event-view`                   | View all settings, toggle states, and participant counts for an event.                                                                                                            |
| `/show-event-roles`             | Show the organizer and participant roles configured for an event.                                                                                                                 |

---

## Event Commands

Organizer-only commands for creating and managing events.

| Command                  | Description                                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/event-create`          | Create a new event manually. Required: `event_name`, `event_location`, `start_time`, `end_time`, `timezone`. Optional: `event_description`, `participant_role`.    |
| `/event-update`          | Update an existing event's details. Only fields you provide will be changed.                                                                                       |
| `/event-delete`          | Delete an event and remove its data.                                                                                                                               |
| `/event-list`            | List all active events for this server.                                                                                                                            |
| `/event-create-startgg`  | Create a new event and automatically import registrant data from a start.gg bracket. Required: `event_link`, `end_time`, `timezone`. Optional: `participant_role`. |
| `/event-update-startgg`  | Link an existing event to a start.gg bracket and pull its data.                                                                                                    |
| `/event-refresh-startgg` | Re-sync the registered participant list from the linked start.gg bracket. Useful if new entrants have signed up since the event was created.                       |

---

## Registration Commands

Registration tracks who is signed up for an event before it begins.

| Command            | Permission | Description                                                                                   |
| ------------------ | ---------- | --------------------------------------------------------------------------------------------- |
| `/register`        | Any user   | Register yourself for an event. Organizers can pass a `user` option to register someone else. |
| `/register-remove` | Organizer  | Remove a user from the registered list for an event.                                          |
| `/register-list`   | Any user   | Show all users currently registered for an event.                                             |
| `/register-clear`  | Organizer  | Clear the entire registered list for an event.                                                |
| `/register-toggle` | Organizer  | Open or close registration. Pass `state` as **Start** or **End**.                             |

---

## Check-in Commands

Check-in is used on event day to confirm attendance. Checking in assigns the participant role (if one is configured).

| Command                 | Permission | Description                                                                                 |
| ----------------------- | ---------- | ------------------------------------------------------------------------------------------- |
| `/check-in`             | Any user   | Check yourself in. Assigns the participant role if one is set for the event.                |
| `/check-in-list`        | Any user   | Show all users currently checked in for an event.                                           |
| `/check-in-list-absent` | Organizer  | Show registered users who have **not** checked in. Set `ping_users` to `True` to ping them. |
| `/check-in-clear`       | Organizer  | Clear the check-in list and remove the participant role from all checked-in users.          |
| `/check-in-toggle`      | Organizer  | Open or close check-in. Pass `state` as **Start** or **End**.                               |

---

## Announcement Commands

Organizer-only commands for sending event announcements to chat.

| Command              | Description                                                                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/announce-event`    | Send a start or end announcement for an event. Choose `announce_type` (start/end) and optionally set `ping_participants` to ping users with the participant role. |
| `/set-event-message` | Set the custom text for a start or end announcement. Pass `announce_type` (start/end) and `message_text`.                                                         |

---

## Help Commands

| Command          | Description                              |
| ---------------- | ---------------------------------------- |
| `/help`          | General overview of how Adomi-san works. |
| `/help-event`    | Lists all event management commands.     |
| `/help-register` | Lists all registration commands.         |
| `/help-check-in` | Lists all check-in commands.             |

---

## Automatic Event Cleanup

Adomi-san automatically detects when a Discord scheduled event has ended or been cancelled. When that happens, she will:

1. Remove the participant role from all attendees
2. Delete the event's data from the server
3. Post a notification to the configured notifications channel
