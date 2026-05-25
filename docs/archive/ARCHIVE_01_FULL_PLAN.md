# POS Application Planning Document
**Target**: SME Food Business (Taco/Food Shop)  
**Timeline**: 16 weeks (4 phases)  
**Platform Strategy**: Phased approach - Mobile first (Week 1-4), Web parallel (Week 5+)  
**Competition**: Loyverse, Toast, Square, Lido POS

---

## Executive Summary

Your current setup uses scattered notes and Google Sheets. This plan converts that into a unified, cloud-synced POS that:
- Replaces manual order entry (~5 mins per order → 30 seconds)
- Automates profit calculation
- Eliminates data re-entry
- Works offline (mobile + web)
- Scales from solo to small team without re-building

**Estimated effort**: 
- MVP (Phase 1): 200-300 dev hours → 4-6 weeks
- Full Loyverse parity: 600+ hours → 16+ weeks

---

## 1. CURRENT STATE ANALYSIS

### What You're Doing Now
| Pain Point | Current Solution | Problem |
|---|---|---|
| Order entry | Notes app | No structure, hard to search |
| Payment tracking | Notes + GSheet | Manual, error-prone |
| Profit calculation | GSheet formula | Slow, not real-time |
| Customer history | Search notes | Impossible to find repeat buyers |
| Multi-channel tracking | GSheet columns | No correlation, hard to analyze |
| End-of-day close | Manual addition | Takes 15+ minutes, errors |
| Staff coordination | Verbal/text | No audit trail, who did what? |
| Inventory | None | Surprises when you run out |

### What You Need to Replace

**From Notes**:
- Quick order capture (customer, item, qty, price, payment)
- Note about delivery status (served, pending, completed)

**From GSheet**:
- BUYER name tracking
- Status (Paid, Pending, Completed)
- Paid-to field (track who collected)
- Date
- Item + quantity
- Food cost + selling price
- Profit calculation
- Channel (Instagram, Online, Walkin)
- Payment mode (COD, GCash, Cash)
- Reference (QR code, order #)

---

## 2. MVP SCOPE (PHASE 1: WEEKS 1-4)

### 2.1 Core Data Model

**Orders Table**
```
- order_id (auto, unique)
- customer_name
- phone (optional, for order lookup)
- order_date + time
- items[] (array of line items)
  - item_id
  - item_name
  - quantity
  - unit_cost
  - selling_price
  - subtotal
- order_total
- order_cost (sum of item costs)
- order_profit (total - cost)
- payment_method (cash | gcash | cod | other)
- payment_status (pending | paid | overdue)
- channel (walkin | instagram | online | delivery | phone)
- notes (delivery status, special requests)
- server/staff_id (who took the order)
- created_at
- updated_at
```

**Items/Menu Table**
```
- item_id
- item_name
- category (tacos | nachos | drinks | sides)
- unit_cost
- selling_price
- is_active
- created_at
```

**Daily Summary (computed from Orders)**
```
- date
- total_orders
- total_revenue
- total_cost
- gross_profit
- by_channel {} (Instagram: $X, Walkin: $Y)
- by_payment {} (Cash: $X, GCash: $Y, COD: $Z)
- by_staff {} (staff_id: total_sales)
```

### 2.2 MVP Features

#### Mobile App (React Native / Flutter)
**Screen 1: Order Entry** (most time spent here)
- Product grid with thumbnails
- Quick qty increase/decrease buttons (no typing)
- Search bar for product name
- Running subtotal + profit
- Payment method selector
- Customer name field (autocomplete from history)
- Notes field (for delivery status: "for delivery", "dine-in", "takeout")
- Submit button → adds to local DB + cloud
- Previous order quick-repeat button

**Screen 2: Orders Today**
- Timeline of all orders with times
- Status badge: Pending / Paid / Served
- Swipe to mark as completed
- Color code by channel or payment status
- Tap to edit/add note

**Screen 3: Daily Summary (Dashboard)**
- Big number: Total revenue today
- Big number: Gross profit today
- Chart: Revenue by payment method (pie or bar)
- Chart: Orders by channel (stacked bar)
- List: Top 5 items sold today
- Timestamp of last sync

**Screen 4: Settings**
- Menu management (add/edit item, cost, price)
- Staff/user setup (if team mode)
- Sync status
- Backup & restore

#### Web App (React - Laptop/Tablet)
**Dashboard**
- Mirror of mobile dashboard
- Larger screens for detailed charts
- Filter by date range

**Orders List**
- Spreadsheet view (like your GSheet, but live)
- Sortable by customer, date, channel, payment method
- Inline edit for notes, payment status
- Bulk actions (mark all as served, export to CSV)

**Analytics** (Phase 2, but prepare data structure now)
- Date range selector
- Revenue trend line
- Top items by quantity & profit
- Top customers by order count
- Payment method breakdown

**Menu Management**
- Table of all items
- Edit cost/price in one place
- Enable/disable items
- Batch upload from CSV

**Settings**
- Store info (name, location, phone)
- Staff user management
- Backup frequency

### 2.3 Technology Stack (Recommended)

**Mobile** (Choose ONE):
- **React Native** (best for your use case: one codebase, iOS + Android)
  - Pros: Single code for both platforms, large ecosystem
  - Cons: Needs experienced dev or longer learning curve
- **Flutter** (Google's alternative, similarly good)
  - Pros: Fast, excellent UI, growing community
  - Cons: Smaller ecosystem than RN
- **No-code**: FlutterFlow or Bubble (web + mobile)
  - Pros: No coding, fast to launch
  - Cons: Limited customization, more expensive at scale

**Web**:
- React (or Svelte/Vue, but React has largest job market)

**Backend & Database**:
- **Option A: Firebase (Easiest for SME)**
  - Firestore (real-time database) + Firebase Auth
  - Cloud Syncing built-in
  - Cost: ~$0-50/month for SME volume
  - Pros: No server management, great for startups
  - Cons: Vendor lock-in, pricing can spike

- **Option B: Supabase (Open-source alternative)**
  - PostgreSQL + real-time sync
  - Cost: ~$25/month
  - Pros: Open-source, transparent pricing, more control
  - Cons: Need to manage infra (or use their hosting)

- **Option C: Custom API (Only if you want control)**
  - Node.js + Express + PostgreSQL
  - Cost: $10-30/month server
  - Pros: Full control, no lock-in
  - Cons: More maintenance, need DevOps knowledge

**Recommendation for you**: Firebase + React Native (or FlutterFlow if budget/timeline is tight)

### 2.4 MVP Feature Prioritization

| Feature | Impact | Effort | Priority | Week |
|---------|--------|--------|----------|------|
| Order entry (mobile) | CRITICAL | Medium | P0 | 1-2 |
| Payment tracking | CRITICAL | Low | P0 | 2 |
| Daily summary (mobile) | HIGH | Low | P0 | 2 |
| Cloud sync | CRITICAL | High | P0 | 3-4 |
| Web order list (mirror) | HIGH | Medium | P1 | 3 |
| Web dashboard (daily) | HIGH | Low | P1 | 4 |
| Menu management | MEDIUM | Low | P2 | 4 |
| Settings/onboarding | MEDIUM | Low | P2 | 4 |
| Profit calculation (auto) | HIGH | Low | P0 | 2 |
| Previous orders quick-repeat | MEDIUM | Medium | P1 | 4 |
| Customer profiles (repeat buyers) | MEDIUM | Medium | P2 | 4 |

### 2.5 MVP Success Metrics

- **Order entry time**: < 30 seconds per order (vs. 5 mins notes)
- **Data accuracy**: No manual re-entry needed
- **Offline capability**: Works without internet for 2+ hours
- **Sync**: Cloud sync within 5 minutes of connection
- **Team readiness**: Non-tech staff can use mobile in < 5 min training

---

## 3. PHASE 2: GROWTH (WEEKS 5-12)

### 3.1 Inventory Management

**Why Phase 2?** Orders are your money-maker; inventory is nice-to-have at start but becomes essential at scale.

**Features**:
- Ingredient tracking (Beef, Chicken, Cheese, Tortillas, etc.)
- Ingredient cost per unit (kg, piece, etc.)
- Auto-deduct from inventory when order placed
- Low-stock alerts ("Beef tacos below 10 pieces")
- Manual adjustment (waste, spoilage, vendor corrections)
- Inventory value report (total cost of stock on hand)

**Data Model**:
```
Ingredients Table:
- ingredient_id
- name
- unit (kg, piece, liter, box)
- current_quantity
- reorder_level (alert when below this)
- cost_per_unit
- supplier
- last_updated

Recipe Table (Item → Ingredients):
- recipe_id
- item_id
- ingredient_id
- quantity_per_item
- unit

Inventory Adjustments:
- date
- ingredient_id
- change (+/-)
- reason (order_fulfilled | waste | restock | correction)
- adjusted_by (staff)
```

### 3.2 Customer Profiles

**Features**:
- Auto-create customer profile on first order
- Track repeat buyer info (name, phone, order history)
- Favorite items (what they usually buy)
- Order count + total spend
- Last order date + next predicted order
- Quick-reorder (one tap to place same order again)
- Notes (allergies, preferences, delivery instructions)

### 3.3 Enhanced Analytics

**Reports to add**:
- **Revenue Trend** (daily/weekly/monthly line chart)
- **Top 10 Items** (by quantity sold, by profit)
- **Top 10 Customers** (by order count, by total spend)
- **Payment Method Breakdown** (pie chart)
- **Channel Performance** (Instagram vs Walkin vs Online)
- **Staff Leaderboard** (by orders taken, by sales value)
- **Profit Margin by Item** (visual ranking)

### 3.4 Multi-Location Support

**If expanding to second outlet**:
- Each location has own menu/pricing
- Shared company-wide inventory (if items are shared)
- Consolidated reporting (all outlets + per-outlet)
- Staff assigned to location
- Multi-outlet login (can switch between locations)

### 3.5 Phase 2 Tech Additions

- **Analytics library**: Recharts (for charts) or Chart.js
- **Advanced querying**: Supabase RLS (row-level security) for staff data isolation
- **Background jobs**: Cloud functions for nightly reports
- **Email notifications**: Send daily summary at end of shift

---

## 4. PHASE 3: SCALING (WEEKS 13+)

### 4.1 Loyalty Program

**Types**:
- Points system: 1 peso = 1 point, every 100 points = discount
- Percentage discount: 5% off for returning customers
- Tiered: Bronze (10 orders), Silver (25 orders), Gold (50 orders) with increasing benefits
- Combo deals: Buy 3 tacos, get 1 drink free

**Features**:
- QR code scan at checkout to add points
- Customer sees points balance on receipt
- Automatic discount calculation
- Loyalty email: "You're 5 points away from 100-point reward"

### 4.2 3rd Party Integrations

**Delivery Apps** (GrabFood, FoodPanda, Shopee):
- API sync for incoming orders
- Auto-print to kitchen
- Mark as ready → auto-notify customer
- Consolidated orders view (all channels)

**Payment Gateways**:
- GCash: Direct payment links in order
- Maya: Credit card payments
- Paypal: For online payments

**Accounting Software**:
- QuickBooks / Zoho Books integration
- Auto-sync daily transactions
- P&L export

### 4.3 Advanced Features

- **Kitchen Display System (KDS)**: Large screen in kitchen, orders queue up
- **Table Management**: If dine-in service (table numbers, bill splitting)
- **Delivery Tracking**: Live map + time estimates
- **Staff Time Tracking**: Clock in/out, break logs
- **Quality Assurance**: Customer feedback after order (rating, comment)
- **Promotional Campaigns**: Email/SMS to customers with loyalty offers

### 4.4 AI-Powered Recommendations (Nice-to-have)

- Next purchase prediction: "Your next order usually has Beef Tacos + Nachos"
- Demand forecasting: "Stock up on Chicken next Wednesday (trending +40%)"
- Pricing optimization: "Raise Quesabirria price 10% (high demand, low stock)"

---

## 5. DATA MIGRATION PLAN

### 5.1 From Current State

**Orders**: Your Google Sheet has historical data
- Export as CSV
- Parse date, buyer, item, quantity, cost, price
- Load into new DB with careful mapping
- Spot-check 10 random rows

**Menu items**: Create master list from all orders
- Beef Tacos (2 pcs), Chicken Tacos, Nachos (Beef), Quesabirria, etc.
- Set cost & selling price from GSheet
- Upload to app

**Customers**: Extract from notes + GSheet
- Name, phone (if available), total orders
- Initial import as bulk upload

### 5.2 Go-Live Strategy

**Week 1-4**: Both systems running in parallel
- New app for all NEW orders
- Old GSheet as backup
- Compare daily totals → if match, you're good

**Week 5**: Cutover (stop using GSheet)
- Archive old GSheet
- All new orders in app only
- Spot-check daily for 2 weeks

---

## 6. COMPETITIVE ANALYSIS: YOU vs LOYVERSE

| Feature | Your App (MVP) | Loyverse | Winner |
|---------|---|---|---|
| Fast order entry | ✓ Tap-based | ✓ Similar | Tie |
| Payment tracking | ✓ All methods | ✓ All methods | Tie |
| Profit calc (auto) | ✓ Real-time | ✓ Real-time | Tie |
| Daily summary | ✓ Mobile + web | ✓ Web | You (mobile!) |
| Inventory | Phase 2 | ✓ Built-in | Loyverse |
| Multi-location | Phase 2 | ✓ Built-in | Loyverse |
| Loyalty program | Phase 3 | ✓ Built-in | Loyverse |
| Offline mode | ✓ Full sync | ✓ Offline | Tie |
| Pricing | $0 (self-hosted) | $49-99/month | You |
| Customization | ✓ Open | ✗ Limited | You |
| Learning curve | Low (SME-focused) | Medium | You |

**Your advantage**: Cheaper, faster, mobile-first, customizable. You can pivot based on what YOUR customers need (vs. generic POS).

---

## 7. IMPLEMENTATION ROADMAP

### Week 1-2: Design + Setup
- Finalize data model (review with accountant)
- Design mobile UI/UX (sketch screens, get feedback from staff)
- Set up dev environment (Firebase project, Git repo)
- Build order entry mockup

### Week 3-4: MVP Development
- Order entry (mobile + basic web)
- Payment tracking
- Daily summary
- Cloud sync + offline mode
- Basic testing

### Week 5: Launch + Parallel Run
- Deploy to TestFlight (iOS) + Google Play (Android)
- Run alongside GSheet for 2 weeks
- Gather feedback from team + customers
- Bug fixes

### Week 6-9: Phase 2 (Growth)
- Inventory system
- Customer profiles + loyalty
- Enhanced analytics
- Multi-staff support

### Week 10-12: Polish + Docs
- Help documentation
- Video tutorials for team
- Performance optimization
- Security audit

### Week 13+: Phase 3 (Scaling)
- Loyalty program design
- 3rd party integrations
- Advanced features based on feedback

---

## 8. BUDGET ESTIMATES

### Development Costs
| Item | Cost | Notes |
|---|---|---|
| Developer (outsource) | $3k-8k | Freelancer for MVP |
| Designer | $500-1.5k | UI/UX design |
| Hosting (Firebase/Supabase) | $50-150/month | Start small, scale later |
| Tools (Figma, GitHub, etc.) | $0-100/month | Many are free for startups |

**Total for MVP**: $3.5k-10k + $50-150/month operational

### Alternative: No-Code / Low-Code
- **FlutterFlow**: $40/month, build yourself (~40 hours learning)
- **Bubble**: $50/month web app, mobile addon needed
- **Airtable + Zapier**: $100/month for simple setup
- **Shopify + custom app**: $29/month + app costs

---

## 9. TEAM & ROLES

### Development Team (MVP)
- **1x Full-stack engineer** (or 1 mobile + 1 web): 200-300 hours
- **1x UI/UX Designer**: 40-60 hours
- **1x QA/Tester**: 20-30 hours
- **You** (product owner): 5 hours/week for feedback

### Operations Team (Go-Live)
- **You**: Manage day-to-day
- **1-2 staff**: Use mobile app in kitchen/register
- **Optional**: Administrator for analytics + menu updates

### Post-Launch Support
- 1x Engineer for bugs + minor features (5-10 hours/week)
- 1x Support person for customer help (2-5 hours/week)

---

## 10. RISK MITIGATION

| Risk | Impact | Mitigation |
|---|---|---|
| Team not adopting app | High | Invest in training (15 min demo), incentivize accuracy |
| Data loss in migration | High | Run in parallel 2 weeks, daily backups |
| Payment sync fails | High | Implement fallback to manual entry, daily reconciliation |
| Scope creep | Medium | Lock Phase 1 features, push extras to Phase 2 |
| Dev delays | Medium | Hire experienced freelancer, strict timeline |
| Server downtime | Medium | Choose Firebase (99.9% SLA), daily DB backups |
| Feature parity with Loyverse | Low | You don't need ALL features; focus on your workflow |

---

## 11. SUCCESS CRITERIA

### Phase 1 MVP
- [ ] All orders from BOTH channels captured in app
- [ ] Payment method tracked for 100% of orders
- [ ] Daily profit calc matches manual calculation ±1%
- [ ] Zero data loss between offline ↔ online
- [ ] Staff can take order in < 30 seconds
- [ ] Daily backup working

### Phase 2 Growth
- [ ] Inventory alerts preventing stockouts
- [ ] Repeat customer profiles showing 80%+ of orders
- [ ] Revenue reports auto-generated daily
- [ ] Team members can log in + see only their orders

### Phase 3 Scaling
- [ ] Loyalty program driving 10%+ repeat orders
- [ ] 3rd party integrations (if applicable)
- [ ] Multi-location rollout successful

---

## 12. NEXT STEPS

1. **Review this plan** with your team (10 mins)
2. **Estimate capacity** (can you dedicate 5 hrs/week feedback?)
3. **Get feedback** from staff (would they use this? any pain points?)
4. **Shortlist developers** (freelancer, agency, no-code)
5. **Schedule kickoff** meeting (this week)
6. **Finalize data model** (Tuesday with accountant)
7. **Start design/mockups** (Wednesday)

---

## APPENDIX A: Sample Data for Testing

```json
{
  "orders": [
    {
      "id": "ORD001",
      "customer": "MIKO",
      "date": "2024-09-06",
      "items": [
        {
          "name": "Chicken Tacos (2 pcs)",
          "qty": 4,
          "cost": 91.68,
          "price": 225,
          "subtotal": 900
        }
      ],
      "channel": "Instagram",
      "payment_method": "COD",
      "status": "Paid",
      "paid_to": "Ching",
      "profit": 533.28
    }
  ]
}
```

---

## APPENDIX B: Quick Reference - Feature Checklist

### MVP (Week 1-4)
- [ ] Order entry screen (mobile)
- [ ] Payment method selector
- [ ] Customer name autocomplete
- [ ] Menu item management
- [ ] Daily summary dashboard
- [ ] Cloud sync + offline
- [ ] Web order list mirror
- [ ] Settings/menu admin
- [ ] Testing + bug fixes

### Phase 2 (Weeks 5-12)
- [ ] Inventory tracking
- [ ] Low-stock alerts
- [ ] Customer profiles
- [ ] Top items analytics
- [ ] Revenue trends
- [ ] Payment breakdown
- [ ] Multi-location (if needed)
- [ ] Staff role management

### Phase 3 (Weeks 13+)
- [ ] Loyalty program
- [ ] 3rd party integrations
- [ ] KDS (kitchen display)
- [ ] Advanced reporting
- [ ] Email/SMS campaigns

---

**Document Version**: 1.0  
**Last Updated**: May 21, 2026  
**Next Review**: After Phase 1 launch
