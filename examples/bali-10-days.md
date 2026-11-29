# Example: auditing a 10-day Bali and Nusa Penida plan

This is a real run of the skill, shortened and with personal details removed. Names, exact dates and hotel names are replaced with descriptions. Prices are in AUD at the time of the run.

**Input:** an 8-page itinerary PDF built by an earlier AI chat that added every stop the traveller named. 10 days in January (wet season), 2 adults plus a third adult who joins some days. Land 15:00 on day 1, fly out 15:00 on day 10. Hotels already booked: a pool villa near Ubud (6 nights), a hillside resort on Nusa Penida (2 nights), a hotel near the airport (1 night). Self-drive rental car for days 1 to 7.

**Prompt:** "Review my itinerary."

Labels the skill used on every number: **[C]** checked on the web, **[E]** its own estimate (+30% for peak, night, mountain roads or rain), **[PDF]** copied from the input and not verified.

---

## Verdict

**Not workable as written. Workable with changes.** Biggest problem: days 2 to 5 are 15h20 of self-driving, four heavy days in a row, with a 5:00 start and several returns after dark. Fix it with a hired driver and a re-sequence. That costs about the same as the rental car.

## Findings (failures only, 4 of 17 shown)

1. **Self-driving load (rules: 3 h a day, no more than 2 heavy days in a row, driver if over 4 h or before 6:00).**
   20h30 of self-driving across days 1 to 6.
   Fix: hired driver on the long days, airport pickup on day 1, harbour transfer on day 7. Drop the rental car and the International Driving Permit.
   Cost: driver and transfers A$280-520 [C rate, E hours]. Saves rental, fuel, parking and permit, A$475-525. Net: saves up to A$245, or costs up to A$45 more.
   Honest note: hours in the car stay about the same. What changes is who drives, when, and the order.

2. **Day 1: self-drive after dark on arrival day, only 60 min from landing to the rental desk, three drives.**
   Airport to Ubud is 1 to 2.5 h, plus about 30 min in the wet season [C]. Realistic arrival 18:30-19:00, after sunset. The plan then went out again to a night market.
   Fix: private transfer from arrivals. Dinner at the villa. Night market moves to day 2.

3. **Day 3: five major stops (limit 3), a night drive, a 4-hour meal gap.**
   The plan said Uluwatu to Ubud takes 1h20 leaving at 19:10. Free-flow is 52 min, typical 1h15-2h, and 2.5-3 h between 16:00 and 19:00 [C]. Planned at 1h40 [E].
   Fix: drop one sight (kept as the swap if the sea cancels parasailing), leave Uluwatu after the jam, snack at the temple.

4. **Gates of Heaven (Lempuyang): queue evidence much worse than the plan's 30-60 min.**
   Google Maps 4.0 from 12,897 reviews, below the 4.3 threshold. Web reports of 1.5 to 4 h queues; one Reddit thread says 3-4 h.
   Kept because the traveller named it, with a cut rule: take a queue number at 07:00; if the wait is over 90 min, skip the photo and move on.

## One corrected day

### Day 6: east (Lempuyang and Besakih), the one early start

| Time | Plan | Travel leg | Cost (A$) |
|---|---|---|---|
| 04:15 | Wake. Breakfast box. | | |
| 04:45 | Driver to Lempuyang | 2h15 [E; C about 2 h from Ubud] | |
| 07:00 | Arrive. Sarong. Take a queue number. Shuttle up. | 10 min shuttle | 5-10 + 4-5 shuttle [PDF] |
| 07:10-09:00 | Queue and Gates of Heaven photo | | |
| 09:00 | Shuttle down. Second breakfast at a warung. | 10 min | |
| 10:00 | Drive to Besakih | 1h15 [PDF] | |
| 11:15-12:30 | Besakih. Pay only at the official counter; agree any guide fee first. | | 6-14 [PDF] |
| 12:30-13:30 | Lunch with a view | | |
| 13:30 | Drive back to the villa | 1h30 [E] | |
| 15:00-18:30 | Pool, massage, pack for the island. Dinner 18:30. Bed by 21:00. | | |

**Cut rule:** if you are still at the Lempuyang gate at 09:30, skip Besakih and be back by about 13:00.

**Reality check:** about 5 h driving as a passenger; about 1 h walking and stairs; 04:45 to 15:00, so agree a fixed driver price with no overtime; 2 major stops. Most likely wrong: a long queue and cloud over Mount Agung. The next day is a travel day (rule met).

Moved here from day 4 so the 5:00 start follows a light day and comes before a travel day.

## Crowd checks (sample)

| Place | Google Maps | Booking.com | Trip.com | Reddit | Verdict |
|---|---|---|---|---|---|
| Pool villa near Ubud | 4.4 from 731 | 8.9 from 92 | 8.8 from 51 | no threads | Meets thresholds. No lift: ask for a ground-floor villa. |
| Hillside resort, Nusa Penida | not checked | 8.5 from 678 | 9.2 from 208 | no threads | Meets thresholds. Thin walls: ask for a room with no room above. |
| Hotel near the airport | not checked | **7.7 from 637** | 8.5 from 268 | no threads | Below the 8.0 threshold. Kept for one night near the airport; check bedding on arrival. |
| Ulun Danu Beratan | 4.6 from 53,127 | n/a | blocked | 1 thread, no complaints | Best before 09:00; the plan arrives at 13:00 to keep the swing in the morning. Trade-off stated. |
| Nusa Penida roads | n/a | n/a | n/a | **4 threads: rough and slow (pattern)** | Supports the driver and the +30% road allowance. |

"Not checked" means the site blocked automated reading. No rating was guessed.

## Changes made and not made

Made (the traveller can overrule any):
- Dropped the rental car; hired driver on long days, airport pickup, harbour transfer.
- Cut one sunset temple that repeated another sea-temple sunset and added about 3 h of driving.
- Cut one sight on day 3 (kept as the swap). Removed a snorkel spot that appeared on two days.
- Moved a sunset seafood dinner from day 6 to day 9, where the hotel is 15-25 min away instead of a 2 h round trip.
- Moved the 5:00 start day so it follows a light day and comes before a travel day. Reversed the north loop so the swing is in the morning.

Not changed:
- The booked hotels and the flights.
- Sights the traveller named (Besakih, parasailing, the ATV, the Kecak show, the manta snorkel).
- Ticket and meal prices from the input. They were not verified.

## Status

- **Decided:** driver instead of rental car; the day order above.
- **Changed this time:** 17 findings applied; Reddit added two small tips (harbour taxi touts, temple fee demands).
- **Still open:** today's exchange rate, fast-boat timetables, live maps times for the long legs, the driver's fixed price for the 10-hour day.

Confidence: 75%. To reach 100%: live maps times for days 3, 5 and 6, the boat timetable, and the driver's written quote.
