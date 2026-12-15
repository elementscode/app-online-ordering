![Online Ordering: The pickup menu a customer sees, with dish photos, prices and the customer's cart.](.github/online-ordering.png)

# Online Ordering

An open source online ordering system for a restaurant, with a pickup menu, card checkout, a kitchen board and a sales dashboard. Use the online ordering system as it is, or ask an AI agent such as Claude Code for each change your restaurant needs.

**[Run the online ordering system on your machine](https://elements.dev/apps/online-ordering)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Order page.** Customers browse the menu by category, choose options for each dish and add dishes to a cart. They pick up as soon as possible or at a time slot from the day's hours.
- **Card checkout.** Customers pay by card with Stripe before the order reaches the kitchen. The server prices the cart from the database, so the browser cannot change a price.
- **Order status.** Each customer gets a status page for the order, from received to ready for pickup, with the pickup time and the restaurant's address.
- **Kitchen board.** Kitchen staff see paid orders in New, Preparing and Ready columns with a timer on each. A staff member moves an order to the next column with one button, or undoes the move.
- **Sold-out items.** Staff mark a dish sold out for the rest of the day. The order page stops offering the dish, and the dish returns the next day.
- **Menu and hours.** The owner adds and edits dishes, prices and photos, hides dishes, and sets the opening hours for each day. A change appears on the order page after the owner saves it.

## Elements

You continue building the online ordering system with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This online ordering system is built with these parts of Elements:

- **Live tables.** Orders and menu items update on the kitchen board, the dashboard and the order page when anyone changes them.
- **Sign-in and sessions.** The owner and the kitchen staff sign in with their own accounts, and the owner pages are closed to kitchen staff.
- **Jobs.** A background job sends the receipt after an order is paid.
- **Email.** The receipt email lists the items, the total and the pickup details.
- **RPC functions.** The browser calls server functions directly to price a cart, start checkout, sign in and save the opening hours.
- **Migrations.** SQL files define the tables and the sample menu, orders and hours, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
