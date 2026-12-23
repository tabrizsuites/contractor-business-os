# Workbook architecture

## Sheets

| Sheet | Role |
| --- | --- |
| `شروع` | Entry point and navigation guidance |
| `تنظیمات` | Business information and calculation settings |
| `قیمت‌نامه` | Source items, categories, units, costs, and suggested prices |
| `برآورد` | Multi-item quantity and cost/sales calculation |
| `هزینه‌ها` | Actual project costs |
| `تغییرات` | Project changes and approval tracking |
| `داشبورد` | Summary indicators and category-level estimate view |
| `پیشنهاد قیمت` | Client-facing quote based on selected estimate rows |

## Data flow

The price list is the main input source for item lookups in the estimate. The estimate calculates direct cost, selling price, and gross profit. Actual costs and approved changes are recorded separately and feed the dashboard. The price-proposal sheet retrieves the selected estimate rows for presentation.

## Important constraints

The current release uses fixed supported ranges. Increasing the number of rows may require extending formulas, validation ranges, charts, and print areas together. Test such changes on a copy and update the release checklist.

