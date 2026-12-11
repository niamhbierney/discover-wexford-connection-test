# Discover Wexford — Backend Connection Test

A small GitHub Pages test page for checking whether a public browser page can reach the Google Apps Script health endpoint.

## Publish with GitHub Pages

1. Open the repository **Settings**.
2. Select **Pages** from the left-hand menu.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then Save.
5. Wait for GitHub Pages to publish. The site should be:
   https://niamhbierney.github.io/discover-wexford-connection-test/

## Run the test

1. Open the published site.
2. Paste the deployed Google Apps Script web app URL ending in `/exec`.
3. Select **Test connection**.
4. If normal fetch fails, select **Test JSONP separately**.
5. Repeat from a private/incognito browser window where you are signed out of Google.
6. Record the results, browser, signed-in/signed-out state, and date.

A passing health response should include `ok: true`, `status: "ok"`, and a timestamp.

## Scope and security

This is only a transport test. It does not read the project Google Sheet, call a weather service, calculate attraction scores, or change any data. Do not add credentials, API keys, private data, or the full dataset to this repository. The Apps Script URL is entered locally in the page and is not saved by this test page.
