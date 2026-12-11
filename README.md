# 🌾 DIAMOND - The Farmer's Operating System

**Track the seeds of Gold. Grow smarter, harvest wealth.**

[![Live Demo](https://img.shields.io/badge/Live-Notion-D24D24?logo=notion)](https://kindly-cheddar-d4d.notion.site/DIAMOND-Farm-Command-Centre-432f385d757c8100bef0e3978c3d6150)

DIAMOND is a comprehensive farm management and agricultural profitability tracking system designed specifically for smallholder farmers in Uganda. Built entirely in Notion, it transforms scattered agricultural records into an organized farm management intelligence system.

---

## 🚀 Live Demo

👉 **[Access the Live DIAMOND Dashboard](https://kindly-cheddar-d4d.notion.site/DIAMOND-Farm-Command-Centre-432f385d757c8100bef0e3978c3d6150)**

The live demo features:
- 📊 Farm Command Centre dashboard
- 🌱 Crop Cycles with profitability tracking
- 🛠️ Farm Activities management
- 💰 Farm Expenses tracking
- 🌾 Harvest & Sales recording
- 📈 Financial intelligence with profit margins

---

## 🎯 What is DIAMOND?

DIAMOND helps farmers answer critical business questions:

1. **What crops am I growing?** → Track all crops across multiple plots
2. **Where am I growing them?** → Manage multiple agricultural plots
3. **What activities should I perform?** → Organize and schedule farm tasks
4. **How much am I spending?** → Track all agricultural expenses
5. **How much produce am I harvesting?** → Record harvest quantities
6. **How much produce am I selling?** → Track sales and buyers
7. **Which crops are generating the highest profit?** → Real-time profitability analysis

---

## 🏆 Key Features

### 📊 **Farm Command Centre**
- Central dashboard with all key metrics
- Visual overview of active crops
- Farm action center with overdue and upcoming activities
- Financial intelligence showing top-performing crops
- Farming calendar for planning

### 🌱 **Crop Cycles Management**
- Track individual crop production cycles
- Link plots, activities, expenses, and harvest records
- Automatic profit calculations
- Profit margin tracking to identify best-performing crops
- Status tracking from planting to completion

### 🛠️ **Farm Activities**
- Organize agricultural tasks by crop cycle
- Track due dates and completion status
- Categories for all common farming activities
- Calendar view for planning

### 💰 **Financial Tracking**
- Track all agricultural expenses by category
- Record harvest and sales in one unified system
- Automatic calculation of:
  - Total Expenses per crop cycle
  - Total Revenue from sales
  - Profit (Revenue - Expenses)
  - Profit Margin (%)
  - Remaining unsold produce

### 📈 **Financial Intelligence**
- Real-time profitability tracking
- Sort crops by profit to identify top performers
- See profit margins to understand efficiency
- Track total farm-wide financial metrics

---

## 🏗️ Architecture

DIAMOND is built entirely in Notion using native features:

| Feature | Used For |
|---------|----------|
| Notion Pages | Main navigation and dashboard |
| Notion Databases | Core operational data |
| Database Relations | Link plots, crops, activities, expenses, harvest |
| Database Rollups | Aggregate financial metrics |
| Notion Formulas | Calculate profit, margins, quantities |
| Database Views | Custom perspectives for different needs |
| Database Templates | Reusable data entry forms |
| Notion Calendar | Farm activities scheduling |
| Notion Gallery | Visual crop overview |

---

## 📋 How to Use DIAMOND

### **For First-Time Users**

1. **Start with the Dashboard**
   - Open the [Live Demo](https://kindly-cheddar-d4d.notion.site/DIAMOND-Farm-Command-Centre-432f385d757c8100bef0e3978c3d6150)
   - Review the Farm Command Centre overview
   - Click through to each section to understand the structure

2. **Understand the Data Flow**
   ```
   Plot → Crop Cycle → Activities & Expenses → Harvest & Sales → Profitability
   ```

3. **Follow the Demo Data**
   - View John's Farm demonstration
   - Examine the maize crop cycle (Plot A)
   - See how expenses, harvest, and sales connect
   - Check the profit calculations

### **For Implementation**

See the detailed implementation guide: [NOTION_SETUP_GUIDE.md](NOTION_SETUP_GUIDE.md)

#### Quick Setup Steps:

1. **Create Workspace Structure** (5 min)
   - Create 7 pages in Notion
   - Set up main navigation

2. **Build Plot Management** (10 min)
   - Create Plot Management database
   - Add your plots
   - Set up views

3. **Set Up Crop Cycles** (15 min)
   - Create Crop Cycles database
   - Configure relations to other databases
   - Add formulas and rollups
   - Set up views

4. **Configure Activities & Expenses** (15 min)
   - Set up Farm Activities database
   - Set up Farm Expenses database
   - Create templates for data entry

5. **Set Up Harvest & Sales** (10 min)
   - Create unified Harvest & Sales database
   - Configure formulas for quantities and revenue

6. **Build Dashboard** (20 min)
   - Create Farm Command Centre
   - Add linked database views
   - Organize metrics and navigation

7. **Add Your Data** (Ongoing)
   - Add your plots
   - Start tracking crop cycles
   - Log activities, expenses, harvest, and sales

See the [CHECKLIST.md](CHECKLIST.md) for a detailed implementation checklist with time estimates.

---

## 🎓 Sample Data Included

The live demo includes **John's Farm** demonstration:

### Plots
- **Plot A** (2 acres) - Maize
- **Plot B** (1 acre) - Beans  
- **Plot C** (0.5 acres) - Tomatoes

### Maize Crop Cycle Results
- **Total Harvested**: 1,000 kg
- **Total Sold**: 800 kg (600 + 200 kg)
- **Sale Price**: UGX 1,500/kg
- **Total Revenue**: UGX 1,200,000
- **Total Expenses**: UGX 320,000
- **Profit**: UGX 880,000
- **Profit Margin**: 73.3%

---

## 📱 Mobile-Friendly

DIAMOND works perfectly on mobile devices:
- Simple, clean interface
- Easy-to-read data tables
- Quick data entry forms
- Visual dashboards optimized for small screens

---

## 🔧 Technical Details

### Currency
- **Default**: UGX (Ugandan Shilling)
- Can be changed to other currencies in settings

### Units
- **Land**: Acres
- **Produce**: Kilograms (kg)
- **Money**: UGX format

### Browser Support
- Works on all modern browsers
- Optimized for Chrome, Firefox, Safari, Edge
- Mobile browsers fully supported

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [NOTION_SETUP_GUIDE.md](NOTION_SETUP_GUIDE.md) | Complete step-by-step Notion setup instructions with all database schemas, properties, formulas, rollups, views, templates, and sample data |
| [CHECKLIST.md](CHECKLIST.md) | Implementation checklist with time estimates and troubleshooting tips |

---

## 🤝 Contributing

This is an open-source project to help smallholder farmers improve their business operations. Contributions are welcome!

### Areas for Improvement
- Additional crops and activity types
- More detailed financial reporting
- Export functionality for reports
- Additional language support
- Offline access improvements

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- Designed specifically for smallholder farmers in Uganda
- Built to work on limited bandwidth and lower-end devices
- Uses only free-tier Notion features for maximum accessibility

---

## 📞 Support

If you have questions or need help implementing DIAMOND:

1. Check the [NOTION_SETUP_GUIDE.md](NOTION_SETUP_GUIDE.md) for detailed setup instructions
2. Review the [CHECKLIST.md](CHECKLIST.md) for implementation help
3. Use the live demo as a reference for how the system should look and function

---

## 🎯 Next Steps

1. **[Try the Live Demo](https://kindly-cheddar-d4d.notion.site/DIAMOND-Farm-Command-Centre-432f385d757c8100bef0e3978c3d6150)**
2. **Read the Setup Guide** ([NOTION_SETUP_GUIDE.md](NOTION_SETUP_GUIDE.md))
3. **Create Your Own Farm Database**
4. **Start Tracking Your Farm Operations**

---

**DIAMOND: Track the seeds of Gold. Grow smarter, harvest wealth.** 🌾

---

*Built for smallholder farmers, by agricultural technology enthusiasts*
