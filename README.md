# IRCTC Redesigned

A responsive redesign of the [IRCTC train search page](https://www.irctc.co.in/nget/train-search). The booking form sits over an illustrated railway landscape, with popular routes just below it.

## Try a journey

1. Select **Bengaluru → Chennai** under **Popular routes** to fill both stations.
2. Use the swap button to reverse the journey.
3. Choose a travel date and class. Enable **Flexible dates** to include the next two days.
4. Select **Search trains** to compare sample departures and fares. Turn on **Available seats only** to hide waitlisted options.

## Run locally

Download the repository and open `index.html` in a browser. No package installation, build step or API key is required.

The page uses HTML, CSS and vanilla JavaScript. The landscape and train are inline SVG. To change the route cards or sample fares, edit the `routes` array in `index.html`. Its first three entries appear on the homepage.

## Demo limits

This is an independent design concept. Schedules, fares and seat availability are simulated locally. The page does not issue tickets or process payments. For live information and bookings, use [IRCTC](https://www.irctc.co.in/nget/train-search).
