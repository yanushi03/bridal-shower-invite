# Connecting the RSVP form to a Google Sheet

The invite is two files that need to stay together: `invite.html` and `lobster.png` (the illustration). They need to sit side by side in the same folder — the page loads the image by filename, so if the image ever goes missing or gets renamed, that's the only thing that breaks. Every RSVP submitted on the page gets appended as a new row in a Google Sheet you control, and the form now blocks a second RSVP under the same name and shows a confirmation pop-up either way. Setup takes about 5 minutes, one time, and uses only your own Google account for the RSVP part (no third-party service, no API keys to manage).

*(A quick note on why it's two files and not one: I tried baking the image directly into the HTML so there'd be nothing to lose track of, but that made one line of the file enormous — over 300,000 characters — which is exactly the kind of thing a lot of text editors mishandle or truncate on save. Keeping the image as its own small file is more fragile in one way [it can go missing] but far more robust in another [the HTML stays easy to open and edit normally].)*

## 1. Create the sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a new blank spreadsheet.
2. Rename it something like **Bridal Shower RSVPs**.

## 2. Add the backend script

1. In the sheet, click **Extensions > Apps Script**.
2. Delete anything in the code editor and paste this in its place:

```javascript
function doGet(e) {
  var callback = e.parameter.callback;
  var name = (e.parameter.name || "").trim();
  var attending = e.parameter.attending || "";
  var dietary = e.parameter.dietary || "";

  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("RSVPs");
  if (!sheet) {
    sheet = SpreadsheetApp.getActiveSpreadsheet().insertSheet("RSVPs");
  }
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(["Timestamp", "Name", "Attending", "Dietary Restrictions"]);
  }

  var result;
  if (!name) {
    result = { result: "error", message: "Missing name" };
  } else {
    var data = sheet.getDataRange().getValues();
    var isDuplicate = false;
    for (var i = 1; i < data.length; i++) {
      if (String(data[i][1]).trim().toLowerCase() === name.toLowerCase()) {
        isDuplicate = true;
        break;
      }
    }
    if (isDuplicate) {
      result = { result: "duplicate" };
    } else {
      sheet.appendRow([new Date(), name, attending, dietary]);
      result = { result: "success" };
    }
  }

  var output = callback + "(" + JSON.stringify(result) + ")";
  return ContentService.createTextOutput(output).setMimeType(ContentService.MimeType.JAVASCRIPT);
}
```

3. Click the disk icon (or Ctrl/Cmd+S) to save. Name the project anything, e.g. "RSVP Backend".

**How the duplicate check works:** before writing a row, the script scans the existing Name column for an exact match (case-insensitive, ignoring extra spaces). If it finds one, it skips the write and tells the page to show "Already RSVPed" instead of adding a second row. It matches on name only, so two different guests who happen to share an exact name would collide — rename one of them slightly in the Sheet if that ever comes up.

## 3. Deploy it as a web app

1. Click **Deploy > New deployment**.
2. Click the gear icon next to "Select type" and choose **Web app**.
3. Set:
   - **Execute as:** Me
   - **Who has access:** Anyone
4. Click **Deploy**.
5. Google will ask you to authorize access — click **Authorize access**, choose your account, click **Advanced > Go to (project name)**, then **Allow**. (This warning appears because it's your own unpublished script, not because anything is wrong.)
6. Copy the **Web app URL** it gives you — it looks like `https://script.google.com/macros/s/AKfycb.../exec`.

## 4. Connect it to the invite

1. Open `invite.html` in any text editor (Notepad, TextEdit, VS Code, etc.).
2. Find this line near the bottom, inside `const CONFIG = { ... }`:

```javascript
rsvpEndpoint: "PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE"
```

3. Replace the placeholder with the URL you copied, keeping the quotes:

```javascript
rsvpEndpoint: "https://script.google.com/macros/s/AKfycb.../exec"
```

4. Save the file.

*(If you'd already connected an earlier version of the script, you don't need to redo this step — just update the Apps Script code above and push a new version, see the section below.)*

## 5. Test it

1. Open the HTML file in a browser (double-click it) and submit a test RSVP. You should see a pop-up confirming "You're on the list!"
2. Submit the same name again — you should now see "Already RSVPed" instead of a second row being added.
3. Check your Google Sheet — only one row for that name should appear in the "RSVPs" tab.
4. Once confirmed, move on to hosting it so guests get a real link (see below).

## 6. Host it as a real link, for mobile

The file is already mobile-responsive on its own, but sending it as a raw HTML attachment is unreliable on phones — Mail and WhatsApp often just offer a download instead of opening it. Hosting it gives you a normal `https://` link guests can tap and it opens straight in their browser.

**Netlify Drop** (free, no account needed):

1. Put `invite.html` and `lobster.png` in the same folder on your computer.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) in your browser.
3. Drag that whole folder onto the page — not just the HTML file, the image needs to go with it.
4. Netlify gives you a live link right away, something like `https://random-name-123.netlify.app`. That's what you send to guests. Open that link yourself first and check the lobster actually shows up before sending it out.
5. Optional: create a free Netlify account afterward if you want to keep that link permanently and rename it to something nicer (e.g. `avishas-lobster-shower.netlify.app`) — without an account, drop-site links expire after a while.

If you ever send the file another way (email attachment, AirDrop, etc.) instead of hosting it, remember to send both files, or the picture won't load for whoever opens it.

**GitHub Pages** (if you'd rather use a repo you control):

1. Create a new repository (public) and add both `invite.html` and `lobster.png` to it in the same commit — git tracks them together, so this is actually the most foolproof way to keep the image from getting separated from the page.
2. Push both files to the `main` branch.
3. Go to the repo's **Settings > Pages**.
4. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
5. GitHub gives you a URL like `https://yourusername.github.io/your-repo-name/`. Your invite will be at `https://yourusername.github.io/your-repo-name/invite.html`.
6. It can take a minute or two to go live after the first push. Open the link yourself and confirm the lobster shows up before sending it to guests.

Any time you push a change to either file, the live page updates automatically within a minute or so — no redeploying by hand.

## If you ever edit the Apps Script again

Editing the code alone isn't enough — you need to push a new version:
**Deploy > Manage deployments > pencil icon > Version: New version > Deploy**. The web app URL stays the same, so you won't need to update the HTML file again.

## Other things you can edit in the invite

Everything guest-facing (bride's name, date, time, address, RSVP deadline, and the contact note for cancellations) lives in the same `CONFIG` object at the top of the `<script>` section, near the RSVP endpoint. Change a value there and it updates everywhere it appears on the page automatically — including inside the "Already RSVPed" and error pop-ups, which reuse `contactNote`.

## Cancellations

There's no cancel button by design, per your request — the invite tells guests to reach you directly if their plans change (the `contactNote` value in `CONFIG`). You'd then delete or edit their row in the Sheet manually.
