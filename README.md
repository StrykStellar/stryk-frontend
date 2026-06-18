# StryKStellar — Frontend

> The daily crypto prediction interface for StryKStellar. Duolingo meets Polymarket on Stellar. Stake XLM. Build streaks. Climb the leaderboard.

---

## Overview

The frontend is a **Next.js 14** app (App Router) that connects directly to Stellar wallets, reads on-chain state via the Stellar SDK, and displays leaderboard + streak data from the backend API. It is designed mobile-first and ships as a PWA — installable on iOS and Android.

---

## Core User Flows

```
1. Connect Stellar wallet (Freighter)
         │
         ▼
2. Land on Today's Predictions
   └── Three cards: CELO / BTC / ETH
       Each shows: current price, pool sizes (UP vs DOWN), time left
         │
         ▼
3. Pick direction + enter stake amount (XLM)
   └── Sign & submit transaction via Freighter
         │
         ▼
4. Streak counter animates (+1 day)
   └── If milestone hit → badge toast + confetti
         │
         ▼
5. EOD: round resolves on-chain
   └── Outcome screen: WIN / LOSS
       Winners see: payout amount + Claim button
         │
         ▼
6. Leaderboard — ranked by streak × accuracy × badge multiplier
```

---

## Project Structure

```
strykstellar-frontend/
├── app/
│   ├── layout.tsx               # Root layout — wallet provider, nav
│   ├── page.tsx                 # Today's predictions (home)
│   ├── leaderboard/
│   │   └── page.tsx             # Leaderboard (weekly / monthly / all-time)
│   ├── history/
│   │   └── page.tsx             # User's prediction history + accuracy
│   ├── profile/
│   │   └── [address]/
│   │       └── page.tsx         # Public profile — streak, badges
│   └── claim/
│       └── page.tsx             # Pending winnings claim page
├── components/
│   ├── predict/
│   │   ├── PredictionCard.tsx   # Main UP/DOWN stake card per asset
│   │   ├── StakeInput.tsx       # XLM amount input with balance check
│   │   ├── PriceBar.tsx         # Live price + pool split bar
│   │   └── CountdownTimer.tsx   # Time left in round
│   ├── streak/
│   │   ├── StreakCounter.tsx    # Flame icon + day count
│   │   ├── StreakCalendar.tsx   # GitHub-style activity heatmap
│   │   └── BadgeToast.tsx      # Milestone celebration overlay
│   ├── leaderboard/
│   │   ├── LeaderboardTable.tsx
│   │   ├── LeaderboardRow.tsx
│   │   └── PeriodToggle.tsx
│   ├── shared/
│   │   ├── WalletButton.tsx     # Connect / disconnect Freighter
│   │   ├── XLMAmount.tsx        # Formatted XLM display
│   │   ├── AssetIcon.tsx        # BTC / ETH / CELO icon
│   │   └── LoadingSkeleton.tsx
│   └── layout/
│       ├── BottomNav.tsx        # Mobile bottom nav (4 tabs)
│       └── TopBar.tsx
├── hooks/
│   ├── useWallet.ts             # Freighter connection + address
│   ├── usePrediction.ts         # Submit stake transaction
│   ├── useRound.ts              # Fetch active round state
│   ├── useStreak.ts             # User streak from backend API
│   ├── useLeaderboard.ts        # Leaderboard data from backend API
│   └── useClaim.ts              # Claim winnings transaction
├── lib/
│   ├── stellar.ts               # Stellar SDK client setup
│   ├── contracts.ts             # Contract call builders
│   ├── api.ts                   # Backend API fetch helpers
│   └── format.ts                # XLM, price, percentage formatters
├── public/
│   ├── manifest.json            # PWA manifest
│   └── icons/                   # App icons (192, 512px)
├── styles/
│   └── globals.css
├── next.config.ts
├── .env.local.example
└── README.md
```

---

## Key Components

### `PredictionCard.tsx`

The main game card. One per asset (BTC, ETH, CELO) on the home screen.

```tsx
<PredictionCard
  asset="BTC"
  currentPrice={67420.50}
  openPrice={66800.00}
  upPool={12400}      // XLM staked UP
  downPool={8100}     // XLM staked DOWN
  userPrediction={null}  // null if not yet predicted
  roundStatus="OPEN"
  closesAt={endOfDayUTC}
/>
```

Displays:
- Asset name + live price + % change from open
- Pool split bar (% of XLM on UP vs DOWN)
- UP / DOWN buttons — disabled after prediction or round close
- Time remaining countdown

### `StreakCounter.tsx`

```tsx
<StreakCounter
  currentStreak={12}
  longestStreak={47}
  milestones={[7, 30, 100]}
  earnedBadges={[7]}
/>
```

Shows a flame icon that grows in size and color intensity with streak length. Pulses on new day.

### `LeaderboardTable.tsx`

```tsx
<LeaderboardTable
  period="weekly"     // weekly | monthly | alltime
  entries={leaderboard}
  highlightAddress={userAddress}
/>
```

Columns: Rank, Address (truncated + ENS-style name if set), Streak, Accuracy, Score, Badges.

---

## Wallet Integration

Uses **Freighter** — the standard Stellar browser extension wallet.

```typescript
// hooks/useWallet.ts
import freighter from '@stellar/freighter-api'

export function useWallet() {
  const connect = async () => {
    const { address } = await freighter.getAddress()
    // store in state / context
  }

  const signTransaction = async (xdr: string) => {
    return await freighter.signTransaction(xdr, { network: 'TESTNET' })
  }

  return { connect, signTransaction, address, isConnected }
}
```

---

## Contract Interaction

```typescript
// lib/contracts.ts
import { Contract, TransactionBuilder, Networks, BASE_FEE } from '@stellar/stellar-sdk'

export async function buildStakeTx(
  userAddress: string,
  asset: 'BTC' | 'ETH' | 'CELO',
  direction: 'Up' | 'Down',
  amountXLM: number
) {
  const contract = new Contract(PREDICTION_POOL_ID)
  const account = await server.loadAccount(userAddress)

  const tx = new TransactionBuilder(account, {
    fee: BASE_FEE,
    networkPassphrase: Networks.TESTNET,
  })
    .addOperation(
      contract.call('stake',
        xdr.ScVal.scvAddress(/* user */),
        xdr.ScVal.scvSymbol(asset),
        xdr.ScVal.scvSymbol(direction),
        xdr.ScVal.scvI128(/* amount in stroops */),
      )
    )
    .setTimeout(30)
    .build()

  return tx.toXDR()
}
```

The hook calls `buildStakeTx`, sends the XDR to Freighter for signing, then submits the signed transaction to Horizon.

---

## PWA Configuration

StryKStellar ships as a Progressive Web App — installable on Android and iOS home screens.

**`public/manifest.json`:**
```json
{
  "name": "StryKStellar",
  "short_name": "StryK",
  "description": "Daily crypto predictions on Stellar. Stake XLM. Build streaks.",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0A0A0A",
  "theme_color": "#7C3AED",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

**`next.config.ts`** — enable service worker via `next-pwa`:

```typescript
import withPWA from 'next-pwa'

export default withPWA({
  dest: 'public',
  register: true,
  skipWaiting: true,
})({
  // Next.js config
})
```

---

## Environment Variables

```env
NEXT_PUBLIC_NETWORK=testnet
NEXT_PUBLIC_HORIZON_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_PREDICTION_POOL_ID=C...
NEXT_PUBLIC_STREAK_NFT_ID=C...
NEXT_PUBLIC_REWARD_POOL_ID=C...
NEXT_PUBLIC_API_URL=https://api.strykstellar.xyz/v1
```

---

## Setup & Running

### Install

```bash
git clone https://github.com/yourhandle/strykstellar-frontend
cd strykstellar-frontend
npm install
cp .env.local.example .env.local
# fill in contract IDs and API URL
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Install the Freighter browser extension to connect a wallet.

### Build

```bash
npm run build
npm start
```

### Deploy

```bash
# Vercel (recommended)
vercel --prod
```

Set environment variables in the Vercel dashboard.

---

## Tech Stack

| Layer | Tech |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| Stellar SDK | `@stellar/stellar-sdk` |
| Wallet | `@stellar/freighter-api` |
| State | Zustand |
| Data fetching | TanStack Query (React Query) |
| Charts | Recharts (streak heatmap, pool bars) |
| Animations | Framer Motion (badge toasts, streak pulse) |
| PWA | `next-pwa` |
| Hosting | Vercel |

---

## Pages at a Glance

| Route | Description |
|---|---|
| `/` | Today's predictions — 3 asset cards, active round |
| `/leaderboard` | Weekly / monthly / all-time rankings |
| `/history` | User's prediction history, accuracy graph |
| `/profile/[address]` | Public profile — streak calendar, badges |
| `/claim` | Pending winnings from resolved rounds |

---

## Design Principles

- **Mobile-first** — bottom nav, large tap targets, thumb-zone stake buttons
- **One action per screen** — each card presents exactly one decision: UP or DOWN
- **Streaks are visible everywhere** — flame counter lives in the top bar at all times
- **Speed** — predictions are optimistically updated in UI before on-chain confirmation
- **Dark by default** — crypto-native aesthetic, purple accent (`#7C3AED`)

---

## License

MIT
