<style>
:root{
  --bg: #faf9fb;
  --panel: #ffffff;
  --ink: #1f2937;
  --muted: #6b7280;
  --border: #e5e7eb;
  --accent: #7b6ef6;       /* lavender */
  --accent-2: #f39fb5;     /* peach-rose */
  --accent-3: #b7e3ff;     /* light aqua for links */
}
html, body { background: var(--bg); color: var(--ink); }
a { color: #3b82f6; }
.osmo-panel{ background: var(--panel); border:1px solid var(--border); border-radius:12px; padding:24px; }
.osmo-cta{ background: var(--accent); color:#fff !important; padding:10px 16px; border-radius:10px; font-weight:700; text-decoration:none; box-shadow:0 4px 14px rgba(123,110,246,.25); }
.osmo-cta:hover{ filter:brightness(.95); }
.osmo-textlink{ color:#2563eb; text-decoration:none; }
.osmo-sub{ color: var(--muted); }
.osmo-chip{ display:inline-block; padding:6px 10px; border-radius:999px; background: #f5f3ff; border:1px solid #e9d5ff; color:#5b21b6; font-size:12px; }
.osmo-grid{ display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:16px; }
.osmo-card{ background: var(--panel); border:1px solid var(--border); border-radius:12px; padding:16px; }
.sticky-nav{ position:sticky; top:0; z-index:999; background:rgba(255,255,255,.8); backdrop-filter:saturate(180%) blur(12px); border-bottom:1px solid var(--border); padding:10px 16px; display:flex; align-items:center; gap:12px; }
.nav-links{ color:var(--muted); }
.nav-links a{ color:#374151; text-decoration:none; margin:0 6px; }
.badge{ background:linear-gradient(90deg, var(--accent), var(--accent-2)); -webkit-background-clip:text; background-clip:text; color:transparent; font-weight:700; }
h1,h2,h3,h4{ letter-spacing:.2px; }
</style>


# OsmoLink — Website Content Prototype 

> **Purpose:** This notebook presents the website copy and lightweight structure **as if** it were the live site.  
> Light theme tuned to match the logo's lavender/peach palette.

**Jump to:**  
[Hero](#1.-HERO-SECTION-(Above-the-Fold)) • [Why Scent](#2.-WHY-SCENT-/-PROOF-IT-MATTERS) • [Product in 30s](#3.-PRODUCT-IN-30-SECONDS-(Benefit-+-Trust,-Before-Deep-Tech)) • [How It Works](#4.-HOW-IT-WORKS-(Simplify,-No-Jargon)) • [Use Cases](#5.-PRIORITY-USE-CASES-(Focus-on-Highest-Near-Term-Adoption)) • [Safety & Refills](#6.-SAFETY,-STANDARDS-&-REFILLS-(Add-Early-Trust)) • [Live Demos](#7.-LIVE-DEMOS-/-PARTNER-LOGOS-(Social-ProOF)) • [Developers](#8.-FOR-DEVELOPERS-(Platform,-Not-Gadget)) • [FAQs](#9.-FAQS-THAT-REMOVE-FRICTION) • [Pre-Order](#10.-PRE-ORDER-BLOCK-(Optimize-to-Convert,-Test-Pricing)) • [Footer](#11.-FOOTER-(Add-the-Trust-Blocks))

_Last updated: 2025-10-08 20:04_

<div class="sticky-nav">  <img src="logo5.png" alt="OsmoLink logo" style="height:28px; border-radius:6px;"/>  <strong style="font-size:16px;">OsmoLink</strong>  <span class="nav-links">    <a href="#">Home</a> · <a href="#2.-WHY-SCENT-/-PROOF-IT-MATTERS">Why Scent</a> · <a href="#3.-PRODUCT-IN-30-SECONDS-(Benefit-+-Trust,-Before-Deep-Tech)">Product</a> ·     <a href="#4.-HOW-IT-WORKS-(Simplify,-No-Jargon)">How It Works</a> · <a href="#5.-PRIORITY-USE-CASES-(Focus-on-Highest-Near-Term-Adoption)">Use Cases</a> ·     <a href="#6.-SAFETY,-STANDARDS-&-REFILLS-(Add-Early-Trust)">Safety & Refills</a> · <a href="#8.-FOR-DEVELOPERS-(Platform,-Not-Gadget)">Developers</a> ·     <a href="#9.-FAQS-THAT-REMOVE-FRICTION">FAQ</a> ·     <a href="#10.-PRE-ORDER-BLOCK-(Optimize-to-Convert,-Test-Pricing)" class="badge">Pre-order</a>  </span></div>

## Section 1. HERO SECTION (Above the Fold)

<div class="osmo-panel">  <div style="display:flex; gap:24px; align-items:center; flex-wrap:wrap;">    <div style="flex:1; min-width:280px;">      <div class="osmo-chip">New • Founders Edition</div>      <h1 style="margin:10px 0 8px 0; font-size:38px; line-height:1.2;">Add the missing sense to your screen.</h1>      <p class="osmo-sub" style="font-size:18px;">        <em>OsmoLink</em> is a precision scent interface that syncs real aromas with games, films, and shopping—low-latency, safe, and creator-ready.      </p>      <p class="osmo-sub" style="margin:0 0 10px 0; font-size:14px;">        • Real-time sync &nbsp;• Food-grade essences &nbsp;• Replaceable cartridges &nbsp;• SDKs for Unity/Unreal/Web      </p>      <p>        <a href="#10.-PRE-ORDER-BLOCK-(Optimize-to-Convert,-Test-Pricing)" class="osmo-cta">Pre-order Founders Edition</a>        <span style="margin-left:14px; font-size:14px;">          <a href="#7.-LIVE-DEMOS-/-PARTNER-LOGOS-(Social-Proof)" class="osmo-textlink">Watch a 30-sec demo</a> ·           <a href="#4.-HOW-IT-WORKS-(Simplify,-No-Jargon)" class="osmo-textlink">See how it works</a>        </span>      </p>    </div>    <div style="flex:1; min-width:260px;">      <div class="osmo-card" style="text-align:center;">        <img alt="OsmoLink brand mark" src="logo5.png" style="height:120px; margin-bottom:10px; border-radius:12px;"/>        <p class="osmo-sub" style="margin:0 0 8px 0; font-size:14px;">Demo video (0:30) — controls: ▶ replay • 🔇 mute</p>        <img alt="Cinematic poster" src="https://via.placeholder.com/960x540.png?text=OsmoLink+Demo+Poster" style="width:100%; border-radius:10px; border:1px solid var(--border);" />        <p class="osmo-sub" style="margin-top:8px; font-size:12px;">Poster image shown here; video loads on interaction in production.</p>      </div>    </div>  </div></div>

## Section 2. WHY SCENT / PROOF IT MATTERS

**Scent changes how we feel, decide, and remember.**

- **Try before you buy:** Experience fragrance, candles, coffee—*before* checkout.  
- **Deeper immersion:** Pair environments and moments with scene-accurate aromas.  
- **Richer connection:** Share a bouquet **scent-gram** for an anniversary.

<div class="osmo-grid">  <div class="osmo-card"><strong>Shopping sample</strong><br/>    <img alt="perfume try-before-you-buy" src="https://via.placeholder.com/400x220.png?text=Shopping+Clip" style="width:100%; border-radius:8px; margin-top:8px;"/></div>  <div class="osmo-card"><strong>Immersive scene</strong><br/>    <img alt="forest rain immersion" src="https://via.placeholder.com/400x220.png?text=Immersion+Clip" style="width:100%; border-radius:8px; margin-top:8px;"/></div>  <div class="osmo-card"><strong>Scent-gram</strong><br/>    <img alt="bouquet scent-gram" src="https://via.placeholder.com/400x220.png?text=Scent-gram+Clip" style="width:100%; border-radius:8px; margin-top:8px;"/></div></div>

## Section 3. PRODUCT IN 30 SECONDS (Benefit + Trust, Before Deep Tech)

**A precise, personal aroma layer for any screen.**

<div style="display:flex; gap:24px; align-items:center; flex-wrap:wrap;">  <div style="flex:1; min-width:280px;">    <ul>      <li><strong>Accurate:</strong> OsmoLink blends micro-essences into true-to-note scents.</li>      <li><strong>Instant:</strong> Scene-timed signal-to-release under a blink<sup>*</sup>.</li>      <li><strong>Safe:</strong> Food-grade bases, low-volume personal diffusion, room-friendly.</li>    </ul>    <p class="osmo-sub" style="font-size:12px;">* Replace with measured latency once benchmarks are finalized.</p>  </div>  <div style="flex:1; min-width:280px;">    <img alt="High fidelity 3D render placeholder of the OsmoLink device" src="https://via.placeholder.com/600x360.png?text=3D+Device+Render" style="width:100%; border-radius:10px; border:1px solid var(--border);" />  </div></div>

## Section 4. HOW IT WORKS (Simplify, No Jargon)

**From on-screen cue to real scent—automatically.**

<ol>
  <li><strong>Signal:</strong> Supported apps/media send tiny scent cues alongside audio/video.</li>
  <li><strong>Blend:</strong> The onboard <em>Scent Engine™</em> mixes micro-essences from the cartridge.</li>
  <li><strong>Release:</strong> A quiet diffuser emits a personal-space puff, timed to the moment.</li>
</ol>

<div class="osmo-grid" style="grid-template-columns:repeat(auto-fit,minmax(220px,1fr));">  <img alt="Step 1 illustrative animation placeholder: signal" src="https://via.placeholder.com/400x220.png?text=Step+1:+Signal" style="width:100%; border-radius:8px; border:1px solid var(--border);"/>  <img alt="Step 2 illustrative animation placeholder: blend" src="https://via.placeholder.com/400x220.png?text=Step+2:+Blend" style="width:100%; border-radius:8px; border:1px solid var(--border);"/>  <img alt="Step 3 illustrative animation placeholder: release" src="https://via.placeholder.com/400x220.png?text=Step+3:+Release" style="width:100%; border-radius:8px; border:1px solid var(--border);"/></div>

## Section 5. PRIORITY USE CASES (Focus on Highest Near-Term Adoption)

**Unlock New Realities.**

<div class="osmo-grid">  <div class="osmo-card">    <h4>Shopping — Fragrance, Candles, Coffee</h4>    <p><em>Smell before you spend.</em> Reduce returns, boost AOV.</p>    <p><a href="#7.-LIVE-DEMOS-/-PARTNER-LOGOS-(Social-Proof)" class="osmo-cta" style="padding:8px 12px;">Try a live scent sample</a></p>  </div>  <div class="osmo-card">    <h4>Entertainment — Films, Streaming, Meditation</h4>    <p><em>Feel the scene.</em> Ocean breeze, forest rain, city ozone, bakery warmth.</p>    <p><a href="#7.-LIVE-DEMOS-/-PARTNER-LOGOS-(Social-Proof)" class="osmo-cta" style="padding:8px 12px;">Explore supported titles</a></p>  </div>  <div class="osmo-card">    <h4>Gaming — PC/Console/VR</h4>    <p><em>Turn environments into intel.</em> Distinguish biome types, storm fronts, hazard smells.</p>    <p><a href="#8.-FOR-DEVELOPERS-(Platform,-Not-Gadget)" class="osmo-cta" style="padding:8px 12px;">See game integrations</a></p>  </div></div>

## Section 6. SAFETY, STANDARDS & REFILLS (Add Early Trust)

**Built to be safe—for homes, offices, and shared spaces.**

- **Ingredients:** Food-grade bases, IFRA-aligned formulations, no visible residue.  
- **Emission:** Low-volume, personal-space diffusion; adjustable intensity.  
- **Allergy controls:** “No-emit list,” scent history, one-tap purge.  
- **Cartridges:** Smart ID, shelf life shown in app, recyclable housing.  
- **Cleaning:** One-minute purge cycle between profiles.  

**Refill Model (transparent):**  
Starter **Foundations** cartridge lasts ~*TBD hours* of mixed scenes. Themed packs available (**Cinema**, **Open-World**, **Café**). Subscriptions optional—pause anytime.


## Section 7. LIVE DEMOS / PARTNER LOGOS (Social Proof)

**See OsmoLink in Action.**

- **Demo:** *Watch the café scene (0:30)* — _(placeholder link)_  
- **Partner:** *Unity sample project* — _(placeholder link)_  
- **Retail pilot:** *Fragrance brand A/B kiosk* — _(if applicable)_  
- **Event:** *Indie game showcase integration* — _(if applicable)_  

<div style="display:flex; gap:16px; flex-wrap:wrap; align-items:center;">  <img alt="Partner logo placeholder A" src="https://via.placeholder.com/180x72.png?text=Partner+A" style="height:48px;"/>  <img alt="Partner logo placeholder B" src="https://via.placeholder.com/180x72.png?text=Partner+B" style="height:48px;"/>  <img alt="Partner logo placeholder C" src="https://via.placeholder.com/180x72.png?text=Partner+C" style="height:48px;"/></div>

## Section 8. FAQS THAT REMOVE FRICTION

**Your Questions, Answered.**

<details>
  <summary><strong>Will this bother others in the room?</strong></summary>
  <p>Personal-space diffusion, low volume, quick dissipation.</p>
</details>

<details>
  <summary><strong>Allergies/sensitivities?</strong></summary>
  <p>Ingredient list, intensity control, “no-emit list,” purge cycle.</p>
</details>

<details>
  <summary><strong>Do I need special content?</strong></summary>
  <p>Works best with supported titles; basic “ambient modes” included.</p>
</details>

<details>
  <summary><strong>Cartridge lifespan & cost?</strong></summary>
  <p>~<em>TBD</em> hours typical; refills from <em>$TBD</em>. Subscriptions optional.</p>
</details>

<details>
  <summary><strong>Noise & power?</strong></summary>
  <p>Near-silent. USB-C powered.</p>
</details>

<details>
  <summary><strong>Cleaning & storage?</strong></summary>
  <p>Auto-purge; cap and store.</p>
</details>

<details>
  <summary><strong>Returns & warranty?</strong></summary>
  <p>30-day risk-free trial, 1-year limited warranty.</p>
</details>


## Section 9. PRE-ORDER BLOCK (Optimize to Convert, Test Pricing)

**Be the first to add scent to screen.**

<div style="display:flex; gap:24px; flex-wrap:wrap; align-items:flex-start;">  <div style="flex:1; min-width:280px;">    <img alt="What's in the box photo placeholder" src="https://via.placeholder.com/520x320.png?text=What%27s+in+the+box" style="width:100%; border-radius:12px; border:1px solid var(--border);"/>    <p class="osmo-sub" style="margin-top:6px; font-size:12px;">Photo and short unboxing clip will replace this placeholder during pilot.</p>  </div>  <div style="flex:1; min-width:280px;">    <ul>      <li><strong>OsmoLink device (Obsidian)</strong></li>      <li><strong>Foundations cartridge</strong></li>      <li><strong>Themed 3-pack</strong></li>      <li><strong>Adapter kit</strong></li>    </ul>    <table>      <tr><td><em>MSRP (anchor)</em></td><td><strong>$349</strong></td></tr>      <tr><td><em>Early Access</em></td><td><strong>$299</strong> (first 2,000 units)</td></tr>      <tr><td><em>Bundle test</em></td><td><strong>$329</strong> with extra Foundations cartridge</td></tr>    </table>    <p>      <a href="#" class="osmo-cta">Pre-order now</a>      <span class="osmo-sub" style="margin-left:10px; font-size:14px;">Ships <em>TBD Quarter/Year</em>. Free returns. 1-year warranty.</span>    </p>    <p class="osmo-sub" style="font-size:12px;">Limited first production run. Orders ship in timestamp order.</p>  </div></div>

## Section 10. FOOTER (Add the Trust Blocks)

**Tech Specs:** Dimensions, weight, power, noise dB, supported OS (add when finalized).  
**Compliance:** IFRA alignment, recycling program, safety testing in progress.  
**Privacy:** Local processing; no scent history leaves device unless opted-in.  
**Contact:** Support • Press • Partnerships.  
**Newsletter:** *Stay in Sync—product drops & partner titles.*  

© 2025 OsmoLink. All Rights Reserved.

---

### Design Language & UX Upgrades (Recap)
- Light, airy canvas with lavender/peach accents from the brand mark.  
- Tightened display tracking, 1.6–1.75 body line-height.  
- Micro-motion ideas reserved for production; video poster-first, defer heavy 3D.  
- WCAG AA contrast; captions for demos; keyboard-focus visible; alt text for images.  
- SEO targets: “scent interface,” “digital scent,” “scent-enabled gaming,” “try perfume online,” “candle scent sampler.”  
- Analytics: scroll depth, demo plays, SDK clicks, FAQs opened, pre-order funnel.  
- Trust cues: real “What’s in the box” photo + unboxing short when pilot units land.

