# ShambaOS - Notion Setup Guide

A comprehensive farm management and agricultural profitability tracking system for smallholder farmers in Uganda.

## 📋 Quick Start

1. Create a new Notion workspace called **"ShambaOS"**
2. Follow the step-by-step instructions below to build each database
3. Set up relations between databases
4. Add formulas and rollups
5. Create the Farm Command Centre dashboard

## 🗂️ Workspace Structure

Create these pages under your ShambaOS workspace:

- `Farm Command Centre` - Main dashboard
- `Plot Management` - Track your agricultural plots
- `Crop Cycles` - Manage individual crop production cycles
- `Farm Activities` - Organize and monitor agricultural tasks
- `Farm Expenses` - Track agricultural production costs
- `Harvest & Sales` - Record crop production and sales
- `Farming Records & History` - Archive past seasons

---

## 📊 Database A: Plot Management

### Properties

| Property Name | Type | Settings |
|--------------|------|----------|
| Plot Name | Title (default) | - |
| Location | Text | - |
| Size (Acres) | Number | Format: Number |
| Soil Type | Select | Options: `Sandy`, `Clay`, `Loam`, `Red Soil`, `Black Cotton` |
| Current Status | Status | Options: `Active`, `Fallow`, `Prepare for Planting` |
| Crop Cycles | Relation | Select → "Crop Cycles" database |
| Notes | Text | - |

### Views

- **All Plots** (default view)
- **Active Plots** → Filter: `Current Status` is `Active`
- **Available Plots** → Filter: `Current Status` is `Fallow` or `Prepare for Planting`

---

## 🌱 Database B: Crop Cycles

### Properties

| Property Name | Type | Settings |
|--------------|------|----------|
| Crop Cycle | Title | - |
| Crop Type | Select | Options: `Maize`, `Beans`, `Tomatoes`, `Potatoes`, `Cassava`, `Coffee`, `Bananas` |
| Plot | Relation | Select → "Plot Management" database |
| Season | Select | Options: `Dry Season A`, `Dry Season B`, `Long Rainy`, `Short Rainy` |
| Planting Date | Date | - |
| Expected Harvest Date | Date | - |
| Actual Harvest Date | Date | - |
| Status | Status | Options: `Planned`, `Land Preparation`, `Planted`, `Growing`, `Ready for Harvest`, `Harvested`, `Completed` |
| Target Yield (kg) | Number | - |
| Activities | Relation | Select → "Farm Activities" database |
| Expenses | Relation | Select → "Farm Expenses" database |
| Produce Records | Relation | Select → "Harvest & Sales" database |

### Rollup Properties

| Property Name | Relation | Property | Calculate |
|--------------|----------|----------|-----------|
| Total Expenses | Expenses | Amount (UGX) | Sum |
| Total Revenue | Produce Records | Revenue (UGX) | Sum |
| Harvested Quantity | Produce Records | Harvested Quantity | Sum |
| Sold Quantity | Produce Records | Sold Quantity | Sum |

### Formula Properties

**Profit:**
```
prop("Total Revenue") - prop("Total Expenses")
```

**Profit Margin (%):**
```
if(prop("Total Revenue") > 0, (prop("Profit") / prop("Total Revenue")) * 100, 0)
```

**Remaining Unsold:**
```
prop("Harvested Quantity") - prop("Sold Quantity")
```

### Views

- **All Crop Cycles** (default)
- **Active Crops** → Filter: `Status` is in `Land Preparation`, `Planted`, `Growing`, `Ready for Harvest`
- **Crops Ready for Harvest** → Filter: `Status` is `Ready for Harvest`
- **Completed Crop Cycles** → Filter: `Status` is `Completed`
- **Crop Gallery** (Gallery view: Show `Title`, `Crop Type`, `Plot`, `Planting Date`, `Status`, `Profit`)
- **Profit Leaders** (Table view: Sort by `Profit` descending)

---

## 🛠️ Database C: Farm Activities

### Properties

| Property Name | Type | Settings |
|--------------|------|----------|
| Activity | Title | - |
| Crop Cycle | Relation | → "Crop Cycles" |
| Activity Type | Select | Options: `Land Preparation`, `Planting`, `Irrigation`, `Fertilizer Application`, `Weeding`, `Pest Inspection`, `Disease Inspection`, `Pruning`, `Harvesting`, `Other` |
| Due Date | Date | - |
| Status | Status | Options: `Pending`, `In Progress`, `Completed`, `Overdue` |
| Completed Date | Date | - |
| Notes | Text | - |

### Views

- **Today's Activities** → Filter: `Due Date` is `Today` AND `Status` is `Pending` or `In Progress`
- **Upcoming Activities** → Filter: `Due Date` is `After Today` AND `Status` is not `Completed`
- **Overdue Activities** → Filter: `Due Date` is `Before Today` AND `Status` is not `Completed`
- **Completed Activities** → Filter: `Status` is `Completed`
- **Activity Calendar** (Calendar view: `Due Date`)

---

## 💰 Database D: Farm Expenses

### Properties

| Property Name | Type | Settings |
|--------------|------|----------|
| Expense | Title | - |
| Crop Cycle | Relation | → "Crop Cycles" |
| Category | Select | Options: `Seeds`, `Fertilizer`, `Pesticides`, `Labour`, `Transport`, `Equipment`, `Irrigation`, `Other` |
| Amount (UGX) | Number | - |
| Date | Date | - |
| Description | Text | - |

### Views

- **All Expenses**
- **Expenses This Month** → Filter: `Date` is `This Month`
- **Expenses by Category** → Group by `Category`
- **Expenses by Crop Cycle** → Filter by Crop Cycle

---

## 🌾 Database E: Harvest & Sales

### Properties

| Property Name | Type | Settings |
|--------------|------|----------|
| Record | Title | - |
| Crop Cycle | Relation | → "Crop Cycles" |
| Record Type | Select | Options: `Harvest`, `Sale` |
| Quantity (kg) | Number | - |
| Unit Price (UGX/kg) | Number | - |
| Buyer | Text | - |
| Date | Date | - |

### Formula Properties

**Harvested Quantity:**
```
if(prop("Record Type") == "Harvest", prop("Quantity (kg)"), 0)
```

**Sold Quantity:**
```
if(prop("Record Type") == "Sale", prop("Quantity (kg)"), 0)
```

**Revenue:**
```
if(prop("Record Type") == "Sale", prop("Quantity (kg)") * prop("Unit Price (UGX/kg)"), 0)
```

### Views

- **All Records**
- **Harvest Records** → Filter: `Record Type` is `Harvest`
- **Sales Records** → Filter: `Record Type` is `Sale`
- **Recent Transactions** → Sort by `Date` descending

---

## 🎯 Farm Command Centre Dashboard

### Layout Structure

1. **Welcome Section**
   ```
   # 🌾 SHAMBAOS
   > Grow Smarter. Track Everything. Farm Profitably.
   ```

2. **Quick Navigation**
   - Link to: Plot Management, Crop Cycles, Farm Activities, Farm Expenses, Harvest & Sales

3. **Farm Overview**
   - Active Crop Cycles count
   - Total Plots count
   - Total Recorded Expenses (from Crop Cycles rollup)
   - Total Harvested Quantity (from Crop Cycles rollup)
   - Total Sales Revenue (from Crop Cycles rollup)
   - Total Recorded Profit (from Crop Cycles rollup)

4. **My Crops**
   - Linked Gallery View of Crop Cycles
   - Display: Crop Type, Plot, Planting Date, Expected Harvest, Status, Profit

5. **Farm Action Centre**
   - Today's Activities view
   - Overdue Activities view
   - Upcoming Activities view

6. **Financial Intelligence**
   - Linked "Profit Leaders" view
   - Display: Crop Cycle, Total Expenses, Total Revenue, Profit, Profit Margin

7. **Harvest & Sales**
   - Linked "Recent Transactions" view

8. **Farming Calendar**
   - Linked "Activity Calendar" view

---

## 📋 Database Templates

### New Crop Cycle Template
- Prefill: `Planting Date` = Today, `Season` = `Dry Season A`, `Status` = `Planned`
- Add a callout: "Don't forget to add related Expenses and Activities!"

### New Farm Activity Template
- Prefill: `Due Date` = Today, `Status` = `Pending`

### Record Farm Expense Template
- Prefill: `Date` = Today, `Category` = `Seeds`

### Record Harvest Template
- Prefill: `Record Type` = `Harvest`, `Date` = Today

### Record Produce Sale Template
- Prefill: `Record Type` = `Sale`, `Date` = Today

---

## 🧪 Demo Data: John's Farm

### Plots
| Plot Name | Location | Size (Acres) | Soil Type | Status |
|-----------|----------|--------------|-----------|--------|
| Plot A | Kawempe | 2.0 | Loam | Active |
| Plot B | Nansana | 1.0 | Red Soil | Active |
| Plot C | Makerere | 0.5 | Clay | Active |

### Crop Cycles
| Crop Cycle | Crop Type | Plot | Season | Planting Date | Expected Harvest | Status |
|------------|-----------|------|--------|---------------|------------------|--------|
| Maize – Plot A | Maize | Plot A | Dry Season A | Jan 10, 2025 | May 10, 2025 | Completed |
| Beans – Plot B | Beans | Plot B | Dry Season A | Jan 20, 2025 | May 20, 2025 | Completed |
| Tomatoes – Plot C | Tomatoes | Plot C | Short Rainy | Mar 1, 2025 | Aug 1, 2025 | Growing |

### Sample Maize Expenses (UGX)
| Expense | Crop Cycle | Category | Amount | Date |
|---------|------------|----------|--------|------|
| Maize Seeds – 5kg | Maize – Plot A | Seeds | 75,000 | Jan 10, 2025 |
| Urea Fertilizer | Maize – Plot A | Fertilizer | 150,000 | Jan 25, 2025 |
| Labour (Weeding) | Maize – Plot A | Labour | 50,000 | Feb 10, 2025 |
| Pesticide Spray | Maize – Plot A | Pesticides | 45,000 | Mar 1, 2025 |

### Sample Maize Harvest & Sales (UGX)
| Record | Crop Cycle | Record Type | Quantity (kg) | Unit Price | Buyer | Date |
|--------|------------|-------------|---------------|------------|-------|------|
| Maize Harvest 1 | Maize – Plot A | Harvest | 1,000 | — | — | May 10, 2025 |
| Maize Sale 1 | Maize – Plot A | Sale | 600 | 1,500 | local market | May 12, 2025 |
| Maize Sale 2 | Maize – Plot A | Sale | 200 | 1,500 | middleman | May 15, 2025 |

**Expected Maize Results:**
- Total Revenue: (600 + 200) × 1,500 = **1,200,000 UGX**
- Total Expenses: 75,000 + 150,000 + 50,000 + 45,000 = **320,000 UGX**
- Profit: **880,000 UGX**
- Profit Margin: **73.3%**
- Unsold: 1,000 − 800 = **200 kg**

---

## 🔧 Testing Checklist

- [ ] Plot registered → Crop Cycle created with relation
- [ ] Farm Activity added → Appears in Activity views
- [ ] Expense recorded → Crop Cycle Total Expenses updates
- [ ] Harvest recorded → Crop Cycle Harvested Quantity updates
- [ ] Sale recorded → Revenue, Profit, Profit Margin updates
- [ ] No double-counting (e.g., harvest recorded twice)
- [ ] Remaining Unsold formula works correctly
- [ ] Profit Leaders sorting works
- [ ] Dashboard displays correct counts
- [ ] No broken relations or incorrect calculations

---

## 📚 Tips for Farmers

1. **Start Simple**: Begin with Plot Management, then add Crop Cycles
2. **Use Templates**: Save time with pre-filled templates
3. **Check Dashboard**: Review Farm Command Centre daily
4. **Update Regularly**: Add expenses, activities, harvest, and sales as they happen
5. **Review Profits**: Check Profit Leaders view monthly to identify top crops

---

## 🆘 Troubleshooting

### Relations not working?
- Ensure both databases exist first
- When creating relation property, select the correct database
- Check that you're linking to the correct record

### Rollups not showing data?
- Verify the relation is set up correctly
- Check that the property name in the rollup matches the source database
- Ensure related records have values in the target property

### Formulas showing 0?
- Verify property names in formulas match exactly (case-sensitive)
- Check that required fields have values
- Ensure Record Type matches exactly ("Harvest" or "Sale")

---

**ShambaOS: Grow Smarter. Track Everything. Farm Profitably.**
