# Cx Site: the Android companion to the Cx Timesheet & Planner

Cx Site is an installable web app. You open it once in Chrome on your phone and choose **Install**. From then on it has its own icon and runs full-screen, like any other app, and it **works with no signal** (data halls, plant rooms). You don't need the Play Store, and there are no updates to install by hand.

## What it does

- **Timer:** one tap on an activity starts the clock (site inspection, witness / critical test, site meeting, CxA coordination, issues walk-down and so on). Tapping another activity switches. The clock keeps running if you close the app or the phone locks. Each timer is stamped with your GPS location. You can switch this off, and you can rename the buttons.
- **Today:** shows the obligations from your Scope of Services that are due today and overdue, using the plan from the PC. Starting a timer marks the day **On site**, which brings up the daily site inspection (DUT-08). Tick tasks off and add notes. You can also log deadline events on the spot, for example an IST passing while you're witnessing it, and the follow-up due date is set straight away.
- **Log:** the last three weeks of site entries, which you can edit or add to. Entries not yet sent to the PC have an amber dot.
- **Cap:** your month-to-date position against the R280 000 cap (the PC figure plus site time logged since).
- **Send to PC:** shares a file through Outlook or OneDrive. On the PC, open **Timesheet entries → Import from site app**. Re-sending is safe: entries update, they don't duplicate. Deletions and unticked tasks carry across too.

## Putting it on your phone (one-off)

An installable web app has to be served from a secure (https) web address. The address only serves the app. Your data stays on your phone and is never sent to the web server.

1. Put the contents of this folder on a free static host, for example Netlify Drop (drag the folder onto app.netlify.com/drop, with a free account so the address is kept) or GitHub Pages.
2. On the phone, open the address in **Chrome**, then tap ⋮ → **Install app** (or **Add to Home screen**).
3. Open **Cx Site**, go to the **Send** tab and enter your name.
4. On the PC, open the Timesheet & Planner and choose **Planner → 📱 Send plan to phone**. Email the file to yourself. On the phone, open the email, save the attachment, then in Cx Site choose **Send → Import plan file…**.

## Routine

- **Morning on site:** check **Today**, then tap the activity you're starting.
- **During the day:** switch activities, type or dictate a short description, tick tasks off and log any events.
- **End of day:** **Send → Send to PC**, then import the file on the PC when you're back at your desk.
- **Weekly, or after you change phases or events on the PC:** send a fresh plan to the phone.

## Updating the app

Replace the files on the host. The phone picks up the new version the next time it opens the app with signal.
