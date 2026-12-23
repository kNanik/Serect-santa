# Configuration

## Locations
Edit the system property `x_widi_secret_sa_0.locations` (type `sys_properties.list` in the navigator, with the Secret Santa application selected).

- Comma-separated, for example `Pune,Delhi,Remote`
- Default: `Hyderabad,Bangalore`
- People are matched only within their location, and each location in use needs at least 2 people
- Set locations before people join. Renaming one later leaves existing entries under the old name

## Draw date
On the **Organizer** tab, choose a date, time and timezone, then select **Save Draw Schedule**. This is an announcement only. Names are **not** drawn automatically.

## Organizers
Users with the `admin` role are always organizers. They can add others on the **Organizer** tab by username, full name or email.

## Portal link
`https://<instance>.service-now.com/x_widi_secret_sa_0_secret_santa.do`
