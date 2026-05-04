# Wealth Passport — Privacy Policy

**Last updated:** May 4, 2026

Wealth Passport ("the App," "we," "us") is a private wealth management application operated by Macek Holdings LLC ("Macek Holdings," "the Company"). This Privacy Policy describes how we collect, use, store, and protect your information.

## 1. Information We Collect

### 1.1 Account Information
- Email address (for authentication via Supabase Auth)
- Display name
- Profile preferences (currency display, notification settings)

### 1.2 Financial Information
We connect to your financial accounts only with your explicit authorization through industry-standard APIs:
- **U.S. bank accounts and credit cards** via Plaid Inc.
- **European bank accounts** via EnableBanking (regulated under PSD2)
- **Multi-currency accounts** via Wise API
- **Cryptocurrency wallets** via WalletConnect and direct API integrations
- **Brokerage accounts** via screenshot upload (processed by Anthropic Claude API; image deleted after extraction)

The financial data we receive includes:
- Account names and last four digits of account numbers
- Account balances (current and historical)
- Transaction history (merchant, amount, date, category)
- Investment holdings (security name, quantity, market value)

We do **not** collect or store:
- Login credentials or passwords for any external account
- Full account or card numbers
- Social Security numbers
- Government-issued ID numbers

### 1.3 Device and Usage Information
- Device type, OS version, app version
- Crash logs and performance metrics (no personally identifiable data)
- Feature usage statistics (anonymized)

## 2. How We Use Your Information

We use the information we collect solely to:
- Provide net worth tracking, spending analysis, and financial insights
- Display your financial data within the App
- Generate locked monthly snapshots at your request
- Provide AI-powered financial guidance via the Concierge feature (when enabled)
- Improve App functionality and fix bugs

We do **not**:
- Sell your data to third parties
- Use your financial data for advertising
- Share your data with marketing partners
- Use your data to train external AI models

## 3. How We Share Your Information

We share data only with:
- **Plaid Inc.**, **EnableBanking**, **Wise**, **Anthropic** (Claude API): processors operating under data processing agreements, used solely to deliver core App functionality
- **Supabase Inc.**: our infrastructure provider, used for secure data storage
- **Apple Inc.** / **Google LLC**: app store and crash reporting providers
- **Law enforcement**: only when legally compelled by valid subpoena, court order, or equivalent legal process

## 4. Data Storage and Security

- All data is stored in Supabase (AWS-hosted, US region) with encryption at rest (AES-256) and in transit (TLS 1.2+)
- Row-level security (RLS) ensures users can only access their own data
- Authentication is handled via Supabase Auth with industry-standard hashing
- API keys for third-party services are stored as encrypted server-side secrets and never exposed to client code
- We do not log or persist credentials of any kind

## 5. Data Retention

- **Active account data**: retained while your account is active
- **Transaction history**: retained for up to 24 months for trend analysis
- **Locked snapshots**: retained indefinitely as part of your historical record
- **Account deletion**: when you delete your account, all personal and financial data is permanently deleted within 30 days

## 6. Your Rights

You have the right to:
- **Access**: request a copy of all data we hold about you
- **Correct**: update inaccurate information
- **Delete**: request permanent deletion of your account and all associated data
- **Disconnect**: unlink any financial account at any time
- **Export**: download your data in standard formats (CSV, JSON)
- **Restrict**: limit how we process your data

To exercise any right, email **privacy@wealthpassport.app**.

EU/UK users have additional rights under the GDPR and UK GDPR, including the right to lodge a complaint with your local data protection authority.

California residents have additional rights under the CCPA, including the right to know, delete, and opt out of "sale" of personal information (we do not sell personal information).

## 7. International Transfers

Your data may be transferred to and processed in the United States. By using the App, you consent to such transfers. We rely on standard contractual clauses (SCCs) for international data transfers from the EU/UK.

## 8. Children's Privacy

Wealth Passport is not intended for users under 18. We do not knowingly collect data from minors. If we discover we have collected data from a minor, we delete it promptly.

## 9. AI Concierge Feature

When enabled, the Concierge feature uses Anthropic's Claude API to provide personalized financial guidance. Conversations and a subset of your financial context (net worth summary, account categories, recent transactions, durable preferences) are sent to Anthropic for processing on a per-request basis.

Anthropic does **not** retain your data after processing requests, does not use it for model training, and operates under a Data Processing Agreement with Macek Holdings LLC.

You may disable Concierge at any time in App settings. Disabling Concierge stops new data from being sent to Anthropic and deletes existing Concierge conversation history within 30 days.

## 10. Cookies and Tracking

The App does not use cookies. We use Supabase Auth session tokens for authentication, stored securely on-device.

## 11. Third-Party Links

Our App may link to third-party websites (e.g., your bank's site, Anthropic's documentation). We are not responsible for the privacy practices of those sites.

## 12. Changes to This Policy

We will notify you of material changes via email and an in-App notification at least 30 days before they take effect. Continued use of the App after changes take effect constitutes acceptance.

## 13. Contact Us

**Macek Holdings LLC**
115 Meridan Street
Pittsburgh, PA 15211
United States

**Privacy questions:** privacy@wealthpassport.app
**General support:** support@wealthpassport.app
**Legal:** legal@wealthpassport.app

---

*This Privacy Policy was last updated on May 4, 2026.*
