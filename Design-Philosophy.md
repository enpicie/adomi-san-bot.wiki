# How It Works: Design Philosophy

## Registration, Check-in, and Participant Roles

Adomi-san uses three distinct concepts to track event attendance. Each one serves a specific purpose.

---

## Overview

When you, as an organizer, create an event, you have full control over enabling/disabling registration and check-in. Use registration to track who is expected to be present for your event, and these people can check-in to verify their presence and receive a Participant Role. Use that role to notify event participants.

---

### Summary

| Concept          | Meaning                   | When assigned  |
| ---------------- | ------------------------- | -------------- |
| Registered       | Expected to attend        | On `/register` |
| Checked in       | Confirmed present         | On `/check-in` |
| Participant role | Opted in to notifications | On `/check-in` |

The flow is: register to get on the list → check in on event day to confirm presence and receive the pingable role → get notified as part of the active group.

---

### Registration — Who is expected

The registered list tracks participants who have signed up for an event. Registration is a statement of intent: a registered user is expected to show up, but has not yet confirmed they are present.

The main use case for the registered list is the `/check-in-list-absent` command, which surfaces everyone who is registered but has not yet checked in. This makes it easy for organizers to see who is missing and optionally send them a reminder ping.

When creating an event for a start.gg tournament via `/event-create-startgg` or refreshing via `/event-refresh-startgg`, Adomin will refresh the list of registered participants, populating it with users registered for the event on start.gg at the time the command is used. It is recommended to use `/event-refresh-startgg` before using `/check-in-list-absent` if your registration is still open.

---

### Check-in — Who is actually present

Checking in is how a participant confirms they are at the event. A check-in is a deliberate action on the user's part — they are actively asserting that they are present and ready in Discord.

Adomin is foucsed on managing events organically independent of any platform, so the `checked_in` list tracked by Adomin is independent of check-in features on start.gg.

---

### Participant Role — Who can be notified

The participant role is assigned at check-in, not at registration. This is intentional to ensure participants only get the pingable role when affirming they are actually present for the event.

Users routinely mute notifications to cope with excessive pings, which means a role ping can silently fail to reach anyone. By gating the role assignment behind a check-in, Adomi-san ensures that every person holding the participant role has explicitly verified their presence. Any announcement or ping directed at that role goes only to people who opted in at the moment it matters.

This creates a handshake: the user's check-in is their signal that they are in attendance and are willing to receive notifications.

---

### Automatic Role Removal — Honoring the handshake

The same logic applies at the end of an event. When a participant checks in, they are consenting to be notified for the duration of that event — not indefinitely. Leaving the participant role on users after an event ends would expose them to unexpected pings from future events they never signed up for.

To prevent this, Adomi-san automatically polls for events that have finished or been cancelled. Once detected, it queues role removal for every participant and processes it without any organizer intervention. This eliminates the risk of human error (forgetting to clean up roles) and ensures the participant role always means exactly one thing: this person is present at an active event and has agreed to be notified.
