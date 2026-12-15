# Money Ledger web edition
Upload the contents of this folder (not the ZIP) to your private GitHub repository. Import the repository into Vercel, choose Other framework, leave build command blank and use repository root as output. Deploy. Open the HTTPS URL in Safari and Add to Home Screen. Open online once before testing offline. Data is local IndexedDB; export JSON backups regularly. No server, API keys or financial records belong in GitHub. The deployed frontend is publicly accessible unless separately protected. CSV opens in Excel; PDF uses browser print. Native Face ID, voice, AI, loans and investments are not implemented. Browser/device testing pending.

## V4 preview
Upload all runtime files to the existing repository root. Back up V3 first. Same IndexedDB database and key; new fields are optional. Test on a separate browser profile before using real data. Run `node test-accounting.cjs` for eight engine assertions. This is a preview, not a production security release. Passkey/Face ID is not implemented; PIN is a local screen gate only. Encrypted exports use AES-GCM, not encrypted live storage or cloud sync. Reconciliation compares closing balances only. Recurring entries require manual posting. Net worth history is manually captured; exchange rates are manual. Swipe highlights existing actions rather than native sliding buttons. Refunds are standalone entries, not matched to originals. Splits create two separate entries. Privacy masks formatted amounts, not every input or export. Goal allocations are INR only. Existing reports are not fully audited for multi-currency/refund category breakdowns. Browser and iPhone integration tests are pending. Do not use as sole record of financial data.

V4.1: INR only; foreign-currency records are rejected on load/restore to avoid silent conversion. Existing manual net-worth items remain in backups but are excluded from calculations. Goal balances use linked account allocations less tagged expenses plus refunds; old manually entered goal amounts without linked accounts are not counted as savings. Deleting/editing transactions recalculates goal balances. Browser and iPhone testing still required.

## V4.2 accounting update
Back up V4.1 before deployment. Goal opening balances are for separately held funds or outstanding liabilities, not funds already included in an account. For funds already included in an account, create a goal with zero opening and use Goal transaction → Allocate. This reduces the account ledger balance and increases the goal balance. If funds remain physically in the same bank, the ledger account now represents available funds rather than the bank statement balance; include separately tracked goal funds when reconciling. Asset withdrawals and liability borrowings increase the account; allocations and principal repayments decrease it. These movements are excluded from income/expense totals. Actual consumption must be recorded as an expense after withdrawing goal funds. Existing linked earmarks are migrated at upgrade date into separate goal movements, preserving net worth; old expense tags remain historical. Legacy unlinked allocations are not assumed to be separate assets: review and enter separately held opening balances manually. Historical snapshots are not rewritten. Category and goal selectors are mutually exclusive for new entries. INR only. Run `node test-accounting.cjs` (18 assertions). Full browser/iPhone testing is pending. Existing PIN/passkey limitations remain.

## V4.3 simplified edition
Trips are accessible in Settings. Choose an optional trip directly in the transaction form; expense/refund entries only contribute to trip reports. Open a trip for budget, category/account breakdown, date filters and CSV. Advanced V4 tool screens and add-entry extras are no longer exposed; historical records remain stored. Security and privacy controls remain. Back up before updating. Browser/iPhone interaction testing is pending.

## V4.4 PIN update
New PINs must be four digits. Unlock automatically verifies on the final digit; no unlock button. Existing six-digit PINs remain valid until changed in Security after unlocking. PIN is a local screen lock only.

## V4.5
Security allows changing an existing PIN to four digits or disabling it, after verifying the current PIN. Unlock is automatic on the final digit. Versioned runtime URLs and a new service worker cache help replace stale builds. Existing six-digit PINs must be entered once before changing them. No financial data is deleted.

V5.0: refreshed local vector icons, navigation, cards, forms and app icon. Existing accounting and storage unchanged.

V5.1: fresh IndexedDB connection for each read/write; retry only if transaction could not start. Existing database unchanged.


## Version 5.2 changes
- Category manager now supports deleting built-in and custom categories (except the protected default `Other`). Existing transactions, deleted-entry history, and matching budgets are reassigned to `Other` so historical totals remain unchanged.
- Transaction lists and trip history show the newest date first; entries on the same date show the most recently added first.
- New income and expense entries default to the `Other` category.
