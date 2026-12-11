# GH Helpdesk

A support ticket tool. People send a request from the public page, and the team logs in with a code to work each ticket until it's done. Tickets are kept in a Google Sheet.

## Set up

1. Make a new Google Sheet, then open **Extensions > Apps Script**.
2. Paste `apps-script/Code.gs` into Code.gs and save.
3. Pick **setup** in the function menu and click **Run** (approve the permissions).
4. Reload the Sheet, then use **Helpdesk > Set login codes**.
5. In Apps Script: **Deploy > New deployment > Web app**, Execute as **Me**, Who has access **Anyone**.
6. Copy the Web app URL (it ends in `/exec`) into `config.js`.

## AI summaries

In the Sheet, use **Helpdesk > Turn on AI summaries** and paste a Claude API key. It's kept in the script's private settings, never in the Sheet or this repo.

## Custom address

To serve it at your own address, add a CNAME DNS record pointing to `msaligumba-hub.github.io`, add a `CNAME` file with the address, and change `APP_URL` at the top of `Code.gs`.
