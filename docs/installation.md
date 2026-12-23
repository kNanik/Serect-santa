# Installation

**You need:** a ServiceNow instance and the `admin` role.

1. Download `update-set/secret_santa_v1.1.0.xml` (on GitHub, open the file and use **Download raw file**).
2. Go to **System Update Sets > Retrieved Update Sets**.
3. Select **Import Update Set from XML**, choose the file and upload it.
4. Open **Secret Santa v1.1.0** and select **Preview Update Set**.
5. Resolve any preview problems, then select **Commit Update Set**.

## Verify
1. Open `https://<instance>.service-now.com/x_widi_secret_sa_0_secret_santa.do`.
2. While logged in as an admin, check that the **Organizer** tab appears.
3. Add at least two test names per location you use, draw, and reveal a match.
4. Select **Clear All Names** before sharing the link.

## Upgrading from an earlier copy
Committing this update set does not delete older records. If you have an earlier version installed, deactivate the **Secret Santa Automatic Draw Job** under **Scheduled Jobs**.
