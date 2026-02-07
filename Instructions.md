# Dyeing Company Billing & Stock Management System - Setup Instructions

Since this system uses advanced VBA UserForms, you need to follow these steps to enable the functionality in your Excel file.

## 1. Convert to Macro-Enabled Workbook
1. Open the delivered `Dyeing_System_Base.xlsx`.
2. Go to **File > Save As**.
3. Choose **Excel Macro-Enabled Workbook (*.xlsm)** from the file type dropdown.

## 2. Enable Developer Tab
1. Right-click any tab on the Ribbon (e.g., Home) and select **Customize the Ribbon**.
2. In the right list, check the box for **Developer**.
3. Click **OK**.

## 3. Import VBA Modules
1. Click the **Developer** tab and then **Visual Basic** (or press `Alt + F11`).
2. In the Project Explorer (left side), right-click on `ThisWorkbook` or the project name.
3. Select **Insert > Module**. Name it `modUtils` and paste the code from `vba_utils.vba`.
4. To create UserForms:
   - Right-click and select **Insert > UserForm**.
   - Use the **Properties** window to rename them (e.g., `frmDashboard`, `frmChalan`, etc.).
   - Design the UI using the Toolbox (Labels, TextBoxes, CommandButtons).
   - Right-click the form and select **View Code**, then paste the corresponding VBA code provided.

## 4. Required UserForm Names
- `frmDashboard`: Main menu with KPI labels and navigation buttons.
- `frmChalan`: Form for entering new chalans.
- `frmBill`: Form for generating bills from chalans.
- `frmParties`: Form for managing customer data.
- `frmStock`: Form for tracking inventory.
- `frmReports`: Form for generating date-wise reports.

## 5. Auto-Start Dashboard
To make the dashboard open automatically when you open the file, double-click `ThisWorkbook` in the VBA editor and paste:
```vba
Private Sub Workbook_Open()
    frmDashboard.Show
End Sub
```

## 6. Sample Data
The base file already contains the necessary sheet structures. You can start by adding a Party in the **Party Master**, then adding initial stock in the **Stock** module.
