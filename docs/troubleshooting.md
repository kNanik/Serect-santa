# Troubleshooting

| Problem | What to check |
|---|---|
| Organizer tab is missing | Log in as an admin or added organizer, then reload. If it is still missing, open an issue with your ServiceNow release. |
| Draw fails: location has only 1 participant | Add another person there, or delete that entry under **Secret Santa > Participants**. |
| "Too many wrong PINs" | Wait 15 minutes. |
| Forgotten PIN | An organizer or admin must delete the entry so the person can rejoin. After a draw, this means resetting and drawing again. |
| "You have already submitted an entry" | Only one entry per browser is accepted. |
| New location not listed | Check the `x_widi_secret_sa_0.locations` property and reload. |
