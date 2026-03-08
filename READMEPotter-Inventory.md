# Homespun - Pottery Wheel Inventory Manager

A comprehensive web-based inventory management system designed for managing pottery wheel assembly parts, projects, and bills of materials (BOM). Features a warm, earthy color scheme matching the Homespun brand aesthetic.

## Features

### 📊 Dashboard
- Real-time inventory statistics
- Total parts count and inventory value
- Low stock alerts
- Recent activity tracking
- Quick overview of inventory health

### 📦 Parts Inventory Management
- Add, edit, and delete parts
- Track quantity, cost, minimum stock levels, and reorder quantities
- **Shipping costs and lead times** - Track shipping per part and delivery times
- **Part variations** - Manage color, size, or style variations for each part
- **Bulk edit capabilities** - Select multiple parts and update quantities or fields at once
- **CSV Import/Export**
  - Import parts from CSV files
  - Export current inventory to CSV
  - Download CSV template with examples
  - Choose to append or replace inventory during import
- Multiple supplier support with URLs
- Location tracking
- Notes and custom fields
- Real-time search and filtering
- QR code generation for parts
- **Supplier view** - See all parts grouped by supplier to optimize orders

### 🎨 Project Management
- Create and manage multiple projects
- Set target pricing
- Custom color coding
- Track project status and profitability
- Bill of Materials (BOM) for each project

### 📋 Bill of Materials (BOM)
- **Flexible CSV Import with Column Mapping**
  - Import BOMs from any CSV format
  - Interactive column mapping interface
  - Smart auto-detection of column names
  - Live preview before import
  - Maps to Part ID, Part Name, Quantity Per Unit, and optional fields
- Link parts to specific projects
- Define quantity per unit for each part
- **Comprehensive cost breakdown**:
  - Material cost (without shipping)
  - Total shipping cost
  - Total BOM cost (with shipping)
- **Lead time visibility** - See delivery times for each part
- **Variation indicators** - Parts with variations show badge in BOM
- Material cost breakdown
- Production quantity calculator
- Automatic stock deduction for production runs

### 🛒 Shopify Integration
- Connect to your Shopify store
- Automatic inventory tracking from orders
- Map projects to Shopify product variants
- Real-time order synchronization
- Auto-deduct materials when orders are fulfilled

### 🔔 Alerts & Notifications
- Low stock warnings
- Browser notifications for critical alerts
- Activity log tracking all changes
- Reorder recommendations with supplier links

### 📱 Barcode Scanner
- Scan parts using device camera or manual entry
- Quick stock adjustments
- Real-time part lookup

---

## Getting Started

### Installation
1. Download the `pottery-wheel-inventory.html` file
2. Open it in any modern web browser (Chrome, Firefox, Safari, Edge)
3. No server or installation required - runs completely in your browser

### First Time Setup
1. **Enable Notifications** (optional)
   - Allow browser notifications for low stock alerts
   
2. **Add Your First Parts**
   - Go to "Parts Inventory" tab
   - Either add parts manually or import from CSV

3. **Create a Project**
   - Go to "Projects" tab
   - Add your first pottery wheel project with target price

4. **Set Up BOM**
   - Go to "BOM" tab
   - Select your project
   - Import BOM from CSV with column mapping, or add parts manually

---

## How to Use

### Parts Inventory

#### Adding Parts Manually
1. Navigate to **Parts Inventory** tab
2. Fill in the part details:
   - **Part ID**: Unique identifier (e.g., MOTOR-001)
   - **Part Name**: Descriptive name
   - **Quantity**: Current stock level
   - **Cost per Unit**: Unit price
   - **Minimum Stock**: Reorder threshold
   - **Reorder Quantity**: How many to reorder when low
   - **Shipping Cost**: Shipping cost per unit
   - **Lead Time**: Delivery time in days
   - **Suppliers**: Add multiple suppliers with names and URLs
   - **Variations**: Check if part has color/size variations
3. Click **Add Part**

#### Managing Part Variations
Perfect for parts with multiple options (colors, sizes, styles):

1. When adding/editing a part, check **"This part has variations"**
2. Add variation rows with:
   - **Name**: Color, size, or style (e.g., "Blue", "Large", "Glossy")
   - **SKU Suffix**: Part ID extension (e.g., "-BLU", "-L", "-GLO")
3. Click **+ Add Another Variation** for more options
4. Example: Pottery Wheel Cover with Blue, Red, Yellow variations

**Benefits:**
- Track one base part with multiple options
- Easy to see which parts have variations in BOM
- Helps with ordering the right quantities of each variation

#### Bulk Editing Parts
Select and update multiple parts at once:

1. **Check the boxes** next to parts you want to edit
2. **Quick quantity changes**:
   - Enter "+50" to add 50 to all selected
   - Enter "-10" to remove 10 from all selected
   - Click "Apply Quantity Change"
3. **Edit other fields**:
   - Click "Edit Other Fields"
   - Update cost, min stock, reorder qty, or location
   - Leave fields blank to keep current values
   - Changes apply to all selected parts
4. Click "Clear Selection" when done

**Use Cases:**
- Received shipment of 10 different parts? Select all and add +50
- Need to update costs after supplier price change? Bulk edit cost
- Moving parts to new location? Update location for multiple parts

#### Importing Parts from CSV
1. Click **Download Template** to see the expected format
2. Prepare your CSV file with columns:
   ```
   id,name,quantity,minStock,reorderQty,cost,supplier,location,notes,shippingCost,leadTime
   ```
3. Click **Import CSV** and select your file
4. Choose to **Add** (append) or **Replace** (overwrite) inventory
5. Review the import summary

#### Exporting Parts
- Click **Export Current Inventory** to download all parts as CSV
- File includes all part information including shipping and lead times
- Filename includes current date

#### Viewing Parts by Supplier
Optimize your orders by seeing all parts from each supplier:

1. Scroll to **"View Parts by Supplier"** section
2. Click **Show Supplier Summary**
3. See grouped view showing:
   - All suppliers with their parts
   - Total parts count per supplier
   - Total inventory value per supplier
   - Direct links to supplier websites
   - Complete part list with costs

**Benefits:**
- Order multiple parts from one supplier to save shipping
- See total value of inventory per supplier
- Quick access to supplier websites

### Bill of Materials (BOM)

#### Importing BOM with Column Mapping
1. Go to **BOM** tab
2. Select your project from dropdown
3. Click **Upload & Map Columns**
4. Select your BOM CSV file
5. **Map columns** in the modal:
   - Map your CSV columns to system fields
   - Required: Part ID, Part Name, Quantity Per Unit
   - Optional: Cost, Min Stock, Reorder Qty, Supplier, Location, Notes, Shipping Cost, Lead Time
6. Review the preview showing first 3 rows
7. Click **Import BOM**

**Column Mapping Features:**
- Auto-detection of common column names
- Flexible mapping for any CSV format
- Works with supplier BOMs, CAD exports, or custom formats
- Creates parts automatically if they don't exist in inventory
- Imports shipping costs and lead times if provided

**Supported CSV Column Variations:**
The system automatically recognizes these column name variations:
- **Part ID**: id, part id, part_id, part number, item id
- **Part Name**: name, part name, description, item name
- **Quantity**: qty, quantity, amount, count
- **Cost**: cost, price, unit cost, unit price
- **Shipping**: shipping, shipping cost, freight
- **Lead Time**: lead time, delivery time, lead days
- And more...

#### Understanding BOM Costs
The BOM now shows a detailed cost breakdown:

**Material Cost (without shipping)**
- Pure part costs
- What you pay for the actual components

**Total Shipping Cost**
- Sum of all shipping costs for all parts
- Helps you see shipping impact on total cost

**Total BOM Cost (with shipping)**
- Complete cost per unit
- Material + Shipping = True cost

**Lead Time Column**
- Shows delivery time in days for each part
- Helps you plan production timelines
- Identify longest lead time parts

**Variations Badge**
- Parts with variations show "📋 X variations" badge
- Reminds you to order correct variation
- Example: Cover has 6 color variations

### Projects

#### Creating a Project
1. Navigate to **Projects** tab
2. Enter project details:
   - Project name
   - Description
   - Target price
   - Color code
3. Click **Add Project**

#### Managing Projects
- Click on a project card to view details
- Track actual cost vs. target price
- View profitability margin
- Delete projects when no longer needed

### Production Planning

#### Calculate Production Quantities
1. Go to **BOM** tab
2. Select your project
3. View complete cost breakdown including shipping
4. Enter desired production quantity
5. Click **Calculate Requirements**
6. View material requirements and stock availability
7. Click **Produce X Units** to deduct from inventory

### Shopify Integration

#### Setup
1. Go to **Shopify Integration** tab
2. Enter your Shopify store details:
   - Shop name (e.g., your-store.myshopify.com)
   - Admin API Access Token
3. Click **Test Connection**
4. Click **Save Settings**

#### Map Products
1. Under "Project-to-Variant Mapping"
2. Select a project
3. Enter the Shopify variant ID
4. Click **Add Mapping**

#### Enable Auto-Sync
- Toggle **Enable Auto-Sync**
- System checks for new orders every 5 minutes
- Automatically deducts materials when orders are fulfilled

---

## Data Management

### Storage
- All data is stored locally in your browser's localStorage
- No data is sent to external servers
- Data persists between sessions
- Each browser/device has separate data

### Backup Your Data
**Method 1: Export to CSV**
- Export Parts Inventory to CSV
- Save project and BOM data separately

**Method 2: Browser Export**
- Open browser console (F12)
- Run: `localStorage.getItem('inventory')`
- Copy and save the JSON data

### Restore Data
- Import CSV files to restore parts inventory
- Manually re-create projects and BOMs
- Or paste saved JSON into localStorage

---

## Tips & Best Practices

### Inventory Management
1. **Set realistic minimum stock levels** - Consider lead time and usage rate
2. **Use consistent Part IDs** - Create a naming convention (e.g., MOT-001, WHEEL-001)
3. **Regular audits** - Check physical inventory vs. system regularly
4. **Update costs** - Keep part costs current for accurate project pricing
5. **Track shipping costs** - Include accurate shipping to understand true costs
6. **Use bulk edit** - Save time updating multiple parts at once
7. **Leverage supplier view** - Order multiple parts from one supplier to save shipping

### Part Variations
1. **Use for similar parts** - Colors, sizes, materials of the same base part
2. **Consistent naming** - Use clear variation names (Blue, Red, not B, R)
3. **SKU suffixes** - Create a standard format (-BLU, -RED, -YEL)
4. **Document in notes** - Add details about variation differences
5. **Real-world example**: Pottery wheel covers with 6 color options

### BOM Management
1. **Keep BOMs updated** - Update when design changes
2. **Test production runs** - Start with small quantities to verify BOM accuracy
3. **Document assemblies** - Use notes field for assembly instructions
4. **Version control** - Create new projects for major design revisions
5. **Include shipping** - Don't forget to add shipping costs to parts
6. **Check lead times** - Plan production based on longest lead time part
7. **Review variations** - Ensure you order correct variation for each part

### CSV Import Best Practices
1. **Clean your data** - Remove empty rows and extra columns
2. **Use UTF-8 encoding** - Prevents character encoding issues
3. **Test with small files first** - Import a few rows to verify format
4. **Backup before large imports** - Export existing data first
5. **Use column mapping** - Don't worry about exact column names, map them during import
6. **Include shipping data** - Add shipping cost and lead time columns if available

### Shopify Integration
1. **Test with one product first** - Verify integration before mapping all products
2. **Check fulfillment status** - Only fulfilled orders trigger inventory deduction
3. **Monitor sync logs** - Review activity log for sync issues

### Bulk Operations
1. **Double-check selections** - Review selected parts before bulk changes
2. **Use positive/negative numbers** - "+50" to add, "-10" to remove
3. **Test with small batch** - Try bulk edit on 2-3 parts first
4. **Clear selection after** - Prevents accidental edits

---

## CSV Format Reference

### Parts Inventory CSV Format
```csv
id,name,quantity,minStock,reorderQty,cost,supplier,location,notes,shippingCost,leadTime
MOTOR-001,"DC Motor 12V",50,10,50,2.50,"Alibaba Express","Shelf A1","12V 100RPM motor",0.25,14
WHEEL-001,"Pottery Wheel Base",25,5,20,15.00,"Local Supplier","Warehouse B","Aluminum base",2.50,7
COVER-001,"Pottery Wheel Cover",100,20,50,3.50,"Alibaba Express","Bin C2","Available in 6 colors",0.50,21
```

**Columns:**
- `id`: Unique part identifier
- `name`: Part name/description
- `quantity`: Current stock quantity
- `minStock`: Minimum stock level for alerts
- `reorderQty`: Quantity to reorder when low
- `cost`: Cost per unit (decimal)
- `supplier`: Supplier name
- `location`: Storage location
- `notes`: Additional notes
- `shippingCost`: Shipping cost per unit (optional)
- `leadTime`: Delivery time in days (optional)

### BOM CSV Format (Flexible with Column Mapping)
Your BOM can have any column names - just map them during import!

**Example 1 - Standard Format:**
```csv
Part Number,Description,Qty,Unit Cost,Shipping,Lead Time
MOT-001,DC Motor,1,2.50,0.25,14
WHEEL-001,Wheel Base,1,15.00,2.50,7
```

**Example 2 - CAD Export Format:**
```csv
Item ID,Item Name,Quantity Per Assembly,Price,Freight Cost,Delivery Days
MOT-001,Motor Assembly,2,2.50,0.25,14
BELT-001,Drive Belt,1,0.75,0.10,7
```

**Example 3 - Supplier Format:**
```csv
SKU,Product Name,QTY,Unit Price,Shipping/Unit,Lead Days,Vendor
MOT-001,Electric Motor 12V,1,$2.50,$0.25,14,Alibaba
WHEEL-001,Base Plate,1,$15.00,$2.50,7,Local Shop
```

All formats work! Just map the columns during import.

---

## Troubleshooting

### Data Not Saving
- Check if browser has localStorage enabled
- Check available storage space
- Try a different browser
- Check browser console for errors

### CSV Import Fails
- Verify CSV format matches expected columns
- Check for special characters or encoding issues
- Try opening CSV in text editor to check formatting
- Ensure no blank rows at beginning or end
- Use column mapping feature for flexible imports

### Bulk Edit Not Working
- Ensure parts are selected (checkboxes checked)
- For quantity changes, use format: +50 or -10
- Leave fields blank in modal to skip updating them
- Clear selection and try again

### Variations Not Showing
- Ensure "This part has variations" checkbox is checked
- Save the part after adding variations
- Refresh the parts table
- Check that variation names are not empty

### Shopify Connection Issues
- Verify shop URL format (your-store.myshopify.com)
- Check API token permissions
- Ensure custom app has correct scopes
- Test connection before saving settings

### Low Stock Alerts Not Working
- Grant browser notification permissions
- Check browser notification settings
- Test notification with "Test Notification" button

### Performance Issues
- Large inventory (1000+ parts) may slow down
- Consider breaking into multiple HTML files by category
- Export and archive old projects periodically

---

## Browser Compatibility

**Fully Supported:**
- Google Chrome (recommended)
- Microsoft Edge
- Firefox
- Safari (Mac/iOS)

**Features Requiring Permissions:**
- Camera access for barcode scanner
- Notification permissions for alerts
- localStorage for data persistence

---

## Design & Branding

### Color Scheme
The inventory manager uses warm, earthy tones inspired by pottery and the Homespun brand:
- **Primary**: Tan/clay gradient (#d4a574 → #c9915d)
- **Background**: Cream/off-white (#fefdfb, #faf8f5)
- **Text**: Natural dark tones
- **Accents**: Warm browns and tans

### Visual Style
- Clean, minimal aesthetic
- Natural, handcrafted feel
- Rounded corners and soft shadows
- Pottery-inspired color palette
- Professional yet approachable

---

## Security & Privacy

- **No external connections** - Except Shopify API if configured
- **Local storage only** - Data never leaves your device
- **No tracking or analytics**
- **API tokens stored in browser** - Clear browser data to remove

---

## Future Enhancements

Potential features for future versions:
- Multi-user support with cloud sync
- Advanced analytics and reporting
- Purchase order generation
- Supplier price comparison
- Barcode label printing
- Mobile app version
- Database backend option
- Variation-specific inventory tracking
- Bulk import of variations
- Supplier lead time tracking and alerts

---

## Support

For questions, issues, or feature requests:
- Check this README first
- Review the activity log for error messages
- Export your data before making major changes
- Test new features with small datasets first

---

## Version

**Current Version:** 2.0  
**Last Updated:** February 2026

**Recent Changes:**
- Updated color scheme to match Homespun brand
- Added shipping cost tracking per part
- Added lead time tracking (delivery days)
- Implemented part variations (colors, sizes, styles)
- Added bulk edit functionality
- Enhanced BOM with shipping cost breakdown
- Improved supplier management with dedicated view
- Added variation indicators in BOM

---

## License

This software is provided as-is for personal and commercial use.

---

## Quick Reference Card

### Keyboard Shortcuts
- Browser search: Ctrl/Cmd + F (works on parts table)
- Bulk select all: Click checkbox in table header

### Common Tasks
| Task | Location | Steps |
|------|----------|-------|
| Add new part | Parts Inventory | Fill form → Add Part |
| Add variations | Parts Inventory | Check "has variations" → Add rows |
| Bulk edit quantities | Parts Inventory | Select parts → Enter +/-N → Apply |
| Bulk edit fields | Parts Inventory | Select parts → Edit Other Fields |
| Import parts CSV | Parts Inventory | Choose file → Import CSV |
| Import BOM | BOM tab | Select project → Upload & Map → Import |
| View by supplier | Parts Inventory | Show Supplier Summary |
| Check costs | BOM tab | View material, shipping, total costs |
| Check low stock | Alerts tab | View warnings |
| Generate QR code | Parts Inventory | Enter Part ID → Generate QR Code |
| Calculate production | BOM tab | Enter qty → Calculate Requirements |
| Export inventory | Parts Inventory | Export Current Inventory |

### Status Indicators
- 🟢 **In Stock** - Quantity above minimum
- 🔴 **Low Stock** - At or below minimum threshold
- ⚠️ **Alert** - Action required
- 📋 **Variations** - Part has color/size options
- **SHARED** - Part used in multiple projects

### Cost Breakdown (BOM)
- **Material Cost**: Pure part costs (no shipping)
- **Shipping Cost**: Total freight for all parts
- **Total Cost**: Material + Shipping

---

**Happy Inventory Managing! 🎨🏺**

*Designed for Homespun Australia - Mini Pottery Wheels*
