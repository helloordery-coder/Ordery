# Ordery

Installers for Ordery, the till for Windows 10 and 11 touchscreens: https://ordery.co.nz

Download **Ordery.msi** from the newest version in [Releases](../../releases). Every feature is free for 30 days on each computer; after that Ordery needs a licence. Card payments go through your Shift4 (formerly Smartpay) terminal, and they are real payments.

By installing Ordery you agree to its [terms of use](https://ordery.co.nz/terms.txt).

This repository only holds installers; the source code is not public.
---

# User manual

The same guide is in Ordery itself: tap **Help** on Home or on the sign-in screen.

**Contents**

1. [Install and set up](#1-install-and-set-up)
2. [Sign in and out](#2-sign-in-and-out)
3. [Pair the card terminal](#3-pair-the-card-terminal)
4. [Take an order](#4-take-an-order)
5. [Take payment: cash or card](#5-take-payment-cash-or-card)
6. [Split the bill](#6-split-the-bill)
7. [When a card payment doesn't finish](#7-when-a-card-payment-doesnt-finish)
8. [Refund or void an order](#8-refund-or-void-an-order)
9. [Check the card terminal](#9-check-the-card-terminal)
10. [Pay later, discounts and sold out](#10-pay-later-discounts-and-sold-out)
11. [Orders, reprints and the day report](#11-orders-reprints-and-the-day-report)
12. [Team, menu, printer and settings](#12-team-menu-printer-and-settings)
13. [Backups, licence and help](#13-backups-licence-and-help)

## 1. Install and set up

**You need:** a PC or all-in-one touchscreen with Windows 10 or 11 (64-bit) and an internet connection. A receipt printer installed in Windows and a second screen for customers are optional. Card payments need a Shift4 (Smartpay) terminal with SmartConnect.

1. Download **Ordery.msi** from the newest version in [Releases](../../releases) and open it. Had the beta on this computer? Uninstall it first in Windows Settings › Apps; your menu and orders stay. If Windows asks you to confirm, choose **More info › Run anyway**.
2. Open **Ordery** from the Start menu or the desktop.
3. The first time, setup walks you through it (about three minutes; you can change all of it later in Settings):
   1. Tap **Get started**.
   2. **About you**: your name and an admin password of at least 8 characters. Keep it somewhere safe.
   3. **Your receipt**: the shop's name, address and phone, **Registered for GST** with your GST number, and a last line such as a thank-you. The preview shows the receipt as you type.
   4. **Your team**: **Add my PIN** for yourself, and your staff (or add them later).
   5. Tap **Finish setup**, then **Go to Home**.
4. Home shows **Finish setting up** until a printer is chosen, the team is added and the demo menu is replaced with yours. For the menu, tap **Replace** beside **Your menu**: import a menu file, start empty, or change the demo. Or email photos of your menu to hello.ordery@gmail.com and we'll make it for you, free. Then [pair the card terminal](#3-pair-the-card-terminal).

## 2. Sign in and out

- **Staff:** type your **Staff No.**, then your **PIN**. You're signed in as soon as the last digit goes in.
- **Owner:** tap **Admin sign-in** and type the admin password.
- **Sign out** when you finish. The till also signs out by itself after 5 minutes with nothing touched, but never in the middle of a card payment.
- 5 wrong PINs lock you out for 15 minutes. A manager can tap **Unlock** on the **Team** page.
- **Change PIN** is at the top of Home. Forgot your PIN? Ask a manager for a new one.
- Forgot the admin password? Tap **Forgot password?** and send the code shown to your provider; the reset code they send back works once, within 3 days.
- **Exit**, top right of Home or the sign-in screen, closes Ordery.

## 3. Pair the card terminal

Pair once. After that, card payments and refunds go to the terminal with the amount already on it; nobody types the amount on the terminal.

1. On Home, tap **Settings**, then **Payments**.
2. Beside **Card terminal**, tap **Pair**.
3. On the terminal, start pairing. It shows a pairing code. (No code? The pairing window in Ordery says where to find it in the terminal's menu.)
4. Type the code into **Pairing code** and tap **Pair**.
5. **✓ Paired** shows, and the terminal's screen shows SMARTCONNECT and Online. Tap **Done**.

- **✗ Not paired**: the code changes each time. Check it and try again.
- The pairing code is only used to pair: Ordery doesn't keep it.
- Changing to another terminal, or a payment says the terminal isn't paired with this till? Tap **Unpair**, then **Pair** with a new code.
- **Unpair** stops sending payments to the terminal. Unpair it on the terminal too, under POS INTEGRATIONS.
- Renamed the shop? Payments keep working; the terminal shows the old name until you **Unpair** and **Pair** again.

## 4. Take an order

1. On Home, tap **Take orders**.
2. Tap an item to add it. If it has options (a size, a milk), pick them and tap **Add**. **Note** is for the kitchen ("extra hot").
3. When the order is complete, tap **Charge** under it.

- Tap a line to change it: **−** and **+** change how many, the pencil changes options and note, the bin takes it off.
- **+ Custom item** adds something not on the menu at a price you type.
- **Clear** empties the order. **A−** and **A+** make the menu smaller or bigger.
- If the power goes off, the order you were taking is still there when the till starts again.

## 5. Take payment: cash or card

Every payment starts with **Charge** under the order; the button shows the amount.

1. Tap **Charge**. Its window shows the order on the left and the money on the right.
2. At the top, choose **Dine in** or **Takeaway** (dine in unless you change it), and tap **+ Table or name** if there is one. Both print on the dockets and the receipt.
3. Pay:
   - **Cash:** take the money, tap **Cash**, then **OK** once you have it (**Back** if not).
   - **Card (purchase):** tap **Card**. The amount goes to the terminal and the customer pays there. The till waits up to 60 seconds, counting down; the order can't change meanwhile.
4. A bar at the bottom of the screen says **Paid**. Dockets print for the counter and the kitchen. Tap **Print last receipt** if the customer wants a receipt. The customer's EFTPOS receipt prints from the terminal.

What the till does with each card result:

| On the terminal | In Ordery |
|---|---|
| Approved | **Paid** bar; the payment is recorded |
| Declined | **Not charged** bar at the top with the reason; nothing recorded. Ask for another card and tap **Card** again, or take cash |
| Cancelled | **Not charged**: cancelled on the terminal; nothing recorded |
| Terminal offline | **Not charged**: the terminal is offline, check it's on and connected; nothing recorded |
| No answer in 60 seconds | See [When a card payment doesn't finish](#7-when-a-card-payment-doesnt-finish) |

- An order of $0.00 (all of it free) is recorded as paid without going to the terminal.
- A surcharge or tip added on the terminal is recorded with the order, and shown on the receipt and in the day report.
- No terminal paired? Take the payment on the terminal first, then tap **Card**.
- If a message says the payment wasn't recorded, don't take the money again: just tap **Card** or **Cash** again.

## 6. Split the bill

Tap **Charge**, then one of the ways to split under **Card** and **Cash**. Every part can be paid by card or cash, until the order is fully paid.

**By item** (each person pays for what they had)
1. Tap what the first person had in the list on the left. Tap a line again for more of it.
2. Tap **Card** or **Cash**. That part is paid and leaves the order.
3. Pick for the next person, and so on, until it's all paid.

**Equally** (everyone pays the same)
1. Tap **−** or **+** for how many people.
2. Tap **Card** or **Cash** for each person in turn ("Person 2 of 4"). The last person pays the few cents left over, so it adds up.

**Amount** (part cash, part card, or any amount each)
1. Type this payment on the keypad (2, 0, 0, 0 is $20.00). **Rest** fills in all that's left.
2. Tap **Card** or **Cash**, then the next amount, until nothing is left.

- A declined card leaves the rest as it was: tap **Card** again, or take cash. With Amount, **Change amount** lets you type another.
- **End split** goes back to paying it all in one go, until someone has paid.
- Once someone has paid by Equally or Amount, the order must be paid in full (not saved for later), and nothing can be taken off it.
- Payments already made are kept even if the power goes off.
- In **Orders**, parts paid by item show as 1/3, 2/3 and so on. **Reprint receipt** prints one receipt for all parts; **Print this part** prints one.

## 7. When a card payment doesn't finish

Sometimes the till can't tell whether the card was charged: the terminal didn't answer in 60 seconds, someone tapped **Stop waiting**, or the power went off or the till restarted while the customer was paying. The order is kept, nothing is recorded, and no other card payment can start until it's sorted out. After a restart, the order panel says *The last card payment never finished. Tap Charge to check it.*

1. Look at the terminal's screen first.
2. Tap **Charge**, then:
   - **Check payment** asks the terminal how it ended. Approved for this order's amount: it's recorded by itself. Declined: nothing is recorded, so take payment again.
   - **Approved: record it** only when the terminal shows it was approved and **Check payment** can't get an answer.
   - **Not paid: carry on** when the terminal shows it was declined or cancelled.

- **Card approved · not recorded yet** means the card was charged but the till couldn't save it. Tap **Paid on terminal: record**. Never charge the card again.
- Refunds work the same way: **Check refund**, **Refunded on terminal: record**, **Not refunded: forget it**.

## 8. Refund or void an order

Managers only. **Refund** gives money back, for an order of any day. **Void** is only for an order rung up by mistake today.

**Refund**
1. Tap **Orders**, then the order, then **Refund**.
2. Choose how many of each item with **−** and **+**, or **Select all**.
3. Choose why: Customer request, Made incorrectly, Long wait, Charged in error or Other.
4. Tap the red button, such as **Refund $5.50 to card**.

- **Card, terminal paired:** the refund goes to the terminal, which asks for the merchant refund card and PIN, then the customer's card. The till waits up to 60 seconds.
- **Declined or cancelled** on the terminal: nothing is recorded. Check the merchant refund card and PIN and try again.
- **Cash:** give it back from the drawer.
- **Paid by card and cash:** choose **Card** or **Cash**; it can't be more than was paid that way.
- A refund slip prints for the customer. The refund comes off the takings of the day it's given.

**Void:** open today's order, tap **Void**, then **Void** again. It comes off today's takings and can't be undone; it gives no money back.

## 9. Check the card terminal

If card payments fail, check the terminal from the till:

1. **Settings › Payments**.
2. Beside **Get terminal status**, tap **Check**.
3. **✓ Terminal status: READY** means the till can reach the terminal and it's ready. Otherwise it says why.

It isn't needed before taking payments; Ordery never checks the terminal before a payment.

## 10. Pay later, discounts and sold out

**Pay later** (turned on by a manager in **Settings › Payments**)
1. Tap **Charge**, then **Pay later**, type the table or name and tap **Save for later**. The kitchen gets its dockets.
2. To pay, tap **Orders › Unpaid**, open the order, add anything new, then **Charge**.

**Discounts:** **Discount** under the order takes a percent or dollars off the whole order; tap a line, then **Discount**, for one item (**Free** gives it away). Staff can give up to the shop's limit, set in **Settings › Payments**.

**Surcharge** (public holidays): in **Settings › Payments**, turn on **Surcharge** and set the percent with **−** and **+**. Every order, card or cash, gets it as its own line. Turn it off when the day is over.

**Sold out:** press and hold an item, then **Sold out today** or **Sold out until further notice**. Press and hold again for **Back in stock**.

## 11. Orders, reprints and the day report

- **Orders** lists the day's orders, newest first. **‹** and **›** change the day; the magnifier searches by number, name, item or staff member.
- Tap an order for **Reprint receipt** or **Reprint dockets**.
- **Cashing up:** in **Orders**, tap **Day report**. Check **Cash** against the drawer and **Card** against the card terminal's own end-of-day totals: Card includes terminal surcharges and tips, with card refunds taken off. **Print** prints it.
- **Insights** on Home shows takings over time, best sellers and busy times.

## 12. Team, menu, printer and settings

- **Team** (on Home): **Add team member** with a name, Staff No. (1–9999), role and a PIN of 4–6 digits. Staff take orders and payments; managers can also refund, void, change the menu and settings, and see takings.
- **Menu:** on the order page, tap **Edit menu**, tap a tab, section or item, change it on the right and **Save**. **Done** when finished. Past orders keep the names and prices they had.
- **Printer:** **Settings › Printing › Printer › Change**. **Print dockets** turns kitchen dockets on or off.
- **Customer display:** plug in a second screen and tap **Show** when asked. Not asked? Turn it on in **Settings › Display**.
- **Look:** **Settings › Display** for theme, full screen or window, and performance.
- **Shop details** (owner only): **Settings › Account** for what prints on receipts.

## 13. Backups, licence and help

- **Backups:** the till copies everything to the backup folder once a day. It keeps this week's copies, and Sunday's from each of the last 10 weeks. Keep that folder off the till, on a USB stick: **Settings › Menu & data › Backups › Change folder**.
- **Clearing practice data:** at the foot of **Settings › Menu & data**, a manager can clear the demo menu, and the owner the team and themes. Practice orders can be cleared until the till has a licence. When the first licence arrives, Home asks the owner what to clear from the trial, for a week. After that orders stay, as the law wants sales kept for 7 years.
- **Licence:** Ordery takes orders free for 30 days. To keep going, open **Settings › Account › Licence**, copy the device code and send it to us at hello.ordery@gmail.com, then paste what they send back and tap **Use this licence**. Nothing to install again: your menu and orders stay. The till needs the internet once every 30 days.
- **Help:** staff, ask your manager first. Managers and owners, contact your provider through https://ordery.co.nz with what you were doing, what the message said, and the device code from **Settings › Account › Licence**.
