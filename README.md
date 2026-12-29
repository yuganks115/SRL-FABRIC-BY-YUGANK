# SRL FABRIC

Extract the complete ZIP and open `index.html`. To host the site, publish the extracted directory with `index.html` at the root. No installation or build step is needed.

## Project map

| Path | Contents |
| --- | --- |
| `index.html` | Home with all twelve products and links to each category |
| `*.html` at the project root | Shop, collections, categories, Contact, Help, About, Policies, Account, Wishlist, Cart and Checkout |
| `products/` | One detail page per product with descriptions, specifications and review forms |
| `assets/` | Logo, icon, product illustrations, fonts and licences |
| `css/style.css` | SRL FABRIC colours, typography, spacing and component styles |
| `js/animation.js` | Existing animation code with GSAP and ScrollTrigger |
| `js/main.js` | Local print preview and CAPTCHA demo for the print and contact forms |

## HTML, Bootstrap and custom CSS

Each page loads Bootstrap 5.3.8 CSS from the jsDelivr CDN followed by the site's only local stylesheet, `css/style.css`. The browser needs internet access to fetch Bootstrap. Only pages with Custom Prints load the Bootstrap 5.3.8 JavaScript bundle from the CDN for the preview carousel.

Use the `:root` block in `css/style.css` for the brand colours, fonts and spacing. The responsive grid uses `container-fluid`, `row` and `col-*`. For example, the shop uses `col-6 col-lg-4` for product cards. The local stylesheet preserves the original 1000px switch to three products per row. All existing GSAP and ScrollTrigger animations stay in `js/animation.js`.

## Home hero

The three WebP photos in `assets/images/srl-*.webp` rotate every 3.5 seconds with a 1.05-second crossfade. Edit `interval` and `fade` in the hero block near the start of `js/animation.js` to change the timing. The original WebP images are decoded before the switch. Supported browsers cache the cropped image and soft background together at the current gallery size. The CSS layout also works without the canvas cache. Previous and next controls support clicks, taps and arrow keys. With reduced motion enabled, the controls switch the images manually. The first photo stays visible when JavaScript is unavailable.

The heading, subtitle and both links are a single block in `index.html`. In `css/style.css`, the three slide classes control framing. On portrait screens the products sit above the text, leaving both links clear of the bottom navigation.

## Inner page banners

The original 20 inner pages and the sample confirmation use local WebP images in `assets/images/` named `*-banner.webp`. The original eight product pages reuse a matching collection image in a shorter header. The category titles and breadcrumbs are real HTML. The photo is decorative.

All banner styles are in the photo-heading section of `css/style.css`. Each cover class sets the crop for its image. If replacing an image, check the area around the logo at mobile widths and keep the left side dark for the title. The new images are illustrative brand mockups. Confirm the product finishes, colours and logo placement against physical stock before a public launch.

## Custom prints

Home, Shop, New arrivals, Best sellers, Sale and all nine category pages share the same Custom Prints form. On phones the shirt sits directly below the file picker. The fields follow it.

Use the arrows or swipe to switch between the T-shirt, cap and hoodie. The preview stays on the selected product. Removing the example clears all three prints. A PNG, JPEG or WebP upload appears on each blank item. Choose another file to replace it or use the cross to clear it. The sample does not count as a file selection.

Both the print request and Contact forms use a five-character demo code. Use the refresh button to change it. Matching the code enables the submit button. Required fields still need to pass browser validation. All processing stays in the tab. Submitting shows a local confirmation, and the site sends and saves nothing.

The client-side code check is a visual demonstration. Before accepting requests, connect both forms to a backend that issues and verifies CAPTCHA challenges and validates submitted data and images.

## Sports T-Shirts

The homepage collection links to `sports-tshirts.html`. All four styles are listed in Shop and have individual pages in `products/`. Sports T-Shirts is a static category checkbox like the other filters. The four WebP jerseys, cap and hoodie are illustrative mockups. Prices, colour choices and artwork placements are examples for approval.

## Navigation and catalogue

All eight header links open distinct pages. The compact menu uses the native HTML disclosure element. The profile icon links to account sections. Contact has its own page. Help contains sizing and FAQs.

Shop displays all twelve products at all times. The search field and filters for categories, collections, size, colour and price are disabled design samples. They have no submission, filtering or sorting logic. Regular navigation links open separate collection pages. New arrivals, Best sellers and Sale use the original product badges. The T-shirts page combines Oversized tees and Regular tees.

The loader runs on direct entry and refresh. It skips internal links and history navigation. For local file links the animation uses a short-lived hint in the current tab. The marquee runs continuously unless reduced motion is enabled or the tab is hidden. Reduced-motion preferences skip the loader and most other animation.

## Footer and cart

Instagram, Facebook and YouTube each have a matching icon and an empty link. Use Find and Replace across all HTML files to set each profile once for the entire site. For example, replace `class="social-instagram" href=""` with `class="social-instagram" href="YOUR_PROFILE_URL"`, using the full URL. Repeat for `social-facebook` and `social-youtube`. The other links are unaffected.

On phones, tap a product photo to open its detail page. On desktop, the eye icon and View details caption appear on hover or keyboard focus. The Remove buttons beside the cart quantities are disabled examples. They do not delete items or change totals.

## Before launch

Prices, ratings, product illustrations, policy details and orders are samples. Confirm these with the client. The original eight styles each use a matching SVG across pages. To update a drawing, replace the corresponding file in `assets/images/`. If product details change, update the static copies of the cards on Home, Shop, collection and related product pages as well.

Use sample data for testing. Contact and review forms provide browser validation only. They do not send messages or publish reviews. Account access, order tracking, cart updates, saved lists and payment require a backend. Add to Cart opens a sample cart.
