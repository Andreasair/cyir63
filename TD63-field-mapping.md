# CY63 v1.0 — TD63 / TD63A field mapping and evidence

**Reviewed 29 December 2026.** The Department's listing identifies 2025, 2024, 2023, 2022 and 2021 editions; 2025 was the latest listed edition at review. The one-page official 2025 PDF was opened and visually inspected in full. The site explicitly allows an employer-created certificate containing all the template particulars. No 2026 template was verified: CY63 locks final output for every year except 2025; other years are reconciliation-only until a separately reviewed template is implemented.

- Official index: https://www.gov.cy/mof-tax/documents/pistopoiitiko-apodochon-t-f-63/
- 2025 PDF: https://www.gov.cy/media/sites/167/2026/05/2025-%CE%A4%CE%A6-TD-63.pdf
- English index: https://www.gov.cy/mof-tax/en/documents/certificate-of-earnings-t-d-63/
- Manager API guide: https://www.manager.io/guides/access-tokens/
- Existing CYPay v2.1: Andreasair/cypay, main/index.html, blob SHA 606d1ea2d403a2a85771035510175cea9d52af97. Reviewed its CYManager object, history reader, bridge, pagination, item names and employee custom-field handling. User's saved developer prompt (Pasted text(7).txt) documents the extension bridge and pagination; legacy statement extension (Pasted text(6).txt, September 9) reads /api4/business-details with name/address. No live payroll or live API response was retrieved: the native shapes below are from the existing code, NOT newly observed live schemas. Pilot acceptance is required.

## Header and particulars

| Official field (2025) | CY63 source / control |
|---|---|
| Tax year; income tax; TD63/TD63A; attach to the year's TD1 | Selected verified template year; fixed header/footer. |
| Employee serial number as in TD7 / TD7A | Exact named custom field if unique, otherwise manual. Do not equate employee UUID/code automatically to TD7 serial. |
| Full name | Employee item.name; confirm. |
| Residential address | Employee address / uniquely named custom field if exposed; otherwise manual. |
| Social Insurance No. | CYPay verified custom field or uniquely named definition; otherwise manual. |
| Tax Identification Number (TIN) | Exact named definition if available; otherwise manual; never substitute SI number. |
| Employment ceased on | Enter date or explicitly mark not applicable. |
| Commenced on (new employees only) | Employment start date / CYPay verified custom key or manual. Print the start date only when relevant to the selected year; confirm dates/N/A. |
| Officer (YES/NO) | Explicit choice; do not infer from pay or job title. |
| Employer name, address | Business-details name/address; fallback active business label, manually confirm. |
| Employer TIN (must be registered) | Exact tax ID custom field if available, otherwise manual; registration confirmation. |
| Employer declaration | Attestation that details are accurate and agree with accounting records; signature space, signatory name, date, designation (e.g. Employer, Accountant, Director, Secretary). |

## Section A — Income (EUR)

| Internal field | Official field | Mapping and control |
|---|---|---|
| aEmoluments | Αποδοχές / Emoluments, insurable at SIF | Salaries, 13th/14th, overtime and similar amounts **only when confirmed insurable**. |
| aAllowances | Χορηγήματα, προμήθειες, οφέλη και παροχές σε είδος / Allowances, benefits, commissions and benefits in kind | Insurable allowances, commissions, benefits; verify actual classification; benefits not same as net cash. |
| aPension | Σύνταξη / Pension, without SIF contributions | Pension amounts in this section only; widow's pension below is separate. |
| aRemuneration | Αντιμισθία και άλλα ωφελήματα / Remuneration and other benefits, without SIF contributions | Non-insurable remuneration / director fees and benefits where appropriate; do not assume director wages are non-insurable. |
| aNonTaxBenefit | Αφορολόγητες παροχές σε είδος / Non-taxable benefits in kind | Confirm classification; not all reimbursements are benefits. |
| aOther | Blank description and amount under without SIF contributions | Accountant supplies precise label if used. |
| aNoGHS | Εισόδημα χωρίς ΓεΣΥ / Income without GHS | Actual amounts not subject to GHS; classification must be exclusive (not duplicative). |
| totalA | Ολικό αποδοχών / Total of emoluments | Sum the seven mutually exclusive A rows; exclude separately taxable income from section below. Review total against annual native gross, explaining legitimate excluded items and noncash adjustments. |

The template calls for retrospective income on a separate certificate for the year to which it refers. CY63 defaults the reporting year to payslip date; accountant may assign a different reporting year for any line with a recorded reason. Such allocations produce the separate retrospective certificate and leave the original payment date visible. Ensure related deductions follow the applicable allocation; no inferred split.

## Section B — Deductions/contributions as per TD7A

| Internal field | Official field | Source/control |
|---|---|---|
| bSI | Ταμείο Κοινωνικών Ασφαλίσεων / Social Insurance Fund | Employee deduction only. |
| bFund | Εγκεκριμένα Ταμεία Συντάξεων και Προνοίας / Approved provident and pension fund | Employee qualifying deduction only, approved fund confirmation; actual amounts. |
| fundTin | ΑΦΜ Ταμείου / Fund TIC | Conditional; enter manually when bFund is present. If multiple funds, verify whether additional schedule is necessary; v1.0 supports one certificate label/TIC, not automatic consolidation of multiple TICs. |
| bUnion | Συντεχνία / Trade union | Actual qualifying deduction. |
| bMedical | Ταμείο Υγείας / Medical fund | Actual qualifying deduction. |
| bGHSIns | ΓεΣΥ σε ασφαλιστέες αποδοχές / GHS on insurable earnings | Actual employee GHS apportioned to insurable earnings; generic GHS item requires accountant mapping/split. |
| bGHSNon | ΓεΣΥ σε μη ασφαλιστέες αποδοχές / GHS on non-insurable earnings | Actual employee GHS on non-insurable earnings. |
| bOther | Blank description and amount | Qualifying other reportable deduction, with label. |
| bPAYEPension | PAYE (a) from pension | Actual withholding from pension. |
| bPAYEOther | PAYE (b) from other amounts | Actual other PAYE withheld. |
| GHS rate note | Template prints 2.65% | Informational only: never multiply historical earnings by this rate. |

Employer contribution list is **never** routed into Section B as an employee deduction. If an employer contribution is a reportable benefit, accountant must establish the correct treatment and document a separate noncash adjustment to the appropriate income field, without doubling amounts already recorded.

## Separately taxed income (excluded from sections A/B)

| Internal field | Official row and columns | Control |
|---|---|---|
| wIncome, wDed, wTax | Σύνταξη χηρείας / Widow's pension — gross income, deductions, tax | Separate recorded earnings/deductions/tax, not repeated in A/B. |
| aif1Income, aif1Tax, aif1SI | Income OEE/AIF carried interest and UCITS performance fee — first row: income, tax and SIF tick | Confirm first row's classification, tick yes/no when used; deduction cell is not applicable. |
| aif2Income, aif2Tax, aif2SI | Same combined heading — second row: income, tax and SIF tick | Same control; both rows available. |
| exemptEarn, otherDed, employer | Reconciliation-only (not an invented TD63 row) | Explicit reviewed exclusion for non-reportable cash/reimbursements, non-reportable salary advances/other deductions, and employer contributions. |

## API mapping

| API GET path, from CYPay / prior extension | Native shape used | Processing |
|---|---|---|
| page-request (bridge) | body.query.business | Active scoped business; checked before and after reads. |
| /api4/business-details | name, address (legacy code) | Fallback manual tax ID/address if not exposed. |
| /api4/base-currency | item/value/body.code | EUR only; unknown currency blocks final until verified. |
| /api4/employee-batch | items[].key, items[].item; name, inactive, currency, customFields2, customFields | Retain inactive/former employees; missing employees flagged; no guessed UUIDs. |
| /api4/payslip-batch | items[].key, item.employee, date, reference, description, earnings[], deductions[], contributions[] (case variants as in CYPay) | Read every page; UUID deduplication and structural validation. |
| /api4/payslip-earnings-item-batch | items[].key, item.name | Map by item key; earnings = recorded units × unitPrice, rounding each line to cents. CYPay accepts implicit units 1; CY63 flags implicit units as requiring verification. |
| /api4/payslip-deduction-item-batch | items[].key, item.name | deductionAmount, signed. |
| /api4/payslip-contribution-item-batch | items[].key, item.name | contributionAmount, signed; employer only. |
| /api4/text-custom-field-batch, /api4/date-custom-field-batch | key, name, nested customFields2.strings/dates; CYPay verified SI/start-date keys | Exact names or verified known GUIDs; conflicting values not autoaccepted. |

Mapping suggestions are **not verified tax classifications**. They require accountant confirmation by selecting/accepting a mapping; actual item UUID and category, not name alone, persist with the current company. Missing item definitions or missing/non-numeric amounts block final. A signed reversal retains its negative value. Same-month multiple valid slips are allowed; same UUID/same day+reference/identical amounts are flagged. Exclude only a verified duplicate after documented reason; do not exclude ordinary reversals. Manual corrections have field, signed amount and explanation; adjustments are displayed separately from source figures. Native cash net = earnings minus deductions; separate employer amount and total cost. No tax rate calculation. Accountant confirms no missing periods, classification, source completeness and comparison with independent payroll totals before issuing. Amounts retain cents; no unspecified statutory rounding is applied.

**Remaining acceptance:** compare against actual API payloads and native payroll totals on a disposable/test business; verify TD7A serial numbers, tax IDs, date/amount signs, pagination, and form acceptance before production use. The official template does not specify a separate employee national identity-card field; CY63 does not invent one.
