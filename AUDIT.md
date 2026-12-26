# Settle — test pass, 25 December 2026

Everything below was seen on a real build (`_harness.html`, iPhone-sized viewport,
375×812) with three groups: a four-person CAD trip with six expenses and one
recorded payment, a two-person CAD flat, and a two-person INR trip. Nothing here
is a guess from reading the code — where I could not reproduce something, I say so.

Ordered by how much it costs you if you leave it alone.

**Since this was written, everything in sections 1 and 2 has been fixed**, bar
1.6, which is still waiting on you. What each fix turned out to be is recorded
under its heading. Section 3's first two are done too; the rest of section 3,
and all of section 4, are features rather than faults and have not been built.

---

## 1. Broken — fix these first

### 1.1 The floating "+" button sits on top of the content, on every screen

**Fixed, and the diagnosis in this heading was half wrong.** Every screen *does*
reserve space: scroll to the bottom of any of them and nothing is under the +.
What I had actually seen was the + passing over content mid-scroll, which is
what a floating button does, plus two real faults. The real faults: on Groups
it sat on the "New group" tile at every scroll position the screen has, so two
plus-circles overlapped - the + is now hidden on Groups and on Account, where
what you add is a group, not an expense, and its own + is already on screen.
And on Today the card's "Overall balance" line finished 33px inside the +'s
band at rest, so the phone layout above it was tightened and the + now floats
just clear of the bar rather than well above it.
The FAB is fixed above the tab bar, but no screen reserves space for it. On
Today it covers the "Overall balance" pill and the two summary tiles; in
Activity it covers the last row; in a group it covers an expense row; on Groups
it lands exactly on the "New group" tile's own "+", so two plus-circles overlap
and the screen looks broken.

**Fix:** one rule — give the scrolling container `padding-bottom` of about
`calc(tab-bar height + FAB height + 24px)`. One change, five screens fixed.

### 1.2 The activity cards cover the header controls

**Fixed.** On phones the stack was pinned 8px from the top, which is inside the
header. It now starts below the header, each card clears itself after 6.5
seconds, and at most three are up at once instead of five.
When several things change at once, the notice stack in the top corner sits over
the flag switcher, the refresh button and your account avatar. Until you dismiss
them one at a time, you cannot switch currency sides or open your account. I hit
this immediately on load with three groups arriving.

**Fix:** move the stack below the header, or inset it so the header's right-hand
controls stay clear; and auto-dismiss after ~6s instead of requiring a tap each.

### 1.3 The group name is truncated far too early

**Fixed.** The title was not clipped - the controls on the right were taking
236px of a 355px bar and leaving it 45. Inside a group on a phone the flag
switcher now steps aside (you are already on one side; switching would throw
you out of the group) and so does the connection light, which in there was
already down to a bare dot and is reported in words by the bar underneath.
"Montreal & Quebec" now has 164px and needs 164.
In a group's sticky header, "Montreal & Quebec" renders as "Mo…" with most of the
bar empty. The title is being clipped at a width much narrower than the space
available.

### 1.4 Theme names and their descriptions run together

**Fixed.** Both were inline spans. They are blocks now.
Settings → Appearance reads **"Warm**Cream and apricot", **"Purple**Borahae 💜",
**"Red**Ember 🔥". A missing separator — they need a space, a middot, or the
description on its own line.

### 1.5 You are called by your full name in one place only

**Fixed.** "You paid Kalai".
"Payments recorded" shows *"Abilash KJM paid Kalai"*. Everywhere else the app
says *"You paid Kalai"*. Pick one — "You" — and use it everywhere you appear.

### 1.6 The reminder noise you reported
Still open. Every reminder path I traced sends exactly one email and one push,
to one person, for the net amount — and payments you have already recorded *do*
reduce that amount, so the four you paid are definitely being subtracted. The
extras are a different kind of message arriving in the same batch. I need the
first few words of two of them to name the right file.

---

## 2. UI — what to change

### 2.1 Tap targets below the 44×44 minimum

**Fixed.** The small round buttons in the top bar, the quiet text links and the
little action pills keep the size they are drawn at and carry an invisible
44x44 pad that catches the tap. The filter chips grew for real, because a pad
would have been clipped by the row they scroll in. Nothing on any screen is
under 44 now except the bare `<input>` inside the search box, whose own frame
is 46.
Measured on the group screen. Apple's and Google's floor is 44×44 / 48×48; these
are all under it:

| Control | Size |
|---|---|
| Back | 38 × 38 |
| Refresh | 32 × 32 |
| Group settings (…) | 32 × 32 |
| Your account | 38 × 38 |
| Side switcher | 72 × 38 |
| Filter chips (Everyone / You / Kalai …) | 32 tall |
| "Open full list" | 20 tall |
| "Pay" button in the plan | 46 × 28 |
| Search field | 23 tall |

The small ones cluster in the header, which is exactly where a thumb is least
accurate. Raise them to 44 with padding — the visual size can stay as it is.

### 2.2 The group tiles are unreadable for the first second

**Fixed.** 600ms from invisible with 60ms a tile became 340ms from 45% opacity
with 34ms a tile, capped at six.
The rise-in animation on the Groups screen starts the tiles so pale that the
names and amounts cannot be read at all. For a second it looks like a loading
failure rather than an entrance. Start them at a higher opacity, or shorten it.

### 2.3 "Add an expense" is permanently open at the top of every group

**Fixed.** Folded to a single 62px row - it was 320 - that opens on a tap and
puts the cursor in the amount. The expenses now start near the top of the
screen.
It takes a full screen before the expense list begins, so the thing you came to
see — what was spent — is two scrolls down, and it duplicates the FAB that is
already on screen. Collapse it to a single tap target and let the list lead.

### 2.4 Expense rows always show every member's share

**Fixed.** The breakdown is a switch beside the search box, off by default and
remembered on this device. With it off the row still says "your share $75.00".
Useful once, noise every other time. Four members means five lines per expense;
the list gets very long very fast. Show the row, reveal the split on tap.

### 2.5 The amount on the Activity month header is ambiguous

**Fixed.** "spent in total".
"DECEMBER 2026 — $1004.15 spent" is the group's whole spend, but it sits on a
screen that otherwise speaks in *your* share. Label it: "spent in total" vs
"your share".

### 2.6 Smaller things

**All four fixed.** The date control is given the sheet's own type, colour and a
proper picker button; the sideways rows fade at the edge, and only while there
is something past it; the graph's amounts went 11px to 12.5 and its names 11.5
to 13, both in full-strength ink. The Pay card's placeholder went from 38%
opacity to 66% and its sub-line to 86%.

One more thing turned up while fixing the graph: on a phone the "You" face at
the bottom of "Who pays whom" was drawn 114px below the box the drawing is
given, straight on top of the first line of the payment list under it. The
drawing now measures how far its lowest face reaches and takes that much room.
- The date field in "Record a payment" is the raw browser date control, which
  looks nothing like the rest of the sheet.
- The horizontal chip rows (Visualize filters, group filters) cut off at the
  right edge with no fade or arrow to say they scroll.
- The "Who pays whom" graph labels and amounts are very small at phone width.
- The UPI card preview on Pay has grey placeholder text on dark green — very low
  contrast, and it is the first thing you see on that tab.

---

## 3. Product gaps

### 3.1 The other currency side is invisible

**Fixed.** Today now carries a fourth figure under the three summary tiles:
"₹3,070.00 outstanding - on the India side, 1 group", and tapping it switches
sides. It shows whenever the other side has a group at all, and says
"Nothing outstanding" when that side is square.
With a rupee group and two dollar groups, the Groups screen says "ACROSS 2
GROUPS", the totals say "Totals on the Canada side", and the rupee group is
nowhere — no count, no badge, no hint it exists. If Today says "Everything is
settled" while ₹3,070 is outstanding one tap away, the app has told you something
untrue in the only place most people look.

**Fix:** a badge on the side switcher when the other side has anything
outstanding, and a line on Today: "₹3,070.00 outstanding on the India side".

### 3.2 A payment can only be the full amount or half

**Wrong - there is nothing to fix.** Full and Half are quick buttons beside a
number field you can type any amount into. I mistook the shortcuts for the
whole control.
"Record a payment" offers *Full $33.87* and *Half $16.93* and nothing between.
Real part-payments are any number. Let the amount be typed.

### 3.3 No receipts
There is nowhere to attach a photo of the bill. For a trip, this is the single
most-requested thing in every app of this kind — it settles arguments about what
an expense actually was.

### 3.4 No recurring expenses
One of my test groups is a flat with internet and hydro. Those arrive every
month and have to be typed every month.

### 3.5 Search is per group
The search box lives inside a group. "Where did that $90 go" is a question you
ask across all of them.

### 3.6 No export
There is a print stylesheet but no CSV or shareable summary. At the end of a
trip people want a statement they can send to someone who does not use the app.

---

## 4. What I would build next

None of these are built. They are the list for whenever you want them.

In the order I would do them:

1. **Receipt photos on an expense.** Highest value per unit of work, and the
   thing that makes a shared-expense app feel trustworthy rather than clever.
2. **One payment that clears a person across every group.** The card already
   nets per person; the settle sheet still makes you record it group by group.
   Record it once, split the record behind the scenes.
3. **Recurring expenses**, with a monthly reminder to confirm rather than silent
   auto-posting — the flat case, solved.
4. **A trip close-out.** "End this trip" → a final statement: who paid what, who
   owes whom, one tap to record every settling payment, and a page you can send
   to the group. This is the moment the app's whole job pays off and right now
   it just... stops.
5. **Budget per group**, with the spend bar you already draw on Visualize. "We
   said $800 for Montreal; we are at $771."
6. **A proper reminder policy**, once 1.6 is diagnosed: one reminder per person
   per day, the choice of what it covers, and a visible "last reminded" so
   nobody sends two.

---

## What I could not test here

The harness runs in memory with no Firebase rules, so none of this covers:
sign-in, invites and joining, the database's own permission rules, real push
delivery, offline queueing and reconnection, or anything the Vercel mailer does
on a live schedule. Those need the real app with two accounts.
