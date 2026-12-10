# TODO 12 · Test Log and Reflection

Name: ____________________  Section: ________  Date: ____________

Device or emulator used (name and API level): ______________________
Does it have a map app? (yes / no / tested both): ______________________

## Self-check result

LabSelfCheckTest: ___ / 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila |Opened Event Details and it showed the title, seats, and National University Manila |Yes |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 |Showed Seats: 0 |Yes |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form |Error showed "Enter an event title" |Yes |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form |Error showed "Enter a whole numer of 0 or more" |Yes |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form |Error still show the same |Yes |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled |Showed "Seats Unavailable" and "Venue unavailable". The maps button is also disabled. |Yes |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open |Google Maps opened with a search for National University. |Yes |

Screenshots attached (file names): ______________________

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> I used an explicit Intent to open Event Details because the screen is inside the app and the EventDetailsActivity is the class. 
> The venue uses an implicit intent because the app doesn't know which map app will be used. It only describes the action and the geo: location, and Android finds an app that can handle it. If none exists, the ActivityNotFoundException is caught and the app shows a Toast instead of crashing. 
> For the seats, the default is -1, so if someone enters 0 it shows "Seats: 0", but if nothing was sent it shows "Seats unavailable".
