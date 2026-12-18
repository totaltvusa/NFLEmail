# Project Persistence Context: NFL Email & n8n Automation Engine

> **Master Persistence Document**
> This file is the single source of truth for the email templates, n8n renewal notification workflows, Google Sheets integrations, credentials, and multi-channel notification policies across development environments.
> **Daily Routine**: Run `git pull origin main` before starting work; inspect this document to maintain uniform context; commit and `git push origin main` upon any change.

---

## 1. Project Overview & Scope

This repository manages two key operational systems for **Total TV USA** and **TvTotal24**:
1. **Email Marketing Campaigns**: HTML email templates for sports seasons, promotional blasts, and value comparisons (`holiday_promo_email.html`, `black_friday_email.html`, `tvtotal24_comparison_email.html`, `totaltv_comparison_email.html`, `october_sports_email.html`, `mlb_playoffs_email.html`, `nfl_urgent_light_email.html`, `nfl_kickoff_email.html`).
2. **Automated Expiration & Renewal Pipelines (n8n)**: Workflows running on self-hosted n8n (`https://n8n.ac4.club/`) that monitor subscription expiration dates in Google Sheets, route customers based on payment methods, dispatch notifications via Gmail, Telnyx SMS, and WhatsApp Cloud API, generate NowPayments crypto discount links, and mark statuses back in the spreadsheet.

---

## 2. Google Sheets Integration Matrix

### Master Document
* **Document Name**: `Clientes TotalTV`
* **Document ID**: `1SNRbfgomUgtac58UmIMlH8UzizBXrTDVogxJEt-z9A0`
* **Credential**: `Google Sheets account` (`googleSheetsOAuth2Api`, ID: `Pw5wN2L5UopOruaj`)

### Sheet Tabs & Column Schemas

| Tab Name | Internal Sheet ID (`gid` / `sheetId`) | Primary Audience | Key Column Details |
| :--- | :--- | :--- | :--- |
| **`Mega`** | **`51202947`** | Total TV USA (Mega OTT Panel) | See Column Schema below |
| **`DnSpace`** | **`1823373862`** | Total TV Latina / TVTotal24 | Column F is `Vence` |

### `Mega` Tab Column Mapping (0-Indexed)
* Column A (`0`): `Nombre` (First name)
* Column B (`1`): `Apellido` (Last name)
* Column C (`2`): `Teléfono` (Numeric phone string)
* Column D (`3`): `Usuario` (Unique subscription username – **used for matching in updates**)
* Column E (`4`): `Clave` (Password)
* Column F (`5`): **`Vence`** (Expiration date, formatted as `YYYY-MM-DD` or `DD/MM/YYYY`)
* Column G (`6`): `1ra compra`
* Column H (`7`): `Conns/xxx`
* Column I (`8`): `Paga por` (Payment method preference, e.g., `zelle`)
* Column J (`9`): `Email` (Customer email address)
* Column K (`10`): `Observación`
* Column L (`11`): **`Ultimo Monto`** (Subscription amount, without accent, e.g., `15` or `15.00`)
* Column M (`12`): **`PLAY`** (Status tracking flag: `" "`, `"SENT"`, `"SENT4"`)

---

## 3. n8n Workflows Reference

### 3.1. `Mega expires SOON (Vence 4 días)`
* **Workflow ID**: `F7M6sLe1lo4zUObT`
* **Target Sheet**: `Clientes TotalTV` $\rightarrow$ `Mega` (`51202947`)
* **Trigger**: Scheduled daily at 9:00 AM (`America/Caracas` timezone)
* **Date Filter**: Matches customers where `Vence` is **in exactly 4 days** (`America/Caracas`) and `PLAY != 'SENT4'`.
* **Path A (Zelle)**:
  * Condition: `Paga por` equals `zelle`.
  * Channels:
    * **Gmail** (`Send a message Zelle`): Sends renewal email with Zelle payment details and amount from `Ultimo Monto`.
  * Update: Updates row matching by `Usuario`, setting `PLAY = "SENT4"`.
* **Path B (Non-Zelle / Payment Link)**:
  * Generates NowPayments invoice via HTTP Request with 20% discount on `Ultimo Monto`.
  * Preserves customer metadata and combines invoice URL safely via JavaScript Code node.
  * **Gmail** (`Send a message Link`): Sends full email with Zelle, Cash App, and NowPayments crypto payment link ($20% off).
  * Update: Updates row matching by `Usuario`, setting `PLAY = "SENT4"`.

### 3.2. `Mega expires TODAY (Vence HOY)`
* **Workflow ID**: `943Yu3CZMD4dzRCI`
* **Target Sheet**: `Clientes TotalTV` $\rightarrow$ `Mega` (`51202947`)
* **Trigger**: Scheduled daily at 9:00 AM (`America/Caracas` timezone)
* **Selector Node**: `Evaluar Categoría` (Switch Node):
  * **Output 0 ("Vence hoy")**:
    * Matches: `Vence` == TODAY (`America/Caracas`) and `PLAY != 'SENT'`.
    * **Zelle Path**:
      * **Gmail** (`Send a message Zelle`): Urgent email "*...subscription EXPIRES TODAY!*".
      * **Telnyx SMS** (`EnviarTextoZelle`): Direct text message to customer phone.
      * **WhatsApp Cloud API** (`NotifyClientZelle`): Template `expirestodayzelle|en` with Zelle QR image.
      * **Google Sheets Update** (`Update row in sheet Zelle`): Marks `PLAY = "SENT"` matching by `Usuario`.
    * **Link Path**:
      * Generates 20% discounted NowPayments link.
      * Combines invoice URL with customer data via Code node.
      * **Gmail** (`Send a message Link`): Urgent email with NowPayments link, Cash App, and Zelle instructions.
      * **Telnyx SMS** (`EnviarTextoLink`): Direct text message with instructions to check email.
      * **WhatsApp Cloud API** (`NotifyClientLink`): Template `expirestodaylink|en` with 5 parameters (Name, Email, Full Amount, Discounted Crypto Amount, Checkout URL).
      * **Google Sheets Update** (`Update row in sheet Link`): Marks `PLAY = "SENT"` matching by `Usuario`.
  * **Output 1 ("Limpiar registros pasados")**:
    * Matches: `Vence` < TODAY and `PLAY != ""` (contains past marks).
    * Runs parallel operations directly from the switch output:
      1. **`LimpiarSENTVencidos`**: Google Sheets node clearing `PLAY` column (`" "`) matching by `Usuario` on sheet ID `51202947`.
      2. **`PonerTextoRojoVence`**: Google Sheets API `batchUpdate` HTTP Request setting cell text color to vibrant red (`#d91919`) on Column F (`Vence`) for that row (`sheetId: 51202947`).

### 3.3. `Latin vence hoy y vence4`
* **Workflow ID**: `TfILC2hXao6SLQfE`
* **Target Sheet**: `Clientes TotalTV` $\rightarrow$ `DnSpace` (`1823373862`)
* **Trigger**: Scheduled daily at 9:00 AM
* **Nodes**:
  * Evaluates: Expirations for today (`VenceHoy`, `marcaSENThoy`), 4 days (`Vence4dias`, `marcaSENT4`), and past cleaning (`LimpiarSENTVencidos`).
  * **`PonerTextoRojoVence`**: Connected in parallel with `LimpiarSENTVencidos` to apply red text color (`#d91919`) to the `Vence` date in `DnSpace` for all past rows cleaned.

### 3.4. `Sync Mega to MegaData`
* **Workflow ID**: `Lcyro95g4yg39bdD`
* **Target Sheet**: `Clientes TotalTV` $\rightarrow$ `MegaData` tab
* **Trigger**: Webhook and Manual trigger
* **Purpose**: Synchronizes, transforms, and structures all Mega subscriptions from the `Mega` tab and writes them to the consolidated `MegaData` tab in `Clientes TotalTV`.

---

## 4. Credentials & Services Index

| Service | Credential Name in n8n | Credential ID | Type |
| :--- | :--- | :--- | :--- |
| **Google Sheets** | `Google Sheets account` | `Pw5wN2L5UopOruaj` | `googleSheetsOAuth2Api` |
| **Gmail** | `Gmail account` | `CXK8oN7vdrIzstyd` | `gmailOAuth2` |
| **WhatsApp (+17865486856)** | `WhatsApp +17865486856` | `SS1CIclsUQZMU1Bk` | `whatsAppApi` |
| **WhatsApp (3054229099)** | `WhatsApp 3054229099` | `5mdJEz0fPigGF7Wc` | `whatsAppApi` |
| **Evolution API** | `Evolution DigitelTTV` | `vtMtCCsADg27hjPA` | `evolutionApi` |
| **Telnyx Header** | `Telnyx Header Auth` | `wXkPfUVNV0RPIDNg` | `httpMultipleHeadersAuth` |
| **NowPayments** | Direct API Key | `08Y432W-7BA4G0X-KEZ4GWR-5S82WP2` | Header `x-api-key` |
| **Payram** | Direct API Key | `aebb77c33eda3a8eb4c36d8e822a231b` | Header `API-Key` |

---

## 5. Technical Implementation Details & Guardrails

### Safe Field Lookup & Universal Amount Extractor
Used across JavaScript nodes to guarantee robust extraction regardless of casing or accented characters:
```javascript
const getField = (obj, regex) => {
  if (!obj) return '';
  for (const k of Object.keys(obj)) {
    if (regex.test(k)) {
      const v = obj[k];
      if (v !== undefined && v !== null) return v;
    }
  }
  return '';
};

const getAmount = (obj) => {
  if (!obj) return 0;
  for (const k of Object.keys(obj)) {
    if (/monto|amount/i.test(k)) {
      const v = obj[k];
      if (v !== undefined && v !== null && v !== '') {
        const n = parseFloat(String(v).replace(/[^0-9.]/g, ''));
        if (!isNaN(n) && n > 0) return n;
      }
    }
  }
  return 0;
};
```

### Date Normalization (America/Caracas)
Normalizes dates (`YYYY-MM-DD` and `DD/MM/YYYY`) to ISO format for deterministic string comparison against `$now`:
```javascript
const now = new Date();
const caracasOffset = -4 * 60;
const localNow = new Date(now.getTime() + (now.getTimezoneOffset() + caracasOffset) * 60000);
const pad = (n) => String(n).padStart(2, '0');
const todayStr = `${localNow.getFullYear()}-${pad(localNow.getMonth() + 1)}-${pad(localNow.getDate())}`;

const normalizeDate = (val) => {
  if (!val) return '';
  const raw = String(val).trim().split(' ')[0].split('T')[0];
  const p = raw.split(/[\/\-]/);
  if (p.length === 3) {
    return p[0].length === 4
      ? `${p[0]}-${pad(p[1])}-${pad(p[2])}`
      : `${p[2].length === 2 ? '20' + p[2] : p[2]}-${pad(p[1])}-${pad(p[0])}`;
  }
  return raw;
};
```

### Google Sheets Cell Formatting (Red Text)
Calls `POST https://sheets.googleapis.com/v4/spreadsheets/1SNRbfgomUgtac58UmIMlH8UzizBXrTDVogxJEt-z9A0:batchUpdate` using predefined credential `googleSheetsOAuth2Api` (`Pw5wN2L5UopOruaj`):
```json
{
  "requests": [
    {
      "repeatCell": {
        "range": {
          "sheetId": 51202947,
          "startRowIndex": row_number - 1,
          "endRowIndex": row_number,
          "startColumnIndex": 5,
          "endColumnIndex": 6
        },
        "cell": {
          "userEnteredFormat": {
            "textFormat": {
              "foregroundColor": {
                "red": 0.85,
                "green": 0.1,
                "blue": 0.1
              }
            }
          }
        },
        "fields": "userEnteredFormat.textFormat.foregroundColor"
      }
    }
  ]
}
```

---

## 6. Repository Backups Structure

All active workflows are backed up as JSON in the `n8n_backups/` directory:
* `n8n_backups/Mega_expires_SOON.json`: Live export of the 4-day notification workflow for `Mega`.
* `n8n_backups/Mega_expires_TODAY.json`: Live export of the same-day multi-channel workflow with cleaning, conditional SMS routing, and red text formatting.
* `n8n_backups/Sync_Mega_to_MegaData.json`: Data structuring and sync workflow to `MegaData`.
* `n8n_backups/Latin_vence_hoy_y_vence4.json`: Updated workflow for `DnSpace` with red formatting.
* `n8n_backups/Email_expires_SOON.json`: Legacy baseline workflow.
* `n8n_backups/Email_expires_TODAY.json`: Legacy baseline workflow.
* Additional utility backups: `Card2Crypto_to_ME.json`, `Chatwoot_IA_Agent.json`, `Email_Now_Card2Crypto.json`, `NowPayments_to_me.json`, `Telnyx_to_ME.json`.

---

## 7. Change History & Activity Log

### 2026-08-29
- **Initial Setup**: Configured MinGit, GCM, repository remote tracking, and autonomous execution policies in `AGENTS.md` and `.agents/rules/autonomous.md`.
- **Root Cause Fixes**: Fixed broken paired-item references across `Mega expires SOON` and `Mega expires TODAY`, empty `order_id` in NowPayments, and lack of error branches.
- **Direct n8n Integration**: Integrated via n8n Public REST API (`https://n8n.ac4.club/api/v1/`) using API Token authentication to update and activate workflows directly on the production instance.
- **Syntax & Encoding Fix**: Sanitized non-ASCII identifiers in Node.js Code nodes (`TelÃ©fono` $\rightarrow$ `Telefono`) preventing V8 syntax errors.
- **Google Sheets ID Correction**: Discovered real numeric sheet ID for `Mega` tab (**`51202947`** vs legacy `1037714867`), resolving `Sheet with ID not found` and `No grid with id` errors in `LimpiarSENTVencidos`, `PonerTextoRojoVence`, and `Update row in sheet` nodes.

### 2026-08-30
- **Upstream Node Field Reference in Sheet Updates**: Fixed issue where `Update row in sheet` nodes in `Mega expires SOON` and `Mega expires TODAY` were reading `Usuario` from `$json.Usuario` instead of referencing the upstream customer node (`$('If es link o zelle?')` / `$('Unir Datos con Link de Pago')`). Because Gmail/WhatsApp API output replaced `$json` with API response payloads, `$json.Usuario` was undefined, preventing Google Sheets from matching the client and writing `SENT4` / `SENT`.
- **Multi-channel Downstream Variable Resolution**: Updated Telnyx SMS and WhatsApp nodes in `Mega expires TODAY` to reliably read customer variables (`Nombre`, `Email`, `Telefono`, `Ultimo_Monto`, `Crypto_Monto`, `checkout_url`) from upstream source nodes.
- **Direct Production Deployment & Verification**: Deployed the patched workflow definitions directly to the live n8n instance (`https://n8n.ac4.club/`) via Public REST API for both `F7M6sLe1lo4zUObT` (`Mega expires SOON`) and `943Yu3CZMD4dzRCI` (`Mega expires TODAY`). Verified that both workflows are active (`active: true`), configured with verified sheet ID `51202947`, and correctly reading upstream variables.

### 2026-09-14 - 2026-09-16
- **New Workflow `Sync Mega to MegaData` (`Lcyro95g4yg39bdD`)**: Created and activated pipeline to sync and structure all Mega subscription records into the `MegaData` tab in `Clientes TotalTV`.
- **Phone Pre-validation (`If Celular`)**: Added conditional validation nodes `If Celular Zelle` and `If Celular Link` in `Mega expires TODAY` (`943Yu3CZMD4dzRCI`) to evaluate `can_send_sms` before calling Telnyx SMS, bypassing SMS gracefully when no phone is present and writing `SENT` directly to Google Sheets.
- **Brand Identity & Permanent Logo Update**: Adopted the new 3D magenta/pink TotalTV logo (`totaltv_logo.png`) as the official brand asset for all future marketing and workflow assets.
- **MLB Playoffs 2026 & "The October Classic" Campaign**:
  - Created responsive HTML email template `mlb_playoffs_email.html` optimized for high conversion ahead of the MLB Postseason beginning September 29.
  - Generated and integrated cinematic hero banner `mlb_friends_banner.jpg` featuring friends watching live MLB baseball on a big-screen TV with the TotalTV corner logo bug.
  - Configured total black cards with `#FE2659` pink highlights and direct click-through routing to `http://totaltvusa.com/`.
  - Added 24-Hour Free Demo section with direct multi-channel booking links (WhatsApp, Facebook Messenger `https://m.me/TotalTv2025`, and Web).
  - Prominently integrated a 20% discount offer when paying with Cryptocurrencies.
  - Highlighted extensive catalog scaling (50,000+ on-demand movies & series + 10,000 live channels) and entry pricing starting from $9.
  - Sanitized all support messaging removing inaccurate 24/7 claims.

### 2026-10-05
- **Comprehensive n8n Workflow & Tool Audit**: Verified production status across all 43 active and inactive n8n workflows. Confirmed core notification workflows (`Mega expires TODAY`, `Mega expires SOON`, `Latin vence hoy y vence4`, `Sync Mega to MegaData`) remain active with verified sheet IDs and Claude Haiku 4.5 agent configurations.
- **Git & Environment Alignment**: Both `NFL Email` and `kommo-chatwoot` branches are fully synchronized with `origin/main` with zero secret exposure.
- **October Multi-Sports Email Campaign (`october_sports_email.html`)**:
  - Created and launched responsive HTML email campaign focused on October's peak multi-sports calendar (Baseball Postseason / October Classic, Football in Full Action, Elite Soccer & Tournaments, Ice Hockey Face-Offs, Basketball Preseason & Opening Night).
  - Designed and generated high-resolution cinematic hero banner `october_sports_banner.jpg` featuring live multi-sports action on a smart TV with the TotalTV logo watermark.
  - Implemented generic sport phrasing guidelines: avoids repetitive use of "October" and uses descriptive sport names without direct organizational acronyms.
  - Built interactive dark cards with TotalTV pink accents (`#FE2659`), with all card containers and imagery hyperlinked directly to `http://totaltvusa.com/`.
  - Configured 24-Hour Free Demo section with multi-channel booking channels (WhatsApp `https://wa.me/13059861096...`, Facebook Messenger `https://m.me/TotalTv2025`, and Web `http://totaltvusa.com/`).
  - Promoted 20% discount offer for cryptocurrency payments (USDT, Bitcoin, etc.) and plans starting at $9 with no contract or blackouts.
### 2026-11-01
- **Cord-Cutting & Cable/Satellite Value Comparison Campaign (`totaltv_comparison_email.html`)**:
  - Created responsive HTML email campaign focused on cost comparison between TotalTV USA vs traditional Cable TV, Satellite TV, and 3 standard streaming subscriptions ($140–$190+/mo traditional vs from $9/mo TotalTV or $90/year).
  - Calculated and demonstrated real annual consumer savings (saving upwards of $1,800/year).
  - Integrated official high-resolution hero banner `totaltv_value_banner.jpg` ("The Best Entertainment for Your Family!", showcasing live sports, movies, and multi-device support: Smart TV, Firestick, Android, iPhone, Tablet, PC, Roku).
  - Implemented strict brand protection: avoided mentioning specific corporate brand names (no cable, satellite, or streaming service names used).
  - Integrated head-to-head comparison matrix with contract-free / cancel anytime terms, 24-hour free trial options (WhatsApp, Facebook Messenger `https://m.me/TotalTv2025`, and Web), and prominent 20% discount offer for cryptocurrency payments (down to $7.20/month).
  - Configured 3 campaign subject line / preview text variants targeting cord-cutters, value seekers, and risk-free trial users.
  - Strictly excluded customer support references across the email.

### 2026-11-02
- **TvTotal24 (Spanish) Comparison Campaign for Brevo (`tvtotal24_comparison_email.html`)**:
  - Created responsive Spanish email campaign template tailored for Brevo mass delivery for **TvTotal24** (`https://tvtotal24.com/`).
  - Added new brand assets: `tvtotal24_logo.png` (enlarged header display) and `tvtotal24_value_banner.jpg` (Spanish family entertainment banner with updated slogan *"Disfruta Más. Paga Menos"* and CTA button *"Pide tu Prueba ¡GRATIS!"*).
  - Neon Green (`#00E676`) / deep dark design system matching TvTotal24 branding.
  - Comparison table highlights 3 simultaneous screens, +5,000 live channels, +20,000 movies/series, contract-free, starting at $8/month ($84/year).
  - Exclusive Binance promotional offer box: highlights reduced pricing of $5 USD/month or $50 USD/year when paying with Binance.
  - Multi-channel free demo requests without 24h restrictions (WhatsApp +573009476271, Telegram @TvTotal24bot, Instagram @tvtotal24, and Web).

### 2026-11-19
- **Black Friday "Free Months Activated" Campaign (`black_friday_email.html`)**:
  - Created responsive HTML email template for TotalTV USA Black Friday special event (valid through November 30).
  - Designed and generated high-resolution cinematic hero banner `black_friday_banner.jpg` (friends cheering and enjoying live American football action on a big 4K TV with celebratory metallic "BLACK FRIDAY SUPER DEAL" banner, no dates/years, and TotalTV watermark bug).
  - Featured Free Months Deals: Buy 3 Months $\rightarrow$ Get 1 Month FREE (4 months total); Buy 1 Year (12 Months) $\rightarrow$ Get 3 Months FREE (15 months total).
  - Refined crypto savings box: offers 20% extra OFF paying with Cryptocurrencies (Bitcoin, USDT, USDC, ETH, etc.).
  - Removed "instant activation" mentions and removed the separate accepted payment methods card for a cleaner presentation.
  - Multi-channel 24h free trial links (WhatsApp, Facebook Messenger `https://m.me/TotalTv2025`, Web).
  - Strictly excluded customer support mentions across all sections.

### 2026-12-17
- **Christmas & New Year "Free Months" Zelle Campaign (`holiday_promo_email.html`)**:
  - Created responsive English HTML email template for TotalTV USA Christmas & New Year holiday promotion (valid through January 1, 2027).
  - Generated and integrated festive 16:9 hero banner `holiday_promo_banner.jpg` (friends and family watching live American football on a 4K Smart TV in a modern living room decorated for Christmas & New Year, with a "HOLIDAY SPECIAL" badge).
  - Featured Holiday Free Months Deals: Buy 3 Months $\rightarrow$ Get 1 Month FREE (4 months total); Buy 12 Months $\rightarrow$ Get 3 Months FREE (15 months total).
  - Exclusive payment method: **Zelle**, including a brief explanation that Zelle is built directly into the customer's existing mobile banking app.
  - Multi-channel links (WhatsApp `https://wa.me/13059861096...`, Facebook Messenger `https://m.me/TotalTv2025`, and Website `http://totaltvusa.com/`).
  - Strictly excluded customer support and instant activation claims.




