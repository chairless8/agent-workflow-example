# Payments

- The Stripe webhook confirms a payment. The success page does not.
- Verify the webhook signature before reading the event.
- A purchase starts as `pending` and changes to `completed` only from the webhook. A free order is completed directly.
- Stripe can send the same event more than once. Lock the purchase row and return early if it is already `completed`.
- Create download tokens and send the email only after the purchase is `completed`, from a queued job.
- Calculate the total on the server from the product prices. Never accept a price from the browser.
- Work with test keys only.
