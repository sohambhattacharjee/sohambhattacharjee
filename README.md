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

### Curiosity Garden

A learning game I'd like to build for my kids, with adaptive questions and a satisfying place to stop. The plan is an open-source iPhone and iPad app for family builds, with progress kept on the device.

Still taking shape. One small prototype at a time.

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
- [UCP checkout recovery proposal](https://github.com/Universal-Commerce-Protocol/conformance/issues/131) — testing what happens when the checkout completion response is lost.

</details>

## Earlier writing

- [Web Payments — Deep Dive](https://www.linkedin.com/pulse/web-payments-deep-dive-soham-bhattacharjee) · 2019  
  Lessons from integrating Google Pay through the Payment Request API.
- [Payment Request API](https://www.linkedin.com/pulse/payment-request-api-soham-bhattacharjee) · 2018  
  An introduction to browser-based checkout.

---

*Engineer by trade. Dad, always. Still figuring things out.*
