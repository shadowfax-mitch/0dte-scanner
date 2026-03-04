# Stripe Integration Guide — 0DTE Scanner SaaS

**Time:** ~20 minutes  
**Prerequisites:** Email address, bank account for payouts

---

## Step 1: Create Stripe Account (3 min)

1. Go to [https://dashboard.stripe.com/register](https://dashboard.stripe.com/register)
2. Sign up with email
3. Verify email
4. **Skip** full business verification for now — you can accept payments in test mode immediately and live mode within minutes

## Step 2: Get API Keys (1 min)

1. In Stripe Dashboard → **Developers** → **API Keys**
2. Copy your **Publishable key** (`pk_live_...`) 
3. Copy your **Secret key** (`sk_live_...`)
4. Store both securely (`.env` file, never commit to git)

```env
# .env
REACT_APP_STRIPE_PUBLISHABLE_KEY=pk_live_xxxxxxxxxxxxx
STRIPE_SECRET_KEY=sk_live_xxxxxxxxxxxxx
```

## Step 3: Create Products & Prices (5 min)

In Stripe Dashboard → **Product Catalog** → **+ Add Product**

### Product 1: Free (Scanner)
- Name: `0DTE Scanner - Free`
- Price: $0 (skip — free users don't need Stripe)

### Product 2: Pro
- Name: `0DTE Scanner - Pro`
- Pricing: **Recurring**, $39/month
- Click **Save**
- Copy the **Price ID** (`price_xxxxx`)

### Product 3: Elite
- Name: `0DTE Scanner - Elite`
- Pricing: **Recurring**, $99/month
- Click **Save**
- Copy the **Price ID** (`price_xxxxx`)

### Optional: Annual Discounts
- Add a second price to each product: $390/year (Pro), $990/year (Elite)
- That's ~17% discount — standard SaaS incentive

## Step 4: Create Checkout Links (No Code Option — 2 min)

**Fastest path — no code changes needed:**

1. Go to **Product Catalog** → click on Pro product
2. Click **Create payment link**
3. Customize success URL: `https://your-domain.com/dashboard?success=true`
4. Copy the payment link
5. Repeat for Elite

**Done.** You now have 2 URLs that accept payments. Wire these to your "Subscribe" buttons.

## Step 5: Add to React App (10 min)

### Option A: Payment Links (Simplest — Recommended for MVP)

```jsx
// PricingSection.jsx
const STRIPE_LINKS = {
  pro_monthly: 'https://buy.stripe.com/your_pro_link',
  elite_monthly: 'https://buy.stripe.com/your_elite_link',
};

function PricingCard({ tier, price, features, stripeLink }) {
  return (
    <div className="pricing-card">
      <h3>{tier}</h3>
      <p className="price">${price}<span>/mo</span></p>
      <ul>
        {features.map((f, i) => <li key={i}>✓ {f}</li>)}
      </ul>
      <a href={stripeLink} className="subscribe-btn">
        Subscribe Now
      </a>
    </div>
  );
}

export function PricingSection() {
  return (
    <div className="pricing-grid">
      <PricingCard
        tier="Free"
        price="0"
        features={['Basic scanner', 'Delayed signals', '3 scans/day']}
        stripeLink={null}
      />
      <PricingCard
        tier="Pro"
        price="39"
        features={[
          'Real-time scanner',
          'Unlimited scans',
          'Regime overlay',
          'Email alerts',
        ]}
        stripeLink={STRIPE_LINKS.pro_monthly}
      />
      <PricingCard
        tier="Elite"
        price="99"
        features={[
          'Everything in Pro',
          'AI trade suggestions',
          'Custom screeners',
          'Discord community',
          'Priority support',
        ]}
        stripeLink={STRIPE_LINKS.elite_monthly}
      />
    </div>
  );
}
```

### Option B: Stripe Checkout (More Control)

Install Stripe:
```bash
npm install @stripe/stripe-js
```

```jsx
// checkout.js
import { loadStripe } from '@stripe/stripe-js';

const stripePromise = loadStripe(process.env.REACT_APP_STRIPE_PUBLISHABLE_KEY);

export async function redirectToCheckout(priceId) {
  const stripe = await stripePromise;
  const { error } = await stripe.redirectToCheckout({
    lineItems: [{ price: priceId, quantity: 1 }],
    mode: 'subscription',
    successUrl: `${window.location.origin}/dashboard?success=true`,
    cancelUrl: `${window.location.origin}/pricing?canceled=true`,
  });
  if (error) console.error(error);
}
```

```jsx
// Button usage
<button onClick={() => redirectToCheckout('price_xxxxx')}>
  Subscribe to Pro — $39/mo
</button>
```

## Step 6: Customer Management (MVP — No Backend)

### Day 1: Manual Allowlist
After someone pays, Stripe emails you. Add their email to an allowlist:

```js
// allowlist.js — simple gating
const ALLOWED_EMAILS = [
  'customer1@example.com',
  'customer2@example.com',
];

export function hasAccess(email) {
  return ALLOWED_EMAILS.includes(email);
}
```

### Week 2+: Stripe Customer Portal
Let users manage their own subscription:

1. Stripe Dashboard → **Settings** → **Customer Portal**
2. Enable it
3. Add link in your app: `https://billing.stripe.com/p/login/xxxxx`

### Month 2+: Webhooks (Automate Everything)
Add a webhook endpoint to auto-provision/revoke access:
- `customer.subscription.created` → grant access
- `customer.subscription.deleted` → revoke access

## Step 7: Test Before Going Live (2 min)

1. In Stripe Dashboard, toggle to **Test Mode**
2. Use test card: `4242 4242 4242 4242`, any future date, any CVC
3. Complete a test subscription
4. Verify you see it in Stripe Dashboard → Customers
5. Toggle back to **Live Mode** when ready

---

## Stripe Fees

- 2.9% + $0.30 per transaction
- On $39/mo: you keep **$37.57** (~96.3%)
- On $99/mo: you keep **$95.83** (~96.8%)
- No monthly fee. No setup fee.

---

## Quick Reference

| Item | Where |
|------|-------|
| Dashboard | https://dashboard.stripe.com |
| API Keys | Dashboard → Developers → API Keys |
| Products | Dashboard → Product Catalog |
| Payment Links | Product → Create payment link |
| Customer Portal | Settings → Customer Portal |
| Webhooks | Developers → Webhooks |
| Test Card | 4242 4242 4242 4242 |
