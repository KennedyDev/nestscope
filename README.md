# NestScope: rent prices around you

A mobile-first web app. It follows your GPS as you drive or walk and shows average rents for studios and 1, 2 and 3 bedroom apartments in the area you're in. Zoom in and every named building is labelled on the map. Tap a building to see:

- prices for a studio or 1, 2 or 3 bedrooms (area average, plus the live range in that building when live listings are on)
- the top 5 rentals in that building, with photos, linking straight to the listing on Bayut
- one-tap searches for that building on Bayut, Property Finder and dubizzle
- Navigate and Google Maps buttons

## Put it online (about 2 minutes)

GPS only works when the app is opened from a secure https link, so host the folder:

1. Go to https://app.netlify.com/drop
2. Drag this whole folder (or the zip) onto the page.
3. Netlify gives you a link ending in `.netlify.app`. Sign up (free) to claim the site. Unclaimed sites are deleted within an hour.
4. Open the link on your phone, allow location, then use "Add to Home Screen" so it opens like an app.

To update it later, drag the new folder onto your site's Deploys page in Netlify.

## Turn on live building listings (optional)

1. Create a free account at https://rapidapi.com
2. Subscribe to the free Basic plan of "Bayut API" by Happy Endpoint: https://rapidapi.com/happyendpoint/api/bayut14 (900 requests a month)
3. In the app, tap the gear icon, paste your X-RapidAPI-Key and tap "Save and test".

The key is stored only in the browser where you paste it. Each new building uses about 2 requests. This is a third-party data service, not run by Bayut, so check its terms before making the app public. For a public launch, move the key to a small server so visitors don't need their own.

## Map

The map comes from OpenFreeMap, which needs no API key and has no usage limits. If a phone can't draw vector maps, the app switches to standard OpenStreetMap tiles automatically.

## Files

- `index.html`: the whole app
- `manifest.webmanifest` and the `icon-*.png` files: home-screen icon and app name

## Data

Area averages are yearly asking rents from each area's Bayut page (listings from the last 6 months, checked December 2026). Dubai areas also show the average of leases registered with the Dubai Land Department. The figures are in the `D` table near the top of the script in `index.html`. Building names come live from OpenStreetMap.
