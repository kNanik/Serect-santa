# Security and known limitations

- The page and its APIs are **public**. Anyone who can reach your instance with the link can see participant names and locations, and can join before the draw. Organizer actions are checked on the server.
- PINs are stored as salted SHA-256 hashes. Short PINs can still be guessed by someone with access to the stored hashes.
- Five wrong PINs lock that name for 15 minutes. This also means someone could deliberately lock another participant out for a while.
- Admins with table access can see who was matched with whom.
- The one-entry-per-browser check can be bypassed by clearing browser data.
- Do not put sensitive personal information in wishlists.
