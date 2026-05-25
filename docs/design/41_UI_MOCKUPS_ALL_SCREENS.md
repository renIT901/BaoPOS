# 41_UI_MOCKUPS_ALL_SCREENS.md

## Detailed UI Mockups - All BaoPOS Screens

**Reference these mockups when building each screen.**

---

## SCREEN 1: LOGIN SCREEN

### Visual Layout

```
┌─────────────────────────────────────┐
│                                     │
│           🍔 BaoPOS                 │  (Logo + Brand)
│      Modern POS for Food            │
│                                     │
│  ─────────────────────────────      │
│                                     │
│  Email                              │
│  ┌─────────────────────────────┐    │
│  │ your-email@example.com      │    │  (Input, 40h, 8r)
│  └─────────────────────────────┘    │
│                                     │
│  Password                           │
│  ┌─────────────────────────────┐    │
│  │ ••••••••••                  │    │  (Input, 40h, 8r)
│  └─────────────────────────────┘    │
│                                     │
│  ☐ Remember me                      │
│                                     │
│  ┌─────────────────────────────┐    │
│  │       SIGN IN               │    │  (Button, 48h, primary)
│  └─────────────────────────────┘    │
│                                     │
│  ─────────────────────────────      │
│                                     │
│  Don't have an account?             │
│  > Sign up here                     │  (Link, primary blue)
│                                     │
└─────────────────────────────────────┘
```

### Specifications

- **Background**: `#FFFFFF` (white)
- **Logo size**: 48px height
- **Logo color**: Primary blue `#1E88E5`
- **Brand text**: 18px, weight 600
- **Input padding**: 12px
- **Input height**: 40px
- **Sign in button**: Full width, 48px height, primary blue
- **Sign up link**: 14px, primary blue `#1E88E5`
- **Total padding**: 24px all sides

### Interactions

- Tap email → Soft keyboard appears
- Tap password → Soft keyboard, password masked
- Tap "Remember me" → Checkbox toggles
- Tap "SIGN IN" → Show loading spinner, attempt login
- Tap "Sign up here" → Navigate to signup screen
- Successful login → Navigate to Dashboard

---

## SCREEN 2: SIGNUP SCREEN

### Visual Layout

```
┌─────────────────────────────────────┐
│ < Back                              │  (Back button)
│                                     │
│  Create Account                     │  (H1 - 24px)
│                                     │
│  ─────────────────────────────      │
│                                     │
│  Business Name                      │
│  ┌─────────────────────────────┐    │
│  │ My Taco Shop                │    │
│  └─────────────────────────────┘    │
│                                     │
│  Email                              │
│  ┌─────────────────────────────┐    │
│  │ your-email@example.com      │    │
│  └─────────────────────────────┘    │
│                                     │
│  Password                           │
│  ┌─────────────────────────────┐    │
│  │ ••••••••••                  │    │
│  └─────────────────────────────┘    │
│  At least 8 characters              │  (Helper text)
│                                     │
│  Phone (optional)                   │
│  ┌─────────────────────────────┐    │
│  │ 09171234567                 │    │
│  └─────────────────────────────┘    │
│                                     │
│  ┌─────────────────────────────┐    │
│  │     CREATE ACCOUNT          │    │  (Primary button)
│  └─────────────────────────────┘    │
│                                     │
│  Already have account?              │
│  > Sign in instead                  │
│                                     │
└─────────────────────────────────────┘
```

### Specifications

- **Back button**: Top left, 14px text + arrow icon
- **Form padding**: 24px horizontal
- **Field spacing**: 16px between fields
- **Helper text**: 11px, gray `#9E9E9E`
- **Required fields**: Email, password, business name
- **Submit button**: Disabled until valid form

### Interactions

- Tap back → Return to login
- Type → Validate on blur (email format, password length)
- Submit → Show loading, create account
- Success → Navigate to Dashboard
- Error → Show error toast (red, 3 seconds)

---

## SCREEN 3: ORDER ENTRY (PRIMARY)

### Visual Layout

```
┌─────────────────────────────────────┐
│ New Order               🔄 Sync ✓   │  (Header, 56h)
│ 6 items selected                    │  (Subtitle)
├─────────────────────────────────────┤
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ 🔍 Search items...              │ │  (Search, 40h)
│ └─────────────────────────────────┘ │
│                                     │
│ All Categories ▼                    │  (Filter dropdown)
│                                     │
│ ┌──────────┬──────────┐             │
│ │ Beef     │ Chicken  │             │  (Grid 2-col, 8gap)
│ │ Tacos    │ Tacos    │             │
│ │ ₱225     │ ₱200     │             │
│ │ [3x]     │ [2x]     │             │  (Qty badge)
│ └──────────┴──────────┘             │
│ ┌──────────┬──────────┐             │
│ │ Nachos   │ Quesabir │             │
│ │ ₱325     │ ₱275     │             │
│ │ [1x]     │          │             │
│ └──────────┴──────────┘             │
│ ┌──────────┬──────────┐             │
│ │ Drinks   │ Sides    │             │
│ │ ₱50      │ ₱80      │             │
│ │ [2x]     │          │             │
│ └──────────┴──────────┘             │
│                                     │
├─────────────────────────────────────┤
│ ╔═══════════════════════════════╗  │  (Summary box)
│ ║ Items: 6                       ║  │
│ ║ Subtotal:     ₱1,825.50       ║  │
│ ║ Cost:         ₱925.00         ║  │
│ ║ ───────────────────────────── ║  │
│ ║ Profit:       ₱900.50 (49%)   ║  │  (GREEN highlight)
│ ╚═══════════════════════════════╝  │
├─────────────────────────────────────┤
│                                     │
│ Customer Name                       │
│ ┌─────────────────────────────────┐ │
│ │ MIKO                            │ │
│ └─────────────────────────────────┘ │
│ Previous: Juan, Maria, Alex...      │  (Helper)
│                                     │
│ Payment Method                      │
│ ◯ Cash    ◉ GCash    ◯ COD         │  (Radio buttons)
│                                     │
│ Notes (optional)                    │
│ ┌─────────────────────────────────┐ │
│ │ For delivery                    │ │
│ │                                 │ │
│ └─────────────────────────────────┘ │
│                                     │
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │  COMPLETE ORDER (₱1,825.50)    │ │  (Primary, 48h)
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Specifications

- **Header**: 56px height, sticky
- **Sync indicator**: Top right, small icon + text
- **Search bar**: Below header, full width
- **Product grid**: 2 columns, 12px gap
- **Product card**:
  - Background: `#FFFFFF`
  - Border: 1px `#E0E0E0`
  - Border radius: 8px
  - Padding: 12px
  - Width: (screen - 36px) / 2
- **Qty badge**: Top right corner of selected items
- **Summary box**: 
  - Background: `#F8F9FA`
  - Border: 2px `#1E88E5`
  - Border radius: 12px
  - Padding: 16px
- **Profit line**: Bold green text `#43A047`
- **Submit button**: 48px height, primary blue, full width

### Interactions

- **Tap product**: Qty selector appears (-, number, +)
- **Tap +/-**: Adjust quantity
- **Tap product again**: Confirm and add to order
- **Search**: Filter products by name
- **Filter dropdown**: Show products by category
- **Customer field**: Show recent customer suggestions
- **Payment**: Tap radio to select
- **Submit**: 
  - Disabled if no items
  - Save order locally
  - Show success toast
  - Clear form for next order

---

## SCREEN 4: DASHBOARD

### Visual Layout

```
┌─────────────────────────────────────┐
│ Today                          🔄   │  (Header)
│ Sept 6, 2024                        │
├─────────────────────────────────────┤
│                                     │
│ ┌────────┬────────┬────────┐        │
│ │ Orders │Revenue │ Cost   │        │  (3-col stats grid)
│ │   12   │₱4,250  │₱2,045  │        │
│ └────────┴────────┴────────┘        │
│ ┌─────────────────────────┐         │
│ │      Profit             │         │  (Highlighted card)
│ │   ₱2,205 (52%)          │         │
│ └─────────────────────────┘         │  (GREEN background)
│                                     │
│ ─────────────────────────────       │
│                                     │
│ Payment Methods                     │  (Section title)
│                                     │
│ GCash:    ₱2,100 (5 orders)        │  (Item with bar)
│ ████████████░░░░░░░░░░ 49%         │
│                                     │
│ Cash:     ₱1,600 (4 orders)        │
│ ██████████░░░░░░░░░░░░ 38%         │
│                                     │
│ COD:      ₱550 (3 orders)          │
│ ██░░░░░░░░░░░░░░░░░░░░ 13%         │
│                                     │
│ ─────────────────────────────       │
│                                     │
│ Top Items Today                     │
│                                     │
│ ✓ Beef Tacos                        │  (List item)
│   18 pcs • ₱480 profit              │
│                                     │
│ ✓ Chicken Tacos                     │
│   14 pcs • ₱410 profit              │
│                                     │
│ ✓ Nachos (Beef)                     │
│   8 pcs • ₱280 profit               │
│                                     │
├─────────────────────────────────────┤
│ Last synced: 2 mins ago ✓           │  (Bottom status)
│                                     │
│ ┌─────────────────────────────────┐ │
│ │     VIEW FULL REPORT            │ │  (Secondary button)
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Specifications

- **Stats grid**: 3 columns, equal width
- **Stat card**: 
  - Padding: 16px
  - Background: `#FFFFFF`
  - Border: 1px `#E0E0E0`
  - Border radius: 8px
- **Profit card** (special):
  - Background: `#F1F8E9` (light green)
  - Border: 2px `#43A047` (green)
- **Stat numbers**: 20px, weight 700
- **Stat labels**: 12px, secondary text
- **Section title**: 13px, weight 600, primary text
- **Progress bar**:
  - Height: 6px
  - Background: `#EEEEEE`
  - Fill: Primary blue (or color-coded)
  - Border radius: 3px
- **List item**:
  - Padding: 10px 12px
  - Background: `#F5F5F5`
  - Border radius: 6px
- **View report button**: Bottom, secondary style

### Interactions

- **Tap any stat**: Drill into details
- **Refresh icon**: Manual sync
- **Tap chart**: See breakdown
- **View report**: Navigate to detailed analytics
- **Pull down**: Refresh data

---

## SCREEN 5: ORDERS LIST

### Visual Layout

```
┌─────────────────────────────────────┐
│ Orders                Filter ▼      │  (Header)
│ 12 orders • ₱4,250 total            │
├─────────────────────────────────────┤
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ 🔍 Search by customer...        │ │  (Search)
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ ORD001  │ MIKO                   │ │  (Order card)
│ │ 9:35 AM │ 3 items                │ │
│ │ GCash   │ ₱900                   │ │
│ │ ──────────────────────────────  │ │
│ │ Beef Tacos ×2, Drinks ×1         │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ ORD002  │ Walk-in                │ │
│ │ 9:28 AM │ 2 items                │ │
│ │ COD     │ ₱550                   │ │
│ │ ──────────────────────────────  │ │
│ │ Chicken Tacos ×2                 │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ ORD003  │ Juan                   │ │
│ │ 9:15 AM │ 4 items                │ │
│ │ Cash    │ ₱1,100                 │ │
│ │ ──────────────────────────────  │ │
│ │ Nachos ×2, Quesabirria ×1...     │ │
│ └─────────────────────────────────┘ │
│                                     │
│ [Scroll for more...]                │
│                                     │
├─────────────────────────────────────┤
│                                     │
│              ╔═════════╗            │
│              ║    +    ║            │  (FAB - bottom right)
│              ║   NEW   ║            │
│              ║  ORDER  ║            │
│              ╚═════════╝            │
└─────────────────────────────────────┘
```

### Order Detail Modal (Tap an order)

```
┌─────────────────────────────────────┐
│ ORD001 - MIKO            [Close X]  │  (Modal header)
├─────────────────────────────────────┤
│                                     │
│ Payment: GCash                      │
│ Status: Paid ✓                      │
│ Time: 9:35 AM, Sept 6, 2024         │
│                                     │
│ ─────────────────────────────       │
│ Items:                              │
│                                     │
│ • Beef Tacos (2 pcs) ×2             │
│   ₱225 × 2 = ₱450                   │
│                                     │
│ • Chicken Tacos ×1                  │
│   ₱200 × 1 = ₱200                   │
│                                     │
│ • Drinks ×1                         │
│   ₱50 × 1 = ₱50                     │
│                                     │
│ ─────────────────────────────       │
│ Subtotal:        ₱700               │
│ Cost:            ₱350               │
│ Profit:          ₱350 (50%)         │  (GREEN)
│                                     │
│ Notes: For delivery                 │
│                                     │
│ ─────────────────────────────       │
│ [Mark Served] [Duplicate Order]     │
│                                     │
└─────────────────────────────────────┘
```

### Specifications

- **Order card**:
  - Padding: 12px
  - Background: `#FFFFFF`
  - Border: 1px `#E0E0E0`
  - Border radius: 8px
  - Margin bottom: 8px
- **Order number**: Bold, primary text
- **Time**: 12px, secondary text
- **Items preview**: 12px, secondary text, truncated
- **FAB button**:
  - Size: 56x56px
  - Background: Primary blue
  - Border radius: 28px (circular)
  - Position: Bottom right, 16px margin
  - Shadow: Elevation 3
- **Modal**:
  - Background: `#FFFFFF`
  - Border radius: 12px (top corners)
  - Slides up from bottom
  - 80% screen height

### Interactions

- **Tap order**: Open detail modal
- **Swipe left**: Show delete option
- **Search**: Filter by customer name
- **Filter**: By date, payment method
- **FAB**: Navigate to Order Entry
- **In modal**:
  - Mark Served: Update status
  - Duplicate: Pre-fill new order
  - Close: Dismiss modal

---

## SCREEN 6: SETTINGS

### Visual Layout

```
┌─────────────────────────────────────┐
│ Settings                            │  (Header)
├─────────────────────────────────────┤
│                                     │
│ BUSINESS INFORMATION                │  (Section title)
│                                     │
│ Business Name                       │
│ ┌─────────────────────────────────┐ │
│ │ My Taco Shop                    │ │  (Editable)
│ └─────────────────────────────────┘ │
│                                     │
│ Phone Number                        │
│ ┌─────────────────────────────────┐ │
│ │ 09171234567                     │ │
│ └─────────────────────────────────┘ │
│                                     │
│ Timezone                            │
│ ┌─────────────────────────────────┐ │
│ │ Asia/Manila ▼                   │ │  (Dropdown)
│ └─────────────────────────────────┘ │
│                                     │
│ ─────────────────────────────       │
│                                     │
│ MENU ITEMS                          │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ Beef Tacos                      │ │  (Menu item card)
│ │ ₱225 sale • ₱91.68 cost         │ │
│ │ Profit margin: 59%              │ │
│ │ [Edit] [Disable]                │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ Chicken Tacos                   │ │
│ │ ₱200 sale • ₱91.68 cost         │ │
│ │ Profit margin: 54%              │ │
│ │ [Edit] [Disable]                │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │       + Add New Item            │ │  (Add button)
│ └─────────────────────────────────┘ │
│                                     │
│ ─────────────────────────────       │
│                                     │
│ BACKUP & SYNC                       │
│                                     │
│ Last backup: 2 hours ago            │
│ [Manual Backup] [Restore Data]      │
│                                     │
│ Sync status: ✓ Synced               │
│ [Force Sync]                        │
│                                     │
│ ─────────────────────────────       │
│                                     │
│ ABOUT                               │
│                                     │
│ Version: 1.0.0                      │
│ Build: 42                           │
│ [Rate App] [Share] [Help]           │  (Tertiary buttons)
│                                     │
│ ─────────────────────────────       │
│                                     │
│ ACCOUNT                             │
│                                     │
│ Current Plan: Free                  │
│ [Upgrade Plan]                      │  (Primary button)
│                                     │
│ ┌─────────────────────────────────┐ │
│ │       SIGN OUT                  │ │  (Danger button)
│ └─────────────────────────────────┘ │
│                                     │
└─────────────────────────────────────┘
```

### Specifications

- **Section titles**: 13px, weight 600, gray (`#616161`)
- **Item cards**:
  - Padding: 12px
  - Background: `#FFFFFF`
  - Border: 1px `#E0E0E0`
  - Border radius: 8px
- **Menu item card**:
  - Shows price, cost, margin
  - Two action buttons (Edit, Disable)
- **Section spacing**: 24px between sections
- **Buttons**:
  - Edit/Disable: Tertiary style
  - Add New Item: Outlined button
  - Sign Out: Danger button (red)

### Interactions

- **Tap input**: Edit business info
- **Tap menu item**: Expand to edit (or navigate to edit screen)
- **Edit button**: Open edit modal
- **Disable button**: Toggle item active/inactive
- **Add New Item**: Open add modal
- **Backup**: Trigger manual backup
- **Force Sync**: Re-sync all data
- **Rate App**: Open app store
- **Share**: Native share dialog
- **Help**: Open help center
- **Upgrade**: Show plans modal
- **Sign Out**: Confirm dialog, then logout

---

## BOTTOM NAVIGATION (All Screens)

### Visual Layout

```
┌─────────────────────────────────────┐
│                                     │
│           [Screen Content]          │
│                                     │
│                                     │
├─────────────────────────────────────┤
│  [+]      [📊]      [📋]     [⚙️]    │  (Tab bar, 60h)
│  New      Today    Orders  Settings │
│           ▔▔▔▔▔                      │  (Active indicator)
└─────────────────────────────────────┘
```

### Specifications

- **Tab bar height**: 60px
- **Background**: `#FFFFFF`
- **Border top**: 1px `#E0E0E0`
- **Shadow**: Elevation 3 (upward)
- **Tab item**:
  - Icon size: 24px
  - Label size: 11px
  - Padding: 8px vertical
- **Active tab**:
  - Icon color: Primary blue `#1E88E5`
  - Label color: Primary blue, weight 600
  - Indicator: 3px bar above
- **Inactive tab**:
  - Icon color: Gray `#9E9E9E`
  - Label color: Gray
  - No indicator

### Tab Definitions

| Icon | Tab | Screen | Purpose |
|------|-----|--------|---------|
| ➕ | New | Order Entry | Primary action |
| 📊 | Today | Dashboard | View stats |
| 📋 | Orders | Orders List | History |
| ⚙️ | Settings | Settings | Configuration |

---

## EMPTY STATES

### When No Data

**Orders List - No Orders Yet**:
```
┌─────────────────────────────────────┐
│                                     │
│                                     │
│           📋                        │  (Large icon)
│                                     │
│      No orders yet                  │  (H2)
│                                     │
│   Start by adding your first        │  (Body text)
│        order to get started         │
│                                     │
│   ┌─────────────────────────┐       │
│   │   + Add First Order     │       │  (Primary button)
│   └─────────────────────────┘       │
│                                     │
│                                     │
└─────────────────────────────────────┘
```

**Dashboard - No Stats Yet**:
```
┌─────────────────────────────────────┐
│                                     │
│           📊                        │
│                                     │
│      Welcome to BaoPOS!             │
│                                     │
│   Add your first order to see       │
│      your daily statistics          │
│                                     │
│   ┌─────────────────────────┐       │
│   │   Start First Order     │       │
│   └─────────────────────────┘       │
│                                     │
└─────────────────────────────────────┘
```

---

## LOADING STATES

### While Data Loads

```
┌─────────────────────────────────────┐
│                                     │
│                                     │
│           ⏳ Loading...              │  (Spinner)
│                                     │
│        Fetching your orders...      │  (Helper text)
│                                     │
│                                     │
└─────────────────────────────────────┘
```

### Skeleton Loaders (Better UX)

Show grayed-out placeholders that look like content:
```
┌─────────────────────────────────────┐
│ ┌─────────────────────────────┐     │
│ │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓        │     │
│ │ ▓▓▓▓▓▓▓▓▓▓▓                  │     │
│ │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │     │
│ └─────────────────────────────┘     │
│                                     │
│ ┌─────────────────────────────┐     │
│ │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓        │     │
│ │ ▓▓▓▓▓▓▓▓▓▓▓                  │     │
│ │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓           │     │
│ └─────────────────────────────┘     │
│                                     │
└─────────────────────────────────────┘
```

---

## ERROR STATES

### Network Error

```
┌─────────────────────────────────────┐
│                                     │
│           ⚠️                        │  (Warning icon)
│                                     │
│      Connection Issue               │
│                                     │
│   Check your internet and           │
│         try again                   │
│                                     │
│   ┌─────────────────────────┐       │
│   │      Try Again          │       │
│   └─────────────────────────┘       │
│                                     │
└─────────────────────────────────────┘
```

---

## SUCCESS STATES

### After Action

**Order saved**:
- Toast appears bottom of screen
- Background: `#43A047` (green)
- Text: "✓ Order saved successfully"
- Duration: 2 seconds
- Animation: Slide up from bottom

---

## COLOR USAGE BY SCREEN

```
LOGIN/SIGNUP:
- Primary: #1E88E5 (sign in button)
- Background: #FFFFFF (clean, focused)

ORDER ENTRY:
- Primary: #1E88E5 (complete order button)
- Success: #43A047 (profit indicator)
- Background: #FFFFFF (main), #F8F9FA (summary card)

DASHBOARD:
- Primary: #1E88E5 (header)
- Success: #43A047 (profit, positive)
- Warning: #FB8C00 (sync status)

ORDERS LIST:
- Primary: #1E88E5 (FAB, highlights)
- Secondary: #F5F5F5 (item backgrounds)

SETTINGS:
- Primary: #1E88E5 (action buttons)
- Danger: #E53935 (sign out, delete)
```

---

**Use these mockups as exact reference. Match the layouts, spacing, and colors.**

**Together with `40_DESIGN_SYSTEM_COMPLETE.md`, you have everything to build pixel-perfect screens.**
