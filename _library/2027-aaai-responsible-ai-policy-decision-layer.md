---
title: "From Safety Signals to Enterprise Actions: A Deployed Responsible AI Policy-Decision Layer and Guardrail Calibration Method"
year: 2027
type: publication
venue: "Proceedings of the Forty-First AAAI Conference on Artificial Intelligence, Vol. 41 (Section: IAAI-27 Deployment Insights: Tools, Practices, and Lessons from the Field)"
authors: "Syed Shariyar Murtaza, Utkarsh Soni, Robert Marineau, Siddhant Arora, Narayanan Srinivasan, Eugene Wen, Romain Martinez"
external_url: https://arxiv.org/abs/2612.08332
pdf_url: https://arxiv.org/pdf/2612.08332
summary: "This paper presents a Responsible AI policy-decision layer deployed in two financial-services products that turns heterogeneous safety signals into calibrated, auditable enterprise actions."
---

AI service providers supply safety and security signals, but enterprise agentic applications must decide how those signals become actions that match each product's scope, escalation policy, and risk tolerance.

**Approach:** The policy-decision layer separates detection from decisioning. It evaluates safety signals against configurable severity thresholds, aggregates prior session violations, and maps the result to four product-owned actions: Allow, Safety Escalation, Block, and Terminate Session. The layer for one product is calibrated using 297 cross-functionally labeled prompts concentrated near the Allow / Block boundary and a deterministic cyclic coordinate ascent search over 178 unique configurations.

**Results:** Compared with the initial policy used before launch, the selected configuration improves macro-F1 from 0.4150 to 0.8920 and accuracy from 0.6498 to 0.8923, with five-fold cross-validation and paired testing supporting the stability of the improvement. Comparisons with zero-shot Llama Guard 3 and HarmBench, along with feedback from a second product, diagnostics, and load testing, provide additional evidence on moderation behavior, scope refusals, and operational performance.

Accepted to the Proceedings of the AAAI Conference on Artificial Intelligence (AAAI 2027).
