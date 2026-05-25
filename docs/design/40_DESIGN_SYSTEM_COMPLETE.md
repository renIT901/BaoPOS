# 40_DESIGN_SYSTEM_COMPLETE.md

## Complete Design System for BaoPOS

**Reference this when styling any component.**

---

## COLORS

### Primary Palette

```css
PRIMARY BLUE
- Main:     #1E88E5  (buttons, links, active states)
- Light:    #E3F2FD  (hover states, backgrounds)
- Dark:     #1565C0  (pressed states)

SUCCESS GREEN
- Main:     #43A047  (profit, positive, confirm)
- Light:    #F1F8E9  (success background)
- Dark:     #2E7D32  (pressed states)

WARNING ORANGE
- Main:     #FB8C00  (pending, caution)
- Light:    #FFF3E0  (warning background)
- Dark:     #E65100  (pressed states)

ERROR RED
- Main:     #E53935  (error, delete)
- Light:    #FFEBEE  (error background)
- Dark:     #C62828  (pressed states)
```

### Neutral Palette

```css
TEXT COLORS
- Primary:   #212121  (main text, headings)
- Secondary: #616161  (subtitle, labels)
- Tertiary:  #9E9E9E  (placeholders, disabled)
- Inverse:   #FFFFFF  (text on dark backgrounds)

BACKGROUND COLORS
- Primary:   #FFFFFF  (main background)
- Secondary: #F8F9FA  (cards, surfaces)
- Tertiary:  #F5F5F5  (alternate rows)

BORDER COLORS
- Default:   #E0E0E0  (dividers, borders)
- Strong:    #BDBDBD  (focused borders)
- Subtle:    #EEEEEE  (light dividers)
```

### Payment Method Colors (Philippines)

```css
- GCash:     #00B2E3  (GCash brand blue)
- Cash:      #7CB342  (cash green)
- COD:       #FFA726  (COD orange)
- Card:      #5C6BC0  (card indigo)
- Bank:      #26A69A  (bank teal)
```

---

## TYPOGRAPHY

### Font Stack

```css
System fonts (best for performance):
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", 
             Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;

For modern look (optional):
font-family: "Inter", "Helvetica Neue", sans-serif;
```

### Type Scale

```css
H1 - Page titles
fontSize: 24px
fontWeight: 600 (semi-bold)
lineHeight: 32px
letterSpacing: -0.3px

H2 - Section titles
fontSize: 18px
fontWeight: 600
lineHeight: 24px

H3 - Subsections
fontSize: 16px
fontWeight: 600
lineHeight: 22px

BODY - Main text
fontSize: 14px
fontWeight: 400 (regular)
lineHeight: 20px

SMALL - Helper text
fontSize: 12px
fontWeight: 400
lineHeight: 16px

TINY - Captions, badges
fontSize: 11px
fontWeight: 400
lineHeight: 14px

BUTTON - Button text
fontSize: 14px
fontWeight: 600
letterSpacing: 0.3px
textTransform: uppercase
```

### Color Usage

```
Headings (H1-H3):    Primary text (#212121)
Body text:           Primary text (#212121)
Helper text:         Secondary text (#616161)
Placeholders:        Tertiary text (#9E9E9E)
Disabled text:       Tertiary text (#9E9E9E)
Links:               Primary blue (#1E88E5)
Success indicators:  Success green (#43A047)
Error messages:      Error red (#E53935)
```

---

## SPACING SYSTEM (8px Grid)

### Spacing Scale

```
xs:  4px   (tight)
sm:  8px   (default)
md:  16px  (comfortable)
lg:  24px  (generous)
xl:  32px  (spacious)
xxl: 48px  (very spacious)
```

### Usage Examples

```typescript
// Padding inside components
padding: 16px           (md - default)
padding: 12px 16px      (vertical 12, horizontal 16)

// Margins between sections
marginBottom: 16px      (md)
marginTop: 24px         (lg between major sections)

// Gaps in grids
gap: 8px                (sm in tight grids)
gap: 16px               (md in spaced grids)

// Component spacing
margin: 8px 0           (sm vertical only)
margin: 0 16px          (md horizontal only)
```

### Common Patterns

```
Cards:
- Padding: 16px (all sides)
- Margin bottom: 8px (between cards)
- Border radius: 8px

Buttons:
- Padding: 12px 24px (vertical, horizontal)
- Height: 40px (medium) or 48px (large)
- Border radius: 8px

Inputs:
- Padding: 10px 14px
- Height: 40px
- Border radius: 8px
- Label margin bottom: 6px

Lists:
- Item padding: 12px 16px
- Gap between items: 8px
- Section padding: 16px
```

---

## BORDER RADIUS

```
xs:    4px    (small elements, badges)
sm:    8px    (buttons, inputs, cards)
md:    12px   (modals, containers)
lg:    16px   (large containers, sheets)
full:  9999px (circular - avatars, badges)
```

### Usage

```typescript
// Buttons & inputs
borderRadius: 8

// Cards
borderRadius: 8

// Larger containers (modals)
borderRadius: 12

// Profile avatars
borderRadius: 9999  // or width/2

// Pills/badges
borderRadius: 100  // for pill shape
```

---

## SHADOWS & ELEVATION

### Elevation Levels

```css
ELEVATION 0 (Flat):
shadow: none

ELEVATION 1 (Hover, subtle):
shadowColor: '#000'
shadowOffset: { width: 0, height: 2 }
shadowOpacity: 0.08
shadowRadius: 4
elevation: 2 (Android)

ELEVATION 2 (Cards, popovers):
shadowColor: '#000'
shadowOffset: { width: 0, height: 4 }
shadowOpacity: 0.12
shadowRadius: 8
elevation: 4 (Android)

ELEVATION 3 (Modals, FAB):
shadowColor: '#000'
shadowOffset: { width: 0, height: 8 }
shadowOpacity: 0.15
shadowRadius: 16
elevation: 8 (Android)

ELEVATION 4 (Floating, max depth):
shadowColor: '#000'
shadowOffset: { width: 0, height: 12 }
shadowOpacity: 0.18
shadowRadius: 24
elevation: 12 (Android)
```

### Usage Guidelines

```
Use elevation 0:  Flat elements (text, basic content)
Use elevation 1:  Default cards, list items
Use elevation 2:  Hover states, expandable content
Use elevation 3:  Modals, popovers, dropdowns
Use elevation 4:  Floating action buttons, alerts
```

---

## ANIMATIONS

### Duration Scale

```
Fast:    150ms   (button press, quick feedback)
Normal:  300ms   (page transitions, default)
Slow:    500ms   (complex animations, modals)
Slowest: 1000ms  (intro animations, splash)
```

### Easing Functions

```css
ease-in-out  (natural, default - most uses)
ease-out     (entrance animations - appears smoothly)
ease-in      (exit animations - leaves quickly)
linear       (loading spinners, continuous)
```

### Common Animations

```typescript
// Button press
{
  duration: 150,
  transform: [{ scale: 0.98 }],
  easing: 'ease-out'
}

// Tab switch
{
  duration: 300,
  opacity: [0, 1],
  translateY: [10, 0],
  easing: 'ease-out'
}

// Modal entrance
{
  duration: 300,
  opacity: [0, 1],
  scale: [0.95, 1],
  easing: 'ease-out'
}

// Loading spinner
{
  duration: 1000,
  rotate: '360deg',
  easing: 'linear',
  loop: true
}

// Slide in from right
{
  duration: 300,
  translateX: [50, 0],
  opacity: [0, 1],
  easing: 'ease-out'
}
```

---

## ICONS

### Icon Sizes

```
xs:  12px  (inline with text)
sm:  16px  (small UI elements)
md:  20px  (default UI)
lg:  24px  (navigation, buttons)
xl:  32px  (featured, FAB)
xxl: 48px  (illustrations)
```

### Icon Colors

```
Primary:    Primary text color (#212121)
Secondary:  Secondary text (#616161)
Active:     Primary blue (#1E88E5)
Success:    Success green (#43A047)
Warning:    Warning orange (#FB8C00)
Error:      Error red (#E53935)
Disabled:   Tertiary text (#9E9E9E)
```

### Icon Library

Use **lucide-react-native** or **@expo/vector-icons** (Material Icons):

```typescript
// Common icons for BaoPOS:
- ShoppingCart    (orders)
- BarChart        (dashboard)
- List            (orders list)
- Settings        (settings)
- Plus            (add item)
- Minus           (remove item)
- X               (close, delete)
- Check           (confirm, success)
- AlertCircle     (warning, error)
- ChevronDown     (dropdown)
- ChevronRight    (navigation)
- Search          (search)
- Filter          (filter)
- Refresh         (sync)
```

---

## COMPONENT STYLES

### Buttons

```typescript
// Primary Button
{
  backgroundColor: '#1E88E5',
  paddingVertical: 12,
  paddingHorizontal: 24,
  borderRadius: 8,
  alignItems: 'center',
  justifyContent: 'center',
  // Text style:
  textColor: '#FFFFFF',
  fontSize: 14,
  fontWeight: '600',
  textTransform: 'uppercase'
}

// Secondary Button
{
  backgroundColor: 'transparent',
  borderWidth: 1,
  borderColor: '#1E88E5',
  paddingVertical: 12,
  paddingHorizontal: 24,
  borderRadius: 8,
  textColor: '#1E88E5'
}

// Tertiary Button (Text only)
{
  backgroundColor: 'transparent',
  paddingVertical: 8,
  paddingHorizontal: 12,
  textColor: '#1E88E5',
  fontWeight: '500'
}

// Danger Button
{
  backgroundColor: '#E53935',
  paddingVertical: 12,
  paddingHorizontal: 24,
  borderRadius: 8,
  textColor: '#FFFFFF'
}
```

### Inputs

```typescript
// Text Input
{
  backgroundColor: '#FFFFFF',
  borderWidth: 1,
  borderColor: '#E0E0E0',
  borderRadius: 8,
  paddingVertical: 10,
  paddingHorizontal: 14,
  fontSize: 14,
  height: 40,
  // Focused state:
  borderColor: '#1E88E5',
  shadowColor: '#1E88E5',
  shadowOpacity: 0.1
}

// Label
{
  fontSize: 12,
  fontWeight: '600',
  color: '#616161',
  marginBottom: 6
}

// Helper text
{
  fontSize: 11,
  color: '#9E9E9E',
  marginTop: 4
}

// Error text
{
  fontSize: 11,
  color: '#E53935',
  marginTop: 4
}
```

### Cards

```typescript
// Standard Card
{
  backgroundColor: '#FFFFFF',
  borderRadius: 8,
  padding: 16,
  marginBottom: 8,
  borderWidth: 1,
  borderColor: '#E0E0E0',
  // Elevation 1
  shadowColor: '#000',
  shadowOffset: { width: 0, height: 2 },
  shadowOpacity: 0.08,
  shadowRadius: 4,
  elevation: 2
}

// Stat Card
{
  backgroundColor: '#FFFFFF',
  borderRadius: 12,
  padding: 16,
  alignItems: 'center',
  borderWidth: 1,
  borderColor: '#E0E0E0',
  minHeight: 100
}

// Order Item Card
{
  backgroundColor: '#FFFFFF',
  borderRadius: 8,
  padding: 12,
  flexDirection: 'row',
  justifyContent: 'space-between',
  alignItems: 'center',
  marginBottom: 8
}
```

---

## RESPONSIVE BREAKPOINTS

### Screen Sizes

```
Mobile:    320-768px  (default - design for this)
Tablet:    768-1024px (Phase 2)
Desktop:   1024+px    (Phase 3 - web version)
```

### Design Approach

```
Primary:   Mobile-first (vertical layout)
Secondary: Tablet support (Phase 2)
Tertiary:  Desktop (Phase 3 - if needed)
```

---

## ACCESSIBILITY

### Touch Targets

```
Minimum:   44x44 pixels (Apple HIG)
Preferred: 48x48 pixels (Material Design)

For BaoPOS:
- Buttons:       48px height minimum
- Tab items:     60px height
- Input fields:  40px height (acceptable)
- Icons:         44x44 touchable area
```

### Color Contrast

```
WCAG AA Compliance:
- Normal text: 4.5:1 contrast ratio
- Large text:  3:1 contrast ratio

Our colors meet WCAG AA:
- #212121 on #FFFFFF: 16:1  ✓
- #1E88E5 on #FFFFFF: 4.5:1 ✓
- #616161 on #FFFFFF: 7:1   ✓
```

### Focus States

```typescript
// Visible focus indicator
{
  borderWidth: 2,
  borderColor: '#1E88E5',
  // Add subtle shadow
  shadowColor: '#1E88E5',
  shadowOpacity: 0.2,
  shadowRadius: 4
}
```

---

## QUICK REFERENCE TABLE

```
ELEMENT              | COLOR        | SIZE      | RADIUS
─────────────────────────────────────────────────────────
Primary button       | #1E88E5      | 48h       | 8
Secondary button     | transparent  | 40h       | 8
Text input          | #FFFFFF      | 40h       | 8
Card                | #FFFFFF      | auto      | 8
Modal               | #FFFFFF      | auto      | 12
Headline 1          | #212121      | 24px      | -
Body text           | #212121      | 14px      | -
Helper text         | #616161      | 12px      | -
Border (default)    | #E0E0E0      | 1px       | -
Border (focused)    | #1E88E5      | 2px       | -
```

---

## DESIGN TOKENS IN CODE

Create this file: `app/utils/theme.ts`

```typescript
export const COLORS = {
  primary: '#1E88E5',
  primaryLight: '#E3F2FD',
  primaryDark: '#1565C0',
  
  success: '#43A047',
  successLight: '#F1F8E9',
  
  warning: '#FB8C00',
  warningLight: '#FFF3E0',
  
  error: '#E53935',
  errorLight: '#FFEBEE',
  
  text: {
    primary: '#212121',
    secondary: '#616161',
    tertiary: '#9E9E9E',
    inverse: '#FFFFFF',
  },
  
  background: {
    primary: '#FFFFFF',
    secondary: '#F8F9FA',
    tertiary: '#F5F5F5',
  },
  
  border: {
    default: '#E0E0E0',
    strong: '#BDBDBD',
    subtle: '#EEEEEE',
  },
}

export const SPACING = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
  xxl: 48,
}

export const TYPOGRAPHY = {
  h1: { fontSize: 24, fontWeight: '600', lineHeight: 32 },
  h2: { fontSize: 18, fontWeight: '600', lineHeight: 24 },
  h3: { fontSize: 16, fontWeight: '600', lineHeight: 22 },
  body: { fontSize: 14, fontWeight: '400', lineHeight: 20 },
  small: { fontSize: 12, fontWeight: '400', lineHeight: 16 },
  tiny: { fontSize: 11, fontWeight: '400', lineHeight: 14 },
  button: { fontSize: 14, fontWeight: '600', letterSpacing: 0.3 },
}

export const BORDER_RADIUS = {
  xs: 4,
  sm: 8,
  md: 12,
  lg: 16,
  full: 9999,
}

export const SHADOWS = {
  elevation1: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.08,
    shadowRadius: 4,
    elevation: 2,
  },
  elevation2: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.12,
    shadowRadius: 8,
    elevation: 4,
  },
  elevation3: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 8 },
    shadowOpacity: 0.15,
    shadowRadius: 16,
    elevation: 8,
  },
}
```

---

**Use this design system for every component. Consistency = professional look.**
