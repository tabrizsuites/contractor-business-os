# Contractor Business OS

**Contractor Business OS** is an open-source Persian Excel toolkit for small contractors and project teams. It connects a price list to multi-item estimates, actual costs, change orders, a project dashboard, and a client-ready price proposal.

## فارسی

**Contractor Business OS** یک ابزار متن‌باز فارسی برای مدیریت برآورد و هزینه‌های پروژه‌های پیمانکاری در Microsoft Excel است.

این پروژه برای پیمانکاران کوچک، مجریان پروژه‌های ساختمانی و تیم‌هایی طراحی شده است که می‌خواهند اقلام پروژه را برآورد کنند، هزینه‌های واقعی را ثبت کنند، تغییرات پروژه را پیگیری کنند و یک پیشنهاد قیمت منظم بسازند.

## What is included

- Price list with item code, category, unit cost, and suggested selling price
- Multi-item project estimate
- Cost, margin, markup, overhead, and risk calculations
- Actual-cost tracking
- Change-order tracking
- Project dashboard
- Price proposal / quote sheet
- Persian user guide, FAQ, and pre-release checklist
- Sample workbook and blank template

## Workbook flow

```text
Price List
    ↓
Estimate
    ├── Actual Costs
    ├── Change Orders
    ↓
Dashboard ──→ Price Proposal
```

## Files

| Path | Description |
| --- | --- |
| `workbooks/Contractor_Business_OS_FA_v1_2_2_FINAL_FIXED.xlsx` | Main sample workbook with formulas and example data |
| `workbooks/Contractor_Business_OS_FA_v1_2_2_TEMPLATE.xlsx` | Blank starting template |
| `docs/user-guide-fa.pdf` | Persian user guide |
| `docs/faq-and-support-fa.docx` | Persian FAQ and support notes |
| `docs/release-checklist-fa.docx` | Pre-release and functional test checklist |
| `docs/sales-page-fa.docx` | Product description and sales-page draft |
| `assets/` | Product screenshots and brand assets |
| `archive/` | Previous local variants retained for reference and excluded from the main release |

## Requirements

- Microsoft Excel 365 or Excel 2021 or newer is recommended.
- Prices in the sample workbook are illustrative and must be replaced with current project prices.
- The current workbook supports 100 price-list items, 15 estimate rows, and 100 actual-cost rows.
- This is an Excel workbook, not an online application or mobile app.
- It is not a replacement for quantity surveying, accounting, contract review, or tax advice.

## Quick start

1. Open the blank template from `workbooks/`.
2. Read `docs/user-guide-fa.pdf`.
3. Go to `تنظیمات` and enter business details and calculation settings.
4. Replace the sample values in `قیمت‌نامه` with your own items and prices.
5. Select items and enter quantities in `برآورد`.
6. Record real expenses in `هزینه‌ها` and approved changes in `تغییرات`.
7. Review `داشبورد` and use `پیشنهاد قیمت` for the client-facing summary.

## Open-source status

This repository is published as a full open-source version. See [LICENSE](LICENSE) for reuse terms and [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## Roadmap

- [ ] Add an English workbook variant
- [ ] Expand rows without manual formula maintenance
- [ ] Improve category chart auto-expansion
- [ ] Add a structured change-log sheet inside the workbook
- [ ] Add automated workbook regression checks
- [ ] Explore a web version while keeping the workbook as an export format

## Feedback

Please open a GitHub Issue with the Excel version, workbook sheet, reproduction steps, and a redacted screenshot when reporting a problem. Do not upload personal customer data, private contracts, passwords, tokens, or confidential prices.

