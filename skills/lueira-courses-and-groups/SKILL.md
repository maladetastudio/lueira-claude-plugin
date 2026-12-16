---
name: lueira-courses-and-groups
description: Build and maintain courses (cursillos) with their criteria, groups, days, capacity and per-session instructors, in the order that keeps existing bookings safe. Can publish a course to the online store and delete courses, groups and days.
---

A course (cursillo) is a multi-day lesson sold for a season. Each participant joins a group and books a number of days. The groups come from segmentation criteria (for example age ranges and levels): 2 age values times 3 levels gives 6 groups. Read what exists first: `list_courses`, `get_course` (settings, groups with their criterion values, a summary of the days), `list_segmentation_criteria`.

Set a course up in this order, checking the result of each step:
1. Criteria and their values: `create_segmentation_criterion` (ENUM takes named values such as levels, RANGE takes numeric ranges such as ages with a unit, BOOLEAN takes yes or no) then `create_segmentation_criterion_value`. Criteria are never deleted: set `is_active` to false to stop using one. A criterion's type cannot change.
2. The course: `create_course`. It is created active and with online store visibility DISABLED unless you set it, so it is never sold online by accident. Only change the visibility when the user asks for the course to be on sale.
3. `set_course_criteria` chooses which criteria split the course. It does not change groups.
4. `generate_course_groups` syncs the groups to every combination of the selected values. A group whose combination is still selected keeps its id and settings.
5. `generate_course_sessions` adds days: one session per chosen weekday from the season's first to last date, in the tenant's timezone. Days that already have a session are skipped, so running it again is safe.

Pricing: a course in CALENDAR pricing mode is priced by the season of the booked dates, from a course pricing calendar (see the pricing skill if available). Changing a course's season dates does not move existing days.

Capacity is set on the course (`update_course`: a fixed maximum and/or an instructor ratio, both applying to every group) plus an optional cap per course day across all groups (`set_course_sessions_max_participants`, up to 100 days at once). Groups and group sessions carry no capacity of their own. A cap may be set below what is already booked: existing bookings stay and no new one fits until the day frees up. Check `get_course_occupancy` (capacity, booked and starting that day, per group column) before and after.

Instructors are assigned per group session, never on the course or the group: `list_course_group_sessions`, then `set_course_group_session_instructors`, which REPLACES the list with exactly the ids given (an empty list removes all). Crew and deleted instructors are refused and overlaps with other bookings are NOT blocked, so check `get_course_group_instructor_availability` (days left without a usable instructor) and `list_instructor_course_sessions` first. `set_course_group_session_participant_instructor` picks who looks after specific participants and only accepts an instructor already on that session.

Be careful with edits. `update_course` replaces whole lists (price matrix, addons, document templates) and replaces capacity and forms as a block: send the complete value, read the course first, and say what you are replacing. Changing the start or end of one group's session moves the course day itself, so it affects every group scheduled that day.

Deletes are guarded for a reason: a group, a session or a day cannot be deleted while it has active bookings, and deleting a course keeps its bookings without cancelling them. Always name the exact course, group or day and get the user's yes before any delete; never delete to get past a refusal.

This skill does not create or change bookings: `list_course_bookings` gives groups, participant counts, days and price, without names. Use `generate_course_briefing` for the participants of one group session (staff only).
