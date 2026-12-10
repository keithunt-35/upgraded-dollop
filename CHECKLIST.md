# ShambaOS Implementation Checklist

## Phase 1: Workspace Foundation (20 min)
- [ ] Create Notion workspace called "ShambaOS"
- [ ] Create 7 pages: Farm Command Centre, Plot Management, Crop Cycles, Farm Activities, Farm Expenses, Harvest & Sales, Farming Records & History
- [ ] Set up Plot Management database with all properties
- [ ] Create 3 views: All Plots, Active Plots, Available Plots

## Phase 2: Crop Cycles & Relations (25 min)
- [ ] Create Crop Cycles database with all properties
- [ ] Set up relation to Plot Management
- [ ] Create 7 status options for crops
- [ ] Create 4 rollup properties: Total Expenses, Total Revenue, Harvested Quantity, Sold Quantity
- [ ] Create 3 formula properties: Profit, Profit Margin (%), Remaining Unsold
- [ ] Create 6 views: All, Active, Ready for Harvest, Completed, Crop Gallery, Profit Leaders

## Phase 3: Farm Activities (15 min)
- [ ] Create Farm Activities database
- [ ] Set up 10 activity types
- [ ] Create 5 views: Today's, Upcoming, Overdue, Completed, Calendar

## Phase 4: Expenses & Harvest & Sales (20 min)
- [ ] Create Farm Expenses database with 8 categories
- [ ] Create Harvest & Sales database with Record Type select
- [ ] Create 3 formulas: Harvested Quantity, Sold Quantity, Revenue
- [ ] Set up relations to Crop Cycles
- [ ] Create 4 views for Harvest & Sales

## Phase 5: Dashboard (20 min)
- [ ] Create Farm Command Centre page
- [ ] Add welcome section with branding
- [ ] Add navigation links
- [ ] Add Farm Overview metrics (linked views)
- [ ] Add My Crops gallery
- [ ] Add Farm Action Centre (linked activity views)
- [ ] Add Financial Intelligence section (linked Profit Leaders)
- [ ] Add Harvest & Sales section
- [ ] Add Farming Calendar

## Phase 6: Templates & Sample Data (20 min)
- [ ] Create 5 templates for all databases
- [ ] Add John's farm demo data (3 plots, 3 crop cycles)
- [ ] Add sample expenses, harvest, and sales records
- [ ] Verify Maize crop shows expected calculations

## Phase 7: Testing (15 min)
- [ ] Test complete workflow: Plot → Crop Cycle → Activity → Expense → Harvest → Sale
- [ ] Verify all rollups update correctly
- [ ] Confirm formulas calculate accurately
- [ ] Validate dashboard displays proper metrics
- [ ] Check for broken relations or incorrect calculations

## Quick Reference
- **Total Time**: ~2 hours
- **Currency**: UGX (Ugandan Shilling)
- **Units**: Acres for land size, kilograms for produce
- **Key Metrics**: Total Expenses, Total Revenue, Profit, Profit Margin (%), Remaining Unsold

## Troubleshooting
- Relations require both databases to exist first
- Rollups need correct property names (case-sensitive)
- Formulas use exact property names from database
- Check property names match in all formulas
