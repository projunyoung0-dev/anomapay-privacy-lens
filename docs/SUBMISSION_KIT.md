# Submission Kit — Privacy Lens

Ready-to-use drafts for the **BNB Privacy Hackathon — AnomaPay Track** ("AnomaPay — Onchain Privacy Made Easy", $10,000).
The GitHub repo and GitHub Pages links are already filled in (`projunyoung0-dev`); only `[X_POST_URL]` and `[VIDEO_URL]` remain to be filled after you post and record.

> **Before you submit:** the app is deployed on GitHub Pages (see `README.md`); still to do: publish the X post and upload the demo video. HackQuest requires four links: **Project codebase · App website · X post introducing the product · Video pitch**.

---

## 0. Pre-submission checklist

| # | Item | Value / Where |
|---|---|---|
| 1 | **Track selected on HackQuest** | AnomaPay — Onchain Privacy Made Easy |
| 2 | **Project codebase (GitHub repo, public)** | `https://github.com/projunyoung0-dev/anomapay-privacy-lens` |
| 3 | **App website (GitHub Pages)** | `https://projunyoung0-dev.github.io/anomapay-privacy-lens/` |
| 4 | **X post introducing the product** | Post drafted in §2, link copied from X after posting |
| 5 | **Video pitch (≤ 2 min)** | Script in §3, uploaded to YouTube (unlisted/public) or X/Loom |
| 6 | **Repo details** | `index.html`, `README.md`, `SUBMISSION_KIT.md`, `screenshots/` present; add a short repo description + website field on GitHub |
| 7 | **Deadline** | Submission window on HackQuest: Dec 15, 2026 – **Jan 15, 2027 18:59** (as displayed on the HackQuest page — confirm the timezone on HackQuest itself) |
| 8 | **Prize** | $10,000 total for the AnomaPay track; allocation pending |

---

## 1. HackQuest project profile

### Project title

```
Privacy Lens — Transparent vs. Shielded Payments Explorer
```

### Tagline (pick one)

```
See exactly what a payment reveals — a live, side-by-side simulator of standard ERC-20 transfers vs. shielded AnomaPay payments.
```

Shorter alternative:

```
Same payment, two realities: what a block explorer exposes vs. what AnomaPay keeps private.
```

### Track

`AnomaPay — Onchain Privacy Made Easy`

### Team / Builder

`Mujeok Notes`

### Tags / built with

`HTML · CSS · JavaScript · AnomaPay · Privacy Education · Onboarding · Simulator`

### Links block

```
Live app:    https://projunyoung0-dev.github.io/anomapay-privacy-lens/
Codebase:    https://github.com/projunyoung0-dev/anomapay-privacy-lens
X post:      [X_POST_URL]
Video pitch: [VIDEO_URL]
AnomaPay:    https://anomapay.app/
Docs used:   https://docs.anoma.net/anoma-pay-introduction
```

### Full description (paste into HackQuest)

**The problem**
On a public EVM chain, one ordinary transfer exposes who paid whom, how much, when, and the full balance history and counterparty graph around both wallets — forever, to anyone with an internet connection. AnomaPay solves this with a shielded pool on EVM chains: the total shielded pool balance stays public, while ownership and internal transfers stay private to the involved parties. But that benefit is abstract. Most people cannot feel the difference between "everything is public" and "only the pool total is public" until they see both side by side.

**What Privacy Lens is**
Privacy Lens is a polished, single-file, zero-dependency web app that puts a standard ERC-20 transfer next to a shielded AnomaPay payment on the same chain — live, in the browser, in seconds. It is an interactive educational simulator and onboarding tool, built for the AnomaPay track's explicit invitation to "privacy education or onboarding" entries.

**What you can do in 60 seconds**
- Pick one of four real-world scenarios: Freelancer Payroll ($2,400 USDT), Birthday Gift ($150 USDC), AI Agent Payout ($45 USDC), Treasury Transfer ($18,000 WBTC).
- Fine-tune the chain (BNB Smart Chain, Ethereum, Arbitrum, Monad, Stable), token (USDC, USDT, USDT0, ETH, XAUm, MON, STABLE, WBTC, XAN) and amount — all grounded in AnomaPay V1's live lists.
- Compare the two paths side by side:
  – **Transparent:** simulated block-explorer view with sender, receiver, exact amount, gas paid separately in the native token, full public balance history, and a counterparty link graph.
  – **Shielded:** what the public sees (the Anoma Protocol Adapter and the pool total only) vs. what stays private to sender and receiver (owner, amount, counterparty, memo, gas paid in the same token).
- Watch the **Exposure Score** drop (e.g. 93 → 11 out of 100) and toggle **Outside observer / Participant**: outsiders see redacted fields and an unidentifiable owner among anonymous pool members; participants can reveal their own details while the public still sees only the pool total.
- Try the **Gas abstraction** explainer: "Pay gas in native BNB" vs. "Pay gas in USDT via AnomaPay", with step-by-step flows and a side-by-side comparison table.
- Follow the **1-minute onboarding checklist** that opens anomapay.app and the AnomaPay intro docs; progress is saved in the browser. Full EN / 한국어 toggle.

**Grounded in AnomaPay V1 (verified Dec 30, 2026 against docs.anoma.net/anoma-pay-introduction)**
- AnomaPay is a privacy-preserving payments network built on the Anoma Distributed Operating System, using the Anoma Resource Machine for shielded transfers of ERC-20 tokens on EVM chains.
- V1 is live on Ethereum Mainnet, BNB Smart Chain, Arbitrum, Monad and Stable, supporting USDC, USDT, USDT0, ETH, XAUm, MON, STABLE, WBTC and XAN.
- The Anoma Protocol Adapter is a smart contract on each supported EVM chain that verifies proofs and controls shielded funds via forwarder contracts.
- The shielded pool total is public; who owns which tokens and internal transfer details stay private to the involved parties.
- Gas abstraction: pay gas in any token as part of your payment.
- Web app at anomapay.app — no downloads required; pay contacts via payment links (email, Telegram, X).

**Honest scope**
Privacy Lens is an interactive educational simulator & onboarding tool. It does not request wallet keys, hold funds, or submit real on-chain transactions. It does not call the AnomaPay SDK or contract endpoints. Every address, balance, pool total, history row and fee shown is synthetic demo data, and the exposure score is an illustrative heuristic. The app says all of this on the page itself. It is an independent project by Mujeok Notes and is not affiliated with or endorsed by Anoma or BNB Chain.

**Quality bar**
Single static HTML file (no build step, no frameworks, no external requests, works offline and from `file://`), responsive from 390 px to 1440 px, keyboard accessible, `prefers-reduced-motion` support, EN/KO localization, and verified with 71 automated headless-Chromium checks (zero console errors, zero external network requests).

**Links**
- Live app: `https://projunyoung0-dev.github.io/anomapay-privacy-lens/`
- Codebase: `https://github.com/projunyoung0-dev/anomapay-privacy-lens`
- X post: `[X_POST_URL]`
- Video pitch: `[VIDEO_URL]`
- Built on facts from: https://docs.anoma.net/anoma-pay-introduction · https://anomapay.app/

### One-line "why this wins" (for the form's short-answer field, if any)

```
Privacy Lens makes AnomaPay's shielded-pool advantage obvious in 10 seconds: a live side-by-side of what a normal ERC-20 transfer exposes vs. what AnomaPay keeps private — grounded in the V1 docs, honest about being a simulator, and it ends by walking the user into anomapay.app.
```

---

## 2. X (Twitter) posts

> **Tips**
> - Attach `screenshots/desktop-en-simulator.png` (or a 20–30 s screen recording) to the launch post — posts with media get far more reach.
> - `[APP_URL]` and `[GH_URL]` below are already filled with the live GitHub Pages and repo links; only `[VIDEO_URL]` (and `[X_POST_URL]` after posting) remain to be filled. X counts every URL as 23 characters regardless of length.
> - Verify official handles (@BNBChain, Anoma) on X before tagging; only tag them if you're comfortable doing so.
> - Keep the "simulator, no real transactions" line in the post — it builds trust and matches the app.

### 2.1 Launch post (single)

```
Every payment on a public chain tells the internet who paid whom, how much, and your full history.

Privacy Lens shows the fix in seconds: normal ERC-20 vs. shielded AnomaPay, side by side.

🔗 https://projunyoung0-dev.github.io/anomapay-privacy-lens/

Simulator · no wallets · no real funds
```

### 2.2 Thread (6 posts)

**1/6**
```
Your salary, your rent, your client list — all public onchain, forever.

We built Privacy Lens to make the fix visible in 10 seconds: same payment, one transparent, one shielded with AnomaPay, side by side.

🧵👇
```
Attach: `screenshots/desktop-en-simulator.png`

**2/6**
```
Left card = a normal ERC-20 transfer. A block explorer shows:
• sender & receiver
• the exact amount
• your full balance history
• a graph of everyone you pay

Exposure score: 93/100.
```

**3/6**
```
Right card = the same payment through AnomaPay.

The public sees the Anoma Protocol Adapter and the pool total — that's it.
Owner, amount, counterparty, memo and gas stay private to sender & receiver.

Exposure score: 11/100.
```

**4/6**
```
Toggle "Outside observer" → "Participant": only the two people involved can reveal the private details, while the public still sees just the pool total.

Try the 4 scenarios: freelancer payroll, birthday gift, AI agent payout, treasury transfer.
```

**5/6**
```
Gas abstraction, explained interactively: normally you need native BNB for fees (or you're stuck). With AnomaPay, the fee is included in the token you're already sending.

Plus a 1-minute onboarding checklist that drops you straight into anomapay.app.
```

**6/6**
```
Privacy Lens: one HTML file, zero dependencies, works offline, EN/KO — and honest about what it is. An educational simulator: no wallet keys, no funds, no real transactions.

Try it: https://projunyoung0-dev.github.io/anomapay-privacy-lens/
Code: https://github.com/projunyoung0-dev/anomapay-privacy-lens

BNB Privacy Hackathon · AnomaPay track
```
(Only tag the official account after confirming its handle.)

### 2.3 Korean launch post (optional, for your own audience)

```
퍼블릭 체인에서 결제 한 번이 알려주는 것: 누가 누구에게, 얼마를 — 그리고 전체 거래 내역까지.

Privacy Lens는 일반 ERC-20 전송과 AnomaPay 실드 결제를 나란히 비교하는 시뮬레이터. 노출 점수 93 → 11.

🔗 https://projunyoung0-dev.github.io/anomapay-privacy-lens/

지갑 키·자금 요청 없음 · 데이터는 합성 예시
```

(X weighted length: 268 / 280 — the earlier longer Korean draft was 338 weighted because Hangul counts double, so it was trimmed to fit. The English launch post §2.1 is 257 weighted; thread 6/6 is 276 weighted, both within 280.)

---

## 3. 2-minute demo video script

### Production notes

- **Format:** 1920×1080 (or 1440×900 browser capture) horizontal, 30/60 fps, dark browser chrome, 100% zoom, English UI (flash the 한국어 toggle once at 1:24 for global-APP appeal).
- **Tools:** OBS Studio (free) or Loom; record browser window; add auto-captions; quiet lo-fi background music at ~10% volume.
- **Pacing:** about 145 words per minute → the narration below is ~300 words ≈ 2:00–2:05. Trim scene 8 if you need to be strictly under 2:00.
- **Cursor:** slow, deliberate moves; hover on the item you're talking about; click only when the narration says so.
- **Suggested title:** `Privacy Lens — See exactly what a payment reveals (AnomaPay Track, BNB Privacy Hackathon)`
- **Suggested description:** the §1 tagline + links to the live app, repo, and AnomaPay docs. Mention "educational simulator, all data synthetic".

### Scene-by-scene script

| Time | On-screen action | Voiceover (EN) | On-screen caption |
|---|---|---|---|
| **0:00–0:08** | Open on the **hero** and scroll a little to the transparent card's counterparty graph; slow zoom on the graph. | "Every payment you make on a public chain can be read by anyone, forever. Here's exactly what that looks like." | *What does one payment reveal?* |
| **0:08–0:20** | Show the **transparent card** (explorer rows → history → graph) for the default Freelancer Payroll scenario. | "A normal ERC-20 transfer publishes the sender, the receiver, the exact amount, your entire balance history, and a map of everyone you transact with. AnomaPay shields the private details on EVM chains you already use." | *Sender · Receiver · Amount · History · Counterparties* |
| **0:20–0:30** | Scroll up to the **hero + honesty strip**. | "This is Privacy Lens — a transparent-versus-shielded payments explorer. It's an educational simulator: no wallet keys, no funds, no real transactions. Every number is synthetic." | *Educational simulator · no keys · no funds · synthetic data* |
| **0:30–0:44** | In **Scenario**, click through the 4 presets quickly and land on **Freelancer Payroll**. Open the **Chain** and **Token** dropdowns to flash the V1 lists. | "Pick a real-world scenario: freelancer payroll, a birthday gift, an AI agent payout, or a treasury move. Fine-tune the chain, token, and amount — all chains and tokens come from AnomaPay V1's live list." | *4 scenarios · 5 chains · 9 tokens — from AnomaPay V1* |
| **0:44–0:58** | Hover the **Transparent** card top to bottom: From/To, Amount, Gas, history rows, link graph. Point at **93/100**. | "On the left, the transparent transfer: a block explorer view exposing both wallets, the exact amount, past transactions, and a counterparty graph anyone can follow. Public exposure score: ninety-three out of a hundred." | *Exposure 93/100 — public to everyone* |
| **0:58–1:12** | Move to the **Shielded** card: pool total, member dots, then the five locked private rows and the "what the public sees" note. Point at **11/100**. | "On the right, the same payment through AnomaPay. The public sees the Anoma Protocol Adapter and the pool total — that's it. Ownership, amount, counterparty, memo, and gas stay private to sender and receiver. Exposure drops to eleven." | *Pool total = public · everything else = private · 11/100* |
| **1:12–1:26** | Click **Participant** in the "View as" toggle. Show the five rows revealing values + the **Exposure ledger** switching icons. | "Switch from outside observer to participant. Now the sender and receiver can see their own details — while the public still sees only the pool total. The exposure ledger shows exactly what's public and what's private." | *Participant view — only the two parties can see this* |
| **1:26–1:40** | Switch to **Treasury Transfer**; edit the amount field (e.g. type `0.4`) and show the score, history and graph updating live. Flip the language toggle to **한국어** for two seconds and back. | "Change the scenario or amount and everything updates live — the exposure score adapts to an eighteen-thousand-dollar treasury move, with the same privacy boundary." | *Live updates · EN / 한국어* |
| **1:40–1:50** | Scroll to **Gas abstraction**. Click "Pay gas in native BNB", then "Pay gas in USDT via AnomaPay". Point at the comparison table rows. | "Gas abstraction is the other pain point. Normally you need native BNB for fees. With AnomaPay, the fee is included in the token you're already sending. No top-ups, no swaps." | *Hold BNB + USDT → USDT only* |
| **1:50–1:57** | Scroll to **1-minute onboarding**; tick step 1 and step 2; hover the "Open anomapay.app" button. | "Five checkbox steps take a new user through their first shielded payment at anomapay.app." | *1-minute onboarding checklist* |
| **1:57–2:05** | Scroll to the **honesty & grounding** section, then cut to a clean end card with the app URL, repo URL and "Mujeok Notes". | "Privacy Lens: transparent versus shielded, side by side. An independent project by Mujeok Notes for the AnomaPay track. Try it at the link below." | *Privacy Lens · by Mujeok Notes · https://projunyoung0-dev.github.io/anomapay-privacy-lens/* |

### Clean voiceover script (read-only copy)

> Every payment you make on a public chain can be read by anyone, forever. Here's exactly what that looks like.
>
> A normal ERC-20 transfer publishes the sender, the receiver, the exact amount, your entire balance history, and a map of everyone you transact with. AnomaPay shields the private details on EVM chains you already use.
>
> This is Privacy Lens — a transparent-versus-shielded payments explorer. It's an educational simulator: no wallet keys, no funds, no real transactions. Every number is synthetic.
>
> Pick a real-world scenario: freelancer payroll, a birthday gift, an AI agent payout, or a treasury move. Fine-tune the chain, token, and amount — all chains and tokens come from AnomaPay V1's live list.
>
> On the left, the transparent transfer: a block explorer view exposing both wallets, the exact amount, past transactions, and a counterparty graph anyone can follow. Public exposure score: ninety-three out of a hundred.
>
> On the right, the same payment through AnomaPay. The public sees the Anoma Protocol Adapter and the pool total — that's it. Ownership, amount, counterparty, memo, and gas stay private to sender and receiver. Exposure drops to eleven.
>
> Switch from outside observer to participant. Now the sender and receiver can see their own details — while the public still sees only the pool total. The exposure ledger shows exactly what's public and what's private.
>
> Change the scenario or amount and everything updates live — the exposure score adapts to an eighteen-thousand-dollar treasury move, with the same privacy boundary.
>
> Gas abstraction is the other pain point. Normally you need native BNB for fees. With AnomaPay, the fee is included in the token you're already sending. No top-ups, no swaps.
>
> Five checkbox steps take a new user through their first shielded payment at anomapay.app.
>
> Privacy Lens: transparent versus shielded, side by side. An independent project by Mujeok Notes for the AnomaPay track. Try it at the link below.

### End card (on-screen text)

```
Privacy Lens — Transparent vs. Shielded Payments Explorer
by Mujeok Notes · BNB Privacy Hackathon · AnomaPay Track

Try it:  https://projunyoung0-dev.github.io/anomapay-privacy-lens/
Code:    https://github.com/projunyoung0-dev/anomapay-privacy-lens
Facts:   docs.anoma.net/anoma-pay-introduction

Educational simulator · synthetic data only · no keys, no funds, no real transactions
```

### Optional Korean voiceover (condensed, ~60 seconds for a shorter KO cut)

> 퍼블릭 체인에서 결제 한 번은 누가 누구에게 얼마를 보냈는지, 그리고 전체 거래 내역까지 영원히 공개합니다.
>
> Privacy Lens는 같은 결제를 일반 ERC-20 전송과 AnomaPay 실드 결제로 나란히 비교하는 교육용 시뮬레이터입니다. 왼쪽은 모든 것이 공개되는 블록 익스플로러 화면, 오른쪽은 AnomaPay에서 공개되는 풀 총잔액만 보여주고 소유자·금액·상대방·메모·가스는 당사자에게만 비공개로 둡니다. 노출 점수는 93점에서 11점으로 떨어집니다.
>
> 관찰자와 당사자를 전환해 보고, 시나리오·체인·토큰·금액을 바꿔 보세요. 가스 추상화 비교와 1분 온보딩 체크리스트도 포함되어 있습니다.
>
> 지갑 키나 자금은 다루지 않으며, 모든 수치는 합성 데이터입니다. BNB 프라이버시 해커톤 AnomaPay 트랙, Mujeok Notes의 독립 프로젝트입니다. 링크에서 직접 체험해 보세요.

---

## 4. Likely judge questions — short honest answers

**Q: Does this integrate the AnomaPay SDK or a smart contract?**
A: No. This is an education / onboarding entry for the AnomaPay track, which explicitly welcomes non-code and education entries. It turns AnomaPay V1's documented mechanics — the Anoma Protocol Adapter, the public pool total vs. private ownership, shielded internal transfers, and gas abstraction — into a hands-on simulator, then links users to anomapay.app to do the real thing. All chains and tokens in the selectors match AnomaPay V1's live lists (verified Dec 30, 2026).

**Q: Why is the exposure score 93 vs. 11? Is that measured?**
A: No — it is an illustrative heuristic: a per-scenario base score adjusted slightly by the USD size of the payment. It exists to make the contrast readable at a glance, and the page labels all numbers as illustrative/synthetic.

**Q: Is anything on the page real?**
A: The factual claims about AnomaPay V1 are taken from docs.anoma.net/anoma-pay-introduction and anomapay.app (sources listed in the "Grounding" section). Every address, balance, pool total, history row and fee is synthetic demo data. The app states this in the header badge, a strip under the hero, the simulator, and the grounding section.

**Q: Does it hold keys or funds?**
A: No. It makes zero network requests and has no wallet connection. It cannot move funds; there is nothing to connect.

**Q: Mobile? Accessibility?**
A: Responsive from 390 px to 1440 px with no horizontal overflow at any tested width; semantic headings, skip link, keyboard-operable toggles, `aria-pressed` states, screen-reader labels for redacted values, visible focus rings, and reduced-motion support.

---

## 5. What to fill in before submitting

- [x] Replace `[GH_USER]` placeholders with `projunyoung0-dev` in `README.md` and this file.
- [x] Deploy to GitHub Pages and confirm the URL loads (`https://projunyoung0-dev.github.io/anomapay-privacy-lens/`).
- [ ] Publish the X post (§2.1) with a screenshot or clip, and copy its URL.
- [ ] Record, upload and caption the 2-minute video (§3), and copy its URL.
- [ ] Confirm the timezone of the HackQuest deadline (page shows **Jan 15, 2027 18:59**) and submit with time to spare.
