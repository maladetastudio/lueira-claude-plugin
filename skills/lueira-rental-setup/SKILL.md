---
name: lueira-rental-setup
description: Set up rental equipment with its products, sizes, individual units, barcodes and packs, and check opening hours and stock when a rental cannot be booked. Can publish and delete rental products.
---

Rental has four levels. Create them in this order, and check what exists first so you do not duplicate it:
1. Product (`list_rental_products`, `create_rental_product`): what is rented, such as "Adult skis". It holds the category, VAT type, price and online store visibility. Take category, brand and season ids from `list_categories`, `list_brands` and `list_seasons`.
2. Variation (`list_rental_product_variations`, `create_rental_product_variation`): the sizes or models of that product. Optional.
3. Unit (`list_rental_product_stock_items`, `create_rental_stock_items`): each physical item, in one location (`list_locations`) and, when the product has sizes, in one variation.
4. Pack (`create_rental_bundle`, then `create_rental_bundle_item` once per slot): several products rented at one price, such as skis, boots and poles.

Products and variations need `products:write` or `inventory:write` depending on the tool; if one is missing from your tools, a permission is missing. A SKU has at most 64 characters, and a product SKU must be unique in the business.

Units and barcodes. `create_rental_stock_items` creates up to 500 units per call, in one of two ways:
- `quantity`: identical units without their own tag.
- `units`: one entry per unit with its `internal_id` (the business's own tag, up to 64 characters), `barcode` (up to 128, unique in the account) and `status`. Use this when the user has a list of numbers or labels.
One barcode already in use refuses the whole call: find what has it with `get_barcode` and ask. If the answer to a creation never arrives, list the units before trying again, or you will create them twice. To retire a unit, set `status` to SOLD or IN_MAINTENANCE with `update_rental_stock_item`. Deleting it cannot be undone, stops its printed barcode from working and does not check bookings.

Packs. Each item is a slot ("Skis") and `product_ids` lists the products that can fill it, in order of preference: automatic assignment tries them first to last. The price belongs to the pack, not to its slots. Check that each slot has at least one active product with units in the sizes customers ask for.

Prices. A product has a flat price per hour, day or session, or a schema with a price per duration. Change them with `update_rental_product_pricing`, not with `update_rental_product`. Rental prices do not change by date. See lueira-pricing.

Opening hours. `get_rental_opening_schedule` returns the days and hours for pick-up and return, up to 62 days per call. It is read-only and the same for every center: the member changes the hours in the admin, in the rental settings.

When a rental cannot be booked online, check:
- The product or pack is active and not DISABLED (lueira-online-store explains visibility).
- The date and time are inside the opening schedule, and the pricing schema allows that start time (`start_times` of the duration).
- There is stock: with `enforce_stock_limit` on and no unlimited stock, the size needs a unit that is AVAILABLE and not booked on those dates. SOLD and IN_MAINTENANCE units do not count.
- Automatic assignment: `enforce_stock_limit` on with `is_auto_assign_enabled` off makes the store refuse every booking of the product. Turn both on, or neither.
- The schema has at least one duration.
Some of these settings may not be returned when you read the product: say which ones you could not check and that the member can see them on the product page of the admin.
A list of units says nothing about a date. Use `list_rental_orders` with `active_from` and `active_to` to see what is out.

New products and packs are not sold online until you set `online_store_visibility` to VISIBLE. Do it only when the user asks and prices, VAT type, units and photos are ready. Deleting a product, variation or pack does not check future rentals: look at `list_rental_orders` first, name the record and get the user's yes.
