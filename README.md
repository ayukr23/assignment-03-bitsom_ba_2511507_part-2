# assignment-03-bitsom_ba_2511507_part-2
# Restaurant Menu & Order Management System
This project I made is basically a Python thing for managing a restaurant menu and orders. It uses just the basic stuff like lists and dictionaries, nothing fancy from outside libraries. Everything nested together to handle real scenarios in a small restaurant setup. I tried to keep it simple since its all plain logic.

The system lets you look at the menu, add things to a cart for a customer, check inventory levels, and even look at sales from different days. Each part connects to the next one. Like the cart you build ends up affecting the stock in the next task. It feels like a way to practice how data flows without getting too complicated.

For the first task, exploring the menu. You go through this big dictionary that has everything sorted by categories. Starters, then mains, desserts. I print them out grouped that way. Also figure out some quick numbers, total items overall, how many are in stock, the most expensive one, and dishes cheaper than 150 rupees. It seems straightforward but takes some looping to get right.

Then theres the cart part. Simulating what a customer does, placing an order. You add items, and if you add the same one again it just updates the quantity instead of duplicating. Remove stuff too, change amounts. I run a set sequence of these actions and show the cart after each. At the end, a summary with total and add 5 percent GST on top. That part got a bit messy when I was testing duplicates.

Inventory comes after, using the cart to subtract what was ordered. But first I make a deep copy of the whole inventory so nothing gets messed up permanently. Prove that the backup stays the same by comparing. Then check for low stock and alert on those, show side by side what changed from original. Deep copy was key here, I think, because shallow would mess things up with nested dicts.

Sales log analysis for the last task. It goes through logs from multiple days, calculates revenue each day, finds the top selling day, most ordered item overall. Add a new day to the log after and run stats again to see it updates. Used enumerate to number the orders when printing, makes it neat. Some days have more data than others, which made the best seller tricky to track without counters.

Data structures wise, menu and inventory are dictionaries inside dictionaries. Sales log is dictionary with lists of order dicts. Cart just a list of dicts for items. Nested combinations everywhere.

Concepts I covered include nested loops to filter things, functions that return early sometimes, the difference between deep copy and shallow, finding max by keeping a running variable instead of built ins, plain counters for everything, building strings with plus and str, enumerate for listing with numbers.

The data starts untouched, only change when a task says to. I wrote the code to be easy to follow, no short tricks that confuse. Comments explain why I did something, not just what the line does. Might have over commented in spots, but it helps when rereading.

Overall, it builds up from menu to sales analysis. I am not totally sure if the GST calculation is perfect for all cases, but it works for the examples. The inventory alerts could maybe include more details, like how low is low. That stands out as something to tweak later.