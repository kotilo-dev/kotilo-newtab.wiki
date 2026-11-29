
The cards sit in one row at the bottom of the page. Turn each one on or off, reorder them or make them wider under **⚙ Settings → Appearance → Cards** (see [Settings and backup](Settings-and-backup#cards)). The newer cards (Countdown, Habits, Reading list, Agenda and GitHub) are off until you turn them on.

![Countdown, Habits, Reading list and Agenda cards](images/cards-new.jpg)

When more cards are on than fit on the screen, arrows at the sides and dots under the row move to the rest; you can also scroll sideways. With only a few cards on, they keep their size and stay in the middle.

Other cards have their own pages: [To-do, Notes and Pomodoro](Focus-to-dos-notes-and-Pomodoro), [Weather](Clock-calendar-and-weather#weather), [Markets](Markets).

## Quick launch

![The Quick launch card](images/quick-launch.jpg)

Tiles for the sites you open most.

- Press **+ Add**, type the address and, if you like, a name.
- Right-click a tile to **edit** or **remove** it. Drag a tile to move it.
- Each [layout](Layouts) can have its own quick launch sites. The Default layout's sites sync with your browser account.

## Countdown

![The Countdown card](images/countdown.jpg)

Days left until a holiday, a release or a birthday. Press **+ Add**, type what it is and pick the date. Click a countdown to edit it; hover over it and press **✕** to delete it. On the day itself the card says **Today!**. Countdowns in the next 7 days also appear in the [Agenda](#agenda), on their date.

## Habits

![The Habits card](images/habits.jpg)

Small daily habits with a streak.

- Press **+ Add** and name the habit (for example *Read 20 pages*).
- Each row shows the last 7 days. Click today's circle to tick it; click it again to untick. You can also tick a day you forgot earlier in the week.
- 🔥 and the number show your current streak: how many days in a row you have done it.
- Right-click a habit to rename or delete it.

Habits sync with your browser account. The last 100 days are kept.

## Reading list

![The Reading list card](images/reading.jpg)

Save pages to read later.

- Paste a link into **+ Paste a link, press Enter**.
- Or right-click any web page or any link in the browser and choose **Add to reading list**.
- Or type `>read example.com` in the search box.

Click a saved page to open it. When you have read it, hover over it and press **✓** to take it off the list. Right-click a page for **Open in new tab**, **Open and mark as read** and **Mark as read**. The reading list stays on this device.

## Agenda

![The Agenda card](images/agenda.jpg)

The next 7 days in one list: your own events, public holidays for your country, your countdowns and, if you like, a calendar you already use.

- Press **+ Add** for an event: a name, a date and an optional time. Click an event to edit it; hover over it and press **✕** to delete it.
- To show your Google, Outlook or Apple calendar, press **⚙** on the card and paste the calendar's **secret iCal (ICS) address**:
  - Google Calendar: Settings → your calendar → *Secret address in iCal format*.
  - Outlook: Settings → Calendar → Shared calendars → *Publish a calendar* → ICS link.
  - Apple iCloud: share the calendar as a *Public calendar* and copy the `webcal://` link.

  The browser asks for permission to read that one address. The calendar is read again every 30 minutes; repeating events are shown too. To stop, press **⚙** and **Remove**.

## GitHub

![The GitHub card](images/github.jpg)

For developers: pull requests waiting for your review, your own open pull requests and the number of unread notifications (🔔).

1. Press **Create a token** on the card. On GitHub, create a personal access token with read access to pull requests; add *notifications* if you want the unread count.
2. Paste the token and press **Connect**. The browser asks for permission to contact api.github.com.

The token is kept on this device only and is not in the backup file. The card refreshes every 5 minutes while it is on; the ⋯ menu has **Refresh**, **Change token…** and **Disconnect**.
