Welcome to Adomin's wiki!

Use `/help` to get some basic help in chat!

## Participant Commands

- `/check-in` - Counts you as checked-in and gives you the designated "Participant" role if an Organizer has set one

## Organizer Commands
These commands require the caller to have the "Organizer" role determined by server admins when setting up Adomin.

### Event Setup
- `/set-participant-role` - Provide a role to assign to event participants when they check-in that can be used to ping users during events
  - Can set option `remove_role` to True to remove the role so participants no longer receive a role on check-in
- `/get-registered-startgg` - Provide a start.gg Event url, and Adomin will load event entrants into the list of registered users
- `/toggle-check-in` - Starts or Ends check-ins to allow or reject new check-ins respectively
  - Choose "Start" to allow Adomin to accept check-ins, and choose "End" to stop her from accepting more

## Check-in and Registration Management
- `/toggle-check-in` - Pass "Start" or "End" state to start or end check-ins, which tells Adomin to start or stop accepting new check-ins
- `/show-check-ins` - Shows a list of all currently checked-in users
- `/show-registered` - Shows a list of all currently registered users
- `/show-not-checked-in` - Shows a list of all users currently registered but not yet checked-in and shows users checked-in but not yet registered
  - Option `ping_users` can be set to "True" to ping and notify all users in the list
  - Default behavior is to **not ping**

- `/clear-check-ins` - Clears the list of checked-in users and removes the Participant role from them
- `/clear-registered` - Clears the list of registered users

## Setup Commands
**These commands require the caller to have Discord's "Manage Server" permission.**
- `/setup-server` - Sets up the server for Adomin to start working with it
  - **Only needs to be called once!**
  - Must provide an role for `organizer_role` that will be required for commands that...
    - Clear data
    - Ping users
    - Setup event data such as Participant role and announcement messages
- `/set-organizer-role` - Changes the role designated as the Organizer role
  - Setting an organizer role is required when calling `/setup-server`, so this is only useful if you want to change the role

## Other Commands
- `/show-event-roles` - Lists designated Organizer and Participant roles Adomin will use