# Go-Live Checklist — 30 Minutes to Paid

Do these in order. Check each box.

---

## Phase 1: Stripe Setup (15 min)

- [ ] Go to [stripe.com](https://dashboard.stripe.com/register) — create account or log in
- [ ] Dashboard → **Developers** → **API Keys** → copy publishable + secret keys
- [ ] Dashboard → **Product Catalog** → **+ Add Product**:
  - [ ] "0DTE Scanner - Pro" → Recurring → $39/month → Save → copy Price ID
  - [ ] "0DTE Scanner - Elite" → Recurring → $99/month → Save → copy Price ID
- [ ] For each product → **Create payment link** → set success URL to your dashboard
- [ ] Copy both payment links

## Phase 2: Wire to App (10 min)

- [ ] Open your React dashboard code
- [ ] Add a `/pricing` route (or section on landing page)
- [ ] Paste pricing component from `STRIPE_INTEGRATION.md` (Option A — Payment Links)
- [ ] Replace placeholder URLs with your Stripe payment links
- [ ] Add basic gate: check user email against allowlist before showing premium features
- [ ] Deploy (`npm run build && deploy` or however you deploy)

## Phase 3: Verify & Launch (5 min)

- [ ] Visit your site → click "Subscribe to Pro" → verify Stripe checkout loads
- [ ] Use test card `4242 4242 4242 4242` to complete test purchase (if in test mode)
- [ ] Switch Stripe to **Live Mode** when ready for real payments
- [ ] Update payment links to live versions
- [ ] Post launch tweet from @Sentinel_Algo (copy from `LANDING_PAGE_COPY.md`)
- [ ] Post in any relevant Discord/Reddit communities

---

## Post-Launch (This Week)

- [ ] Enable Stripe **Customer Portal** (Settings → Customer Portal) — lets users self-manage
- [ ] Set up email notifications so you know when someone subscribes
- [ ] Add subscriber emails to allowlist as they come in
- [ ] Send welcome email to first subscribers (personal touch matters early)

## Post-Launch (This Month)

- [ ] Add webhook for auto-provisioning (no more manual allowlist)
- [ ] Add annual pricing option
- [ ] Collect feedback from first 5 paid users
- [ ] Iterate on features based on what Pro users actually want

---

## If Something Goes Wrong

| Problem | Fix |
|---------|-----|
| Stripe checkout doesn't load | Check publishable key is correct, not secret key |
| Payment link 404s | Recreate from Product Catalog |
| Test card declined | Make sure you're in Test Mode |
| User paid but can't access | Add their email to allowlist manually |
| Need refund | Stripe Dashboard → Payments → find payment → Refund |

---

**You're 30 minutes from recurring revenue. Go.**
