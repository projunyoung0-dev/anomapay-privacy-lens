# Privacy Lens — Transparent vs. Shielded Payments Explorer

**See exactly what a payment reveals.**

An interactive, single-file web app by **Mujeok Notes** for the **BNB Privacy Hackathon — AnomaPay Track** ("AnomaPay — Onchain Privacy Made Easy", $10,000).

[![Track](https://img.shields.io/badge/BNB%20Privacy%20Hackathon-AnomaPay%20Track-34d399?style=flat-square)](#)
[![Build](https://img.shields.io/badge/build-none%20%C2%B7%20single%20HTML%20file-22d3ee?style=flat-square)](#)
[![Simulator](https://img.shields.io/badge/data-100%25%20synthetic-f59e0b?style=flat-square)](#-honest-scope--limitations)

| | |
|---|---|
| **Live app (GitHub Pages)** | https://projunyoung0-dev.github.io/anomapay-privacy-lens/ |
| **Codebase (GitHub)** | https://github.com/projunyoung0-dev/anomapay-privacy-lens |
| **AnomaPay app** | https://anomapay.app/ |
| **AnomaPay docs (grounding source)** | https://docs.anoma.net/anoma-pay-introduction |
| **HackQuest hackathon page** | https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon |

---

## The problem

On a public EVM chain, a single ordinary transfer exposes **who paid whom, how much, when, and the full balance history and counterparty graph around both wallets** — forever, to anyone.

AnomaPay fixes this with a shielded pool on EVM chains: the **total** shielded pool balance stays public, while ownership and internal transfers are private to the involved parties. But that benefit is abstract — most people cannot *feel* the difference between "everything is public" and "only the pool total is public" until they see both side by side.

**Privacy Lens makes that difference visible in seconds** — with a live simulator, a gas-abstraction explainer, and a 1-minute onboarding checklist that hands the user straight to AnomaPay.

---

## What Privacy Lens does

A zero-dependency, offline-capable single page (`index.html`) with an **EN / 한국어 toggle** (English by default for judges):

| Feature | What it does |
|---|---|
| **4 interactive scenario presets** | Freelancer Payroll (`$2,400 USDT`), Birthday Gift (`$150 USDC`), AI Agent Payout (`$45 USDC`), Treasury Transfer (`$18,000 WBTC` — `0.25 WBTC` at an illustrative price) |
| **Real AnomaPay V1 selectors** | Chains: BNB Smart Chain, Ethereum, Arbitrum, Monad, Stable · Tokens: USDC, USDT, USDT0, ETH, XAUm, MON, STABLE, WBTC, XAN · editable amount with live `≈ $` estimate |
| **Side-by-side live simulator** | **Left — Transparent (standard ERC-20):** a simulated block-explorer view with sender, receiver, exact amount, gas paid separately in the native token, full public balance history, and a counterparty link graph. **Right — Shielded (AnomaPay):** what the public sees (the Anoma Protocol Adapter and the **pool total only**) vs. what stays private to sender & receiver (owner, amount, counterparty, memo, gas paid in the same token) |
| **Exposure Score meter** | A 0–100 public-exposure score for both paths (e.g. `93 → 11`), with an exposure-delta pill and a live "Exposure ledger" of public vs. private data points |
| **"Outside observer / Participant" toggle** | Outside observer: every private field is redacted behind lock icons and the shielded owner is unidentifiable among 30 anonymous pool members. Participant: the sender/receiver can reveal their own details (owner, amount, counterparty, memo, gas) while the public still sees only the pool total |
| **Gas abstraction explainer** | Toggle **"Pay gas in native {BNB/ETH/MON/USDT0}"** vs. **"Pay gas in {token} via AnomaPay"**: 3-step flows, a side-by-side table ("You must hold", "Fee paid in", "With 0 BNB in your wallet", "Extra steps"), and an honest same-token note (`ETH` on Ethereum/Arbitrum, `MON` on Monad, `USDT0` on Stable) |
| **1-minute onboarding checklist** | 5 checkable steps → opens `anomapay.app` and the AnomaPay intro docs; progress persists in `localStorage` with a reset button and a completion banner |
| **Honesty & grounding section** | States plainly that Privacy Lens is an educational simulator, lists the grounded AnomaPay V1 facts with sources, maps each simulator element to the AnomaPay concept it illustrates, and marks every number as synthetic |
| **Finishing touches** | Fully responsive (390 → 1440 px), keyboard accessible, `prefers-reduced-motion` support, no external fonts, scripts, images or network requests, works from `file://` |

### Screenshots

| Simulator (EN, observer view) | Shielded card (participant view) |
|---|---|
| ![Simulator](screenshots/desktop-en-simulator.png) | ![Shielded card](screenshots/desktop-en-shielded-participant.png) |

| Full page (EN) | Korean simulator | Mobile |
|---|---|---|
| [screenshots/desktop-en-full.png](screenshots/desktop-en-full.png) | ![KO](screenshots/desktop-ko-simulator-participant.png) | ![Mobile](screenshots/mobile-en-hero.png) |

---

## Grounded AnomaPay V1 concepts (verified Dec 30, 2026)

Everything factual in the app comes from the official AnomaPay introduction at
<https://docs.anoma.net/anoma-pay-introduction> and <https://anomapay.app/>:

- **AnomaPay** is a privacy-preserving payments network built on the **Anoma Distributed Operating System**; it uses the **Anoma Resource Machine** to enable shielded transfers of ERC-20 tokens on EVM-compatible blockchains.
- **V1 is live on**: Ethereum Mainnet, BNB Smart Chain, Arbitrum, Monad, and Stable.
- **Supported tokens**: USDC, USDT, USDT0, ETH, XAUm, MON, STABLE, WBTC, XAN.
- **Anoma Protocol Adapter**: a smart contract deployed on every supported EVM chain that verifies the cryptographic proofs authorizing transfers and controls shielded funds via deployed forwarder contracts.
- **Shielded vs. Transparent**: the **total shielded pool balance is public**; who owns which tokens inside the pool — and internal transfers between AnomaPay users — are **private to the involved users**.
- **Gas abstraction**: pay for gas in any token as part of your payment; the underlying gas management is handled by AnomaPay's infrastructure.
- **Access**: web app at `anomapay.app`, no downloads or extensions required; pay contacts via payment links (email, Telegram, X).

How the simulator maps to those concepts:

| Simulator element | AnomaPay concept it illustrates |
|---|---|
| "What the public sees" panel with the pool total | Public shielded-pool balance held by the Anoma Protocol Adapter |
| Outside-observer / participant toggle and redacted private rows | Internal transfers and ownership visible only to involved users |
| "Deposit / withdraw boundary" note in the Exposure ledger | Deposits into / withdrawals from the pool appear as transfers to/from the adapter; inside the pool, ownership and transfers stay private |
| Gas toggle and comparison table | Gas abstraction — pay gas in any token as part of the payment |

---

## Honest scope & limitations

> **Privacy Lens is an interactive educational simulator & onboarding tool. It does not request wallet keys, hold funds, or submit real on-chain transactions. Every address, balance, pool total, history row and fee on this page is synthetic demo data.**

- **Not an SDK integration.** Privacy Lens does not call the AnomaPay SDK or contract endpoints; it is an education / onboarding entry, which the AnomaPay track explicitly welcomes ("Technical builds, LLM-assisted projects and non-code entries are welcome" — "privacy education or onboarding").
- **Exposure scores are illustrative heuristics** (a base per scenario, lightly adjusted by the USD size of the payment), not measurements of any real chain data.
- **Illustrative numbers.** Pool totals, gas fees, addresses (`0x7A3f…9C2e` etc.) and USD prices are made-up demo values; nothing should be read as a quote or live state.
- **Boundary honesty.** The app explicitly notes that deposits into and withdrawals out of the shielded pool are visible as transfers to/from the adapter — the privacy advantage applies to ownership and internal transfers *inside* the pool, not to the boundary.
- **Independence.** An independent hackathon project by Mujeok Notes. Not affiliated with or endorsed by Anoma or BNB Chain.
- **No analytics, no cookies, no network calls.** The only persisted state is the language preference and checklist progress in `localStorage`.

---

## Run locally

No build step, no dependencies, no server required:

```bash
# Option 1 — just open the file
open index.html            # macOS   (or: xdg-open index.html on Linux, start index.html on Windows)

# Option 2 — any static server (optional)
python3 -m http.server 8000
# → http://localhost:8000/index.html
```

Requires any modern browser (Chrome, Safari, Firefox, Edge). Works fully offline.

---

## Deploy to GitHub Pages

> Already deployed by this repo: the live site is <https://projunyoung0-dev.github.io/anomapay-privacy-lens/> (Pages: `main` branch, `/` root). The steps below are for reproducing the deployment elsewhere.

1. Create a new public repository (for example, `anomapay-privacy-lens`) and put the contents of this folder at its root (`index.html`, `README.md`, `SUBMISSION_KIT.md`, `screenshots/`).

   ```bash
   cd anomapay-privacy-lens
   git init -b main
   git add .
   git commit -m "Privacy Lens — Transparent vs. Shielded Payments Explorer (AnomaPay track)"
   git remote add origin https://github.com/projunyoung0-dev/anomapay-privacy-lens.git
   git push -u origin main
   ```

2. On GitHub: **Settings → Pages → Build and deployment → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save**.
3. Wait 1–2 minutes for the first deployment. Your app is live at:
   https://projunyoung0-dev.github.io/anomapay-privacy-lens/
4. Paste that URL into the HackQuest submission as the **App website**.
5. Optional: add the screenshot from `screenshots/desktop-en-simulator.png` as the GitHub repo's social preview image (Settings → General → Social preview).

> Because everything is in one static `index.html`, GitHub Pages, Netlify, Vercel, Cloudflare Pages or any static host works without configuration.

---

## How it addresses the AnomaPay judging criteria

| Criterion (HackQuest, provisional) | How Privacy Lens answers it |
|---|---|
| **AnomaPay integration or use** | Turns AnomaPay V1's core mechanics (Anoma Protocol Adapter, public pool total vs. private ownership, shielded internal transfers, gas abstraction) into a hands-on simulator, then hands the user to `anomapay.app` through a guided 1-minute checklist. All chains/tokens in the selectors match AnomaPay V1's live lists. |
| **Real user value** | Targets the exact audiences AnomaPay names — freelancers/employees receiving payroll, friends sending gifts, AI agents settling API bills, treasuries moving funds — and shows what each payment leaks today. Also serves as the missing "explain it in 10 seconds" tool for sharing in chats, posts and demos. |
| **Ease of use** | One click per scenario, sensible defaults, instant updates, plain-language labels, EN/KO toggle, works on a phone, no login, no wallet connection, no download. |
| **Quality of the result** | Polished dark-mode fintech UI, responsive layout, accessible controls, reduced-motion support, zero dependencies, works offline, 71 automated headless-browser checks pass with no console errors and no external requests. |

---

## Verification

Verified locally on **Dec 30, 2026** with headless Chromium (Playwright) at 1440×900, 768×900 and 390×844:

- 71/71 behavioral checks passed (scenario presets, chain/token/amount updates, exposure scoring, observer/participant toggle, gas toggle, checklist persistence across reloads, EN↔KO switching and persistence, no horizontal overflow at 390 px).
- 0 console errors, 0 page errors, **0 external network requests** on load.
- Inline JavaScript passes `node --check`; all 190 i18n keys exist in both EN and KO; every external link is `https://` with `target="_blank" rel="noopener noreferrer"`.
- External links checked: `https://anomapay.app/` (200), `https://docs.anoma.net/anoma-pay-introduction` (200), `https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon` (200).

---

## Project structure

```
anomapay-privacy-lens/
├── index.html          # The entire app — single file, zero dependencies (~133 KB)
├── README.md           # This file
├── SUBMISSION_KIT.md   # HackQuest draft, X posts, 2-minute demo video script
└── screenshots/        # Desktop / mobile / Korean captures used in this README
```

---

## Tech notes

- **Single file**: HTML + CSS + vanilla ES5-compatible JavaScript; inline SVG icons; inline data-URI favicon. No frameworks, no fonts, no CDNs, no trackers.
- **i18n**: flat EN/KO dictionary (`I18N`), `data-i18n` attributes for static copy, `t(key, vars)` for dynamic strings; language persisted in `localStorage` (`privacy-lens.lang.v1`), English by default.
- **Persistence**: checklist state in `localStorage` (`privacy-lens.onboarding.v1`), wrapped in `try/catch` so private mode never breaks the page.
- **Accessibility**: semantic landmarks, skip link, `aria-pressed` toggles, labelled form fields, screen-reader labels on redacted/private values, visible focus rings, `prefers-reduced-motion` fallbacks.

---

## Credits

- **Project, design & code**: Mujeok Notes
- **Grounded facts**: [AnomaPay — Introduction](https://docs.anoma.net/anoma-pay-introduction) · [anomapay.app](https://anomapay.app/)
- **Hackathon**: [BNB Privacy Hackathon — AnomaPay Track](https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon) (HackQuest, Dec 15, 2026 – Jan 15, 2027)

---

## 한국어 요약

**Privacy Lens**는 일반 ERC-20 전송과 AnomaPay 실드 결제를 나란히 비교하는 교육용 시뮬레이터입니다.

- **한국어 토글**(우측 상단 EN/한국어)로 전체 화면을 한국어로 즉시 전환할 수 있습니다.
- 4가지 시나리오(프리랜서 급여 · 생일 선물 · AI 에이전트 정산 · 트레저리 내부 이체)와 AnomaPay V1 지원 체인 5개·토큰 9개를 선택할 수 있습니다.
- 왼쪽 카드는 블록 익스플로러에 노출되는 모든 정보(송신자·수신자·금액·전체 내역·거래 상대 그래프), 오른쪽 카드는 AnomaPay에서 공개되는 것(프로토콜 어댑터와 **풀 총잔액만**)과 송신자·수신자만 아는 정보(소유자·금액·상대방·메모·가스)를 보여줍니다.
- **외부 관찰자 / 당사자** 토글, **노출 점수(Exposure Score)**, **가스 추상화** 비교, **1분 온보딩 체크리스트**(진행 상황 브라우저 저장)를 포함합니다.
- 지갑 키·자금·실제 온체인 거래는 일절 다루지 않으며, 모든 주소·잔액·수수료는 합성 데모 데이터입니다.
