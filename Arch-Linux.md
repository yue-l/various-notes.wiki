####How to track my Display Manager
Sometimes, it could be confusing for new "Archers" to check which Display Manager they are using for the session. They can try:

`loginctl` to obtain the session, then
`loginctl show-session $sessionId` to see the current DM.
