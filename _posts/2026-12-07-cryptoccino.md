---
layout: issue
title: "Cryptoccino — Monday 07 December 2026"
date: 2026-12-07
issue_date: 2026-12-07
description: "AI broke cryptography, Bitcoin slid 30%, and everyone is very calm about it."
headline: "AI Labs Crack Internet Cryptography, Bitcoin Drops 30% Before Steadying on 'No Immediate Threat' Assurances"
lead_slug: ai-labs-crack-internet-cryptography-bitcoin-drops-30-before-steadying-on-no-immediate-threat-assurances
card: /assets/cards/2026-12-07.png
beats:
- id: the_tape
  title: Markets
  items:
  - lead_in: Binance migrates $15 billion in BTC to SegWit addresses.
    text: The exchange shifted a large tranche of its cold-storage holdings to native
      SegWit addresses, widely read as a defensive posture in response to the cryptography
      concerns dominating this week's news cycle. SegWit addresses are not quantum-resistant,
      but the move signals that large custodians are auditing their address exposure.
      No user funds were disrupted.
    slug: binance-migrates-15-billion-in-btc-to-segwit-addresses
  - lead_in: Over 43,000 dormant BTC reactivated since December 3, most not hitting
      exchanges.
    text: On-chain data from Kairos Research shows a wave of long-dormant coins moving
      for the first time since the cryptography disclosures broke, consistent with
      holders rotating to newer address formats or simply checking exposure. The fact
      that few of these coins have reached exchange deposit addresses suggests liquidation
      is not the primary motive. It is the largest reactivation event of this type
      in several years.
    slug: over-43000-dormant-btc-reactivated-since-december-3-most-not-hitting-exchanges
  - lead_in: Wallets tied to Multicoin's Kyle Samani send $53 million in SOL to trading
      desks.
    text: Addresses linked to the Multicoin Capital co-founder transferred roughly
      $53.1 million worth of SOL to FalconX and Wintermute during this week's volatility.
      The timing against a broad market drawdown will draw scrutiny, though movements
      to OTC desks do not necessarily indicate open-market sales. Multicoin has not
      commented publicly.
    slug: wallets-tied-to-multicoins-kyle-samani-send-53-million-in-sol-to-trading-desks
- id: projects_money
  title: Projects & Money
  items:
  - lead_in: Payward receives conditional OCC approval for a US national trust bank.
    text: Kraken's parent company cleared a significant regulatory hurdle, with the
      Office of the Comptroller of the Currency granting conditional approval to operate
      a federally chartered trust bank. If the conditions are met, Payward would be
      able to offer bank-grade custody under federal oversight rather than relying
      on a patchwork of state licences. It is one of the more substantive US regulatory
      wins for a crypto-native firm in some time.
    slug: payward-receives-conditional-occ-approval-for-a-us-national-trust-bank
  - lead_in: LayerZero launches Zero mainnet with an on-chain trading engine and ARK
      as genesis validator.
    text: The Zero mainnet went live alongside ATLAS, a centralised-liquidity on-chain
      trading engine designed to aggregate cross-chain order flow. ARK Invest joined
      as a genesis validator, marking one of the more visible institutional commitments
      to a chain's launch infrastructure. The launch lands in the middle of significant
      market stress, which will test real usage numbers quickly.
    slug: layerzero-launches-zero-mainnet-with-an-on-chain-trading-engine-and-ark-as-genesis-validator
  - lead_in: Espresso Systems claims a laptop-scale method to quantum-harden existing
      Bitcoin holdings.
    text: The a16z-backed team published an experimental scheme that it says allows
      individual Bitcoin holders to migrate coins into a quantum-resistant lock without
      requiring a protocol-level network upgrade. The proposal is unaudited and explicitly
      experimental. Given this week's panic, expect rapid scrutiny from the Bitcoin
      development community.
    slug: espresso-systems-claims-a-laptop-scale-method-to-quantum-harden-existing-bitcoin-holdings
  - lead_in: France proposes holding licensed DeFi platforms liable for underlying
      protocol failures.
    text: A French regulatory proposal would make MiCA-licensed platforms financially
      responsible when DeFi protocols they offer access to suffer failures or exploits.
      Critics argue this creates a perverse incentive structure that pushes sophisticated
      European users toward unlicensed, offshore access points. The proposal is at
      consultation stage but sets an uncomfortable precedent for the EU's broader
      DeFi regulatory direction.
    slug: france-proposes-holding-licensed-defi-platforms-liable-for-underlying-protocol-failures
- id: security_desk
  title: Security Desk
  items:
  - lead_in: Ethereum Foundation declares BN254 curve broken, Tornado Cash users told
      to withdraw.
    text: The Foundation stated that the BN254 elliptic curve, used by Tornado Cash
      and several other privacy and ZK tools, is insecure against even non-quantum
      attackers. Users were asked to withdraw funds over the coming weeks; regular
      ETH holders were told no immediate action is required. Buterin separately characterised
      the broader validator cryptography as no longer within comfortable safety margins.
      See Lead for the full market context.
    slug: ethereum-foundation-declares-bn254-curve-broken-tornado-cash-users-told-to-withdraw
  - lead_in: NHN Cloud confirms breach via Nvidia GPU driver vulnerability.
    text: The South Korean cloud provider acknowledged a successful attack that exploited
      a flaw in Nvidia's GPU drivers, the first confirmed case of this attack vector
      being used against an AI data centre at scale. Scope and data exposure have
      not been fully disclosed. The incident will likely accelerate patching cycles
      across GPU-heavy infrastructure providers.
    slug: nhn-cloud-confirms-breach-via-nvidia-gpu-driver-vulnerability
  - lead_in: LG Electronics hit by suspected cyberattack, halting LG Energy Solution
      factories globally.
    text: A suspected intrusion disrupted LG Electronics systems and cascaded into
      production halts at LG Energy Solution battery plants worldwide. The attack
      vector has not been confirmed publicly. The incident is a reminder that OT/IT
      integration at large manufacturers creates wide blast radii from a single compromise.
    slug: lg-electronics-hit-by-suspected-cyberattack-halting-lg-energy-solution-factories-globally
  - lead_in: WHI Holdings IPO pricing delayed after cyberattack.
    text: The Japanese firm is likely to miss its planned IPO pricing date after sustaining
      a cyberattack during the run-up to listing. The timing is about as damaging
      as it gets for investor confidence. No detail on attack type or data affected
      has been released.
    slug: whi-holdings-ipo-pricing-delayed-after-cyberattack
- id: on_the_hill
  title: On the Hill
  items:
  - lead_in: NSA considers restricting AI-powered cryptography research as labs voluntarily
      pause.
    text: Following OpenAI and Anthropic's disclosures, Reuters reported that the
      NSA is evaluating formal restrictions on AI-assisted cryptanalysis work. Sam
      Altman confirmed the US government is seeking oversight of this research category.
      Google has also paused related work, suggesting the pause is effectively industry-wide
      pending a policy framework.
    slug: nsa-considers-restricting-ai-powered-cryptography-research-as-labs-voluntarily-pause
  - lead_in: US expands chip export restrictions to Brazil and Indonesia; Taiwan is
      expected to align.
    text: The Commerce Department extended semiconductor export controls beyond the
      existing China-focused framework to cover Brazil and Indonesia, two countries
      seen as potential transshipment routes. Taiwan is reportedly preparing complementary
      measures, partly driven by a joint US-Taiwan probe into AI servers allegedly
      rerouted to China. Goldman Sachs is characterising the direct impact on China
      as limited for now, though the trajectory is clearly toward tightening.
    slug: us-expands-chip-export-restrictions-to-brazil-and-indonesia-taiwan-is-expected-to-align
  - lead_in: CIA Director says Jensen Huang should have disclosed Megaspeed ties;
      DOJ probe under way.
    text: CIA Director Ratcliffe stated publicly that Nvidia's CEO should have reported
      his relationship with Megaspeed, a firm now under DOJ investigation for alleged
      foreign-agent violations. Congressional scrutiny of Nvidia's export compliance
      is running in parallel. The situation is moving fast and has potential to complicate
      Nvidia's Washington relationships at a delicate moment for chip policy.
    slug: cia-director-says-jensen-huang-should-have-disclosed-megaspeed-ties-doj-probe-under-way
---

<div class="mood-gauge" role="meter" aria-label="Market mood" aria-valuemin="1" aria-valuemax="5" aria-valuenow="5" aria-valuetext="Extra bold">
  <p class="mood-label">Today's Roast</p>
  <div class="mood-beans"><span class="bean-filled"><svg class="bean" viewBox="0 0 14 18" width="14" height="18" aria-hidden="true"><ellipse class="bean-body" cx="7" cy="9" rx="6" ry="8.5"/><path class="bean-seam" d="M 7 1 C 5 5 5 13 7 17" fill="none"/></svg></span><span class="bean-filled"><svg class="bean" viewBox="0 0 14 18" width="14" height="18" aria-hidden="true"><ellipse class="bean-body" cx="7" cy="9" rx="6" ry="8.5"/><path class="bean-seam" d="M 7 1 C 5 5 5 13 7 17" fill="none"/></svg></span><span class="bean-filled"><svg class="bean" viewBox="0 0 14 18" width="14" height="18" aria-hidden="true"><ellipse class="bean-body" cx="7" cy="9" rx="6" ry="8.5"/><path class="bean-seam" d="M 7 1 C 5 5 5 13 7 17" fill="none"/></svg></span><span class="bean-filled"><svg class="bean" viewBox="0 0 14 18" width="14" height="18" aria-hidden="true"><ellipse class="bean-body" cx="7" cy="9" rx="6" ry="8.5"/><path class="bean-seam" d="M 7 1 C 5 5 5 13 7 17" fill="none"/></svg></span><span class="bean-filled"><svg class="bean" viewBox="0 0 14 18" width="14" height="18" aria-hidden="true"><ellipse class="bean-body" cx="7" cy="9" rx="6" ry="8.5"/><path class="bean-seam" d="M 7 1 C 5 5 5 13 7 17" fill="none"/></svg></span></div>
  <p class="mood-detail"><strong>Extra bold</strong> · top move 10.0% (DOGE)</p>
</div>

<div class="pour-band" markdown="1">

> **The Pour.** AI broke cryptography, Bitcoin slid 30%, and everyone is very calm about it.
>
> **Today.** AI-found crypto weaknesses trigger a 30% BTC slide, then a partial recovery _Markets_ · Ethereum Foundation flags BN254 as broken, urges Tornado Cash withdrawals _Security Desk_ · Payward lands conditional OCC approval for a national trust bank _Projects &amp; Money_.
{: .pour}

<section class="prices">
  <p class="prices-label">Prices</p>
  <ul class="chips">
    <li class="chip"><span class="chip-left"><span class="ticker">BTC</span><span class="price">$47,740</span></span><span class="chip-right"><span class="change up">+8.6%</span><svg class="spark" viewBox="0 0 82 24" width="82" height="24" preserveAspectRatio="none"><polyline fill="none" stroke="#4C7A47" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" points="1.0,20.6 4.5,21.1 8.0,23.0 11.4,20.8 14.9,21.0 18.4,17.1 21.9,15.1 25.3,14.7 28.8,5.2 32.3,8.2 35.8,8.8 39.3,6.0 42.7,4.3 46.2,6.0 49.7,8.1 53.2,4.5 56.7,3.8 60.1,5.4 63.6,9.7 67.1,5.9 70.6,7.4 74.0,4.9 77.5,1.0 81.0,1.3"/><circle cx="81.0" cy="1.3" r="1.8" fill="#4C7A47"/></svg></span></li>
    <li class="chip"><span class="chip-left"><span class="ticker">ETH</span><span class="price">$1,487</span></span><span class="chip-right"><span class="change up">+7.2%</span><svg class="spark" viewBox="0 0 82 24" width="82" height="24" preserveAspectRatio="none"><polyline fill="none" stroke="#4C7A47" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" points="1.0,22.0 4.5,23.0 8.0,22.0 11.4,19.5 14.9,20.4 18.4,17.7 21.9,16.5 25.3,18.3 28.8,10.2 32.3,15.0 35.8,13.1 39.3,10.1 42.7,5.7 46.2,9.1 49.7,7.9 53.2,6.3 56.7,5.9 60.1,8.9 63.6,12.7 67.1,11.1 70.6,11.4 74.0,7.5 77.5,1.0 81.0,1.4"/><circle cx="81.0" cy="1.4" r="1.8" fill="#4C7A47"/></svg></span></li>
    <li class="chip"><span class="chip-left"><span class="ticker">BNB</span><span class="price">$464</span></span><span class="chip-right"><span class="change up">+6.1%</span><svg class="spark" viewBox="0 0 82 24" width="82" height="24" preserveAspectRatio="none"><polyline fill="none" stroke="#4C7A47" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" points="1.0,20.7 4.5,21.8 8.0,23.0 11.4,20.2 14.9,20.0 18.4,17.2 21.9,16.3 25.3,17.1 28.8,5.8 32.3,11.3 35.8,9.0 39.3,6.1 42.7,2.6 46.2,4.3 49.7,4.8 53.2,2.0 56.7,1.0 60.1,2.6 63.6,7.2 67.1,4.6 70.6,5.0 74.0,3.4 77.5,1.0 81.0,3.1"/><circle cx="81.0" cy="3.1" r="1.8" fill="#4C7A47"/></svg></span></li>
    <li class="chip"><span class="chip-left"><span class="ticker">SOL</span><span class="price">$61.89</span></span><span class="chip-right"><span class="change up">+5.2%</span><svg class="spark" viewBox="0 0 82 24" width="82" height="24" preserveAspectRatio="none"><polyline fill="none" stroke="#4C7A47" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" points="1.0,21.9 4.5,21.8 8.0,23.0 11.4,18.8 14.9,20.6 18.4,17.9 21.9,15.3 25.3,14.6 28.8,6.4 32.3,10.4 35.8,8.6 39.3,4.9 42.7,1.0 46.2,4.4 49.7,5.1 53.2,3.7 56.7,2.1 60.1,5.8 63.6,11.2 67.1,8.0 70.6,10.2 74.0,8.6 77.5,5.0 81.0,6.5"/><circle cx="81.0" cy="6.5" r="1.8" fill="#4C7A47"/></svg></span></li>
    <li class="chip"><span class="chip-left"><span class="ticker">XRP</span><span class="price">$0.7843</span></span><span class="chip-right"><span class="change up">+5.8%</span><svg class="spark" viewBox="0 0 82 24" width="82" height="24" preserveAspectRatio="none"><polyline fill="none" stroke="#4C7A47" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" points="1.0,23.0 4.5,22.5 8.0,22.2 11.4,18.3 14.9,21.3 18.4,18.9 21.9,17.8 25.3,18.6 28.8,3.0 32.3,6.6 35.8,6.3 39.3,2.2 42.7,1.0 46.2,5.3 49.7,6.7 53.2,4.4 56.7,1.8 60.1,4.9 63.6,9.3 67.1,6.7 70.6,7.2 74.0,5.6 77.5,1.2 81.0,2.9"/><circle cx="81.0" cy="2.9" r="1.8" fill="#4C7A47"/></svg></span></li>
    <li class="chip"><span class="chip-left"><span class="ticker">DOGE</span><span class="price">$0.0500</span></span><span class="chip-right"><span class="change up">+10.0%</span><svg class="spark" viewBox="0 0 82 24" width="82" height="24" preserveAspectRatio="none"><polyline fill="none" stroke="#4C7A47" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" points="1.0,23.0 4.5,22.3 8.0,20.8 11.4,18.7 14.9,20.3 18.4,17.1 21.9,16.5 25.3,15.4 28.8,5.7 32.3,10.9 35.8,8.6 39.3,4.6 42.7,3.6 46.2,4.8 49.7,3.5 53.2,2.7 56.7,2.8 60.1,4.4 63.6,7.4 67.1,4.6 70.6,5.3 74.0,4.8 77.5,1.0 81.0,3.2"/><circle cx="81.0" cy="3.2" r="1.8" fill="#4C7A47"/></svg></span></li>
  </ul>
</section>

</div>

<section class="lead" markdown="1">

**MARKETS**
{: .kicker}

## AI Labs Crack Internet Cryptography, Bitcoin Drops 30% Before Steadying on 'No Immediate Threat' Assurances
{: #ai-labs-crack-internet-cryptography-bitcoin-drops-30-before-steadying-on-no-immediate-threat-assurances}

[`bloomberg_crypto`](https://www.bloomberg.com/news/articles/2026-12-06/bitcoin-steadies-after-reassurances-over-ai-encryption-threats) [`theblock`](https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823) [`decrypt`](https://decrypt.co/384652/ai-found-cryptography-weaknesses-not-an-immediate-threat-say-anthropic-and-openai) [`cryptobriefing`](https://cryptobriefing.com/openai-anthropic-post-quantum-cryptography-2027/)
{: .sources}

<div class="fng-chip" aria-label="Crypto Fear &amp; Greed Index" title="Crypto Fear &amp; Greed Index. Scale 0 (extreme fear) to 100 (extreme greed)."><span class="fng-label">Fear &amp; Greed</span><span class="fng-value">6<span class="fng-scale">/100</span></span><span class="fng-class">Extreme Fear</span> <span class="fng-delta down">−13 / 7d</span></div>

**What happened.** OpenAI and Anthropic disclosed that unreleased models had identified weaknesses in widely used internet cryptography, triggering a four-day, nearly 30% Bitcoin sell-off and locking in roughly $9 billion in holder losses over two days. Both firms subsequently paused that line of research and issued statements saying the findings do not affect post-quantum standards and pose no immediate public threat. The NSA is now weighing whether to restrict AI-powered cryptography research more broadly, per Reuters.

**Why it matters.** The sell-off is the sharpest single-cause drawdown Bitcoin has seen in years, and the Fear &amp; Greed Index sits at 6, deep in Extreme Fear and down 13 points on the week, which makes the partial recovery look thinner than headlines suggest. The underlying question, whether AI can accelerate attacks on elliptic-curve signatures faster than chains can migrate, is not resolved by a press statement. Vitalik Buterin said publicly that the cryptography behind Ethereum validators is 'no longer comfortably safe', and the Ethereum Foundation separately flagged the BN254 curve as already compromised.

**The catch.** Market stabilisation rests almost entirely on the labs' own reassurances and Saylor-style confidence signals, not on any technical fix. OpenAI and Anthropic have set a 2027 target for a full post-quantum migration, which means two years of uncertain exposure. Governments moving to restrict this research may slow the threat timeline, but they also reduce visibility into how fast the problem is actually advancing.

</section>

<img class="section-card" id="the_tape" src="{{ "/assets/cards/2026-12-07-the_tape.png" | relative_url }}" alt="Markets" width="1200" height="300" loading="lazy" decoding="async">

> **Binance migrates $15 billion in BTC to SegWit addresses.** The exchange shifted a large tranche of its cold-storage holdings to native SegWit addresses, widely read as a defensive posture in response to the cryptography concerns dominating this week's news cycle. SegWit addresses are not quantum-resistant, but the move signals that large custodians are auditing their address exposure. No user funds were disrupted. [`cryptobriefing`](https://cryptobriefing.com/binance-moves-15b-bitcoin-segwit-addresses/)
{: #binance-migrates-15-billion-in-btc-to-segwit-addresses}

> **Over 43,000 dormant BTC reactivated since December 3, most not hitting exchanges.** On-chain data from Kairos Research shows a wave of long-dormant coins moving for the first time since the cryptography disclosures broke, consistent with holders rotating to newer address formats or simply checking exposure. The fact that few of these coins have reached exchange deposit addresses suggests liquidation is not the primary motive. It is the largest reactivation event of this type in several years. [`cryptobriefing`](https://cryptobriefing.com/dormant-bitcoin-reactivated-kairos-research/)
{: #over-43000-dormant-btc-reactivated-since-december-3-most-not-hitting-exchanges}

> **Wallets tied to Multicoin's Kyle Samani send $53 million in SOL to trading desks.** Addresses linked to the Multicoin Capital co-founder transferred roughly $53.1 million worth of SOL to FalconX and Wintermute during this week's volatility. The timing against a broad market drawdown will draw scrutiny, though movements to OTC desks do not necessarily indicate open-market sales. Multicoin has not commented publicly. [`cryptobriefing`](https://cryptobriefing.com/kyle-samani-wallets-move-sol-falconx-wintermute/)
{: #wallets-tied-to-multicoins-kyle-samani-send-53-million-in-sol-to-trading-desks}

<img class="section-card" id="projects_money" src="{{ "/assets/cards/2026-12-07-projects_money.png" | relative_url }}" alt="Projects &amp; Money" width="1200" height="300" loading="lazy" decoding="async">

> **Payward receives conditional OCC approval for a US national trust bank.** Kraken's parent company cleared a significant regulatory hurdle, with the Office of the Comptroller of the Currency granting conditional approval to operate a federally chartered trust bank. If the conditions are met, Payward would be able to offer bank-grade custody under federal oversight rather than relying on a patchwork of state licences. It is one of the more substantive US regulatory wins for a crypto-native firm in some time. [`cointelegraph_regulation`](https://cointelegraph.com/news/payward-wins-conditional-occ-approval-for-us-national-trust-bank?utm_source=rss_feed&utm_medium=rss_tag_regulation&utm_campaign=rss_partner_inbound)
{: #payward-receives-conditional-occ-approval-for-a-us-national-trust-bank}

> **LayerZero launches Zero mainnet with an on-chain trading engine and ARK as genesis validator.** The Zero mainnet went live alongside ATLAS, a centralised-liquidity on-chain trading engine designed to aggregate cross-chain order flow. ARK Invest joined as a genesis validator, marking one of the more visible institutional commitments to a chain's launch infrastructure. The launch lands in the middle of significant market stress, which will test real usage numbers quickly. [`cryptobriefing`](https://cryptobriefing.com/layerzero-launches-zero-atlas-trading-venue/) [`cryptobriefing`](https://cryptobriefing.com/ark-invest-layerzero-zero-genesis-validator/)
{: #layerzero-launches-zero-mainnet-with-an-on-chain-trading-engine-and-ark-as-genesis-validator}

> **Espresso Systems claims a laptop-scale method to quantum-harden existing Bitcoin holdings.** The a16z-backed team published an experimental scheme that it says allows individual Bitcoin holders to migrate coins into a quantum-resistant lock without requiring a protocol-level network upgrade. The proposal is unaudited and explicitly experimental. Given this week's panic, expect rapid scrutiny from the Bitcoin development community. [`decrypt`](https://decrypt.co/384650/a16z-espresso-shield-bitcoin-quantum-attacks)
{: #espresso-systems-claims-a-laptop-scale-method-to-quantum-harden-existing-bitcoin-holdings}

> **France proposes holding licensed DeFi platforms liable for underlying protocol failures.** A French regulatory proposal would make MiCA-licensed platforms financially responsible when DeFi protocols they offer access to suffer failures or exploits. Critics argue this creates a perverse incentive structure that pushes sophisticated European users toward unlicensed, offshore access points. The proposal is at consultation stage but sets an uncomfortable precedent for the EU's broader DeFi regulatory direction. [`cointelegraph_regulation`](https://cointelegraph.com/opinion/frances-defi-liability-proposal-could-leave-platforms-paying?utm_source=rss_feed&utm_medium=rss_tag_regulation&utm_campaign=rss_partner_inbound)
{: #france-proposes-holding-licensed-defi-platforms-liable-for-underlying-protocol-failures}

<img class="section-card" id="security_desk" src="{{ "/assets/cards/2026-12-07-security_desk.png" | relative_url }}" alt="Security Desk" width="1200" height="300" loading="lazy" decoding="async">

> **Ethereum Foundation declares BN254 curve broken, Tornado Cash users told to withdraw.** The Foundation stated that the BN254 elliptic curve, used by Tornado Cash and several other privacy and ZK tools, is insecure against even non-quantum attackers. Users were asked to withdraw funds over the coming weeks; regular ETH holders were told no immediate action is required. Buterin separately characterised the broader validator cryptography as no longer within comfortable safety margins. See Lead for the full market context. [`theblock`](https://www.theblock.co/news/ecosystems/2026-12-06-ethereum-foundation-says-widely-used-cryptography-is-weak-urges-tornado-cash-users-to-withdraw-funds-450811) [`decrypt`](https://decrypt.co/384656/tornado-cash-users-told-to-calmly-withdraw-as-ethereum-foundation-flags-bn254-flaw) [`theblock`](https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816)
{: #ethereum-foundation-declares-bn254-curve-broken-tornado-cash-users-told-to-withdraw}

> **NHN Cloud confirms breach via Nvidia GPU driver vulnerability.** The South Korean cloud provider acknowledged a successful attack that exploited a flaw in Nvidia's GPU drivers, the first confirmed case of this attack vector being used against an AI data centre at scale. Scope and data exposure have not been fully disclosed. The incident will likely accelerate patching cycles across GPU-heavy infrastructure providers. [`cryptobriefing`](https://cryptobriefing.com/nhn-cloud-cyberattack-nvidia-gpu-flaw/)
{: #nhn-cloud-confirms-breach-via-nvidia-gpu-driver-vulnerability}

> **LG Electronics hit by suspected cyberattack, halting LG Energy Solution factories globally.** A suspected intrusion disrupted LG Electronics systems and cascaded into production halts at LG Energy Solution battery plants worldwide. The attack vector has not been confirmed publicly. The incident is a reminder that OT/IT integration at large manufacturers creates wide blast radii from a single compromise. [`cryptobriefing`](https://cryptobriefing.com/lg-cyberattack-lg-energy-solution-factories-halt/)
{: #lg-electronics-hit-by-suspected-cyberattack-halting-lg-energy-solution-factories-globally}

> **WHI Holdings IPO pricing delayed after cyberattack.** The Japanese firm is likely to miss its planned IPO pricing date after sustaining a cyberattack during the run-up to listing. The timing is about as damaging as it gets for investor confidence. No detail on attack type or data affected has been released. [`cryptobriefing`](https://cryptobriefing.com/whi-holdings-ipo-pricing-delay-cyberattack/)
{: #whi-holdings-ipo-pricing-delayed-after-cyberattack}

<img class="section-card" id="on_the_hill" src="{{ "/assets/cards/2026-12-07-on_the_hill.png" | relative_url }}" alt="On the Hill" width="1200" height="300" loading="lazy" decoding="async">

> **NSA considers restricting AI-powered cryptography research as labs voluntarily pause.** Following OpenAI and Anthropic's disclosures, Reuters reported that the NSA is evaluating formal restrictions on AI-assisted cryptanalysis work. Sam Altman confirmed the US government is seeking oversight of this research category. Google has also paused related work, suggesting the pause is effectively industry-wide pending a policy framework. [`theblock`](https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823) [`cryptobriefing`](https://cryptobriefing.com/us-government-ai-cryptography-oversight-altman/)
{: #nsa-considers-restricting-ai-powered-cryptography-research-as-labs-voluntarily-pause}

> **US expands chip export restrictions to Brazil and Indonesia; Taiwan is expected to align.** The Commerce Department extended semiconductor export controls beyond the existing China-focused framework to cover Brazil and Indonesia, two countries seen as potential transshipment routes. Taiwan is reportedly preparing complementary measures, partly driven by a joint US-Taiwan probe into AI servers allegedly rerouted to China. Goldman Sachs is characterising the direct impact on China as limited for now, though the trajectory is clearly toward tightening. [`cryptobriefing`](https://cryptobriefing.com/us-expands-chip-export-restrictions-to-brazil-indonesia-taiwan-may-align/) [`cryptobriefing`](https://cryptobriefing.com/taiwan-us-probe-ai-server-transshipment-china/) [`cryptobriefing`](https://cryptobriefing.com/goldman-sachs-us-chip-controls-china/)
{: #us-expands-chip-export-restrictions-to-brazil-and-indonesia-taiwan-is-expected-to-align}

> **CIA Director says Jensen Huang should have disclosed Megaspeed ties; DOJ probe under way.** CIA Director Ratcliffe stated publicly that Nvidia's CEO should have reported his relationship with Megaspeed, a firm now under DOJ investigation for alleged foreign-agent violations. Congressional scrutiny of Nvidia's export compliance is running in parallel. The situation is moving fast and has potential to complicate Nvidia's Washington relationships at a delicate moment for chip policy. [`cryptobriefing`](https://cryptobriefing.com/ratcliffe-jensen-huang-security-clearance/) [`cryptobriefing`](https://cryptobriefing.com/doj-probes-former-megaspeed-executive-nvidia/)
{: #cia-director-says-jensen-huang-should-have-disclosed-megaspeed-ties-doj-probe-under-way}

## What else is grinding?
{: .brewing-label}

- BB84 launched QAddress, a quantum-resistant address standard for Solana, as developers across chains rush post-quantum mitigations to market. [`cryptobriefing`](https://cryptobriefing.com/bb84-qaddress-quantum-resistant-solana-address/)
- Anthropic became the youngest company to reach a $1 trillion market valuation, before its shares slipped more than 2% in the first session of Wall Street's new 23-hour extended trading pilot. [`cryptobriefing`](https://cryptobriefing.com/anthropic-youngest-company-1-trillion-market-value/) [`cryptobriefing`](https://cryptobriefing.com/us-stocks-begin-23-hour-trading/)
- SoftBank's credit risk has reached its highest level since 2009 amid investor concerns about OpenAI revenue projections. [`cryptobriefing`](https://cryptobriefing.com/softbank-credit-risk-highest-since-2009-amid-openai-revenue-concerns/)
- DOGE made payment codes mandatory across federal transactions, with Musk claiming the move could yield $100 to $200 billion in annual savings, a figure that remains unverified. [`cryptobriefing`](https://cryptobriefing.com/doge-mandatory-payment-codes-musk-savings/)
- CXMT began high-bandwidth memory production in China, the first credible domestic challenge to SK Hynix and Samsung's near-monopoly, as the US chip export framework strains to keep pace. [`cryptobriefing`](https://cryptobriefing.com/cxmt-hbm-production-us-china-chip-war/)
- Michael Saylor floated a voluntary 'Quantum Transition' mechanism for Bitcoin and hinted Strategy is preparing another BTC purchase, leaning into the panic rather than hedging it. [`theblock`](https://www.theblock.co/news/business/2026-12-06-michael-saylor-strategy-bitcoin-purchase-quantum-transition-450824)

---

> **Last sip.** The labs say there is no immediate threat, the NSA is drafting restrictions, and nobody outside a handful of research teams knows exactly what those models found.
{: .last-sip}
