# Notes

## Explain one fix

The double-booking check only tested whether the new booking's start date was inside an existing booking. That missed cases where the new booking started before an existing booking but still overlapped it. I changed the overlap check to the standard inclusive range check: two bookings overlap unless one ends before the other starts.

## Show the failure

Original code wrongly allowed Canon DSLR Camera from 2026-01-09 to 2026-01-12; the fixed code blocks it because it overlaps the existing 2026-01-10 to 2026-01-15 booking.

## AI use

I used AI(Codex + Obisidian) to help inspect the small codebase, identify the likely bug locations, and keep the fixes focused. The changes were checked by reviewing each changed code path and running Flask test-client requests to confirm that overlapping bookings are blocked, same-day rentals are charged for one day, and maintenance equipment is hidden and cannot be booked.
