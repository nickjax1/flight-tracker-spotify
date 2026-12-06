# Flight Tracker: Spotify sign-in return page

Spotify only sends people back to secure (https) web addresses after they sign in, and the
Flight Tracker display only has a plain local address like `http://192.168.1.42`. This tiny
GitHub Pages site bridges the two:

1. The display's settings page sends you to Spotify to sign in. It includes the display's
   local address in Spotify's `state` value.
2. Spotify sends you back to `https://nickjax1.github.io/flight-tracker-spotify/callback/` with a one-time code.
3. `callback/index.html` passes that code straight to `http://<display address>/spotify/callback`.
   It only ever forwards to home-network addresses (10.x, 172.16–31.x, 192.168.x, or `*.local`).
4. The display trades the code for a Spotify token using PKCE, so no secret is stored here or on the display.

Nothing is saved or sent anywhere else. The page needs no build step.

## Setup

- In the Spotify Developer Dashboard, add this redirect URI to the app exactly:
  `https://nickjax1.github.io/flight-tracker-spotify/callback/`
- Turn on GitHub Pages for this repo: Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.
