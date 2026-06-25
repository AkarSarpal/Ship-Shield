# ShipShield — Demo Guide

A structured walkthrough for presenting all product features. Total runtime: ~8 minutes.

---

## Pre-demo setup (do before the presentation)

```bash
cd SmartInvoiceAI
pip install -r requirements.txt
streamlit run enhanced_ui.py
```

Open `http://localhost:8501` in your browser. All 6 tabs — including the BOL Scanner — are in the Streamlit app. No second window needed.

No API keys are needed — all demo scenarios run on the local mock registry.

---

## Act 1 — The Problem (2 min)

**Tab: Email Ingestion (Tab 5)**

Start here. This grounds the audience before showing the solution.

1. Open **Tab 5 — Email Ingestion**.
2. Select **"Demo scenario"** radio button.
3. Choose **"✅ CLEAN — Legitimate invoice email"**.
   - Show the headers: sender domain matches, no reply-to, no urgency keywords.
   - Point out: `vec_risk = CLEAN`. This is a normal email.

4. Now switch to **"🚨 HIGH RISK — VEC attack"**.
   - Show the email:
     ```
     From:     "Atlantic Shipping BV" <billing@atlantlc-shipping.com>
     Reply-To: urgent.payments@gmail.com
     Subject:  URGENT: Updated Banking Details — ACTION REQUIRED
     ```
   - Three flags appear instantly:
     - 🚨 HIGH — Reply-to domain (`gmail.com`) ≠ sender domain — replies go to the attacker
     - ⚠️ MEDIUM — Reply-to is a consumer email provider
     - 🔶 LOW — Subject contains urgency keywords
   - **Key talking point:** We didn't open the invoice. Fraud caught at the email layer.

5. Point to the **Recommended Actions** box that appears automatically.

6. **Optional — show IMAP demo:** click **"Live Mailbox (IMAP)"** radio → open the **"Try demo inbox"** expander → click **Load demo inbox**. Three messages appear (CLEAN / MEDIUM / HIGH risk) showing what an accounts payable inbox scan looks like. Talking point: *no credentials needed — connect to any real mailbox with an app password.*

---

## Act 2 — Invoice Extraction (1.5 min)

**Tab: Invoice Extraction (Tab 1)**

Show that the AI can read multilingual, real-world invoices.

1. Open **Tab 1 — Invoice Extraction**.
2. Select **"Upload Image 📤"**.
3. Upload any invoice image from `.Dataset/` (e.g. `French_invoice.png` to show multilingual).
4. Click **"Extract Invoice Data"**.
   - LLaMA-4 Scout extracts: invoice number, vendor, amounts, dates, line items.
   - Confidence scores appear per field (highlight any field below 0.7 in red).
5. Show the **Edit Invoices** table — fields are editable if OCR missed something.
6. Briefly show **Download CSV / JSON** buttons.

> **Talking point:** 92.7% extraction accuracy across 8 languages, 3.2 s/invoice average.

---

## Act 3 — Telemetry Validation (3 min)

**Tab: Telemetry Validation (Tab 4)**

This is the core differentiator. Walk through four scenarios.

1. Open **Tab 4 — Telemetry Validation**.
2. Toggle **"Enable Telemetry Validation"** on.
3. The status banner shows: `Mock mode — using local registry`.

### Demo 3a — CLEAR (legitimate)

- Select **"✅ CLEAR — Vessel docked, port matches, IBAN correct"**.
- Click **"Run Telemetry Check"**.
- Result: green banner, risk score `0.0`, all checks show ✅.
- Vessel: *Atlantic Explorer* | Port: Rotterdam | Dock date: 2026-06-20.

### Demo 3b — Port mismatch (VEC port swap)

- Select **"🚨 BLOCKED — Port mismatch (fraudulent discharge port)"**.
- The only change: `discharge_port` → `Port of Antwerp`.
- Click **"Run Telemetry Check"**.
- Result: red banner, risk score `0.95`.
- ❌ `discharge_port` — *Invoice claims 'Port of Antwerp'. Registry shows: 'Port of Rotterdam'.*
- **Talking point:** The document is identical. Only the physical check catches this.

### Demo 3c — IBAN hijack (VEC financial payload)

- Select **"🚨 BLOCKED — IBAN hijacked (account substitution)"**.
- Vessel and port are correct. Only the IBAN was swapped to the attacker's account.
- Click **"Run Telemetry Check"**.
- Result: red banner, risk score `1.0`.
- ❌ `iban` — *IBAN on invoice does not match registered carrier IBAN. Possible account hijack.*

### Demo 3d — Cargo type impossible (Skuld Case B)

- Select **"🚨 BLOCKED — Cargo type mismatch (Case B — tanker vs grain)"**.
- Vessel: *Mediterranean Star* — a tanker. Invoice claims: bulk grain.
- Click **"Run Telemetry Check"**.
- Result: red banner, risk score `0.9`.
- ❌ `cargo_type` — *Tanker vessel invoiced for dry bulk cargo 'grain' — physically incompatible.*

> **Optional extras if time allows:**
> - DWT exceeded (Case C) — claims 60,000 MT, vessel max 45,000 MT
> - Late submission (Case D) — invoice 34 days after vessel departed
> - Duplicate voyage (Case B) — voyage VOY-2026-441 already billed

---

## Act 4 — BOL Scanner (1 min)

**Tab 6 — BOL Scanner** (in the same Streamlit window)

1. Open **Tab 6 — 🚢 BOL Scanner**.
2. Upload a Bill of Lading image (any `.jpg` / `.png` from `.Dataset/`).
3. Click **"Scan & Validate BOL"** — one button runs both steps.
   - Left: image preview.
   - Right: extracted BOL fields (vessel, MMSI, voyage, ports, cargo, tonnage, shipper, consignee).
   - Below: CLEAR / REVIEW / BLOCKED verdict with per-field breakdown.
4. **Talking point:** Same extraction engine, same telemetry verdict — now inside the main app. No second window needed.

> **Optional:** For a standalone API demo, run `uvicorn bol_scanner_app:app --reload --port 8502` and open `http://localhost:8502`. This shows the `/scan` endpoint for ERP integration use cases.

---

## Act 5 — Fraud Detection Rules (30 sec)

**Tab: Fraud Detection (Tab 3)**

If you have extracted invoices in Tab 1:

1. Open **Tab 3 — Fraud Detection**.
2. Show the anomaly flags: duplicate invoice numbers, high-amount outliers, abnormal tax ratios.
3. Mention Isolation Forest runs unsupervised — no labelled fraud data needed.

---

## Competitive positioning (talking point)

| Solution | Validates math | Physical event check | Shipping-specific | VEC email |
|---|---|---|---|---|
| QuickBooks / Xero | Partial | ✗ | ✗ | ✗ |
| Abnormal Security | ✓ | Email only | ✗ | ✓ |
| **ShipShield** | ✓ | **✅ AIS telemetry** | ✅ | **✅** |

> "The document is clean. The document is always clean. We check whether the ship actually docked."

---

## Common questions

**"What if the vessel isn't broadcasting AIS?"**
Absence of a live signal triggers a `REVIEW` verdict (not `BLOCKED`) — a human reviews instead of auto-blocking. In production, pair with MarineTraffic historical port-call records.

**"Does this need internet?"**
No. The mock registry covers all demo scenarios fully offline. Live API keys (AISStream, MarineTraffic) upgrade the port check to real-time, but the decision engine is identical.

**"What about non-maritime invoices?"**
The email VEC layer and anomaly detection (Tab 3) apply to any industry. The physical telemetry layer is maritime-specific.

**"How does it integrate with existing ERP systems?"**
The validation engine is a single Python function — `telemetry_context_validation(payload)`. The roadmap includes a REST plugin for Odoo / ERPNext / QuickBooks.

---

## Quick demo sequence (3 min version)

If time is limited, run only these four steps:

| Step | Tab | Scenario | Shows |
|---|---|---|---|
| 1 | Email Ingestion | VEC attack demo | Layer 1: email header fraud |
| 2 | Telemetry Validation | CLEAR scenario | Baseline: legitimate invoice |
| 3 | Telemetry Validation | IBAN hijack | Payment redirect attack |
| 4 | Telemetry Validation | Port mismatch | Physical event check |
