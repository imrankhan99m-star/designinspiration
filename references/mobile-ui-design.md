# Mobile UI Design

Mobile users are on small screens, using thumbs, often distracted, and often on slow networks. Mobile design is not desktop design shrunk down. It is designing for **one-handed, glanceable, interruptible** use.

## Contents

1. [Platform context](#platform-context)
2. [Touch targets](#touch-targets)
3. [Thumb zones and reachability](#thumb-zones-and-reachability)
4. [Mobile navigation](#mobile-navigation)
5. [Bottom navigation](#bottom-navigation)
6. [Responsive layouts](#responsive-layouts)
7. [Mobile typography](#mobile-typography)
8. [Mobile forms](#mobile-forms)
9. [Gestures, feedback and motion](#gestures-feedback-and-motion)
10. [Mobile states and performance](#mobile-states-and-performance)
11. [Mobile review checklist](#mobile-review-checklist)

---

## Platform context

| Building | Follow |
|---|---|
| Native iOS (SwiftUI/UIKit) | Apple Human Interface Guidelines: SF Pro, tab bars, navigation bars, sheets |
| Native Android (Compose) | Material Design 3: navigation bar, top app bars, FABs, Material components |
| Cross-platform (React Native, Flutter, Expo) | A neutral shared design, with platform-specific details where users expect them (back behavior, haptics, date pickers, sheets) |
| Mobile web / PWA | Responsive web conventions; respect browser chrome and safe areas; no fake native chrome |

**Read the project first:** React Native projects may use NativeWind, Tamagui, React Native Paper or Gluestack. Use what is there.

## Touch targets

| Guideline | Minimum target |
|---|---|
| Apple HIG | 44 × 44 pt |
| Material Design | 48 × 48 dp |
| WCAG 2.2 (2.5.8, AA) | 24 × 24 CSS px (with spacing exceptions); 44 × 44 recommended (2.5.5, AAA) |

**Rules:**
- The visual element can be smaller than the tap area. Extend the hit area with padding or `hitSlop` (React Native).
- **Spacing between targets:** at least 8px, so users don't hit the wrong one.
- Destructive actions should not sit right next to frequent actions.
- Text links in paragraphs are hard to tap. Prefer full-width rows or buttons for navigation.

## Thumb zones and reachability

Most phone use is one-handed, with the thumb reaching the bottom and center of the screen most easily.

```text
┌───────────────┐
│  hard   hard  │  ← top corners: rare actions (settings, close, profile)
│   ok     ok   │
│  easy  easy   │  ← lower middle: content interaction
│  EASY  EASY   │  ← bottom: primary nav and primary actions
└───────────────┘
```

**Implications:**
- Put **primary navigation at the bottom** (a tab bar).
- Put **primary actions at the bottom**: sticky CTA bars, FABs, bottom sheets.
- Put **rare or destructive actions** at the top or in menus.
- **Bottom sheets** beat centered modals for choices and actions on mobile.

## Mobile navigation

| Pattern | Best for | Notes |
|---|---|---|
| **Bottom tab bar** | 3–5 top-level destinations, frequent switching | The default for most apps. Always visible |
| **Top app bar + back** | Hierarchical drill-down | Title centered (iOS) or left (Android); back on the left; 1–2 actions on the right |
| **Hamburger drawer** | Many secondary destinations, mobile web | Low discoverability: don't hide primary destinations here |
| **Segmented control / top tabs** | 2–4 sibling views within a screen | Swipeable on Android |
| **Bottom sheet** | Contextual actions, filters, pickers | Supports partial (peek) and full heights; drag handle; dismiss on swipe down |
| **FAB** | One dominant creation action (Android/Material) | Bottom right; don't use more than one |

**Wayfinding:** a clear screen title, a visible back affordance, and preserved scroll position and tab state when switching tabs.

## Bottom navigation

- **3–5 items.** Two is too few (use tabs instead); six or more doesn't fit, so move extras to a "More" item or a profile screen.
- **Icon + label** for every item. Icon-only tab bars hurt discoverability. Labels are 10–12px, weight 500.
- Height: about 49pt plus the safe area (iOS), or 80dp (Material 3).
- **Active state:** a filled icon variant plus the primary color, or a pill indicator behind the icon (Material 3). Inactive items in a muted color that still meets 3:1 for the icon.
- **Order by importance and frequency.** Home first. A central "+" action is acceptable for creation-centric apps (social, fintech transfers).
- **Respect the safe area:** `padding-bottom: env(safe-area-inset-bottom)` on the web, `SafeAreaView` or `useSafeAreaInsets` in React Native.
- Hide the bottom bar on immersive or flow screens (checkout, compose, camera), and show it on top-level screens.
- Badges for notifications: small dots or counts, sparingly.

## Responsive layouts

- **Single column by default.** Use two columns only for compact items (a photo grid, 2-up stat cards).
- **Screen margins:** 16px (common), or 20–24px for an airier feel. Keep them consistent on every screen.
- **Cards:** full width minus the margins; 12–16px radius; 16px padding.
- **Lists over tables:** rows of 56–72px with a leading avatar or icon, a title and subtitle, and a trailing value or chevron.
- **Horizontal scroll carousels:** good for secondary collections (cards, quick actions). Show a partial next item so the scroll is discoverable.
- **Viewport units:** use `100dvh` (dynamic viewport) instead of `100vh` on mobile web to avoid browser-chrome jumps.
- **Safe areas:** account for the notch or Dynamic Island, the home indicator, and Android gesture areas. On the web, use `viewport-fit=cover` plus `env(safe-area-inset-*)`.
- **Orientation and large phones:** test at 360 (small Android), 390 or 393 (common iPhone sizes), and 430 (Pro Max). Tablets often need a two-pane layout.

## Mobile typography

| Role | Size | Notes |
|---|---|---|
| Large title | 28–34 | iOS large titles collapse on scroll |
| Screen title | 17–20, semibold | |
| Body | 16–17 | iOS body is 17pt; **16px minimum** on mobile web inputs to prevent iOS zoom-on-focus |
| Secondary | 14–15 | |
| Caption | 12–13 | Use sparingly |
| Hero number (balance, total) | 32–48, semibold, tabular | The focal point of financial or fitness home screens |

- **Support Dynamic Type / font scaling.** Layouts must not break at 130–200% text size. Avoid fixed-height text containers.
- Use the platform font (SF Pro / Roboto, or `system-ui`) for a native feel, or the brand font for brand-forward apps.
- Shorter line lengths naturally; keep paragraphs short (2–3 lines).
- Truncate titles with an ellipsis rather than shrinking the font.

## Mobile forms

Forms are where mobile UX succeeds or fails.

- **One column, labels above the inputs.** Never rely on placeholder text alone as a label.
- **Input height:** 44–52px; font size **16px or more** (prevents iOS Safari zoom).
- **Correct keyboard types:** `type="email"`, `type="tel"`, `inputmode="numeric"` / `"decimal"`; in React Native, `keyboardType`.
- **Autofill:** `autocomplete="email"`, `"one-time-code"`, `"cc-number"`, `"street-address"`; in React Native, `textContentType` / `autoComplete`.
- **Return key behavior:** "Next" moves to the next field; the last field submits.
- **Minimize typing:** pickers, toggles, segmented controls, smart defaults, and auto-detection (card type, city from postcode).
- **Inline validation** after blur, not on every keystroke; errors appear directly below the field, in plain language.
- **Keep the CTA visible:** a sticky bottom button that sits above the keyboard (`KeyboardAvoidingView` in React Native, or the `visualViewport` API on the web).
- **Split long forms into steps** with a progress indicator; keep each step short.
- **Password fields:** a show/hide toggle; no confirm-password field when you have a reset flow.
- **OTP:** a single input with `autocomplete="one-time-code"`, displayed as segmented boxes.

## Gestures, feedback and motion

- **Gestures supplement buttons, they never replace them.** Swipe-to-delete also needs an accessible menu option.
- Standard gestures: pull-to-refresh, swipe back (iOS edge), swipe to dismiss sheets, long-press for context menus.
- **Pressed states:** an immediate visual response (opacity 0.7, a scale of 0.97, or a ripple on Android).
- **Haptics** (native): light impact for toggles and selections, success or error notifications for outcomes. Use them sparingly.
- **Motion:** 200–300ms for most transitions; spring physics feel native. Respect reduced-motion settings.
- **Optimistic UI:** update immediately and reconcile with the server. Mobile networks are slow.

## Mobile states and performance

- **Skeletons** for loading lists and cards. Avoid blocking full-screen spinners.
- **Offline / poor connection:** a clear banner, cached content where possible, queued actions with retry.
- **Empty states:** a friendly icon, one line, one CTA, centered vertically in the available space.
- **Errors:** inline for forms; a toast or snackbar (at the bottom, above the tab bar) for transient failures, with retry.
- **Performance:** lazy-load images with fixed aspect ratios; virtualize long lists (`FlatList`/`FlashList` in React Native); keep the main-thread work light for smooth scrolling.

## Mobile review checklist

- [ ] All touch targets are at least 44×44pt (iOS) or 48×48dp (Android), with 8px or more between them.
- [ ] Primary navigation is at the bottom, with 3–5 labeled items.
- [ ] Primary actions are in the thumb zone; destructive actions are not adjacent to frequent ones.
- [ ] Safe areas are respected (notch, home indicator) on every screen.
- [ ] Body text is 16px or larger; layouts survive 200% font scaling.
- [ ] Inputs use the correct keyboard types and autofill; the CTA stays visible above the keyboard.
- [ ] Every gesture has a visible alternative.
- [ ] Tested at 360, 390 and 430 widths; nothing overflows horizontally.
- [ ] Loading, empty, offline and error states are designed.
- [ ] Contrast meets AA in both light and dark modes.
