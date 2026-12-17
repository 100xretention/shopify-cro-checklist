# Shopify CRO, AOV & Retention Checklist

A free, practical checklist for auditing a Shopify or Shopify Plus store. It covers the three levers that move revenue from the traffic a store already has: **conversion rate**, **average order value** and **repeat purchase**.

Use it as a self-audit, as a backlog for an A/B testing program, or as a review list before a redesign. Every item is phrased as something you can check in under ten minutes.

Maintained by [100xretention](https://www.100xretention.com), a Shopify CRO and retention agency. Pull requests with new checks are welcome.

## How to use it

1. Measure first. Record a baseline for conversion rate, AOV, revenue per visitor (RPV) and 90-day repeat rate before you change anything.
2. Walk the store on a real phone, as a new visitor, with a cleared cart.
3. Tick each item that passes. Anything that fails goes on a backlog, ranked by traffic to that page times the expected effect.
4. Test the big changes. Ship the obvious bugs straight away; A/B test anything that changes the offer, price, layout or flow.
5. Judge tests on revenue per visitor, not conversion rate alone, and check gains in order value against contribution margin.

## 1. Measurement and analytics

- [ ] GA4 (or your analytics tool) records `view_item`, `add_to_cart`, `begin_checkout` and `purchase` with revenue that matches Shopify within about 5%.
- [ ] Purchase events are not double-counted on the thank-you page refresh.
- [ ] Conversion rate and RPV can be segmented by device, traffic source and new vs returning visitors.
- [ ] Checkout funnel steps (information, shipping, payment) are visible as separate steps.
- [ ] Site search terms are tracked, including searches with zero results.
- [ ] A/B testing tool flicker is under 100 ms, and test traffic is split evenly.
- [ ] Tests are planned with a sample-size calculator and run for full weeks.
- [ ] There is a written baseline and a single test log that records every hypothesis and result.

## 2. Speed and technical health

- [ ] Mobile Largest Contentful Paint is under 2.5 s on the home, collection and product pages.
- [ ] Interaction to Next Paint is under 200 ms; no long tasks block taps on Add to cart.
- [ ] Cumulative Layout Shift is under 0.1; images and app widgets reserve their space.
- [ ] Unused apps are uninstalled and their leftover theme code is removed.
- [ ] Hero and product images are served at the displayed size, in WebP or AVIF.
- [ ] Third-party scripts (chat, reviews, pop-ups) load after the main content.
- [ ] No 404s from internal links, and redirected product URLs point to the closest live product.

## 3. Home page and navigation

- [ ] The first screen on mobile says what you sell, who it is for and why it is better, in one line.
- [ ] A clear primary call to action leads to the best-selling collection or product.
- [ ] Social proof (review count, rating, press, customer number) is visible without scrolling far.
- [ ] Main navigation uses the words customers search for, not internal category names.
- [ ] Mobile menu shows best sellers or top categories first.
- [ ] Search is visible, tolerates typos and shows products as you type.
- [ ] Announcement bar carries one message that matters (free shipping threshold, offer, guarantee).

## 4. Collection pages

- [ ] Filters match how customers choose (size, type, concern, price), not just product tags.
- [ ] Default sort puts best sellers or best converters first.
- [ ] Product cards show price, rating and a clear image on a consistent background.
- [ ] Variant swatches or quick add let shoppers add without opening every product.
- [ ] Out-of-stock products are pushed down or hidden.
- [ ] Collection intro copy helps shoppers choose instead of padding the page for SEO.

## 5. Product pages

- [ ] Price, rating, primary benefit and Add to cart are visible on the first mobile screen.
- [ ] Add to cart stays reachable on long pages (sticky bar on mobile).
- [ ] Images show the product in use, at scale, and in every variant.
- [ ] Variant selection is obvious; the default variant is the most popular one.
- [ ] Delivery date or shipping time, returns policy and guarantee sit near the button.
- [ ] Reviews load fast, can be filtered, and include photos.
- [ ] Top objections are answered on the page (sizing, ingredients, how to use, compatibility).
- [ ] Subscribe-and-save is offered where the product is replenished, with the saving shown in money.
- [ ] Bundles or "complete the set" offers appear near the button, not only at the bottom.

## 6. Cart

- [ ] Cart drawer opens on add, shows the line item and a clear checkout button.
- [ ] Free shipping progress bar shows how far the shopper is from the threshold.
- [ ] The threshold is set about 20 to 30% above current AOV.
- [ ] Cart upsells are relevant to what is already in the cart and can be added in one tap.
- [ ] Discount code field does not dominate the cart (shoppers leave to hunt for codes).
- [ ] Express checkout buttons (Shop Pay, Apple Pay, Google Pay, PayPal) are shown.
- [ ] Quantity changes and removals update totals without a page reload.

## 7. Checkout

- [ ] Shop Pay and wallet payments are enabled; guest checkout is allowed.
- [ ] Shipping costs are not a surprise; they match what the cart promised.
- [ ] Address autocomplete works and form errors are explained inline.
- [ ] Trust markers (secure payment, returns, contact) are visible in checkout branding.
- [ ] Checkout and thank-you page extensions do not slow the page or add distractions before payment.

## 8. Average order value

- [ ] Bundles are priced so the saving is clear and margin still holds.
- [ ] Volume or tiered discounts (buy 2, save 10%) are tested on consumables.
- [ ] Post-purchase one-click offers run after payment, before the thank-you page.
- [ ] Gift with purchase is tested against percentage discounts at the same cost.
- [ ] Every AOV win is checked against contribution margin, not just revenue.

## 9. Email and SMS (Klaviyo)

- [ ] Core flows are live: welcome, browse abandonment, cart abandonment, checkout abandonment, post-purchase, win-back and replenishment.
- [ ] Sign-up form offers a clear reason to join and collects SMS consent separately.
- [ ] Flows are split for first-time vs repeat buyers.
- [ ] Post-purchase flow teaches product use before it asks for the next order.
- [ ] Replenishment timing matches how long the product actually lasts.
- [ ] Flow revenue is judged with a holdout group, not attributed revenue alone.
- [ ] List hygiene: unengaged profiles are sunset; deliverability is monitored.

## 10. Retention, subscriptions and loyalty

- [ ] 60-, 90- and 180-day repeat purchase rates are known by first product bought.
- [ ] Subscription portal lets customers skip, swap and delay without contacting support.
- [ ] Cancellation flow offers a pause, a swap or a discount before cancel.
- [ ] Loyalty or referral program rewards actions that lead to the next order.
- [ ] Customer service tags record why people return or cancel, and the top reasons feed the test backlog.

## 11. Trust and content

- [ ] Real contact details, returns policy and shipping policy are one tap from every page.
- [ ] Reviews are recent and include negative ones with replies.
- [ ] About page names the people behind the brand.
- [ ] Claims (clinically tested, best-selling, award-winning) are backed by a source.

## Further reading

- [How to reduce cart abandonment](https://www.100xretention.com/blog/how-to-reduce-cart-abandonment/)
- [A/B testing examples](https://www.100xretention.com/blog/ab-testing-examples/)
- [Conversion rate optimization tools](https://www.100xretention.com/blog/conversion-rate-optimization-tools/)
- [Customer retention strategy](https://www.100xretention.com/blog/customer-retention-strategy/)
- [Ecommerce loyalty programs](https://www.100xretention.com/blog/ecommerce-loyalty-program/)

## Contributing

Open an issue or pull request with a new check. Keep each item short, testable and specific to Shopify stores.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, share it and adapt it with credit to [100xretention](https://www.100xretention.com).
