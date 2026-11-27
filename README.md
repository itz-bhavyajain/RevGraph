# RevGraph — B2B Account–Product Knowledge Graph & Solution-Selling Engine

> **Creative Newtech Limited × E-Cell, IIT Bombay Hackathon — Problem Statement 1 ("Beyond Distribution")**  
> *Team RevGraph: Bhavya Jain & Arjun Kashyap*

---

## Overview

Creative Newtech Limited (CNL) serves sub-distributors, resellers, system integrators, and enterprise accounts across siloed product divisions (Surveillance STQC, Honeywell Branded, Enterprise IT & Systems, and Annuity/AMC) — meaning each sales team sees only its own slice of a customer and misses high-margin solution bundles. **RevGraph** is a lightweight, CRM-native Account–Product Knowledge Graph and explainable AI engine that unifies cross-division ERP invoices, detects missing bill-of-materials (BOM) and recurring annuity gaps, resolves co-sell overlaps before outreach, and tracks deals from first signal to closed-won revenue with **zero net-new sales headcount**.

---

## Walkthrough of the 4 Tabs

1. **Salesperson View:** Ranks cross-division solution opportunities by AI Opportunity Score (`0–100`), displays an Account 360 (`Currently Buys` vs. `Recommended Integrated Solution Stack`) with plain-English "Why Now" reasons, and includes a **1-click `Generate Pitch` modal** plus stage tracking (`Detected` → `Claimed` → `Pitched` → `Proposal` → `Closed-Won`).
2. **Sales Head View:** Tracks live revenue mix shift from single-SKU distribution to integrated solutions and recurring ARR (Chart.js), resolves cross-division overlaps via **1-click `70/30 Co-Sell Split`** approval, monitors the **SLA Watchlist** (`48h Warning` → `168h Escalation`), and logs every action in a **Live Activity & Audit Log**.
3. **Graph & AI Engine:** Renders an interactive SVG **Account–Product–Solution Knowledge Graph** (clickable owned emerald nodes vs. missing amber gap nodes), includes a **Live Business Signal Simulator** (STQC tender, Honeywell volume, warranty expiry, CyberPowerPC bulk order), exports the **Account 360 JSON Schema**, and documents **Model Assumptions & Data Cleaning Rules**.
4. **6-Month Pilot & ROI:** Interactive simulator with 4 sliders (`Pilot Accounts`, `Attach Lift`, `Bundle Value`, `Annuity Share`) computing incremental deals, gross revenue, and recurring ARR against pre-agreed **`GO — SCALE` / `ITERATE` / `HOLD / STOP`** gates and a cluster-randomized A/B attribution framework.

---

## Try the Live Demo in 60 Seconds

1. **Generate a Pitch & Close a Deal (`Salesperson View`):** Select **Apex SecureTech Systems**, click **`Generate Pitch`**, copy or click **`Mark as Pitched`**, then click **`Mark Closed-Won`**.
2. **Approve Co-Sell Split & Reassign SLA (`Sales Head View`):** Switch to `Sales Head View` to see `Closed-Won` KPIs update live, click **`Approve 70/30 Split`**, click **`Reassign & Reset SLA`**, and inspect the **Live Activity & Audit Log**.
3. **Inspect Graph & Inject a Live Signal (`Graph & AI Engine`):** Click any node in the SVG Knowledge Graph, then pick an account & signal and click **`Inject Signal & Route to Salesperson`** to watch a new scored opportunity route to the top of Tab 1.
4. **Test Pilot Decision Gates (`6-Month Pilot & ROI`):** Drag the **`Incremental Solution Attach Lift`** slider from `14%` down to `4%` and back to watch the gate flip between `HOLD / STOP GATE`, `ITERATE`, and `GO — SCALE PAN-INDIA`.

---

## AI Scoring Formula & GSTIN/PAN Unification

- **Explainable Scoring Formula (CPU-only, zero GPU):**
  $$\text{Score} = 0.35 \cdot \text{GraphGap} + 0.30 \cdot \text{CoPurchaseLift} + 0.20 \cdot \text{BizSignal} + 0.15 \cdot \text{Recency}$$
- **GSTIN / PAN Account 360 Unification:** Invoices across CNL's divisions are unified on the 15-character **GSTIN** and rolled up to parent corporate entities using the embedded **10-character PAN** (positions 3–12), with fuzzy branch matching, duplicate-order deduplication, and credit-utilization guardrails (`<85%` routable; `≥85%` or overdue paused for Finance credit-limit review).

---

## Synthetic CNL Dataset Disclaimer

All accounts, GSTINs, ERP purchase histories, opportunity values, and scoring factors in this prototype are **synthetic and illustrative**, created per Problem Statement 1 rules to demonstrate end-to-end pipeline integrity and workflow design. All state runs client-side in memory (no backend/ERP connector); click **`Reset`** in the header anytime to restore the baseline.

---

## Local Run

Run `python -m http.server 8080` and open `http://localhost:8080`, or open `index.html` directly in any modern browser.
