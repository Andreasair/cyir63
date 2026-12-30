# CY63 v1.1 — Employee Summary pilot

## Installation / live test
1. Keep CY63 v1.0 unchanged. Host this **index.html** as a separate LedgerX / Manager.io extension using the same hosting and extension configuration as CYPay. Do not upload it to Manager's live server or change settings without approval. Use a private, trusted origin accessible to the Manager browser. The file is self-contained; no CDN, analytics, credentials, or external data transfer.
2. In Manager, open Reports → Employee Summary → New Report. For each employee choose the entire tax year (1 January through 31 December), including former/inactive employees where applicable. Save it. If two saved summaries match the same employee and year, resolve the duplicate report definitions in Manager before loading. Do not double count them.
3. Open CY63 **inside** the Manager business; choose tax year and Load Data. Check company and employee identity. The extension reads saved report definitions and calls the report view by actual key; only GET. A standalone browser can run the anonymised example, not access Manager.
4. Review the report mapping and annual reconciliation. Complete custom fields or edit the fields in CY63. Changes in CY63 stay in memory, except item-name mappings saved locally per company. No edits to Manager, no manual payroll amount override. Use the existing CY63 v1.0 transaction reconciliation for duplicate payslips, corrections, periods and monthly drill-down.
5. Preview or download one draft PDF or all loaded employees in one A4 PDF. Print using a PDF viewer. The original form is the supplied 2025 template, cleaned of prior values. The actual downloadable PDF uses a 300 dpi raster of the cleaned template with overlaid text (not an interactive PDF form); it can be amended within CY63 before export. The separate sample and blank PDF retain vector form artwork. The 2025 form alone is available for reviewed output; all other years are explicitly watermarked DRAFT. Verify the form for each new tax year before issuing.
6. Pilot limitation: live Manager response not captured in this workspace. The official JSON schemas were inspected, and the parser is verified using a schema-shaped local fixture, not a live API response. If the deployed bridge or report rows differ, send a redacted response or screenshot of the error; don't bypass checks. A successful live test and accountant sign-off are necessary before production issuance.

## Custom fields to create in Manager (recommended names)
Employee: TIN (text), Social Insurance Number (text), TD7A Serial Number (text), Residential Address (text), Employment Start Date (date), Employment End Date (date), Officer (YES / NO) (text), Fund TIC (text; where relevant).
Business details: Company TIN (text), Company Address (text), Certificate Signatory (text), Signatory Capacity (text).
Use native address whenever already available. TIN/SI/serial are text, not numeric, to preserve leading zeroes. Creation is manual in Manager settings, scoped to applicable record types. Field discovery matches actual custom-field definition names to their returned IDs; ambiguous values remain blank. Enter date/signature details in CY63; actual signature is left blank for the employer. Employee hire/termination dates are only applicable where the form specifies them. Manual review required.

## Verified official schema endpoints
- GET /api4/employee-summary-batch (Skip, PageSize): saved report definitions, employee ID, fromDate/toDate.
- GET /api4/employee-summary-view (Key, Language): calculated report, rows/cells/values. Key comes from actual saved definitions, not an invented UUID. Exact period and employee match.
- GET /api4/employee-batch
- GET /api4/business-details
- GET /api4/text-custom-field-batch and /api4/date-custom-field-batch for actual custom-field IDs.
References: https://www.manager.io/openapi/get-employee-summary-batch.json ; https://www.manager.io/openapi/get-employee-summary-view.json ; https://www.manager.io/guides/access-tokens/

## Mapping for supplied example (suggestions, confirm classifications)
| Report row | Certificate position | EUR |
| --- | --- | ---: |
| Gross Salary | A · Insurable emoluments (suggested classification; verify actual tax/SI status) | 9,055.00 |
| Social Insurance - Deductions 8.80% | B · Social Insurance fund | 356.84 |
| GeSY - Deductions 2.65% | B · GHS on insurable earnings (suggested; verify split) | 107.46 |
| PAYE Liability | B · PAYE other amounts | 76.08 |
| Total deductions | Reconciliation only | 540.38 |
| Net pay | Reconciliation only | 8,514.62 |
| Employer contributions total | Excluded from employee deduction fields | 624.48 |

All values come from Manager report totals, no reapplication of historical rates. Missing numeric amounts or summary totals flag reconciliation errors. Not every payroll item is reportable; review all mappings. Name-based matches are suggestions and not proof of statutory classification. The sample report shows salary, deductions and net pay, but does not independently establish insurable/ non-insurable earnings or retroactive remuneration. AIF/UCITS final issue is blocked in this pilot, because row-level insurance ticks are not yet implemented. For more detailed official field mapping see v1.0 TD63-field-mapping.md.

## Tests
Run `node tests.cjs` (Node 18+). Fixture is synthetic and uses the supplied report's amounts without personal identifiers; test output is written to the system temporary directory if available. Checks: report parsing, exact totals, reconciliation differences, missing numeric values, date filtering, custom-field discovery/conflict, tax-year lock and A4 multi-page PDF encoding. The provided sample PDF has been visually checked; its tax year is not certified.
