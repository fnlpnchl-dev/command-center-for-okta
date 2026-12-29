# Privacy Policy

**Command Center for Okta** (the "extension"), by Fenil Panchal.
An independent extension. Not affiliated with, endorsed by, or sponsored by
Okta, Inc. Okta is a trademark of Okta, Inc.

Last updated: December 29, 2026 (version 1.38.2)

## The short version

The extension sends nothing to its developer or to anyone else. It has no
server, no analytics, no telemetry, and no crash reporting. Every request it
makes goes to your own Okta organization, from your own browser, using the Okta
session you are already signed in to.

The one exception is the Assistant, which is off until you connect a model of
your own to it. Then what you type there is sent to the endpoint you chose,
with instructions naming what the extension can read and your org's user
profile attribute names. No person, group member or log entry is sent: the
extension reads Okta itself. See [The Assistant](#the-assistant-when-you-connect-a-model).

What you choose to keep, such as notes, snapshots and access reviews, stays in
this browser profile. The panel verifies the current organization and
administrator when reading directory and assignment data. The storage section
below describes which historical records the extension keeps and how to remove them.

**From version 1.24.1, the checks around each read use an answer up to 30
seconds old.** The extension asks Okta who is signed in with one request to
`/api/v1/users/me` through the Okta console page. It still asks when a visit
or an operation begins, and before a saved list, a saved card, or a screen
kept while the panel was hidden is shown. Versions 1.23.1 to 1.24.0 also asked
before and after every single read. Okta allows that address 40 requests in
its window, and in a live organization longer screens spent them and could not
finish. From 1.24.1, while a screen is reading, the most recent answer is used
for up to 30 seconds instead. It is held in the extension's memory only, and
is dropped at once when Okta answers any read as not signed in. A console page
that loads again, or a different organization in the tab, is noticed without
it. Three things follow, wherever this policy says something happens only
after Okta has confirmed who is signed in:

- If the Okta session in a console page changes to another administrator
  without the page loading again while a screen is in the middle of reading,
  what is read in the following 30 seconds at most is treated as the earlier
  administrator's, until the next check.
- A saved section inside a person's, group's or application's page opens
  together with a live read of that object, and is shown on the answer used
  for that read, which can be up to 30 seconds old.
- When Okta's limit on that address is nearly spent, or Okta answers the
  request itself with "too many requests", the other checks also use an answer
  up to 30 seconds old instead of stopping the screen. With no such answer,
  the request is sent.

**From version 1.24.2, what the side panel has just read is kept in memory for a
short time.** When the side panel reads a person, a group, an application or
what belongs to one, the answer is kept in the extension's memory, for the
administrator and organization it was read for, so that opening the same thing
again shortly afterwards is drawn at once and sends Okta nothing for it. How
long depends on what it is: from 15 seconds (the System Log) and 30 to 60
seconds (a person and their groups, factors and roles) to 5 minutes (a group,
and the list of group rules used to say which groups a rule fills) and 10
minutes (an application); the profile schema is kept for an hour. Version
1.23.0 did the same; versions 1.23.1 to 1.24.1 read everything on every visit.
Nothing of this is written to the browser's storage. It is gone when the
extension's background worker stops, which Chrome does after about half a
minute without activity, and when the browser closes; a sign-out that Okta
reports empties it at once. Refresh, and any control that says again, retry,
sync or refresh, empties it and reads from Okta, and so does bringing the
side panel back into view after it was hidden. Inside that time, while the
panel stays in view, it shows what Okta said then, not what it would say now:
a change made in Okta a moment ago, or access removed from you since, shows
after the kept answer has lapsed or on Refresh. The Groups, Rules and Applications list screens are not
part of this, and are as the next paragraph says.

**From version 1.28.0, what a screen worked out is kept for a return to it.**
When you press a button that reads Okta and shows a result (a check, a
comparison, a simulation, a scan, a report, a search), or open a tab that
reads, the result is kept in the side panel's own memory so that it is still
there when you switch to another tab of the same page and back, or open
something from it and press Back. Before 1.28.0 it was thrown away and read
again each time. This is a second keeping, apart from the one above: it is in
the panel, not the background worker, so it does not go when the worker
stops. What it holds is what Okta returned for that result: the people,
groups, applications, rules, policies, certificates, zones or log events on
it, with their names and, where the result shows them, profile values.
- It is never written to the browser's storage or to disk, and never sent
  anywhere. It goes when the side panel is closed or reloaded.
- It is given back only to the same administrator in the same organization,
  after the panel has confirmed again who is signed in.
- It is kept for half an hour from when it was read, and no longer.
- A result is given back only on a return to the visit that made it: Back to
  the screen, or a tab pressed inside it. A screen opened afresh, from the
  rail, a link or a list, reads Okta afresh. Two screens are the exception,
  because their results take minutes and start only when you press a button:
  Stale access and Compare show their last result for the half hour however
  you come to them.
- A result shown this way says so, with the time it was read ("Shown as read
  from Okta at 2:41 PM. It was not read again on your return.") and a **Read
  again** button. It is what Okta said then, not what it would say now.
- Read again gives up that one result and reads it from Okta. Refresh, Sync,
  and any other control that says again or retry, give up every kept result,
  as does a refusal from Okta, **Clear** in Settings, and a change of cache
  setting.
- Very large results are not kept: an Assistant report of more than 2,000
  rows, a rule check of more than 2,000 people, or an API explorer response
  over about 1 MB. The screen says so on a return, and Read again reads it.

**From version 1.29.0, two more results are kept this way.**
- **People › Count.** When you press **Count**, the extension reads the
  people of your organization to count them by a profile attribute you choose:
  the active people, or everyone if you choose **Everyone**, and at most
  25,000. For a count by conditions it asks Okta's search only for the people
  who meet them. Of each person it keeps the Okta id, name, login, status,
  last sign-in, the date the account was created, and the profile's values,
  since any of them may be the attribute you count by next. This is kept in
  the panel's memory under the rules above (never on disk, never sent
  anywhere, the same administrator and organization, half an hour), and the
  conditions you typed are kept as typed work, below. A copied table or a
  downloaded CSV is made only when you press its button, and goes where you
  put it.
- **A group's Members.** The member list is kept for a return when the group
  has 5,000 members or fewer; a larger list is read again, as before. A
  member now opens as a card on that page, drawn from the list already read.
  For that, each member is held with division, title, manager and the date
  the account was created, as well as the id, status, last sign-in, name,
  login, email and department held before. The card's "In this group" line
  is the extension's own check of the group's rules against that profile;
  nothing more is read from Okta for it beyond the group's rule list.

**From version 1.30.0, Count and query is on five screens and can ask more.**
It is on People, Groups, Applications, Rules and Policies. None of them is
read until you press **Count**. Opening the screen reads the list of profile
attributes and user types, and typing the name of a group or an application
in a condition asks Okta's search for it.
- For groups, applications, group rules and policies, the extension reads the
  list itself and what a question about it needs: for groups, the group rules;
  for applications, the authentication policies' names and, only when you ask
  about them, the groups assigned and whether anyone is assigned; for policies,
  their rules, and the names of the applications, groups and network zones
  they involve.
- For people, a question can also need who is in a group you name, who is
  assigned an application you name, who signed in to it in the last 90 days
  (from Okta's System Log: only which person, of each entry), who has an admin
  role, and the kinds of MFA method a person has enrolled. Each is read only
  when a condition asks about it. Of a method only its kind is kept, never a
  phone number, a device or a key.
- Of each person, the dates the account was activated, last changed status,
  last changed password and was last updated, and the user type, are held
  beside what is listed above. All of it is kept in the panel's memory under
  the same rules, never on disk, and never sent anywhere.
- If you press **Save**, the conditions are kept in this browser: see "Saved
  questions" below.

**From version 1.31.0, Org changes.** Nothing is read until you press **Read
from Okta**. It then reads your group rules, the people of your
organization who are not deactivated, with their profiles (at most 25,000), and, for the days you
choose (at most 90), the System Log's entries for people added to or removed
from groups and for changed profiles. Reviewing a change can also read the
applications a group opens, who is in a group, which groups the people who
moved or a person you choose are in, and who signed in to an application; each
only when you open the review or press its button. All of it is kept in the
panel's memory under the rules above, and nothing is sent anywhere but your
Okta organization. Two things are kept in this browser, only when you ask:
your answers about each change, and a copy of the organization to compare with later. See
"Org changes decisions" and "Org changes copy" below. A list you paste to plan
a change is kept as typed work, in memory.

**What you typed is kept too, for the same half hour.** A group rule or a
policy you were drafting, a change to a note you had not saved, a question
typed to the Assistant and not sent, a path typed in the API explorer, an
address typed on Network zones, and the search, filter and page you had
chosen in a list, are kept in the panel's memory so that leaving the screen
does not lose them. A draft holds what you typed and chose, including the
names of the groups you chose. It is never stored and never sent; it is for
the same administrator and organization only; and unlike a result it is not
given up when Okta is read again, since it is your work, not Okta's answer.
It is given up after half an hour, when the panel closes, on **Clear** in
Settings, and when you discard it.


The Groups, Rules and Applications lists are read from Okta every time they are
opened, and nothing of them is kept. That is the default. You can choose, in
Settings, to keep copies of those three lists. A kept copy is then opened
without reading the list from Okta again, after one request that asks Okta who
is signed in, and is shown only if Okta names you. It shows what Okta let you
read when it was read, which may no longer be what you
are allowed to read. See [Directory caching](#directory-caching-when-you-turn-it-on).

The sheets the extension draws on Okta's own group, user and application pages
work the same way, by a separate choice: read from Okta every time by default,
and kept only if you turn on a cache mode for them in Settings. See
[Console overlay saved copies](#console-overlay-saved-copies-when-you-turn-them-on).

A saved copy is a record of an earlier read, not a check of your access now.
Sync reads from Okta. If Okta refuses you a group, user or application, its
saved copies are retired, and deleted when the browser allows. The one case in
which that cannot be guaranteed, a browser profile whose storage refuses every
write at once, is described under "What that does not cover".

When Chrome hides the side panel, for example when you switch to another
window, a screen that had finished loading is kept in the panel's memory
for up to half an hour (five minutes, and only some screens, before version
1.28.0), in every mode, and put back only after Okta has
confirmed again who is signed in. Nothing is stored for that. See "When the
side panel is hidden".

## What the extension reads

While you have your Okta Admin Console open, the extension issues read-only
requests to your organization's Okta API on your behalf. Depending on which
screen you open, that can include:

- user profiles, status, and sign-in history
- the kinds of factor people have enrolled (never a secret or a phone number)
- group definitions, membership, and group rules
- applications, their assignments, and their provisioning settings
- policies and their rules, the applications each is assigned to, and the device assurance policies, user types and authenticators their rules name
- network zones: the addresses, countries and networks each holds
- event hooks and inline hooks, and API tokens with the admin roles of the people who own them
- administrator role assignments
- System Log events
- from version 1.35.0, on Applications › Access requests: Okta Identity
  Governance's access request catalog (each entry's name, label, whether it can be
  requested and the application it is about, and what is listed under an entry);
  and, for an application whose row you open, its access request conditions
  (who can ask, what they get, for how long, and the approval sequence named),
  its approval sequences, and its requests. Of a request only its status and the
  date it was made are used: who asked is not kept or shown
- Okta's own policy simulation, when you run one in Authentication diagnostics:
  which policy and rule of each kind would apply to the person or groups you
  chose signing in to the application you chose. What you chose (by Okta id),
  and any address, zone, device or risk level you set, is sent to your own Okta
  org and nowhere else

This is your own Okta directory data, read with your own permissions. The
extension cannot see anything your Okta administrator role cannot already see.

From version 1.32.0, moving around the Admin Console reads nothing for the
small Command Center icon, and opening its menu reads nothing. Earlier versions
read a short summary of each person, group or application you opened there.
The summary is read once, with a few requests, when you open one of the large
overlays: it gives the counts on the tabs and the Overview. From version
1.32.1 it includes your organization's list of group rules and, where what you
read is kept, the last change to a group's members from the System Log. It is held in the memory of
that Okta page until the overlay is closed or shows something else, or Okta
refuses you that person, group or application. It is written to storage only
if you chose to keep what you read (see
[Console overlay saved copies](#console-overlay-saved-copies-when-you-turn-them-on)).

From version 1.32.0, resting the pointer on a name in the side panel or in an
overlay shows a small card drawn from what has already been read: no request
is made. Opening a card by pressing a name may read about that one person,
group, application or group rule from Okta with a few requests: the item
itself, and what the card shows beside it, such as a person's admin roles and
applications, a group's applications and group rules, or an application's
groups and certificates. What is read for a card is held in memory, not in
storage, unless you chose to keep what you read.

From version 1.33.0, the side panel and the large overlays can draw a map of who
can open what. Nothing is read for it until you press **Draw the map**, which
says first about how many requests it takes. It reads, from your own Okta org,
the person, group or application it is about, the groups, applications and
people on the map, your organization's group rules, which group rule Okta
credits for a membership, and up to 90 days of the System Log for that person
or group. In the side panel the map is held in memory with the other results of
your visit, for half an hour at most, and is never written to any storage. On
Okta's page it is held in that page's memory until the overlay is closed or
shows something else, and it is kept as the rows under it are: nowhere in Live
access; a group's or an application's map in Session cache; and, only if you
chose "Keep it", every map, a person's included, in Persistent cache for as
long as you chose. Only a map Okta answered in full is kept: one that was
stopped, paused or missing an answer is shown and not kept. A map that reached
one of the extension's own limits (the first 2,000 people of an application,
the latest 1,000 changes in the System Log) is kept, and says under its title
that it is part of the whole. A kept map says when it was last synced, and
Sync removes it and reads again. If Okta refuses the map's read, every saved
copy of that person, group or application is removed.

What you type in the
menu's search is sent only to your own Okta org, as a search.
What you type into Workflows › **Build a flow** is not sent anywhere, not
even to Okta: it is read in the panel and forgotten when you leave the screen.

**From version 1.37.0, Find a flow on Okta's Workflows Console.** On your
organization's Workflows Console (an address like
`https://your-org.workflows.okta.com`) the extension adds a **Find a flow**
button, to find a flow by name across every folder. Nothing is read when the
page loads. When you open it and no list is kept yet, or when you press
**Sync**, it reads from that console, with the session you are signed in to
there:

- the id of your Workflows organization;
- the folders;
- for each folder, its flows.

From those answers versions 1.37.0 and 1.37.1 kept only this: for a folder its
id, its name and the folder it is in; for a flow its id, its name, its folder
and whether it is on. Those versions did not read what a flow does, its cards,
its connections or its history. From version 1.38.0 more is read and kept, as
the part below says. These are read-only requests to addresses of the console
itself (`/app/api/org`, `/app/api/group` and `/app/api/flo`, and from 1.38.0
the ones named below). Okta does not publish them and may change them; if it
does, the panel says what could not be read, and reads nothing else instead.
What you type in its search box is matched in the page and sent nowhere.
**Export** writes what is on the screen to a file on this computer.

To open with Ctrl+K (Command+K on a Mac) or "/", and so that keys typed in
its search box do not reach the page behind it, the extension listens for
keys on the Workflows Console from the moment the page starts. It looks only
for those keys and for keys typed in its own box. It does not keep or send
any key, and it does nothing while the switch below is off.

The list is kept in Chrome's storage for this extension, under that console's
address, with the time it was read, until **Sync** reads it again or you press
**Clear** beside Kept answers in Settings. It is kept for the console, not for
each administrator: someone else who uses this same Chrome profile on that
console sees the names of the flows and folders that were read. The switch
**Find a flow in the Workflows Console** in Settings takes the button and its
keys away.

**From version 1.38.0, a flow in plain words, what starts a flow, where things
are used, what to check and what changed.** The same panel now has five tabs.
Everything it reads comes from that console, with the session you are signed
in to there, by read-only requests. It never runs, turns on, turns off, edits
or tests anything, and it never asks Okta to test a connection.

- **This flow.** When you open the panel on a flow's page, it reads that one
  flow (`/app/api/publisher/flo/<id>`) and Okta's own history of it
  (`/app/api/flo/<id>/versions`), by itself, and says in plain words what
  starts the flow, what each card does and what the flow changes. This is the
  only place where the inside of a flow is read without a press, and it is
  the flow whose page you opened. The words are worked out in the page by
  rules; nothing is sent to a model or anywhere else. To write them it uses
  what is typed into the cards, and it shows those values in the sentences.
  What looks like a secret is cut out and said as "not shown": a field named
  as a password, a secret, a token, an API key, an authorization, a
  credential, a signature or a webhook; a value in the form of a known kind
  of key; the values after the "?" of any address; and what follows "password
  is" or "key is" in a text. This goes by name and by form, so it cannot
  catch every secret that someone typed into a card as ordinary text. The
  words for the flows you opened most recently, 30 at most, are kept with the
  time each was read, so the tab opens at once the next time, together with
  whether you chose **Show every step**. **Copy the words** puts them on the
  clipboard, and **Export** writes them to a file on this computer.

- **Flows.** From the same list of flows it now also keeps, for each flow:
  Okta's number for it, the names of the cards and applications that list
  names (the first card says what starts the flow), how many times it ran,
  when it last ran, and when it was made and last edited. After the list is
  shown it reads Okta's count of runs and errors for the flows of each folder
  (`/app/api/org/flostats`) and keeps those two numbers for each flow.
- **Used where.** Nothing inside a flow is read until you press the button
  that says how many flows it will read. It then reads each flow once
  (`/app/api/publisher/flo/<id>`) and the list of connections
  (`/app/api/config`). From a flow it keeps, for each card: the application,
  the card's name, the number of the connection the card uses, the numbers of
  the flows it calls, and any Okta id of a group, an application or a person
  typed into the card. It keeps nothing else that is typed into a card. From a
  connection it keeps its number, its name and its application, and nothing
  about how the connection signs in. An id or an Okta page address you paste
  to look something up is matched in the page and sent nowhere.
- **To check.** Worked out from the two readings above. Nothing more is read.
- **Changed.** Each time **Sync** reads the list again, the list it replaces
  is kept beside it (each flow's name, folder, whether it was on, and when it
  was last edited), to say what is new, gone, turned on or off, renamed,
  moved or edited. For flows that were edited, and only when you open this
  tab, it reads Okta's own history of that flow (`/app/api/flo/<id>/versions`),
  for at most 20 flows, and keeps who saved each version, when, and how many
  cards changed.

It does not read tables, the runs of a flow or what a run carried.

These are kept in Chrome's storage for this extension, under that console's
address, until **Sync** reads them again or you press **Clear** beside Kept
answers in Settings. Like the list, they are kept for the console, not for
each administrator: someone else who uses this same Chrome profile sees the
names of flows, cards and connections, the names of the people who saved a
flow, the Okta ids typed into cards, and, for the flows whose page was opened,
the plain words with the values typed into their cards. That holds on the Admin Console too:
an administrator who cannot open the Workflows Console, but uses this same
Chrome profile for the same organization, sees the names of those flows,
their folders and their cards in an access map (the next part).

**Which flow did this, on the Admin Console side.** Where an access map says
that Okta Workflows added someone to a group or assigned an application, the
extension looks in what is kept for that organization's Workflows Console and
names the flows that have that group or application typed into a card. It
makes no request for this. If the flows were never read inside, it says so
instead.

If you turn on **Live activity**, the extension also reads your org's System Log
about once a minute while the panel is open, to show admin changes as they
happen. It is off until you turn it on, and it pauses whenever the panel is
hidden, the browser is offline, or your org's rate limit runs low.

If you watch a group or an application, the extension reads your org's System
Log every 20 seconds while the panel is on screen, for changes to the members
of what you watch, and the home checks each watched one in full every 5
minutes. Nothing is read for the watchlist while the panel is hidden, or when
nothing is watched.

From version 1.24.0, Stale access › **Groups** reads your org's groups, with
Okta's counts of their members, applications and push mappings, and the group
rules, into the memory of the side panel for that visit. When you ask it to
check for groups with the same members, it reads the members of the groups
that share a member count with another, and keeps of each group only how many
there are and a one-way fingerprint (SHA-256) of their Okta ids, not the
members. When you ask whether a group can be retired, it reads that group's
admin roles and, once for the visit, your org's policies and their rules, to
see which groups they name. Nothing from this tab is written to the browser's
storage. Group names and Okta ids, and the names of the rules that fill or
read them, are written to a file only when you export.

## What the extension stores

Everything below is kept in Chrome's storage for this extension, on this
computer, in this browser profile. None of it is sent anywhere.

**Your preferences**, which apply in every org:

| Key | What it is |
| --- | --- |
| `theme` | light or dark |
| `density` | row spacing |
| `zoom` | text size |
| `timeFormat` | whether times are written 12-hour or 24-hour |
| `timeZone` | the time zone Okta's times are written in |
| `railPinned` | whether the navigation rail is pinned open |
| `syncFollow` | whether the panel follows the Admin Console |
| `syncPush` | whether the console follows the panel |
| `consoleActions` | whether the Command Center icon is shown in the Admin Console |
| `consoleCards` | whether a click on a group rule or a person on Okta's group pages opens the extension's card |
| `consoleFlowFind` | whether **Find a flow** is shown in Okta's Workflows Console |
| `consolePos` | which corner of the Admin Console the icon sits in |
| `workflowChecks` | which follow-up checks Workflows › Health runs |
| `liveStrip` | whether Live activity is on, how often it checks, and when it pauses |
| `massThreshold` | how many of one kind of change within an hour the home calls a mass change |
| `diagView` | whether Authentication diagnostics shows its Beginner or its Engineer view |
| `exportColumns`, `exportPreamble` | the columns you chose for exports, and whether files start with a description of themselves |
| `assistant` | the Assistant's provider, endpoint, model name, effort, and how its key is sent, when you connect a model |
| `assistantKeyKept` | the Assistant's key, only if you tick **Remember the key on this computer**; otherwise it is held in memory, below |
| `schemaVersion` | the layout of this storage, so an update can carry it forward |

**What you choose to keep, per org.** Each is stored under that org's address,
so one org's data is never shown in another:

| What | What it holds | Kept because |
| --- | --- | --- |
| Notes | the text you write, and which person, group, application or rule it is about | you wrote a note |
| Saved questions | up to 40 for each kind of thing: the name you gave, and the conditions as you typed them, including any value or pasted list in them, and the name and Okta id of a group, an application or a user type you chose. Never who or what was found | you pressed **Save** under Count and query. The × beside each removes it |
| Org changes decisions | for each change you reviewed: what changed, and for each group you decided on, the decision, its end date and note, who decided and when, and the names and Okta ids of the groups and people it concerns | you answered whether people need a group. **Delete Org changes data** in Settings removes them all |
| Org changes copy | one copy per org, in the extension's own IndexedDB: when it was taken, and for each person who was not deactivated the Okta id, name, login, department, division, organization, cost center, title, user type, manager, and any attribute an active group rule compares with a value | you pressed **Keep a copy to compare with next time**. It is never replaced by itself. **Delete the copy** removes it, as does **Delete Org changes data** in Settings; clearing caches does not |
| Watchlist | the groups and applications you watch, and their member counts when last checked | you chose to watch one |
| Snapshots | the members of one group or application at the moment you took it: each person's Okta id, name and login | you took a snapshot, to compare with later |
| Stale access checks | for each of the last 24 checks: when, at which threshold, and how many were found; and which people, by the kind of finding and their Okta id only, with when each was first found | you ran a check, so the next one can say what is new, what was resolved, and how long the rest have been open |
| Exceptions | for a direct assignment: the person and the application, by name and Okta id, the reason you wrote, the end date you gave, and who wrote it and when; up to 500 | you recorded why an assignment exists |
| Stale access settings | the profile attribute that holds an end date, and up to 50 pairs of applications or groups you said nobody should hold together, by name and Okta id | you named them |
| Verified removals | for each of up to 50 reviews: the people a Remove decision named, by name and Okta id, whether Okta still assigned them their applications (by id), and when that was checked | you pressed Verify |
| Saved comparisons | up to 30 comparisons: which people, groups, applications, rules, policies or roles were compared, by Okta id and name, and what each held when you saved it, by Okta id only: its groups, applications, members or permissions | you saved a comparison, to see later what has changed |
| Recent comparisons | for you as the signed-in administrator, the last 8 comparisons drawn: which people, groups, applications, rules, policies or roles were compared, by Okta id and name (each name cut to 60 characters), and when. Never what any of them held | you drew a comparison, so the Compare screen can offer it again with one press. **Clear recent**, beside them, removes them all, and the × beside each removes that one |
| Access reviews | the people and access under review, your decisions, and your comments | you started a review |
| Privileged applications | which applications you marked as privileged | you marked them |
| Since you last looked | the counts on the home screen the last time you saw it, so it can show what changed | you opened the home screen |
| Recent requests | the last 6 requests you typed into the Assistant, word for word, to ask again with a click | you pressed **Ask**. **Clear**, beside them, removes them |
| Saved reports | up to 50 Assistant reports: the words you asked with, and the plan, which is the reads it makes (searches, and groups and applications by the name you used or the Okta id you chose) and the steps that combine them. Never what a report found | you pressed **Save as a report**, so it runs again without the model |
| Pinned sign-ins | for up to 50 applications, the one sign-in you pinned as working: the addresses, names, formats, algorithms and certificate fingerprints it carried, the names of the attributes and claims it sent, and the person masked. Once the System Log was read for it, also its steps by title, the authenticators and policy rules Okta named, the network it came from as a prefix (`203.0.113.x`, never the full address), its platform, browser and country, the errors Okta reported, and how long it took. Never a code, token, assertion, verifier or attribute value | you pressed **Pin as the working sign-in**, so later sign-ins to the application can be compared with it. **Unpin** removes it |
| Sign-in watch | up to 10 applications you chose, by Okta id and label, and your thresholds: the window, a failure count, a failure rate, a rise against the window before, and a count of failed authenticator prompts | you added an application under Authentication diagnostics › Health › **Sign-in watch**. **Stop watching** removes it |
| Trace audit | for each trace, imported file or message, and past sign-in diagnosed here: when, by whom (your login), which application, and the verdict. Up to 200 lines. Nothing from the sign-in itself | on unless you turn it off under **Trace settings and audit**, where it can be cleared |
| Trace settings | how long summaries of recent sign-ins are kept, and whether the trace audit is on | you changed them |

**Where the panel reopens.** For each organization and administrator, the name
of the navigation section last open (for example `groups`), so a reopened panel
starts there instead of on the home. Only the section's name: no person, group,
application or rule, no search and no tab.

**Directory and assignment reads.** The worker binds directory reads to the originating
Okta organization, tab, document and administrator. Unless you turn on directory
caching, below, reopening a directory screen requires fresh endpoint access, and
nothing of a directory list is shown before Okta has answered. Assignment reads,
memberships, and the page of any one person, group, application or rule always
require fresh endpoint access, in every mode. The extension removes obsolete automatic directory
and assignment caches on upgrade. Explicitly saved notes, snapshots and reviews
remain available as historical records in this browser profile.

### Directory caching, when you turn it on

Settings › **Directory caching** offers three modes for the Groups, Rules and
Applications lists. The choice is yours alone: it is stored for one
administrator in one organization, and no other administrator and no other
organization is put into a cache mode by it.

| Mode | What is kept | Where | For how long |
| --- | --- | --- | --- |
| **Live access** (the default) | no saved copy | nowhere | not kept. (A screen can be held in the panel's memory for up to half an hour while the panel is hidden, in any mode: see "When the side panel is hidden".) |
| **Session cache** | the Groups, Rules and Applications lists you have read | this panel's memory only, never on disk | 5 minutes unless you choose 1, 15 or 30; and no longer than the panel and the Okta console page stay open |
| **Persistent cache** | the same lists | this browser profile on this computer, in the extension's own IndexedDB database (`cc-directory`) | 24 hours unless you choose 1 hour, 8 hours, 3 days or 7 days |

**Turning a cache mode on.** No install, upgrade or other administrator's choice
turns one on. Choosing a cache mode shows what it keeps and what that risks.
It is on only after you tick the box that says you understand and press the
button. The extension records which mode you agreed to and when, and a stored
mode without that record is treated as Live access. A copy read before you
last turned the mode on is not shown. Choosing Live access takes effect at
once and removes your saved lists.

**What a saved list holds.** One record per organization, administrator and
list, holding only what the list on screen draws:

- a group: its Okta id, type, name, description, dates, and its counts of members, applications and push mappings, and whether it carries admin privileges. No member.
- an application: its Okta id, name, label, status, sign-on mode, features, dates, its username template and its SAML NameID format. No assigned person or group.
- a group rule: its Okta id, name, status, type, dates, its condition, the Okta ids of the groups it assigns to, the names Okta gave for the groups it names, and how many people it excludes. Never who.

With them: the organization's address, your Okta user id, when the list was
read, whether it is the whole list, how many pages were read, and the
identifiers of the read it came from. Up to 50,000 rows a list. Saved lists
are not encrypted. Anyone who can read this browser profile's files on this
computer can read them without signing in to Okta.

Your choice of mode, the two expiry times, whether automatic refresh is on, and
the record of your confirmation are kept in the extension's local storage, for
you in that organization.

**A saved list is a historical record, not a check of your access.** It is what
Okta returned to you when it was read. If your access to a list, or to some of
its rows, is removed or narrowed afterwards, the earlier rows can still be
shown to you until the copy expires, you press Sync, or Okta refuses a read of
that list. Knowing who is signed in does not show what they may still read.
So:

- A saved list is marked **Saved copy**, with when it was read, whether it is the whole list, where it is kept and until when, and the words "Not checked with Okta now".
- Opening a saved list does not read the list from Okta again. It sends one request, which asks Okta who is signed in (see below), and the rows are drawn only after Okta has answered. Searching, filtering and paging a saved list on screen send nothing.
- A saved list feeds only the list on screen. Opening a person, group, application or rule from it reads that object from Okta, and Okta's answer decides what is shown. Membership sources, memberships, assignments, reviews, rule impact, exports and findings are read from Okta and never taken from a saved list.
- **Sync** reads the whole list from Okta and replaces the copy with exactly what Okta returns: additions, renames, removals, and a narrower list if your access is narrower.
- Automatic refresh is off unless you turn it on. On, opening a saved list also reads it from Okta behind the screen, no more often than once a minute (Session cache) or once every 15 minutes (Persistent cache).

**Who a saved list is shown to.** Only the administrator who read it, in the
organization it was read from. Each time a saved list is opened, the panel
first asks Okta who is signed in, through the Okta console page (one request to
`/api/v1/users/me`, sent after you opened the list), and draws the list's rows
only if Okta names the administrator the list belongs to, in the same
organization and console page the panel is connected to. Until Okta answers,
the list's heading and its "Saved copy" line are on screen and none of its rows
are. A Session cache copy is also tied to the Okta console page it was read
through. When a panel opens, the section it restores is drawn on the panel's
own first check of who is signed in, which it makes as it opens. When a hidden
panel is shown again, the list it was showing is drawn on the check of who is
signed in that the panel sends once it is visible again (one request), and that
answer is used for that one list once. While the panel was hidden, nothing of
the list stayed on screen; what you had typed, filtered and scrolled to is
kept in the panel's memory and comes back with it. (A screen read live
can itself be kept in memory for up to half an hour while
the panel is hidden, in any mode: see "When the side panel is hidden".)

If Okta names another administrator, the saved list is not drawn, the panel
starts afresh for whoever is signed in now, and they are shown none of it. If
Okta does not answer, or answers without naming an administrator (for example
a rate limit, or an ended session), the saved list stays hidden and nothing is
read in its place until you press Try again or Sync. Another administrator, or
the same administrator in another organization, has their own mode, which is
Live access until they choose otherwise.

This matters on a browser profile that more than one administrator signs in
to: an Okta sign-in in another tab replaces the session behind a console page
that does not itself change, and the extension cannot see that happen. It finds
out from Okta's answer when a saved list is next opened, and from its own
regular check of who is signed in (when the panel starts, when it becomes
visible, with every read from Okta, and every 45 seconds while it is visible).
A check that Okta has not answered within 15 seconds counts as not confirmed:
what is on screen is put away, and comes back only once Okta answers. The panel
also notices locally, without asking Okta, when it has had no confirmed answer
for more than 60 seconds (as when its timers were delayed, or the computer
slept), and then puts what is on screen away and asks Okta once before drawing
it again. A panel opened while it is hidden draws nothing until it is shown,
and then asks Okta first.
Saved lists are also locked, until the next check, as soon as the console tab
loads another page, the Okta session ends, or a read reports a change of
administrator, organization or page.

What this does not cover:

- A list already on screen when the session changes stays on screen until the panel's next check of who is signed in, or until you open something else. While the panel is visible and running this is normally within 45 seconds plus Okta's answer, and no more than about 65 seconds when a check goes unanswered or the panel's timers are delayed; when the panel becomes visible again it checks first. Searching, filtering and paging that list in that time send nothing and are not re-checked. This is the same for a list read in Live access.
- While the computer sleeps, or Chrome or the operating system pauses the panel, nothing runs and nothing is checked. The panel puts the list away and checks with Okta within a few seconds of running again, not at a set time on the clock. A list's expiry is judged the same way: an expired copy on screen leaves within a few seconds of the panel running again.
- Okta is asked once per opening, not continuously. A change of session after Okta has answered and before the rows are drawn (a few milliseconds) is not seen at that opening.
- Settings shows how many rows each of your saved lists holds and when it was synced only after asking Okta who is signed in (one request) and Okta naming you; otherwise it says that what is kept is not shown.

Use Live access on a browser profile that more than one administrator signs in
to if even these intervals matter to you.

**When a saved list is removed or stops being shown.**

- It expires. Expiry ends when a copy may be shown; it does not by itself delete it (see below). An expired copy is not shown, a copy on screen is taken off the screen at its expiry, and nothing is read in its place until you ask.
- Okta refuses you the list, or your session (HTTP 401 or 403): the copy is removed from the panel and from disk, in every open panel, and is not shown in place of the refusal.
- You press Sync: the copy is replaced. A Sync that fails for a reason that says nothing about access, such as the network or a rate limit, leaves the earlier copy, still marked as a saved copy, with why the Sync failed.
- You choose Live access, or change from Persistent cache to Session cache: your copies are removed from disk.
- You press **Clear directory cache**: every saved directory list in this browser profile is removed, whoever it belongs to. The panel's refresh button removes yours.
- The administrator, organization or console page changes: copies in the panel's memory are discarded.
- A record this version cannot read, or one that is damaged, is not shown and is removed.
- Removing the extension deletes everything.

**Expiry is not deletion.** A Persistent cache record past its expiry stops
being shown at once, but it is deleted from disk only when one of these
happens:

- the administrator it belongs to opens that list again in Persistent cache;
- a side panel starts in Persistent cache, connected to Okta. Then the records of the administrator signed in that are past the expiry they chose, every record of another administrator synced more than 7 days earlier, every unreadable record, and the records of all but the six most recently synced administrators are deleted;
- one of the removals above (Live access, Clear directory cache, a refusal from Okta, removing the extension).

If none of these happens, for example because no panel is opened again in
Persistent cache, an expired record stays on disk, not shown, for as long as
the browser profile keeps it. Removing the extension deletes it.

When Okta permits private caching, the console tab can keep the first page of
a directory query for groups, rules, applications or users in memory for up to
one minute. A repeat read verifies the administrator and asks Okta whether that
exact page is still current and accessible. Closing the side panel can leave
these pages in the open console tab. They are cleared when that console
document closes. Sync requests fresh directory data. These pages are never
written to the extension’s persistent storage. This is separate from directory
caching, above, and happens in every mode: the administrator is verified and
Okta is asked before such a page is used.

**Group rule history.** Okta keeps no earlier version of
a group rule, and its System Log records no edit to one. So that a rule's page
can show what it said before it changed, each time the rules are read the
extension compares each one with the copy it last read:

| What | What it holds |
| --- | --- |
| Rule history | for each group rule, the copy last read (its name, status, condition, the groups it assigns to by Okta id, and how many people it excludes, never who), when it was first and last read, and up to 10 earlier versions, with when each change was seen |

New rule history is scoped to the organization and administrator. The panel shows it only for rules the current administrator can read. Legacy organization-only history is withheld. Remove org data can erase the legacy copy.

The panel's refresh button does not delete the rule history, since an earlier
version cannot be read from Okta again. Removing the extension deletes it.

**Session storage.** When you open a group rule from its ID, the extension
opens Okta's Group Rules page in a new tab and keeps, in Chrome session storage,
which tab it opened, the organization's address, your Okta user id, the rule's
id and when it was asked. That new tab uses it once, within one minute, to look
for the rule's row on the page; it is removed when it is used, when an expired
one is next looked for, or when that tab closes, and Chrome clears session
storage when it closes. The Assistant's key is held in Chrome session storage, unless you ask for it to be
remembered on this computer. A key belongs to its address: connecting the
Assistant to another address forgets it, so it is never sent anywhere but
where you entered it. The Assistant's earlier answers in this session are held
in the panel's own memory, not in storage, and go when it closes: the answers
the model gave, which are plans, never what they found. From version 1.28.0
the one answer on screen is kept for a return to it, as every screen's result
is (see "what a screen worked out is kept for a return to it"): for up to
half an hour, in memory only, with the rows its plan read from Okta, so that
Back shows it without asking the model or Okta again. Those rows are never
sent to the model. **Forget**, connecting another model, and **Ask again**
give it up. Sign-in watch reads
the System Log under the current administrator's permissions. Its automatic
summary is held only for the current view. Health reads signing-key rollover
information on request. Returning to Health starts a new visit.

You can delete any note, snapshot or access review from the panel, and stop
watching anything you watch. Removing the extension from Chrome deletes
everything it stored.

**Exports.** When you choose Export, Chrome downloads the selected CSV or JSON.
JSON includes the organization, exporter, timestamp and reading gaps. A plain CSV
starts with the column headers. Selecting the CSV provenance option includes
those details above the table. Partial directory exports identify gaps before
download and include INCOMPLETE in the file name. From version 1.38.2 every CSV
file the extension saves starts with its column headers, and its notes (what it
is, the organization, the time it was read, a search or a filter, what could not
be read) follow the last row, or come first when **Notes at the top of CSV
files** is on in Settings, which is the same choice as the provenance option. A
file's name says what the file is about, which can include the name of a person,
a group or an application you were looking at, or the start of a question you
typed to the Assistant; it says INCOMPLETE when rows are missing and, in fixed
words, that a search or a filter was on. The words of a search on the Workflows
Console are in the notes, not in the name.

**In memory during a read.** An operation holds its pages while you work.
Completed HTTP responses do not authorize another directory read. Live activity
keeps the events it has displayed in panel memory. When the summary of a group
has read your organization's whole rule list, the extension's
background worker holds that list for the group's Members sheet opened from the
same overlay, so the sheet does not read it again: it is used once, only within
one minute, only for the same organization, administrator, console page and
tab, and never for a Sync or the Rules sheet. It is never written to storage,
and it goes when it is used, when newer lists replace it (at most four are
held), or when the worker stops.

**When the side panel is hidden.** Chrome hides the side panel when its
window is covered or minimised, for example when you switch to another
application, not only when you close it. Whatever was on screen leaves the
panel's page at once.

Up to version 1.27.0 most screens were then read from Okta again when you
came back, and only a few (the directory lists and some sections of a
person's, group's and application's page) were kept, for five minutes. **From
version 1.28.0 every screen that had finished loading is kept**, in the
panel's own memory and off the page, for at most **half an hour**, and put
back as it was when you come back, so that looking at another window does not
redraw it or read it again. The one exception is the home, which is drawn
afresh.

This is not a saved copy and does not depend on a cache mode: it happens in
Live access too. It is never written to disk or to any browser storage, and it
goes when the panel is closed or reloaded. It is put back only after Okta has
answered one request, sent once the panel was visible again, asking who is
signed in, and has named the same administrator in the same organization,
console tab and console page. What is put back is what was on screen when you
left, not a new read. That includes a rule's page, the parts that come from
the System Log or from access as it was when read (recent sign-ins, membership
history, access counts, password age), and the result of a check you ran. If
your access, or anything in Okta, changed meanwhile, that shows at the next
read of it: **Refresh**, **Sync**, **Read again**, or opening the screen
again.

When you come back after five minutes or more, the screen says so at its top:
"Shown as it was when the panel was last in view, at (time). Nothing was read
again while it was out of view.", with **Read again**, which reads the screen
from Okta.

The half hour counts from each time the panel is hidden, not from when the
screen was read. A screen that is put back and later hidden again can be kept
for up to half an hour again, each time only after a new confirmation of who
is signed in. So what you see can be older than half an hour in all, as it can
on a panel that was never hidden. A kept screen is a record of what Okta
returned when it was read. It is not a check of your access now, and the
extension does not treat it as one.

With two-way sync on (Settings; off by default), opening an item in the panel
can move the Okta console tab to that item's page. The console page then
loads again, a kept screen is discarded, and the side panel may itself reload
and read from Okta again, as in version 1.23.4.

Not kept this way:
- the home, which is drawn afresh;
- any screen that was still loading, reading or syncing when the panel was
  hidden: it is drawn afresh, and what you had typed and chosen on it, and
  any result kept for a return (see "what a screen worked out is kept for a
  return to it", above), come back with it;
- a directory list shown from a saved copy: it is drawn from its copy again,
  under that copy's own rules.

The kept screen is discarded, and the screen is drawn afresh, when:
- half an hour has passed;
- Okta names another administrator, organization, console tab or console
  page, does not answer within 15 seconds, or says the session ended;
- the console page reloads or its tab closes, or the panel moves to another
  screen (including by following the console);
- a saved copy on it expires, is cleared, is refused by Okta, or loses its
  consent. A saved copy keeps its own time: being kept this way never extends
  it, and it is looked up again before the screen is put back;
- either cache choice is changed.

What you typed and chose on a screen (a search, a filter, the page of a list,
an open card, the place scrolled to) is kept in the panel's memory in the
same way, for half an hour at most, and comes back on Back and on a return
from another window. It holds no row or value read from Okta.

**Lifecycle log.** To help find out why the panel refreshed, the panel keeps a
short record, in its own memory only, of when it was hidden and shown and what
it did: event names, times in milliseconds, and counts of requests. It holds
no Okta data, address, name, login or ID. It is not stored and not sent
anywhere. Settings › **Copy lifecycle log** puts it on your clipboard, and
only then.

### Console overlay saved copies, when you turn them on

Settings › **Console overlay saved copies** is a separate choice from Directory
caching, for the sheets the extension opens on Okta's own group, user and
application pages. Neither choice turns the other on. It is yours, in one
organization: another administrator, or you in another organization, starts
in Live access.

**From version 1.32.1, the overlay asks you once whether to keep what you
read.** "Keep it" turns on Persistent cache for you in that organization, for
7 days, people included. "Not now" keeps nothing and is remembered. Nothing is
kept on your computer without that yes, or the same choice made in Settings.

| Mode | What is kept | Where | For how long |
|---|---|---|---|
| **Live access** (default) | nothing | — | — |
| **Session cache** | a sheet Okta answered in full: group members, group applications, group push mappings, group rules, user groups, application assignments, application groups | Chrome's session storage, which only the extension's own pages and background worker can read, never Okta's page; never on disk | until you press Sync, for at most 8 hours (5 minutes before version 1.32.1), and never past closing the browser |
| **Persistent cache**, chosen in version 1.32.1 or later ("Keep it") | every sheet about one group, person or application that Okta answered: members, groups, applications, group rules with their conditions, push mappings, admin roles, sign-in factors, seats, provisioning and history from the System Log; how each membership arrived; the counts on the tabs; the preview of a row; and, from version 1.33.0, an access map you drew. This includes people's names, logins and statuses | the extension's own IndexedDB database (`cc-overlay`) in this browser profile on this computer | until you press Sync, for at most 7 days; you can choose 1, 4, 8 or 24 hours, or 3 days |
| **Persistent cache**, chosen before version 1.32.1 | group applications, group push mappings, application groups and group rules (each rule's expression left out); the people sheets as in Session cache | the same database | 8 hours unless you choose another time |

**Never kept, in any mode:** access reviews, rule impact, findings, exports, a
person's whole profile in their card, and any read that failed or was held
back. Live access, Session cache and a Persistent cache chosen before version
1.32.1 also never keep roles, factors, the System Log, provisioning or seats.

**Showing a saved sheet.** It is not read from Okta again. One request asks
Okta who is signed in, sent after you opened the sheet, and the first time in
a console page the group, user or application itself is read. The saved rows
are shown only if Okta names you and still lets you read that resource. The
sheet says when it was last synced. Sync reads it from Okta again.

**From version 1.34.0, group push mappings are kept for the organization, not
only one group at a time.** In Session cache and Persistent cache the
extension also keeps one record for you in that organization. It holds each
application's whole list of group push mappings (for each mapping: its ID, the
IDs of the group pushed and of the group written to, its status, when it last
pushed and Okta's error text), the list of applications able to push a group
(their IDs, names, labels, status, sign-on mode, features and dates), the names
of the groups written to that it looked up, with when each was looked up, and
the IDs of applications Okta refused you, with when, and the IDs of groups whose
part of a list was put right since the list was read whole, with when. No person is in it. It is
kept in the same place and for as long as a push mappings sheet in the table
above, and is never larger than Session cache holds for one copy (about 2 MiB):
past that, the longest lists are left out and those applications are asked
about one group at a time. Sync on a push mappings sheet reads it again and
replaces it. Nothing of it is kept in Live access, and nothing of it is kept
from an export.

**From version 1.35.0, the access request catalog is kept the same way.** In
Session cache and Persistent cache, where your choice included the side panel's
sections, Applications › Access requests keeps one record for you in that
organization, in the same place and for as long as the record of push mappings
above. It holds exactly what the screen draws: the catalog's entries (their IDs,
names, labels, whether each can be requested, and the application each is
about); the list of applications (their IDs, names, labels, status, sign-on mode
and features); and, for each application whose row you opened, with when it was
read: its access request conditions (each one's ID, name, description, status,
priority and approval sequence ID, and of its three settings only the type, a
duration, and the names or IDs of the groups or entitlement bundles it lists; a
setting of any other kind, one that names people or one Okta does not document,
is kept as its type and how many it names, and the names are shown only when read
from Okta), the IDs and names of its
approval sequences, what is listed under its catalog entries (ID, name, label
and whether it can be requested), and its requests as a status and a date each.
No person is in it. Only a catalog and an application list read whole are kept,
and only a set-up whose every part Okta answered in full (or refused, or
answered that there is none). The screen shows the record again, with when it
was last synced, only after Okta has confirmed who is signed in, and puts it away
as every saved copy is put away when Okta no longer confirms it or it is
retired. Opening a row you had not opened reads that application from Okta and
adds it; nothing else is read until you press Sync, which reads the list again,
asks Okta rather than the panel's memory of the last few minutes, and replaces
the record. A refusal of the catalog, a 401 or a 404, on the tab or in its file,
removes the record (the screen says whether it was removed), and an application
Okta refuses you leaves it. Nothing of it is kept in Live
access. The Access requests file takes each opened application's set-up from
this record and reads the catalog and the application list again; it keeps
nothing.

**Read in the background, without a click.** In Session cache and Persistent
cache, when you open the Okta admin console, the extension reads each
application's push mappings in the background to fill or refresh that record,
if it is missing, incomplete or more than a day old. It does the same after a
push mappings sheet or the side panel's Group push tab has its answer, for the
applications that answer did not need. These reads ask two applications at a
time, wait while you are opening anything else, stay behind the share of
Okta's rate limit the extension leaves for your own console, and stop when you
close the tab or when Okta no longer names you as signed in. They are only
reads, like everything else the extension sends. In Live access none of this
happens. The one exception is a browser profile shared by several administrators:
if another administrator chose Session or Persistent cache for the same
organization in it, opening the console while you are in Live access sends one
request asking Okta who is signed in, and then nothing more.

The record is used to know which applications to ask when you open a group, on
Okta's group page, in the side panel's Group push tab (only where your choice
of mode included the side panel's sections) and on a group's card, so that not
every application is asked again. Each time, Okta is asked for that group, for
its count of push mappings, and again for each application kept as pushing it,
and the rows shown as the answer are what Okta answered then. An application
kept as not pushing the group is not asked again while those answers add up to
Okta's count, and the sheet says so with the date those lists were read.
Where your access to the group was already confirmed in that console page in
the last five minutes, the kept rows can be shown for the moment it takes to
ask Okta, marked As kept with when they were kept, and are then replaced by
Okta's answer. If Okta cannot be asked about an application at that moment,
its kept rows stay on the sheet, marked As kept with their date and the
reason. Names of groups and applications taken from the record are said to be
as kept, with their date. If Okta refuses you a read of an application, its
kept list is removed. This one record serves both the console overlay and the
side panel.

How each membership arrived (by a group rule or not) is asked of Okta for as
long as the sheet is open. From version 1.33.3 it is asked with the member
list itself, 200 members to a request, and a few memberships are also asked
about one at a time, to compare Okta's two answers. Where Okta's member list
does not say it, each membership is asked about one at a time, a batch at a
time, as in earlier versions. What is read is the same either way: the IDs
and names of the group rules that manage a membership.
From version 1.32.1 those answers are kept with the sheet they are about, in
the same place and for as long, with the names and conditions of the group
rules they name. Opening the sheet again asks only about what is missing;
Sync asks about all of it again. In versions 1.23.4 to 1.32.0 they were not
kept, and were asked again at every opening.

From version 1.23.8, a saved Rules sheet in Persistent cache, which keeps each
rule's name and state but not its condition, reads one rule from Okta when you
open that rule's card: the rule itself, by its ID. It is shown in the card and
is not kept. From version 1.32.0, a rule's card also reads the names of up to 20
people the rule always skips (one request, only when there are any). They are
held in the page's memory and not stored. A saved copy written by an earlier version of the extension is
not shown after an update: it is removed, and the sheet is read from Okta.

**From version 1.29.0, a person's card on a group's page in the Okta Admin
Console.** When you click a person's name in a group's list of people there,
or in the extension's Members sheet over that page, the extension reads that
one person from Okta, by ID (one request), and shows the name, Okta ID,
status, login, email, department, division, title, manager, last sign-in and
the date the account was created in a card over the page. It is read only
when you click. Only those fields leave the extension's worker for the page.
They are held by the open card and nowhere else: not in the Members sheet,
not in a saved copy, not in storage, and they are gone when the card closes,
another card opens or the page changes. Nothing is sent
anywhere but your Okta organization.

**From version 1.30.0, that card shows every attribute of the person's
profile,** and the dates the account was activated, last changed status, last
changed password and was last updated. The whole profile then leaves the
extension's worker for the card, and is held by the open card and nowhere
else, as above. What Okta sends beside the profile (credentials, links) never
leaves the worker. To name the attributes, the extension also reads your
organization's user types and its list of profile attributes, which say
nothing about any person; these are kept in the worker's memory for up to an
hour.

**While it is on screen.** Okta is asked who is signed in about every 45
seconds (one request each time, and nothing else). The sheet is put away, and
its rows leave the page at once, when Okta names someone else, or no longer
accepts the sign-in.

From version 1.32.1 nothing else puts it away. When Okta does not answer, or
Chrome has stopped the extension's background worker, or the computer was
asleep, the rows stay, the sheet says since when Okta has not confirmed who is
signed in, and it is asked again. A sheet, and an open card, also stay when
you look at another tab or window: nothing is checked while the page is
hidden, and it is asked when you come back. So if another administrator signs
in in this browser while the page is hidden or Okta cannot be reached, the
rows you left open stay on the page until Okta's next answer. Close the sheet
if you share the browser.

**When Okta refuses.** If Okta refuses a read of a section (HTTP 401 or 403),
or no longer has the group, user or application itself (404), every saved copy
of that group, user or application for you in that organization is retired.
This includes the side panel's copies. The rows on screen go at once, and so
do the counts held for it. Other Okta tabs of the same organization are
told, and put away a copy they show; if the browser cannot pass that on, they
put it away at their own next check, within about a minute. A rate limit
(429), a network failure, or a section Okta does not support (404 on the
section only) is not a refusal: the copy stays, and the sheet says what
happened.

**Retired, then deleted.** These are two steps. Retiring writes a record in
the extension's own database that makes every earlier copy of that resource
ineligible at once, whatever bytes remain; deleting then removes the bytes.
Clearing, choosing Live access and changing your choice work the same way,
for all of your copies in that organization.

If Chrome's storage refuses the record or the deletion, the copies are **held
back** instead: none of them is shown, and no new copy of that group, user or
application is saved, until the retirement is recorded. The hold is written
in two places:
- Chrome session storage, which only the extension's own pages and worker can
  read;
- the extension's storage in this browser profile (`chrome.storage.local`,
  where your settings are), so that it outlasts the background worker
  stopping, the browser restarting, and the extension being reloaded or
  updated, all of which empty session storage.

The hold holds the organization's address, your Okta user id, the id of that
group, user or application (none when it is for Clear or a change of choice),
and the time. It never holds a row, a name or anything else read from Okta.
While either record cannot be read, nothing saved is shown. The retirement is
tried again within seconds, whenever a saved copy of it is next looked up, and
whenever the background worker starts, including the first start after a
browser restart. The hold is cleared only once the retirement has been
recorded, or when the extension is removed.

**What that does not cover.** If Chrome refuses the database record and both
hold records at the same moment (a profile whose storage cannot be written at
all, such as a full or failing disk), only the page or worker that saw the
refusal holds the copies back, for as long as it keeps running. It keeps
trying, and writes the hold as soon as either place accepts it. If it stops
before then, a saved copy that could not be deleted can be shown again until one
of these happens:
- it expires;
- Okta refuses it again (the first time a saved sheet of a resource is shown
  in a console page, the resource itself is read from Okta);
- you press **Clear overlay saved copies**.

The hold kept in the browser profile sits with the extension's settings: it
can be read, like them, by anyone who can read this browser profile on this
computer, and by the extension's own scripts on Okta's pages, never by Okta's
page itself.

**A read in progress never brings a copy back.** A read that began before you
pressed **Clear overlay saved copies**, changed or withdrew your choice, or
before a refusal, keeps nothing when it finishes.

**What a saved sheet can show.** What Okta let you read when it was read. If
your access is narrowed afterwards, the earlier rows can be shown until one of
these happens:
- the copy stops being shown (below);
- you press Sync;
- Okta refuses a read of that resource;
- the checks above put it away.

A Persistent cache copy can be read by anyone who can read this browser
profile on this computer, without signing in to Okta.

**When a copy stops being shown, and when it is deleted.** These are not the
same moment.
- A copy is no longer shown once it is older than its mode's limit: 8 hours
  in Session cache, or the time you chose in Persistent cache (at most 7 days).
- It is physically deleted when any of these happens:
  - something tries to show it after that limit;
  - the extension's background worker next starts. Copies past the longest
    limit (7 days) are deleted then, and session copies past 8 hours;
  - a newer copy needs the space;
  - you choose Live access, or **Clear overlay saved copies**;
  - Okta refuses the resource.

  In those last two cases a copy stops being shown at once in any event. If
  the browser refuses the deletion, the copy is held back, not shown, until
  the deletion is completed (see "Retired, then deleted").
- Session copies also go when the browser closes.
- Removing the extension deletes everything.
- No fixed clock time for deletion is promised.

**How much is kept.** Sizes are counted in bytes, so names in any alphabet
count at their real size.
- One copy: 2 MiB in Session cache; 50,000 rows or 16 MiB in Persistent cache.
- All Session cache copies: 8 MiB.
- On disk: 64 MiB for one administrator in one organization, 256 MiB in all,
  and copies for at most 8 administrators.

Past a bound, the oldest copies are deleted first. A copy over its own bound
is not kept, and the sheet says so.

**Withdrawing consent.** Choosing Live access takes effect at once: nothing
is read from storage in Live access, and your copies are retired and deleted.
If the browser refuses that, the panel says the copies could not be removed
yet instead of saying they were; they are held back, as described under
"Retired, then deleted", and deleted when storage allows. A copy written by a
read that was still running is refused and deleted. Choosing Session cache
instead of Persistent cache retires and deletes your copies, from disk too,
on the same rule. **Clear overlay saved copies** says so when a removal is
refused.

**The side panel's detail sections, under the same choice.** When you choose
Session cache or Persistent cache, the consent text also names five sections
of the side panel's detail screens: a group's Members, Rules and Applications,
a user's Groups and an application's Users. If you confirm, a section Okta
answered in full is kept in Chrome's session storage for **5 minutes** and
never written to disk, in either mode. If you turned a cache mode on before
this version, these sections stay live until you choose the mode again with
the new text; Settings says so.

- Kept: the rows the section shows (for people: id, status, last sign-in, name, login, email and department, and from version 1.29.0, for a group's members, also division, title, manager and the date the account was created; for rules: the name, status, expression and the groups they name). Never kept: a group's push history (System Log), any overview, any header, the rule screen, any finding such as missing assignments or lost access, and any section Okta did not answer in full.
- Shown: only after Okta has answered a read of the group, user or application itself, sent after you pressed the section, or after a new request asking who is signed in. The section is labelled **Saved copy** with when it was read. Checks of current access are turned off on a saved copy until you press Sync.
- Removed: when Okta refuses that group, user or application; when you choose Live access; when the panel's refresh button is pressed; after 5 minutes; and when the browser closes. A removal the browser refuses is held back on the same rule as a sheet's ("Retired, then deleted"). While a saved section stays on screen, who is signed in is asked again about every 45 seconds, and it is put away on the same rule as a saved sheet.
- A copy kept by the side panel is never shown by the console overlay, nor the other way round. The one exception is the record of group push mappings described above, which both use, under the overlay's rules, to know which applications to ask.

**Console appearance.** Settings › Console appearance keeps one display
preference (Precision Light, Midnight Dark or System; Comfortable or Compact
tables) for the surfaces the extension draws on Okta's console. It is not
Okta data.

## The Assistant, when you connect a model

The Assistant is off until you connect a model to it: Claude, through
Anthropic's own API, or an endpoint that takes a Chat Completions request;
the name of a model; and a key if the endpoint needs one. The endpoint is yours to choose: an AI provider's API, your
company's gateway, or a model running on your own computer. The extension has
no server of its own in between.

**What is sent, each time you press Ask**, and only to that endpoint:
- the words you typed;
- instructions that list the read-only questions the extension can run, the
  shapes of answer it accepts, today's date, and your org's user profile
  attribute names (such as `department` or `employeeType`), read from Okta's
  user schema.

**What else is sent, and when**, only to that endpoint:
- when you press **Change this answer**, the answer you are changing, which is
  the model's own plan, rule, search or build sheet, with your new words;
- when the extension cannot use an answer (a step it cannot run, an attribute
  your org does not have), that answer and the extension's reasons, once, so
  the model can correct it. **What was sent to the model** shows this too.

**What is never sent:** any person, group member, application assignment, log
entry, or anything else the extension has read from Okta. The model answers
with a plan. The extension checks it, says it back in its own words, and runs
it against Okta itself, read only, through the same path as every other screen.
**What was sent to the model**, under each answer, shows the exact text.
**Ask again**, on an answer kept for a return, sends that same request to the
model again, and when the answer changed an earlier one, that earlier answer
with it. Nothing else is added to what is sent.

What you type is your own: if you type a person's name, it is sent as you
typed it.

**Explain with the Assistant, on a traced sign-in.** Authentication
diagnostics can ask your connected model to explain a trace's diagnosis in
plain words. Nothing is sent until you press **Explain with the Assistant**,
see exactly what would be sent, and press **Send**. What is sent is the
diagnosis's own findings, in words: each step of the sign-in and how far it
got, and each finding's title, what happened, why it matters and what to
check. People's names, logins and email addresses are masked. No SAML message,
token, code, assertion, System Log entry or other value read from Okta or the
browser is sent. The answer is shown labelled as AI-generated, beside the
findings it was given.

**The key** is held in the browser's memory until Chrome closes, unless you
tick **Remember the key on this computer**, which writes it to the extension's
storage on this computer. It is sent only to the endpoint, in the header you
chose.

**Forget** removes the endpoint, the model, the key, and Chrome's permission to
reach that address. Saved reports stay; they run without the model. From version
1.28.0 it also gives up the model's last answer, if one was being kept for a
return. A saved report's last run, which used no model, stays for its half
hour.

What the endpoint does with a request is set by whoever runs it, under your
agreement with them. The developer of this extension has no access to it.

## Credentials

The extension never asks for, receives, or stores an Okta password, API token,
client secret, or private key.

It works by reusing the session you already have. A small script running on
your Admin Console page reads the anti-forgery token that the console itself
places in the page, and issues same-origin requests with your existing session
cookie. Chrome keeps that cookie. The extension never reads it, and could not
send it anywhere, because the requests go only to your own Okta organization.

Because the reads use your session, they appear in your Okta System Log
attributed to you, exactly as if you had clicked through the Admin Console
yourself. That is deliberate: your organization's audit trail stays accurate.

## Read-only

The extension cannot change anything in Okta. This is enforced in three
independent places:

1. the script on the console page accepts only `GET` and `HEAD` requests, with
   the one exception below
2. it rejects any path that is not a same-origin `/api/v1/` path, but for, from
   version 1.35.0, the few read-only addresses of Okta Identity Governance's
   access requests named under "What the extension reads", each by its exact
   shape and with the query words Okta documents for it
3. there is no interface anywhere in the extension that submits a change

**The one exception is Okta's policy simulation**, the API behind Okta's own
Access Testing Tool. It is a `POST` because Okta defines it that way, but it
changes nothing: Okta reads your policies and answers which rules would apply.
The extension sends it to exactly one path,
`/api/v1/policies/simulate?expand=EVALUATED&expand=RULE`, and nowhere else. The
script on the console page builds the request body itself from a fixed set of
checked fields (an application, a person or groups, and optionally an address,
zones, a device and a risk level, each by Okta id or a fixed value) and refuses
the whole request if anything else is present. No other path can be sent
anything but a read. Like every read, it appears in your System Log attributed
to you.

The rule builder and policy builder validate and explain what you write and
produce what Okta would need, but they cannot save. You copy the result into
Okta yourself. The Assistant is held to the same: its plans run through the same
read-only path, its rules open in the simulator, and its Workflows build sheets
are for you to build.

## Where the extension runs

Chrome grants required host access across the matching Okta hosts. The extension targets its console scripts to these routes:

```
https://*.okta.com/admin/*         https://*.okta.com/report*
https://*.oktapreview.com/admin/*  https://*.oktapreview.com/report*
https://*.okta-emea.com/admin/*    https://*.okta-emea.com/report*
```

From version 1.37.0 it also runs one script of its own, for **Find a flow**, on
Okta's Workflows Console, and none of the Admin Console's scripts there:

```
https://*.workflows.okta.com/*
https://*.workflows.oktapreview.com/*
https://*.workflows.okta-emea.com/*
```

These hosts are within the Okta sites the extension already had access to; no
permission was added for them. What that script reads is under "What the
extension reads", above.

It does not run on Okta sign-in pages, on end-user dashboards, or on any other
website, and it cannot see which other sites you visit, with one exception you
start yourself: a live trace, below.

**From version 1.28.1, when it finds no Okta Admin Console tab, the extension
asks Chrome why.** Chrome can keep an extension off a site in three ways: by
the extension's own Site access setting, by a list of sites where no extension
is allowed in this Chrome profile, or by your organization's policy. The panel
could not tell any of these from no tab being open. So, only when no console
tab is found:
- it asks Chrome whether any of the sites above is being withheld from it in
  this profile;
- it offers a script that does nothing to each open tab whose address Chrome
  does not show it. On a site the extension has no access to, Chrome refuses,
  and nothing runs in the page. From the words of each refusal the extension
  learns only whether this profile's list, or your organization's policy,
  keeps extensions off that tab's site.

It does not learn the address, title or content of any of those tabs. It keeps
two counts (tabs kept off by the profile, tabs kept off by policy) in memory,
to word the message, and sends them nowhere. **Allow in Chrome**, on that
message, asks Chrome for the sites listed above and for nothing else; Chrome
shows its own question, and the answer is yours.

## Sign-ins from somewhere else, past sign-ins, and sign-in health

Authentication diagnostics › **Inspect** analyzes a sign-in that did not happen
in this browser:

- **A HAR file** someone exported from their browser. It is read in the side
  panel, and from it only what a live trace keeps is taken (below): SAML and
  OAuth parameters, each response's status, redirect address, content type and
  Okta's request id, and the tokens or error in Okta's token responses. Cookies,
  `Authorization` headers and what was typed into Okta's sign-in are never
  read. The file's text is dropped once read; what is taken is held in the
  panel's memory like a trace's, and never stored or sent.
- **A pasted SAML message, token or address**, read the same way.
- **An application's or identity provider's SAML metadata**, compared with its
  settings in Okta, read through your Admin Console session. The metadata is
  not kept.

A signature that matches a key inside an imported file is labeled as a
file-key match. To confirm the issuer independently for a token from one of
your org's own authorization servers, the extension can read the server and
its keys through your Admin Console session after confirming the exact issuer.

**Past sign-ins** reads one person's System Log events for a window you choose,
and **Health** reads your org's sign-ins to applications for a window, up to
3,000 events, through your Admin Console session like any other read, and only
when you ask. Choosing **Check signing keys** in Health reads the current
application and key inventory for certificate rollover.

**Sign-in watch** reads the System Log for the applications you put on it:
their sign-ins, refusals, policy decisions and token requests, and failed
authenticator prompts, for your window and the one before, up to 3,000 events.
It reads only while the side panel is open, when Needs attention opens or
refreshes, when Health opens, or when you press **Check now**. If the log is
unavailable or a rate limit intervenes, the panel reports the missing evidence.
Closing the panel stops these checks.

**Investigate** reads, for the person and application you pick: the person,
their groups and authenticators, the application and its assignment, its
signing keys, network zones, the global session and application sign-in
policies and their rules, Okta's policy simulation, and the person's System
Log events for a window. It writes nothing; **Preview the fix** shows what a
change would look like and changes nothing in Okta.

**Compare** sets two kept sign-ins side by side: recent ones, pinned ones, or a
file you import. An imported file is read in the side panel, held in memory
until the panel closes, and never sent anywhere; one from another Okta org is
refused, so two orgs' sign-ins are never mixed. **Save this comparison** writes
both sign-ins' profiles (above, with the person masked) and the changes to your
downloads folder.

**Guided examples** are made up in the side panel: an example org on a reserved
name, a made-up person and applications, System Log events written for the
example and marked synthetic, and messages signed with a key made in the
browser for it. Nothing is read from Okta, nothing is kept, and the key is
dropped when the panel closes.

**Shareable reports (HTML)**, from Investigate or a sign-in's Export menu, are
shown to you first in a frame that runs no script, and written to your
downloads folder only when you press **Download HTML**. Like the other reports
they hold no code, token, assertion, verifier, cookie or password, and people
are masked unless you tick the box to include them.

## The live tracer, when you start a trace

Authentication diagnostics › **Live tracer** shows the steps of one sign-in as
it happens. It does nothing until you press **Start trace**, and then:

- **Chrome asks you first.** It shows you the sites the trace will watch (your
  Okta org's sign-in address, its custom domains, and the addresses of the
  application you chose, each with why) and asks you to allow the extension
  to see requests to exactly those. That is the optional `webRequest`
  permission and those sites' host access. Capture ends when you press **Stop
  trace**, close its tab or the originating panel, the worker restarts, or ten minutes pass. Only the initiating panel and verified administrator can read the trace. Chrome returns access added for
  the trace. The extension records which grants need cleanup and retries when
  Chrome wakes, including after a browser restart. Existing grants are preserved.
  The cleanup record contains the grant patterns, a random identifier, state
  and expiry. The starting URL and captured traffic are excluded.
- **Only one tab is watched**, a new one the trace opens. Nothing in any other
  tab or window is seen. It uses this browser profile's sign-ins.
- **What is read, by name and nothing else:** the SAML messages and OAuth /
  OpenID Connect parameters a sign-in carries in its addresses and form posts
  (`SAMLRequest`, `SAMLResponse`, `RelayState`; `client_id`, `redirect_uri`,
  `scope`, `state`, `nonce`, the PKCE challenge and verifier, the code, and
  any error), and from each response only its status, its `Location`, its
  content type and Okta's request id. Every other parameter is kept as its
  name only.
- **What is never read:** cookies (the extension never asks Chrome for them),
  `Authorization` headers, and anything you type into Okta's sign-in, whose
  requests are recorded only by the name of the step and whether it
  succeeded. A client secret, password or refresh token in a request is
  recorded as present, never its value.
- **Where it goes:** nowhere. Codes, tokens, assertions and PKCE verifiers are
  held in the side panel's memory to be decoded and checked, are never shown on
  screen, and are dropped ten minutes after the trace stops, or when the panel
  closes. The worker holds them in memory only until the panel collects them.
  What is kept, in memory for the browser session and for 30 minutes unless
  you choose 2 hours or until Chrome closes, is a summary: each step's kind,
  status and address without values, each check's result, the names, formats
  and fingerprints a comparison needs, and people's identifiers masked.
- **Two reads beyond your Okta session:** to verify an OpenID Connect token's
  signature, the extension fetches your authorization server's published keys
  (its `/.well-known/openid-configuration` and `/v1/keys`), only from your
  Okta org or its custom domains, without cookies, while the trace runs. To
  verify a SAML signature it reads the application's signing certificate from
  Okta, through your Admin Console session, like any other read.
- **DevTools.** An application that exchanges its code from the browser gets
  its tokens in a response body, which Chrome only lets DevTools read. If you
  open DevTools on the trace's tab, the extension's DevTools page reads the
  body of responses from Okta's token endpoints in that tab, and nothing else,
  and only while a trace runs there.
- **Okta's own record.** When a trace stops, the extension reads your org's
  System Log for the trace's few minutes, for the person who signed in or the
  application, through your Admin Console session like any other read, and
  shows Okta's events beside the browser's steps. **Read the System Log
  again** reads it once more; nothing is read in the background.
- **Copying and downloading** a trace's summary or report leaves out every
  code, token, assertion and verifier, and masks people unless you tick
  **Show people's identifiers**. A report names your org, you, and when it was
  made. It is saved where your browser saves downloads, and nowhere else.

## Third parties

There are none of the extension's choosing. No data is sold or shared. No
third-party code, library, font, or service is loaded at runtime. All code ships
inside the extension package.

When you connect a model to the Assistant, the endpoint you chose receives what
is described in [The Assistant](#the-assistant-when-you-connect-a-model), at your
direction, and nothing else.

## Permissions, and why each one exists

| Permission | Why |
| --- | --- |
| `storage` | keep your preferences, the notes, saved questions, Org changes decisions, watchlist, snapshots and reviews you choose to keep, the explicit historical records listed above, your choice of directory caching mode, your choice of overlay saved copies, the console appearance, and the section the panel reopens on. Session cache copies of overlay sheets are kept in Chrome's session storage. If the browser refuses to remove an overlay copy, the record that holds it back (an address, ids and a time, no Okta data) is kept here until the removal is done. Saved directory lists and overlay sheets, when you turn on Persistent cache, are kept in the extension's own IndexedDB databases, which need no permission |
| `sidePanel` | the interface is a Chrome side panel, so it can sit beside the console |
| `scripting` | put the console-page script back into an admin tab that was already open, for example after the extension updates. From 1.28.1, also to learn from Chrome's refusal whether extensions are kept off an open tab's site, when no console tab is found (see "Where the extension runs") |
| host access to the Admin Console paths above | follow which console screen you are on, and issue the same-origin read-only requests described above |
| a script on the Workflows Console hosts above (no further permission) | show **Find a flow** there and, when you open it, read the folders and flows from that console; from 1.38.0 also Okta's counts of runs and errors, and, only when you press the button for it, the cards inside each flow, the connections and a flow's history |
| a keyboard command (no permission) | **Find a flow in Okta's Workflows Console** can be given a key of your choice at `chrome://extensions/shortcuts`. It has none until you give it one |
| optional host access (`https://*/*`, `http://localhost/*`, `http://127.0.0.1/*`) | asked for only when you connect a model to the Assistant, and only for that endpoint's address; given back when you press Forget. And when you start a live trace, only for the sites it lists; returned when it stops, with retry on Chrome wake after any cleanup failure. Nothing is asked for at install |
| `alarms` | wakes the worker to expire trace capture and retry removal of optional grants |
| optional `webRequest` | asked for only when you start a live trace, to see that trace tab's requests to the sites it lists; returned if acquired for the trace, with retry on Chrome wake |
| DevTools page (no permission) | while DevTools is open on a live trace's tab, read the responses of Okta's token endpoints there; nothing otherwise |

## Children

The extension is a tool for enterprise identity administrators and is not
directed at children.

## Changes

Material changes to this policy will be published with a new "last updated"
date before the version they apply to is released.

## Contact

Questions about this policy: **panchal.fenil09@gmail.com**
