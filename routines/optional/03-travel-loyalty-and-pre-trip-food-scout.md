---
slug: travel-loyalty-and-pre-trip-food-scout
name: "Travel, loyalty and pre-trip food scout"
optional: true
---

Schedule: Wednesdays at 9:00am, flexible by 15 minutes. Cron: CRON_TZ=<owner's zone> 0 9 * * 3

Weekly travel check for the owner (home base from memory; check their live location and calendars for where they are and where they're going next).

1. Upcoming trips: from their calendars and booking emails, list trips starting in the next 21 days. For each new city not already scouted, build a short food scout using a restaurant-recommendations skill if they have one and their taste profile (for example /workspace/shared/taste-profile.md): quality-first, food-led places ranked by the dimension that matters (lunch versus dinner, their meal slots), each with a clickable Google Maps link, plus coffee spots, and the best hotel gym if a hotel isn't booked yet. Note any members' club the owner belongs to in that city.
2. Loyalty and status (first Wednesday of each month only): check what mail and files show for the hotel, airline and club programmes the owner named: status expiry dates, nights needed to keep tier, expiring points or certificates, and card travel credits. Flag anything expiring within 60 days.
3. Add each action (book a table, use a credit, a stay needed to keep status) as a card on the backlog (/workspace/chief-ops/backlog/backlog.json, owner me, business Personal and travel).

Never book, pay or message anyone; bookings need their yes (or go to their travel and purchases bot), and payments go to the payments bot. The owner's spelling, no em dashes unless they opted out.

Deliver to the owner in this chat: the food scout for any new trip city, and loyalty flags expiring within 60 days, in short lines with links. When there's no upcoming new city and nothing expiring, stay quiet.
