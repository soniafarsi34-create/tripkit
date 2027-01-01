# TRIPKIT 4.0 — Product direction and market notes

Research checked: 1 January 2027. This is a product hypothesis, not proof of product-market fit.

## 1. The specific user problem

A traveller may search Google Flights, but Google explicitly says airlines decide the extent to which they participate in its flight results. A missing result therefore does not prove that there is no flight: it can be a coverage/participation issue, a date/schedule issue, or a stale/limited result.

Official Google Help:
- https://support.google.com/faqs/answer/2760166?hl=en

Ryanair has its own search and discovery products:
- Ryanair Fare Finder: https://www.ryanair.com/it/it/fare-finder
- Ryanair Timetable: https://www.ryanair.com/it/it/lp/timetable
- Ryanair Discovery (Google Play): https://play.google.com/store/apps/details?id=com.ryanair.discovery
- Ryanair Discovery (App Store): https://apps.apple.com/gb/app/ryanair-discovery/id6569239073

Ryanair Discovery already supports searching cheapest fares across multiple departure/destination airports and map areas, date ranges, trip duration, currency and passengers. Its Google Play listing reported 500K+ downloads and an August 2025 update at the time checked. Therefore, a new product cannot credibly claim that multi-airport discovery alone is unique.

A separate independent site, RYsearch, also describes direct and one-stop Ryanair connection search, but its page describes a narrower set of preset geographic corridors:
- https://www.3210.ie/

## 2. A promising data route

Ryanair's public MCP documentation describes a read-only service at:
- https://services-api.ryanair.com/mcp-server/mcp
- Docs: https://services-api.ryanair.com/mcp-server/docs

The documentation lists tools for:
- searching routes from an airport;
- finding active airports and drawing route maps;
- finding connecting flights and layovers;
- cheapest one-way and round-trip offers across date ranges;
- exact-date flight search;
- a booking-link handoff to Ryanair.

The server docs say no authentication is required and describe the data as live/read-only. However, the docs do not by themselves prove that a third-party commercial app has permission to redistribute/display the data, nor that browsers on every origin can call the endpoint (CORS). TRIPKIT includes a client-side experimental integration and a fallback to Ryanair's official search. The live browser call has not yet been end-to-end verified on iOS.

Ryanair's Terms of Use say the Ryanair website is the only authorised site to sell Ryanair Group flights; price comparison sites may apply for a written licence to access flight, price and timetable data. The terms also prohibit commercial automated extraction/screen scraping. Before a commercial launch, obtain written confirmation/licence covering the intended API use, caching, display, refresh rate and booking links:
- https://www.ryanair.com/gb/en/lp/legal/terms-of-use

## 3. What TRIPKIT should do differently

The proposed wedge is not simply “another cheap flight finder”. It is a journey decision tool:

1. **Multi-airport search:** choose several airports within an acceptable travel radius, include custom IATA codes and search a date window.
2. **Direct + self-connect discovery:** show direct flights, then optionally show one-stop Ryanair combinations with layover and total travel time.
3. **True door-to-door cost:** flight + airport transfer + baggage + seat + local transport + other predictable costs.
4. **Transfer risk label:** clearly distinguish an airline-protected itinerary from two separate self-transfer tickets. Never imply that a self-connect is protected.
5. **One-click handoff:** booking takes place on Ryanair's own site; TRIPKIT never pretends that a flight is reserved.
6. **Share the actual plan:** travellers can share a route/date card or activity invite, not just a generic profile.

## 4. Social and daily habit: do not clone Facebook, Tinder and Duolingo

The product thesis is:
- Tinder-like discovery, but for a concrete activity or route rather than endless profile swiping;
- Facebook-like groups, but centred on a real plan with date, location and cost;
- Duolingo-like daily practice, but focused on useful phrases for the user's upcoming destination.

The beta contains local activity cards, shareable crew cards and a small daily phrase quiz with XP/streak. It does NOT yet have a public user database, profiles, chat, identity verification, real matching or push notifications. Those require a backend and product-safety work before launch.

Adjacent products already exist:
- SociaTrip positions itself as a travel-buddy network with destination/date overlap, trip chats and meetups: https://sociatrip.com/
- Travel Buddy markets verified travellers, matching, chat and group trips: https://play.google.com/store/apps/details?id=com.beatravelbuddy.travelbuddy

Therefore, the differentiated concept should be **route-first social matching**: opt in to show a specific route/date, meet for one leg or activity, and keep exact location private by default.

## 5. Other product ideas worth testing

| Idea | Repeated pain | Why it could spread | Main obstacle |
|---|---|---|---|
| Door-to-door flight cost comparator | A €19 flight becomes expensive after transfers and bags | Easy to share a better total-price result | Reliable fares and ancillary data licences |
| Route-first travel crew | Solo travellers want company for one activity/leg | Every shared itinerary can invite another person | Cold-start network, safety and moderation |
| Group decision link | Friends cannot settle dates, places, budgets in chat | Every organiser sends a link to the group | Must be faster than a WhatsApp poll |
| Everyday micro-learning | People want a five-minute daily learning habit | Streaks, progress and social challenges | Competitive category; content quality |
| Real-time trip disruption helper | Missed connections, cancelled transfers and unclear next steps | High urgency and strong word of mouth | Live status data and liability/accuracy |

## 6. What “works” means before launch

The current release is a working PWA prototype for local planning, cost calculations, shareable cards and the daily quiz. It is not yet a production travel marketplace or public social network.

Before spending money on a backend, test one narrow cohort:
- 30–50 travellers who frequently use low-cost flights;
- measure whether searches lead to official booking clicks;
- measure if users share route cards with at least one other person;
- measure whether they return for a second flight search;
- measure daily quiz completion and 7-day return.

Only build cloud accounts, chat and public matching after the small test shows repeat use. The success target is repeat usefulness, not feature count.

## 7. Recommended sequence

1. Validate multi-airport Ryanair search and official booking handoff, including CORS and permission/licensing.
2. Add one-stop connection risk scoring and true door-to-door costs.
3. Launch a private beta for route cards and activity invites, with reporting/blocking and privacy controls before public discovery.
4. Add daily phrase lessons and streaks; later build richer language content if people return.
5. Obtain API/data licensing and partner agreements before monetising flight data or selling bookings.



## TRIPKIT Together 5.0 — New build

The working beta now includes a **Universal Plan Link** creator. It supports dinners, aperitivi, running, day trips, study sessions, workouts and free-form plans. Organisers can include date/time, city, indicative budget, capacity and a newline-separated list of poll choices. The app creates a self-contained URL fragment carrying the plan. Invitees can open the same plan and share an RSVP and selected poll option back to the organiser via the device share sheet.

This is deliberately **not described as live collaborative voting**: there is no cloud database, account system or server-side vote aggregation yet. Responses are sent manually (e.g. through WhatsApp). This avoids inventing a social network with fake users or pretending static-hosted data syncs across devices.

The next validation step is to test whether an organiser can create a plan, send the link to two people, and receive responses with little friction. If that repeated loop works, a backend can add shared voting counts, identity, comments and group chat with moderation, reporting and blocking.
