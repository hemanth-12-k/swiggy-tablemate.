# TableMate — Swiggy-inspired campus dining prototype

A React + Vite interactive frontend concept for Food for Thought 2.0. The original experience and Campus Hub modules are retained, with three additional interactive Campus Hub features.

## Run locally
1. Install Node.js 18 or newer.
2. Extract the project ZIP.
3. Open a terminal in the extracted project folder.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the local URL printed by Vite.

To create a production build, run `npm run build`.

## Existing experience retained
- Responsive Home, Food, TableMate, Dineout and Offers navigation.
- Restaurant discovery, search, filters, favourites and table-request demo.
- Cart, quantity controls and checkout simulation.
- TableMate dining plans and campus profiles.
- Campus Hub group-order room, split bill, craving poll, food events, mood matching, leaderboard and rewards.
- Food Genie chatbot, profile/location controls, notifications and mobile navigation.

## New Campus Hub features

### 1. Food Radar
- Campus map-style overview with selectable restaurant pins.
- Restaurant cards with food imagery, ratings, indicative prices, distance, availability, crowd level and estimated wait.
- Sort controls for nearby, less crowded, lowest wait, budget-friendly and highest rated.
- Refresh action changes the simulated crowd and wait data.
- Details view and Order Now actions use the existing cart.

### 2. Swiggy Food Rescue
- Surplus meal listings with original/discounted prices, discount percentage, quantity selector, pickup point, freshness note and pickup countdown.
- Reserve Meal confirmation and cart integration.
- Running savings, rescued-meal and estimated waste-prevention totals.
- Food Hero achievement state and an empty state after all sample listings are reserved.

### 3. Food Democracy
- Create a named food poll, add options, share/copy its room code and join the sample room by code.
- Vote and change a vote while the poll is open; sample participant votes and vote-share bars are shown.
- Simulated three-minute countdown, close-poll action, winner announcement and Food Genie-style result explanation.
- Order Together routes the winning choice into the existing group-order area; poll history stores previous winners.

## Demo data and limitations
This remains a frontend-only prototype. Crowd levels, wait times, availability, surplus inventory, pickup windows, participant counts and votes are simulated locally. Poll sharing/joining works only in this browser prototype; it is not a multi-user real-time service. Food Genie analysis is simulated decision support. No real restaurant POS, backend, authentication, student messaging, payments, food reservations or Swiggy APIs are connected. Cart checkout remains a demo and no payment is collected.

Some food images are loaded from Unsplash over the internet, so image availability depends on network access.
