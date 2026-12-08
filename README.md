# Meè & U website, version 3 (skinn.in style home, Instagram-style videos)

Extra: the Watch and shop section opens Instagram-style videos with a tagged product and Add to bag. Set the video (mp4 URL) and ig (reel link) fields in the RL array; the bag opens as a side drawer.

Open index.html in a browser. Images are in /images.

What works: home, shop with filters and sorting, product pages, bag (saved in the browser), checkout form, order confirmation, about, contact, policies.

What is demo only and must be replaced before going live:
- Products, prices and copy live in the P array near the top of the script.
- Checkout does not take real payment. Connect Razorpay and verify every payment on your server before marking an order paid. Read prices from your database, never from the browser.
- Orders, admin panel, stock, shipping and email need a backend (for example WooCommerce, or Supabase with your own API routes).
- Add your Meta Pixel snippet in the head. The code already calls fbq for ViewContent, AddToCart, InitiateCheckout and Purchase.
- Replace the WhatsApp number (WA constant) and the [placeholders].

New in version 3:
- Home: rotating hero, category tiles, shop by scent, new arrivals, Watch and shop reels, Instagram grid, email signup.
- Video viewer: progress bar, Follow, Bag with live count, Like, Go to post (opens the reel link), Share, Sound (when an mp4 is set), tagged product with Add to bag, swipe up or down for next video.
- To go live with videos: in the RL array set video (mp4 URL) and ig (reel link) for each reel, and replace [handle] and the IG constant.
