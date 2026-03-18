# Quick Start Guide

Managing check-ins for your event is Adomi-san's core responsibility!

Before starting, call `/show-event-roles` to see if Adomi-san is already set up in your server. If you see roles listed, you can skip step 1.

---

## First-Time Server Setup

These steps only need to be done once per server.

1. Create a Discord role for event organizers. Users with this role can run privileged commands.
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
3. Check the list any time with `/register-list`.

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

For details on every command, see the [Full Command Reference](./Adomi-is-here-to-help!.md).
