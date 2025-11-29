Smoothing out the check-in process is Adomin's core responsibility!

## Quick Start
*Before getting started,* you can call `/show-event-roles` to see if Adomin is already set up to work in your server! If you see roles, you can skip to step 4 of the steps below.

Follow these steps to quickly get set up to use Adomin for handling check-ins for your event:

1. Create a role for event organizers: this will be used to allow users with this role to run privileged commands not available to participants
2. Ensure data is setup for your server with `/setup-server`
3. **If you want ping present event participants during your event,** use `/set-participant-role` to set a role to assign users when they check in
4. If you are running a start.gg-hosted bracket, run `/get-participants-startgg` and provide your start.gg event link to load participants from your bracket
  - Example link: [https://www.start.gg/tournament/midweek-melting-1/event/mbaacc-double-elim](https://www.start.gg/tournament/midweek-melting-1/event/mbaacc-double-elim)
5. Run `/toggle-check-in` with "Start" state to begin accepting check-ins!
6. Check [full command documentation](https://github.com/enpicie/adomi-san-bot/wiki/Adomi-is-here-to-help!) for information on what you can do after check-in has started!