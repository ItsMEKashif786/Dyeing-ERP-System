# 🏭 Dyeing ERP System - Professional Billing & Stock Management

A complete, professional-grade **single-file HTML application** for dyeing companies to manage billing, stock, chalans, and reports. No backend required - everything works offline with local storage.

## ✨ Features

### 🏢 Multi-Company Management
- Add and manage unlimited companies
- Switch between companies instantly
- Each company has independent data
- Company-specific settings (GST, tax rates, starting numbers)

### 📋 Chalan Management
- Auto-incrementing or manual chalan numbers
- Configurable starting number in settings
- Track shade name and quantity
- Professional print-ready chalan format
- Link chalans to bills

### 💰 Billing System
- Create bills from pending chalans
- Manual rate and amount input per item
- Automatic GST calculation (CGST + SGST)
- Real-time bill summary
- Professional invoice printing
- Automatic chalan status update to "Billed"

### 📦 Stock Management
- Track stock by shade name and quantity
- Set low-stock alert levels per item
- Visual low-stock warnings
- Stock summary reports
- Multiple unit types (KG, Meter, Piece)

### 👥 Party Management
- Add and manage customers/parties
- GST and Non-GST party types
- Contact information tracking
- Party-wise sales reports

### 📊 Reports & Analytics
- Sales report (date-wise)
- Party-wise sales analysis
- Stock summary with low-stock alerts
- CSV export for all reports
- Real-time KPIs on dashboard

### ⚙️ Professional Settings
- Configure chalan starting number
- Configure bill starting number
- Set default low-stock levels
- Choose default unit (KG/Meter/Piece)
- Company GST and tax configuration

### 💾 Data Management
- Complete local storage persistence
- Export/import backup functionality
- One-click data backup
- No server or database required

## 🚀 Getting Started

### Option 1: HTML Version (Recommended - Fastest)
1. Download `Dyeing_ERP_Ultimate.html`
2. Open in any modern web browser (Chrome, Firefox, Edge, Safari)
3. No installation required - works completely offline
4. All data stored in browser local storage

### Option 2: Excel VBA Version
1. Download `Dyeing_System_Base.xlsx`
2. Follow instructions in `Instructions.md`
3. Import VBA modules into Excel
4. Compatible with Excel 2016+

## 📖 How to Use

### Step 1: Create a Company
- Click "Companies" tab
- Click "➕ Add Company" button
- Fill in company details (Name, GST, Address, etc.)
- Set CGST and SGST percentages
- Click "Save Company"

### Step 2: Select Company
- Use the dropdown in the header to select your company
- All data will be filtered for that company

### Step 3: Add Parties
- Click "Parties" tab
- Click "➕ Add Party" button
- Enter party details (Name, Contact, Phone, GST)
- Choose party type (GST/Non-GST)
- Click "Save Party"

### Step 4: Manage Stock
- Click "Stock" tab
- Click "➕ Add Stock" button
- Enter shade name and quantity
- Set low-stock alert level
- Click "Save Stock"

### Step 5: Create Chalans
- Click "Chalan" tab
- Click "➕ Create Chalan" button
- Enter chalan number (or use auto-generated)
- Select party and enter shade name & quantity
- Click "Create Chalan" or "Create & Print"

### Step 6: Create Bills
- Click "Billing" tab
- Click "➕ Create Bill" button
- Select party and pending chalans
- Enter rate and amount for each chalan item
- Review automatic tax calculation
- Click "Create Bill" or "Create & Print"

### Step 7: View Reports
- Click "Reports" tab
- Select report type (Sales/Party-wise/Stock)
- Set date range
- Click "Generate Report"
- Download as CSV if needed

### Step 8: Configure Settings
- Click "Settings" tab
- Set chalan and bill starting numbers
- Configure low-stock levels
- Save settings

## 🖨️ Print Features

### Print Chalan
- Click print icon next to any chalan
- Opens professional chalan format
- Shows company details, party info, and fabric details
- Use browser print function to save as PDF

### Print Invoice/Bill
- Click print icon next to any bill
- Opens professional invoice format
- Shows itemized chalans with rates and amounts
- Displays GST breakdown (CGST + SGST)
- Use browser print function to save as PDF

## 💾 Data Backup & Restore

### Export Data
- Click "Export" button in header
- Downloads complete system data as JSON
- Keep as backup

### Import Data
- Click "Import" button in header
- Select previously exported JSON file
- All data will be restored

## 🔒 Data Storage

- **Local Storage**: All data stored in browser's local storage
- **No Cloud**: Data never leaves your computer
- **Offline**: Works completely offline
- **Persistent**: Data persists even after closing browser
- **Backup**: Export data regularly for safety

## 🌐 Browser Compatibility

- ✅ Chrome/Chromium (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Edge (Latest)
- ✅ Opera (Latest)

## 📋 System Requirements

- Modern web browser
- No installation required
- No backend server needed
- No database required
- Works on Windows, Mac, Linux

## 🎯 Key Features Highlights

| Feature | Details |
|---------|---------|
| **Multi-Company** | Manage unlimited companies with separate data |
| **Chalan System** | Simplified shade + quantity tracking |
| **Flexible Billing** | Manual rate and amount input |
| **GST Support** | Configurable CGST and SGST |
| **Stock Alerts** | Low-stock warnings with visual indicators |
| **Reports** | Sales, party-wise, and stock reports |
| **Print Ready** | Professional chalan and invoice formats |
| **Offline** | Works completely offline |
| **No Backend** | No server or database required |
| **Data Backup** | Export/import functionality |

## 🔧 Technical Details

- **Language**: HTML5 + CSS3 + JavaScript (ES6+)
- **Storage**: Browser Local Storage API
- **Framework**: Vanilla JavaScript (no dependencies)
- **Size**: Single file (~90KB)
- **Performance**: Instant loading, no network calls

## 📝 File Structure

```
Dyeing_ERP_Ultimate.html    - Main application (single file)
Dyeing_System_Base.xlsx     - Excel VBA version
Instructions.md             - Setup instructions for Excel version
README.md                   - This file
```

## 🎨 UI/UX Features

- Modern gradient design with premium color scheme
- Responsive layout for all screen sizes
- Smooth animations and transitions
- Professional business-grade interface
- Intuitive navigation
- Real-time calculations
- Visual feedback for all actions

## 💡 Tips & Tricks

1. **Keyboard Navigation**: Use Tab to navigate between fields
2. **Quick Print**: Click print icon directly from tables
3. **CSV Reports**: Download reports as CSV for Excel analysis
4. **Backup Regularly**: Export data backup weekly
5. **Clear Cache**: If issues occur, clear browser cache and reload

## ❓ FAQ

**Q: Will my data be saved?**
A: Yes, all data is saved in browser local storage automatically.

**Q: Can I use this offline?**
A: Yes, completely offline. No internet required after loading.

**Q: Can I export my data?**
A: Yes, click "Export" to download all data as JSON backup.

**Q: Is my data secure?**
A: Data stays on your computer in browser local storage. Never sent to any server.

**Q: Can I use this on mobile?**
A: Yes, it's responsive and works on tablets and phones.

**Q: How do I clear all data?**
A: Go to Settings → "Clear Company Data" to reset everything.

## 🚀 Future Enhancements

- Mobile app version
- Cloud sync option
- Advanced analytics
- Inventory forecasting
- Payment gateway integration
- Email invoice delivery
- SMS notifications

## 📞 Support

For issues or feature requests, please create an issue in this repository.

## 📄 License

This project is provided as-is for dyeing industry professionals.

---

**Made with ❤️ for Dyeing Industry Professionals**

**Version**: 1.0.0  
**Last Updated**: February 2026
