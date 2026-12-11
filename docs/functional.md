# Functional documentation

What JOYRIDR does, from the point of view of the people using it. For how it is built see [architecture.md](architecture.md) and [technical.md](technical.md).

## The idea

JOYRIDR is like Uber or Bolt, except that the rider books a **joyride**: time in someone's sports car or supercar. Drivers list their cars, riders find cars near them, book a time slot, pay in the app and meet the driver.

## Roles

| Role | Can |
|---|---|
| **JoyRider** (rider) | Browse cars nearby, book rides, pay, chat with drivers, cancel, review the ride. |
| **JoyDriver** (driver) | List cars (each needs admin approval), set a weekly schedule and time off, set a base location and service radius, confirm or decline requests, start and complete rides, chat with riders, review riders. |
| **Admin** | Approve or reject cars, verify drivers, see all rides and cars, handle reports, ban users. |

A user picks rider or driver when signing up. Admins are set up by the team.

## Accounts

- Sign up with email and password; log in; reset a forgotten password with a 6-digit code sent by email.
- Profile: name, username, profile photo, phone number.
- Phone numbers are shown to the other side only while a ride is confirmed or in progress.
- Delete account (Profile): open rides are closed with the usual refund rules and personal data is removed.
- Block a user (no more bookings or chats between the two) and report a user, car, review or message.

## Drivers and cars

- **Cars**: make, model, year, colour, category, transmission, horsepower, 0–100, top speed, seats, description, licence plate, photos, and a price per hour (€).
- A new car is **pending** until an admin approves it; only approved, listed cars appear to riders. The driver is notified of approval or rejection.
- **Schedule**: a weekly schedule of working hours, plus one-off time off. Times are in the driver's time zone (default Europe/Zagreb).
- **Base location and service radius** (10/25/50/100 km): where the driver starts from, and how far they will drive to pick a rider up.
- **Accepting rides**: a driver can pause new bookings.

## Finding and booking a ride

1. **Explore** shows cars near the rider, nearest first, with a green dot when the driver still has a free slot today and "Available tomorrow 10:00"-style hints otherwise. Exact driver addresses are never shown here.
2. The rider opens a car, sees its details and the driver, and taps to book.
3. **New ride**: pick a day, a duration (30 min – 4 h) and a free start time. Times come from the driver's schedule minus time off and other rides, on a 30-minute grid, at least 2 hours ahead and at most 60 days ahead.
4. **Meeting point**:
   - *Pick me up* — the driver comes to the rider's current location, which must be inside the driver's service radius.
   - *I'll come to the driver* — the driver's base address is revealed once the ride is confirmed.
   - *Agreed location* — an address typed by the rider, which either side can change later.
5. The price (price per hour × duration) is shown on the request button. The rider pays with card or Apple Pay; the money is **held, not taken**.
6. The ride is now **requested** and the driver is notified.

## Ride lifecycle

| Status | Meaning |
|---|---|
| Awaiting payment | Booked, payment sheet not finished. The slot is held for 15 minutes. |
| Requested | Paid (held). Waiting for the driver. |
| Confirmed | Driver accepted. The money is taken now. |
| In progress | The driver started the ride (possible from 30 minutes before the start). |
| Completed | The driver finished it, or it was completed automatically 60 minutes after its booked end. |
| Declined | The driver said no. The hold is released. |
| Expired | Not paid in time, or the driver didn't answer within 24 hours (and never later than 1 hour before the start). The hold is released. |
| Cancelled | Cancelled by the rider, the driver or the system. |

- Drivers get a reminder before a request expires.
- A confirmed ride that the driver never starts is cancelled after its booked end and the rider is refunded in full.

## Cancellation and refunds

- Rider cancels a **requested** ride: the hold is released, nothing is charged.
- Rider cancels a **confirmed** ride at least 24 hours before the start: full refund. Later: no refund (the driver kept that time free).
- Driver cancels: always a full refund.
- The app shows the consequence before the rider confirms a cancellation.

## After the ride

- Both sides can leave a review (1–5 stars and a comment). The other side is notified.

## Chat

- Riders and drivers can message each other from a car or a ride. The inbox shows unread counts. Blocked users can't chat.

## Notifications

In-app notifications (bell icon, with an unread badge) are created for:

| Event | Who is notified |
|---|---|
| Ride requested (paid) | Driver |
| Request about to expire | Driver |
| Ride confirmed / declined | Rider |
| Ride cancelled | The other side (both when the system closes it) |
| Ride expired | Rider and driver |
| Ride started / completed | Rider |
| Meeting point changed | The other side |
| New review | The person reviewed |
| Car approved / rejected | Driver |

Tapping a notification about a ride opens that ride.

## Admin

- Review pending cars (approve / reject with a reason), verify drivers.
- See all rides (filterable) and all cars.
- Review reports: dismiss, remove the content, or ban the user. A ban closes the user's open rides with refunds.
