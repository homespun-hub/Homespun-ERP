# Homespun Garage Workflow Guide
## Best Practices for Building Multiple Pottery Wheels

This guide outlines the most efficient workflow for assembling pottery wheels in your garage workspace, optimized for inventory tracking and quality control.

---

## Overview

**Goal**: Efficiently build multiple wheels while maintaining accurate inventory, minimizing errors, and optimizing time.

**Key Principles**:
1. Batch similar tasks together
2. Track inventory in real-time
3. Use filters to find parts quickly
4. Verify BOM before starting each batch
5. Quality check at key milestones

---

## Pre-Production Setup (Do Once per Week/Batch)

### 1. Review Shopify Orders
- Check pending orders in Shopify Integration tab
- Note quantities and color variations needed
- Priority: Oldest orders first

### 2. Verify BOM and Parts Availability
**In BOM Tab:**
1. Select your project (e.g., "Homespun Mini - Standard")
2. **Use filters** to check critical items:
   - Filter by "Max Lead Time" to identify parts with long delivery times
   - Filter by "Shared Only" to see parts used across multiple projects
3. Check "Available Stock" column against needed quantity
4. **Note low stock items** - these will show in red

**Calculate Requirements:**
1. Enter production quantity (e.g., "20 wheels")
2. Click "Calculate Requirements"
3. Review material requirements
4. Check if any parts show insufficient stock
5. **Before proceeding**, order any parts that are low

### 3. Check Part Variations
**In Parts Inventory Tab:**
1. **Use column filters**:
   - Filter by Part Name = "cover" (or wheel cover)
   - Check variations badge (📋 6 variations)
2. Click edit on cover part to see all color options
3. Match variations to order requirements
4. Verify you have correct colors in stock

### 4. Review Shipping & Lead Times
**In BOM Tab:**
1. Filter by "Max Lead Time" = 7 days (or your threshold)
2. See which parts need early ordering
3. **Use "View Parts by Supplier"** to consolidate orders:
   - Group parts by supplier
   - See total order value per supplier
   - Optimize shipping costs

---

## Production Workflow (Day of Assembly)

### Stage 1: Pre-Assembly Prep (Morning - 30 minutes)

#### Organize Workspace
1. Clear assembly area
2. Set up quality check station
3. Prepare packing materials
4. Have laptop/tablet open to inventory system

#### Pull Parts for Batch
**Use Filters to Find Parts Fast:**

**In Parts Inventory Tab:**
1. **Filter by Part ID** - Enter prefix (e.g., "MOT" for motors)
2. **Filter by Status** - Select "In Stock" only
3. **Filter by Cost Range** - Find expensive parts to double-check

**For each part needed:**
1. Search/filter to find the part
2. Physical count in garage
3. Verify against "Available Stock" in system
4. If count doesn't match, adjust in system using +/- buttons

**Quick tip**: Use bulk select + bulk edit if you need to adjust multiple parts

#### Create Production Checklist
Print or write down:
- [ ] Quantity to build
- [ ] Color variations needed (from orders)
- [ ] BOM cost breakdown (material + shipping = total)
- [ ] Critical quality checkpoints

---

### Stage 2: Assembly Production (Batch Process)

#### Batch 1: Base Assembly (All Wheels)
**Do all bases first for entire batch**

1. Pull all base components for X wheels
2. Assemble all bases
3. **Quality Check**: Test motor on each base
4. Set aside completed bases

**After Batch 1:**
- In Parts Inventory, use **bulk edit** for base components:
  - Select all base parts (motor, base plate, screws, etc.)
  - Apply quantity change: "-20" (if building 20 wheels)
  - Click "Apply Quantity Change"

#### Batch 2: Cover Assignment (By Color)
**Group by color variation**

1. Check orders for color breakdown:
   - 5× Blue, 3× Red, 7× Green, 2× Yellow, 2× Pink, 1× Turquoise
2. Pull covers by color from inventory
3. Match covers to bases
4. Set aside by color group

**Track Variations:**
- Each color is tracked as a variation of COVER-001
- Main part quantity decreases by total (20 covers)
- Variation helps you know which colors you have

#### Batch 3: Final Assembly & Testing
1. Attach covers to bases (by color group)
2. Install drip tray magnets
3. Connect USB cables
4. **Quality Check**:
   - Power on each wheel
   - Test speed control
   - Check drip tray attachment
   - Verify correct color match to order

#### Batch 4: Packaging
1. Package each wheel with:
   - USB cable
   - Clay sample (if included)
   - Instructions
   - Accessories
2. Apply shipping labels (match to order)
3. **Final Count**: Verify quantities by color

**After Production:**
- Go to BOM tab
- Select project
- Enter quantity produced (e.g., "20")
- Click "Produce 20 Units"
- System automatically deducts all parts

---

### Stage 3: Post-Production (End of Day - 20 minutes)

#### Inventory Reconciliation
1. **Check Alerts Tab**
   - Review any low stock warnings
   - Note parts at reorder threshold

2. **Use Filters to Audit**:
   **In Parts Inventory:**
   - Filter by Status = "Low Stock"
   - Review lead times for low stock items
   - **Use "View Parts by Supplier"**:
     - See which suppliers have multiple low-stock parts
     - Place consolidated orders to save shipping
     - Click supplier URLs to order directly

3. **Update Costs if Needed**:
   - If you received new parts at different prices
   - **Use bulk edit** to update costs:
     - Select all parts from that supplier
     - Click "Edit Other Fields"
     - Update cost, shipping cost, or lead time
     - Apply to all selected

#### Activity Log Review
- Check Activity Log in Alerts tab
- Verify production quantities match
- Note any discrepancies for investigation

---

## Weekly Workflow

### Monday Morning: Planning
1. Review Shopify orders from weekend
2. Calculate total production needs for week
3. **Filter BOM by Lead Time** - identify parts to order
4. **Check supplier view** - consolidate orders
5. Place orders for long lead-time items

### Mid-Week Check (Wednesday)
1. Verify parts deliveries received
2. Update inventory as parts arrive:
   - Filter by supplier name
   - **Bulk edit** to add received quantities
3. Reconcile any discrepancies

### Friday: Quality Audit
1. Review week's production
2. Check alert log for any patterns
3. **Export inventory** to CSV for backup
4. Update BOM if any design changes

---

## Tips for Maximum Efficiency

### Use Filters Strategically

**Parts Inventory Filters:**
- **Part ID**: Find part families (MOT-, COVER-, BASE-)
- **Name**: Search descriptions (motor, wheel, drip)
- **Status**: Focus on low stock or in-stock only
- **Cost Range**: Quality check expensive parts first

**BOM Filters:**
- **Part ID/Name**: Find specific components in large BOMs
- **Shared/Unique**: See which parts are used across projects
- **Max Lead Time**: Production planning - identify bottlenecks

### Bulk Operations Save Time
**When to use bulk edit:**
- Restocking after deliveries (add quantities to multiple parts)
- Price updates from supplier (update costs)
- Moving parts to new storage location
- Adjusting min stock levels seasonally

**How:**
1. Use filters to narrow down parts
2. Select checkboxes for relevant parts
3. Apply changes once to all

### Supplier Consolidation
**Save on shipping:**
1. Click "Show Supplier Summary"
2. See all parts available from each supplier
3. When restocking, buy from same supplier where possible
4. Track shipping costs per part for accurate BOM pricing

### Part Variations Best Practices
**For covers (or any part with options):**
- One part ID (COVER-001)
- Multiple variations (Blue, Red, Green, Yellow, Pink, Turquoise)
- Track total quantity across all colors
- Use variation badge in BOM to remind yourself
- When ordering: specify color, use SKU suffix

**Example Order to Supplier:**
- COVER-001-BLU × 10
- COVER-001-RED × 5
- COVER-001-GRN × 15

### Quality Control Checkpoints
**Critical checks at each stage:**
1. **Motor testing**: Every motor before installation
2. **Base assembly**: Verify screws tight and motor secure
3. **Cover fit**: Check magnet alignment
4. **Power-on test**: Speed control responsive
5. **Color verification**: Match order before packing

---

## Common Scenarios & Solutions

### Scenario 1: Running Low on Parts Mid-Production

**Problem**: Realize halfway through batch that you're short on motors.

**Solution:**
1. Stop current batch
2. In Parts Inventory, filter by Part ID = "MOT"
3. Check current stock vs. needed
4. Go to BOM, check lead time
5. If urgent: Check alerts for supplier link, order with expedited shipping
6. **Use "View by Supplier"** to add other needed parts to same order
7. Mark wheels-in-progress as separate from complete

### Scenario 2: Wrong Color Cover Used

**Problem**: Accidentally used blue cover instead of red on 3 wheels.

**Solution:**
1. Swap covers immediately
2. In Parts Inventory:
   - Adjust blue covers: +3 (returns to stock)
   - Adjust red covers: -3 (takes from stock)
3. Update any notes about the order
4. Double-check remaining wheels against order list

### Scenario 3: Bulk Order Arrives

**Problem**: 500 screws arrive from supplier.

**Solution:**
1. Go to Parts Inventory
2. **Filter by Supplier** = "Alibaba" (or your supplier)
3. Find screw part ID
4. Click + button 500 times... NO!
5. **Use bulk edit**:
   - Check the screw parts
   - Enter "+500"
   - Apply change
   - Done in seconds

### Scenario 4: Design Change to BOM

**Problem**: Engineering adds heat sink to motor assembly.

**Solution:**
1. Add new part (HEATSINK-001) to Parts Inventory
2. Enter cost, shipping, lead time, supplier
3. Go to BOM tab
4. Select project
5. In "Add Part to BOM", select new part
6. Set quantity per unit = 1
7. Click "Add to BOM"
8. BOM automatically recalculates with new cost
9. Check if target price still works

### Scenario 5: Need to Build Wheels with Specific Lead Times

**Problem**: Rush order needs wheels built only from parts with 3-day lead time or less.

**Solution:**
1. Go to BOM tab
2. **Filter by Max Lead Time** = 3
3. Review filtered list
4. Any parts not showing? They have longer lead time
5. Either:
   - Wait for those parts to arrive, OR
   - Source alternative parts with shorter lead time

---

## Mobile/Tablet Workflow

**Best setup for garage:**
1. **Tablet mounted** near workbench
2. Keep inventory system open in browser
3. Use filters to quickly find parts
4. Adjust stock in real-time as you pull parts
5. No paper tracking needed

**Quick Actions on Mobile:**
- Filter by part ID or name
- Tap +/- to adjust quantities
- Check BOM on one device
- Pull parts guided by another device
- Use supplier links to reorder from phone

---

## Metrics to Track

### Daily
- Units produced
- Defects/rework needed
- Time per assembly stage
- Parts usage vs. BOM

### Weekly
- Total production
- Inventory turnover
- Low stock frequency
- Supplier order consolidation savings

### Monthly
- Compare BOM cost to actual
- Shipping cost analysis
- Lead time trends
- Variation demand (which colors sell most)

---

## Assembly Station Setup Recommendations

### Station 1: Parts Picking
- Inventory system open
- Storage bins organized by Part ID
- Scanning/counting area
- Bins for staged parts

### Station 2: Base Assembly
- Motor installation tools
- Testing equipment
- Quality check checklist
- Completed base staging

### Station 3: Final Assembly
- Cover attachment
- Cable management
- Drip tray magnets
- Power testing

### Station 4: Packaging
- Boxes and materials
- Labels printer
- Order picking list
- Shipping station

---

## Inventory System Shortcuts

### Fastest Way to Find Parts
1. Use search bar for general search
2. Use column filters for specific criteria
3. Combine both for powerful filtering

### Fastest Way to Update Stock
- **Single part**: +/- buttons
- **Multiple parts same change**: Bulk edit quantity
- **Multiple parts different changes**: Edit individually
- **After production**: "Produce X Units" in BOM

### Fastest Way to Check Costs
- **One project**: BOM tab, see breakdown
- **Compare variations**: Filter by Part ID, see all costs
- **Supplier comparison**: View by Supplier

---

## Emergency Procedures

### Critical Part Shortage During Production
1. **Immediate**: Check Alerts tab for supplier links
2. **Filter** Parts Inventory by that part type
3. Call supplier for rush order
4. Check if other projects can share parts (filter by "Shared")
5. Adjust production schedule

### Inventory Count Doesn't Match System
1. Stop using affected parts
2. Physical count in garage
3. Update system to match reality
4. Investigate discrepancy in Activity Log
5. Adjust processes to prevent recurrence

### Quality Issue Found in Batch
1. Quarantine affected units
2. Check BOM for that component
3. Filter inventory by problem part
4. Check if issue is across multiple parts from same supplier
5. Contact supplier if vendor issue
6. Update notes on part in system

---

## Best Practices Summary

✅ **Do:**
- Use filters to find parts quickly
- Update inventory in real-time as you work
- Bulk edit for efficiency
- Check BOM before starting production
- Consolidate supplier orders
- Track variations properly
- Regular backups (export CSV)

❌ **Don't:**
- Wait until end of day to update inventory
- Manually adjust 100+ parts one by one
- Forget to check lead times before production
- Order from multiple suppliers when one has all parts
- Skip quality checks to save time
- Ignore low stock alerts

---

## Workflow Checklist Template

**Print and use daily:**

### Pre-Production
- [ ] Review Shopify orders
- [ ] Check BOM for project
- [ ] Filter BOM by lead time
- [ ] Verify all parts in stock
- [ ] Check color variations needed
- [ ] Calculate production quantity
- [ ] Review supplier summary if reordering

### During Production
- [ ] Physical count matches system
- [ ] Batch similar tasks
- [ ] Quality check each stage
- [ ] Update inventory as parts used
- [ ] Track variations used

### Post-Production
- [ ] Produce X units in BOM
- [ ] Check alerts for low stock
- [ ] Filter by low stock status
- [ ] Review supplier summary
- [ ] Place consolidated orders
- [ ] Export inventory backup

---

**Remember**: The inventory system is designed to save you time, not create more work. Use filters and bulk operations to work smarter, not harder!

**Questions?** Check the README or review the Activity Log to see what happened.
