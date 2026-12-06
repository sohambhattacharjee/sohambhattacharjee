<div align="center">

# Dad Engineer

**Software, side projects & small discoveries.**

Soham Bhattacharjee

</div>

---

I'm Soham. I build software for a living and occasionally for my kids.

My work spans e-commerce checkout, payments, and order orchestration. I'm particularly interested in the awkward moments: a payment times out, a process restarts, or an agent needs permission to act. What actually happened, and what is safe to do next?

This is a small home for the things I'm building, the questions I'm following, and useful notes along the way.

## Things I'm building

### [Agent Engine](https://github.com/work-steward/agent-engine)

An experimental execution engine for AI-assisted workflows. I'm exploring how to keep actions within approved limits, preserve progress across restarts, and make uncertain outcomes visible.

The repository includes a synthetic inventory demo: a warehouse applies a change but loses the response. The engine has to handle the uncertainty before another attempt can be safe.

[Read the walkthrough](https://github.com/work-steward/agent-engine#try-it) · [Explore the design](https://github.com/work-steward/agent-engine/blob/main/docs/architecture.md)

### [Wingbeat](https://github.com/sohambhattacharjee/wingbeat)

A Rust and WebAssembly sandbox for rewinding a digital ecosystem, changing one condition, and comparing the resulting histories. The same simulation runs in the browser and from the command line.

The latest experiment replays the 2012 Great Plains drought and asks what might change if rain arrived earlier. It combines historical weather with a simplified soil-water and vegetation model.

### [Curiosity Garden](https://github.com/sohambhattacharjee/curiosity-garden)

An offline trivia app for iPhone and iPad, built for my kids and covering kindergarten through grade 5. Questions, progress, parent settings, and reports stay on the device.

Open source, with family builds through Xcode and no monetization.

### [Call Santa](https://github.com/sohambhattacharjee/call-santa)

A little red telephone, an elf named Pip, and a North Pole concert. An offline iPhone and iPad app where children's choices shape the next song, with spoken or tapped answers.

Another family project, built with SwiftUI.

## From the notebook

Some smaller experiments around the same questions:

- [Payment failover tests](https://github.com/sohambhattacharjee/payment-failover-tests) — processor timeouts, backup routing, and reconciliation.
- [Agentic software factory study](https://github.com/sohambhattacharjee/agentic-software-factory-study) — exploring AI-assisted maintenance of a synthetic legacy application.

<details>
<summary>A few more things I've been working through</summary>

### Small experiments

- [Checkout currency tests](https://github.com/sohambhattacharjee/checkout-currency-tests) — quote preservation and partial refunds when exchange rates change.
- [Limited-release recovery tests](https://github.com/sohambhattacharjee/limited-release-recovery-tests) — detecting duplicate or missing orders after an interrupted launch.
- [Brownfield application](https://github.com/sohambhattacharjee/brownfield-agentic-migration) — the synthetic legacy application behind the software factory study.

### In other projects

- [Temporal order recovery test](https://github.com/temporalio/reference-app-orders-go/pull/137) — checking recovery after a worker restart without creating a duplicate order.
- [Hyperswitch payment status fix](https://github.com/juspay/hyperswitch-saleor-payment-app/pull/98) — a lookup that failed before reaching the payment provider.
- [UCP checkout recovery test](https://github.com/Universal-Commerce-Protocol/conformance/pull/159) — merged coverage for recovering the original order after the completion response is lost.
- [UCP payment credential test](https://github.com/Universal-Commerce-Protocol/conformance/pull/173) — proposed coverage to catch credentials echoed in checkout responses; under review.
- [Quizzer](https://github.com/sashanka/quizzer) — contributing to an existing tool that turns source material into Google Forms quizzes. Open proposals cover [contributor guidance](https://github.com/sashanka/quizzer/pull/2), [CI](https://github.com/sashanka/quizzer/pull/3), and [quiz validation](https://github.com/sashanka/quizzer/pull/4).

</details>

## Writing

- [Fanatics — Journey to Cloud](https://medium.com/fanatics-tech-blog/fanatics-journey-to-cloud-2d0083a6adc9) · 2022  
  Our migration from an on-premises e-commerce platform to AWS, published in the Fanatics Tech Blog.
- [Web Payments — Deep Dive](https://www.linkedin.com/pulse/web-payments-deep-dive-soham-bhattacharjee) · 2019  
  Lessons from integrating Google Pay through the Payment Request API.
- [Payment Request API](https://www.linkedin.com/pulse/payment-request-api-soham-bhattacharjee) · 2018  
  An introduction to browser-based checkout.

---

*Engineer by trade. Dad, always. Still figuring things out.*
