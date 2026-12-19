# Example: Mobile Banking Interface

> **User:** "Build a beautiful mobile banking interface."

This walkthrough demonstrates mobile-first design principles. The references are *illustrative descriptions*, not real links.

---

## Step 1: Understand the product

**Stack discovery:** an Expo (React Native) app with Expo Router, **NativeWind** (Tailwind for React Native), `lucide-react-native`, and `react-native-safe-area-context`. There are only a placeholder `index.tsx` and an auth flow. The agent keeps this stack.

**Questions (two):**
1. **"Personal or business banking? Which markets?"** *Personal; UK and EU, so GBP and EUR.*
2. **"Brand color?"** *None yet; "modern and friendly, but it has to feel safe".*

**Product brief:**
- Young professionals, used daily, often one-handed, in short sessions (under 30s): check balance, see recent spend, send money.
- Top journeys: **1)** check balance and recent activity, **2)** send money to a contact, **3)** freeze a card.
- Trust and clarity matter more than decoration. Speed to the key action is everything.

## Step 2: Discover inspiration

Per the source-selection table: **Mobile app → Mobbin, Dribbble.**

In this session, the user is logged in to Mobbin in the browser the agent controls, so the agent can view finance-app screens there. It also searches Dribbble.

| # | Source | What it is |
|---|---|---|
| A | Mobbin | A shipped challenger-bank home screen: balance hero, quick actions, transaction list |
| B | Mobbin | The same category's "Send money" flow: contact picker → amount keypad → confirm |
| C | Mobbin | A card-management screen with a freeze toggle and a card visual |
| D | Dribbble | A concept banking app with a warm palette and expressive balance typography |

## Step 3: Analyze the references

- **Common patterns (shipped apps A–C):**
  - A bottom tab bar with 4–5 items.
  - The balance as the hero at the top.
  - **3–4 circular or rounded quick actions** (Send, Request, Top up, More) right under the balance.
  - Transactions grouped by day.
  - The send flow as a **full-screen numeric keypad** with a fixed bottom CTA.
- **Navigation:** Home · Payments · Cards · Profile. The send action is reachable from Home and via a central tab or button.
- **Interaction:**
  - A pull-to-refresh balance.
  - A tap-to-hide balance (privacy).
  - Bottom sheets for transaction details.
  - Haptics on success.
- **Distinctive move (D):** a warm, friendly palette and large, confident balance typography. It is approachable without looking childish.
- **Pitfalls in D:**
  - 10px labels.
  - Low-contrast pastel text.
  - Icon-only tabs.
  - A gesture-only delete.

## Step 4: Define the visual direction

```markdown
## Design direction
Personality: friendly, safe, effortless
Style: light-first with a deep "ink" header card; warm neutrals (stone); single accent: emerald-600
Color: accent #059669 (fills with white bold text ≥ 18.66px, or use #047857 for small text) · ink #1c1917 · surface #fafaf9
       negative amounts: foreground color with "−" (spending is normal, not an error); red only for failures/declines
Type: system font (SF Pro / Roboto) for native feel · balance 40/600 tabular · body 17 · secondary 15 · caption 13
Spacing: 4pt base · screen margin 20 · card padding 16–20 · list rows 64
Radius: 12 buttons/inputs · 20 cards · full for quick actions/avatars
Touch: ≥ 44pt targets · quick actions 56pt circles with 13pt labels
Nav: bottom tab bar (Home, Payments, Cards, Profile) · Send = primary quick action on Home
Motion: 250ms springs; haptic success on transfer; respect Reduce Motion
```

**Mobile-first decisions:**
- **Thumb zone:** the quick actions sit in the upper-middle (glanceable). The **"Send" CTA in the flow is pinned to the bottom**, above the keyboard or keypad.
- **Spending is not an error:** debits use the normal text color with a "−" sign, and red is reserved for failed payments. This lowers anxiety, which matters for "feels safe".
- **Privacy:** tapping the balance masks it (`••••`). The preference is persisted.

## Step 5: Implement

```text
app/(tabs)/_layout.tsx        # Tab bar: icon + label, safe-area aware, active = filled icon + accent
app/(tabs)/index.tsx          # Home: BalanceCard, QuickActions, TransactionList (SectionList by day)
app/(tabs)/cards.tsx          # CardVisual (original design), Freeze switch, limits
app/send/index.tsx            # Contact picker (search + recent avatars)
app/send/amount.tsx           # Custom keypad, currency formatting, sticky Continue button
app/send/confirm.tsx          # Review sheet + success state with haptic
app/transaction/[id].tsx      # Presented as a bottom sheet (modal presentation)
components/Money.tsx          # Intl.NumberFormat, tabular-nums, sign handling, a11y label
components/QuickAction.tsx    # 56pt circle, icon 24, label below, accessibilityRole="button"
components/Skeleton.tsx       # Shimmer placeholders matching list rows
tailwind.config.js            # theme tokens: colors, radius, font sizes
```

**Key details:**
- `SafeAreaView` and `useSafeAreaInsets` on every screen; the tab bar adds the bottom inset.
- Every `Pressable` has a pressed state (opacity 0.7 or a 0.97 scale), an `accessibilityLabel`, and `hitSlop` where the visual is smaller than 44pt.
- The amount keypad uses large 64pt keys, with live formatting ("£1,250.00"). The Continue button is disabled until the amount is valid, and the reason is shown ("Exceeds available balance").
- **Dynamic Type:** text uses scalable sizes; the layouts were tested at the largest accessibility size. The balance wraps instead of clipping.
- Transaction rows: merchant initial avatar · name (17) and category/time (15, muted) · amount right-aligned (tabular). Tapping one opens the detail sheet.
- **States:**
  - Skeleton rows while loading.
  - An empty state for a new account ("Your transactions will appear here" + "Add money").
  - An offline banner with cached data and a "Last updated 9:41" timestamp.

## Step 6: Visual quality review

The agent runs the app with the Expo web target and checks the layout with screenshots at 390×844 and 360×800. It **notes that native-specific behavior** (haptics, the real safe areas on a notched device, Dynamic Type) **could not be verified in this environment**, and lists it for the user to check on a device or simulator.

| Found | Fix |
|---|---|
| Quick-action labels at 11pt; "Top up" wrapped at 360 wide | 13pt labels; the action width set to a quarter of the content width; label `numberOfLines={1}` with a shorter "Add" |
| The accent `#10b981` (emerald-500) with white text was 2.5:1 on buttons | Changed to emerald-600 (`#059669`) with bold 18pt text (large text); small accent text uses emerald-700 |
| The transaction list had no section headers for days | Added sticky "Today / Yesterday / Mar 2" headers (15pt, muted) |
| The tab bar had icon-only inactive items in the first pass | Labels added for all tabs |

## Step 7: Final summary (excerpt)

```markdown
**Design direction:** Friendly, safe, effortless. Warm neutrals, single emerald accent,
big confident balance, everything important within thumb reach.

**References:** 3 Mobbin screens (via your logged-in session) + 1 Dribbble concept (URLs listed).
Patterns only; card artwork and icons are original / Lucide.

**Mobile-first decisions:** bottom tabs with labels; quick actions under balance; pinned bottom CTAs in flows;
≥ 44pt targets; neutral (not red) debits; tap-to-hide balance.

**Verification:** Expo web screenshots at 390 and 360 widths reviewed.
NOT verified: haptics, device safe areas, Dynamic Type at max size on a real device. Please check on a simulator.
```
