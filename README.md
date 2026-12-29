# Campus Lunch (prototype)

A simulated prototype for Swiggy's Food for Thought Challenge 2.0. It is a single HTML file, no install needed.

Prototype Vedio Link :- https://drive.google.com/file/d/1thuD1cJOnJDrOO3ep1KPJMxUUaqIGJoX/view?usp=drivesdk

## The idea

Students at a college pre-book lunch for a fixed slot (for example 1:35 pm) in the Swiggy app. Swiggy groups all orders from the college into one batch and one trip to a single pickup point, so food arrives hot at the lunch break.

- Booking locks at 10:30 am. After the lock, a cancellation does not reduce the discount tier for others.
- Even a single order is delivered.
- Pre-booking fee falls as more students book: 5% for 1-5 orders, 4% for 6-14, 3% plus a 10% group discount at 15+ (the discount is assumed to be kitchen-funded).

## What the prototype shows

- **Student tab:** pick a slot, choose food, see the live count and fee tier, pay (simulated), get the "hot at 1:35 pm" timeline.
- **Kitchen tab:** locked order count, start-cooking time, prep list.
- **Rider tab:** one trip, one drop point.
- **Swiggy tab:** trip cost per order falls as the batch grows (use the slider).
- **Swiggy Food MCP panel:** shows real Food MCP tool names (search_restaurants, get_restaurant_menu, update_food_cart, apply_food_coupon, place_food_order, get_food_delivery_status). Proposed tools that do not exist yet are marked "proposed": campus_slot_batch, jit_prep_alert.

## How to run

1. Download `index.html`.
2. Open it in any browser.
3. Also USE the  Live Link*

## Notes and limits

- All data is sample data. MCP calls are **simulated**; no real order is placed and no Swiggy account is used.
- Numbers on the Swiggy tab are illustrative. Trip cost uses the Rs 70.80 delivery fee of one real test order as a proxy, and Rs 140 average order value is an assumption.
- Built with plain HTML, CSS and Java Script.

## Team

- **Team name:- SyntaX6
- **Team Member :- Bhavna Yadav, Tanvi Vyas, Ashish Sahu, Aditya Lodhi
