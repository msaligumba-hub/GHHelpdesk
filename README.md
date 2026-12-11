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

## Email tickets (optional)

Mail sent to your help addresses (Settings > Help addresses) can become tickets.

1. Make each help address deliver into the Gmail of the Google account that runs the script: an alias of that account, or a Google Group that account is a member of.
2. In the Google Sheet: **Helpdesk > Turn on email tickets**, and allow Gmail access when asked.
3. Send a test email to each address. It shows up as a ticket within about 5 minutes (or use **Helpdesk > Check the help inbox now**).

Replies that keep the ticket number (for example GH-0012) in the subject go onto that ticket. While email tickets are on, the emails people get say they can just reply, and new-ticket notices go to the help addresses unless Settings names other ones. Bounces, out-of-office replies and the helpdesk's own notices are skipped.
