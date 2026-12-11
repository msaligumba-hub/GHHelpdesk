# GH Helpdesk

A support ticket tool. People send a request from the public page, and the team logs in with a code to work each ticket until it's done. Tickets are kept in a Google Sheet.

## Set up

1. Make a new Google Sheet, then open **Extensions > Apps Script**.
2. Paste `apps-script/Code.gs` into Code.gs and save.
3. Pick **setup** in the function menu and click **Run** (approve the permissions).
4. Reload the Sheet. Make a Google sign-in key: in Google Cloud, create a project, set up **Google Auth Platform** (Internal for organization-only sign-in), and add a **Web application** client with your site's address under Authorized JavaScript origins. Then use **Helpdesk > Set Google sign-in key** and paste the Client ID.
5. On the **Team** tab, list everyone who can sign in: their Google email, a name, and `admin` or `team`. Remove a row to take someone's access away.
6. In Apps Script: **Deploy > New deployment > Web app**, Execute as **Me**, Who has access **Anyone**.
7. Copy the Web app URL (it ends in `/exec`) into `config.js`.

## AI summaries

In the Sheet, use **Helpdesk > Turn on AI summaries** and paste a Claude API key. It's kept in the script's private settings, never in the Sheet or this repo.

## Custom address

The app is served at https://help.marksph.art (see the `CNAME` file). If that ever changes, update `APP_URL` at the top of `Code.gs` too.
