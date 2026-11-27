# Understanding the report

The report (window or HTML export) starts with a table of contents and then lists the blocks of the file. The names follow the European regulation (see [Regulations and links](Regulations-and-links)).

## Daily activity graph

Each day is drawn on a 0–24 h scale (UTC):

| Colour | Meaning |
|---|---|
| Green | Driving |
| Yellow | Work |
| Black | Availability |
| Red | Break / rest |
| Orange | Short break |
| Purple | Unknown |

Under each graph, the list of **activity changes** gives the time, the activity, the slot (driver or co-driver), whether the card was inserted, and the raw data.

## Monthly timesheet

For every month, a **Timesheet** table gives the driving, working, rest and available times, with a **Summary** row at the end.

## Other sections of a driver card

| Section | Content |
|---|---|
| Card identification | Card number, issuing country and authority, validity, holder |
| Driving licence information | Number and issuing country of the licence |
| Driver activity data | The daily records: date, distance, activity changes |
| Vehicles used | Registration plates, odometer values, first and last use |
| Places | Where the daily work periods started and ended |
| Events and faults | Recorded events (for example overspeeding, card conflict) and faults, with their time and vehicle |
| Specific conditions | Ferry/train crossing, out-of-scope periods |
| Control activity data | Last roadside control |
| Card download | Last download of the card |
| Certificates | Card and certification authority certificates |

Empty event, fault and specific-condition slots are not listed.

## How much data is on the card?

A driver card holds between 5548 and 13780 bytes of activity data. For most drivers this is about one year of records (a real card read with this version contained 484 days), and fewer days if the activity changes very often.

## Limits

- The signatures of the data blocks are **not verified**: ReadEsm only reads and displays the data.
- The report is not an official document and must not replace the legal printouts or a download made by an authorised body.
