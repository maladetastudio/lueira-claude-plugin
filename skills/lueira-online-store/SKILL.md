---
name: lueira-online-store
description: Organise the online store (menu, catalog groups, product visibility, blocked days) and find out why customers cannot see or book something. Changes show to customers straight away.
---

Reads need `products:read` and changes `products:write`. A change here is live as soon as the tool succeeds, so say what customers will see and get the user's yes before you publish, hide or replace anything.

Visibility: products, packages, courses and rental packs have `online_store_visibility`. VISIBLE is listed and bookable, HIDDEN is not listed but can be booked by anyone with its link, DISABLED cannot be opened or bought. New products start DISABLED unless you set it (a new shop product is always DISABLED). Change it with the update tool of that product type. An inactive product is never sold. Activities (`get_activity`, `update_activity`), lesson levels (`list_lesson_levels`, `update_lesson_level`) and locations (`get_location`, `update_location`) have their own online store switch; `get_center` shows the one of a center.

Catalog groups are pages of the store at `/catalog/{slug}`. Read `list_catalog_groups` and `get_catalog_group` first. A MANUAL group holds the items you pick and a RULE group fills itself, for example every rental product of a category. The four system groups (school, rent, shop, pass) are locked.
1. Try the definition with `preview_catalog_group`: it counts what the store would show and warns about items that are not sold online.
2. `create_catalog_group`. It is published by default; send `is_published` false to prepare it first.
3. For a MANUAL group, `set_catalog_group_items` with the complete ordered list: it replaces the previous one.
4. Add the group to the menu. `set_online_store_navigation` REPLACES the whole menu, so read `get_online_store_navigation`, add your entry and send every entry back, each with its `is_visible`. An empty group is never shown.

Blocked days: a day lock hides group and private lessons on given dates, for the whole day or a range of start times. Use `list_online_store_product_blocks`, `create_online_store_product_block`, `update_online_store_product_block` and `delete_online_store_product_block`. Group packages that include a blocked product are blocked too. It does not cancel bookings and does not affect rental, shop or courses. An update replaces each list it receives, so send every date you want to keep.

Why can't customers book? Ask for the product, the date and time, the language and the number of people, then check in this order and stop at the first cause that explains it:
1. Visibility and state: the product is active and not DISABLED (HIDDEN explains "I can't find it").
2. Something to book: a group lesson needs a future session (`list_group_lesson_sessions`), a course needs days and open groups (`get_course`, `get_course_occupancy`).
3. Blocks: `list_online_store_product_blocks` for that product or for all products, on that date and time.
4. Cut-off: the session's `cut_off_seconds` wins over the product's, and the product's over the business setting. With none set, a group or private lesson cannot be booked online on the same day. A value of 0 allows booking until it starts. A course has its own cut-off.
5. Places: free capacity on the session, and `get_group_lesson_session_available_seats` when the lesson uses material or a boat.
6. Minimum participants: the store refuses a booking when the people already booked plus the new ones stay below the minimum. The first small booking of an empty session fails while staff can still add it.
7. Price: a group lesson session needs its own price or a pricing schema with prices. A private lesson priced by calendar needs a season on that date (`list_private_lesson_calendar_days`) with a price for that number of people and duration. A course or package needs a price for that exact number of people and days. See lueira-pricing.
8. Instructor: private lessons always need one, and group lessons and courses do when the product requires an available instructor (a group session that already has one is fine). An instructor counts only when they are active, teach that activity, speak the language booked, work in that center and declared availability covering the whole lesson. Check with `get_available_instructors` for the exact activity, language and times, then `list_instructors` and `list_instructor_availability` to see which condition fails.
9. Instructors already taken: an instructor assigned to a group lesson session is busy for that time even when the session has no bookings, so empty sessions with instructors assigned in advance can leave nobody free for private lessons. Look for overlapping sessions with `list_group_lesson_sessions` (`instructor_id`) and `list_instructor_course_sessions`. Offer to take instructors off the empty sessions; never do it without a yes.
10. Rental: opening hours and stock, see lueira-rental-setup.

Name the cause and the record that shows it. If a setting is not returned by any tool (the business cut-off, for example), say you could not check it and where to look in the admin instead of guessing. If nothing explains it, report what you ruled out.
