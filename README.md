# ScreenView Cinema

**See the screen from your seat before you book.** ScreenView is an interactive cinema booking demo. Explore a 3D auditorium, compare sightlines from individual seats, and take a sample booking through to a downloadable ticket.

## Open the demo

Download [index.html](./index.html) using GitHub’s **Download raw file** button, then open the downloaded file in your browser. The artwork, 3D renderer, and QR code generator are bundled into the file, so the demo works offline without a build step or an account.

## Try the seat view

1. Choose **Explore the auditorium** on the home page to go straight to the seat map. For the full booking flow, choose a film, branch, date, and showtime first.
2. On desktop, hover over a seat to see the screen from its position. On a phone, tap a seat to open its preview. With a keyboard, focus the map and use the arrow keys to move between seats.
3. Compare **A6** near the front, **I6** near the back, and **A1** at the front left. Watch how the screen fills the frame and check the distance, side angle, and upward viewing angle. The measurements use the demo hall’s geometry.
4. Click an available seat on desktop or choose **Select seat** in the mobile preview. Choose **Review order** when you’re ready.

Browsers with WebGL can render the auditorium in 3D. A 2D perspective preview is available when WebGL is unavailable.

## Demo checkout

Review the seat prices and booking fees, enter a sample email address, and complete the simulated payment to download a demo ticket. The payment screen also lets you simulate a declined payment and retry. Films, showtimes, prices, and seat availability are sample data. Checkout makes no charge and sends no email.

## Customize the cinema

Edit the `CFG` object in `index.html` to change the cinema name, branches, movie lineup, showtimes, prices, or hall dimensions. The seat map and viewing angles use the same hall configuration.
