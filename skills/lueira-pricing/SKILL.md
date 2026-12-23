---
name: lueira-pricing
description: Set up and change prices for group lessons, private lessons, packages, courses and rental, with schemas, calendars and seasons, including prices that depend on the group size. Changes apply to live prices.
---

Every price is an integer in minor units (cents) with a currency. Ask for missing prices; never invent them. Reads need `products:read` and changes `products:write`. First find how the product is priced now, because each type has its own model:

| Product | Priced by |
|---------|-----------|
| Group lesson | A pricing schema (FLAT or TIERED) or one flat price per session |
| Private lesson | A pricing calendar (people x duration, per season) or a flat hourly rate |
| Group lesson package, course | Its own matrix (people x sessions or days) or a pricing calendar with seasons |
| Private lesson package | One price, or a matrix of people x hours |
| Rental product or pack | A duration schema, or a flat price per hour, day or session. Rental has no price by date |

Shared prices: a schema or a calendar is used by every product that points at it. Before you edit one, find the products that use it and say that all of them change. To change one product only, create a new schema or calendar and attach it to that product.

Group lessons. FLAT has one price per participant type (Adult, Child): `create_group_lesson_pricing_schema`, then `add_group_lesson_pricing_items`. TIERED has a price per person for each group size: `add_group_lesson_pricing_tiers`, with bands that neither overlap nor leave gaps. Bookings are priced from the session, not from the product: `set_group_lesson_product_pricing` sets the product, and sessions that already exist keep their own price or schema until you change them with `update_group_lesson_sessions`. Tell the user which future sessions still have the old price.

Private lessons. Prefer a calendar: `create_private_lesson_calendar`, `create_private_lesson_calendar_season` with `pricing_matrix` (or `time_ranges` when the price depends on the time of day), `set_private_lesson_calendar_days` to give each selling date a season, then `set_private_lesson_product_pricing`. A date with no season cannot be booked, and neither can a number of people that has no price. A lesson costs the shortest configured duration that covers it.

Packages and courses. Packages: `set_group_lesson_package_pricing`, with `create_group_package_calendar`, `create_group_package_calendar_season` and `set_group_package_calendar_days` for calendar mode. Courses: `update_course` (`price_matrix`, or `pricing_mode` CALENDAR with `pricing_calendar_id`), with `create_course_pricing_calendar`, `create_course_pricing_calendar_season` and `set_course_pricing_calendar_days`. In calendar mode consecutive days in the same season are priced together, and the blocks are added up. A cell applies only to that exact number of people and days, so list every combination on sale, including the short blocks left when a booking crosses two seasons. To reuse package prices for courses, `clone_group_package_calendar_to_course_calendar` makes a copy.

Rental. `create_rental_pricing_schema` takes one total price per duration (for example 1 day, 3 days) and a price per extra day. Attach it with `update_rental_product_pricing`, or with `update_rental_bundle` for a pack.

A price that depends on the group size. Users often ask for an extra that is added by itself, such as "a supplement if there is only one person" or "10 more from the fifth person". Extras cannot have that condition: an addon has one price and the customer chooses it. Put the difference in the price instead:
- Private lesson: in the matrix, give each number of people its own total.
- Group lesson: use a TIERED schema with one band per group size.
- Course or package: use a different price per number of people in the matrix or in each season.
Explain this option, show the resulting table and ask before creating it.

Replacing and deleting:
- Sending `pricing`, `pricing_matrix`, `time_ranges`, `pricing_ranges` or `price_matrix` replaces the whole set. Read the current values, change what was asked and send everything back.
- `set_*_days` tools take single dates and ranges with optional weekdays, up to 800 dates per call.
- Deleting a private lesson calendar or season does not check what uses it: products lose their price and dates stop being bookable. Deleting a rental schema sends its products back to their flat price. Course and package calendars refuse to be deleted while in use.

Afterwards read the prices back, show them as a table with the currency, and check that every selling date has a season. New prices do not change orders already made: this server cannot edit orders.
