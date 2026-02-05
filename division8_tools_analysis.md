# Division 8 Estimating Software Analysis
## What Do These Tools Do and What Gaps Remain?

---

## CORE TOOLS USED BY DIVISION 8 ESTIMATORS

### 1. **Bluebeam Revu** 
**What it does:**
- PDF markup and annotation
- Digital quantity takeoff (measure lengths, areas, volumes, counts)
- Calibrate plans to scale and measure directly on screen
- Export measurements to Excel via "Quantity Link"
- Overlay feature to compare different versions of drawings
- Collaborative markup and real-time collaboration
- Create custom tool chests for repeated workflows

**Strengths:**
- Industry standard for PDF markup
- Great for visual markup and communication
- Strong measurement tools
- Excel integration
- Compare drawing versions (overlay feature)

**Limitations:**
- **Not Division 8 specific** - general construction tool
- **Doesn't understand door/hardware specifications**
- **No built-in hardware database or pricing**
- **Still requires manual data entry** for hardware sets
- **Learning curve** - takes time to master
- **Doesn't parse specs automatically**
- **No hardware schedule generation**

**What estimators still do manually:**
- Read and interpret hardware specifications
- Build hardware sets from scratch
- Look up product codes and pricing
- Cross-reference specs vs drawings
- Track hardware prep requirements

---

### 2. **On-Screen Takeoff (OST)**
**What it does:**
- Digital quantity takeoff from PDF/DWG drawings
- Click-to-measure tools for lengths, areas, counts
- Overlay feature to compare drawing versions (shows red = removed, blue = added)
- Auto-count with OCR (counts similar symbols automatically)
- Create reusable "styles" for common assemblies
- Integrates with Quick Bid for pricing
- Takeoff Boost AI - automates some measurements

**Strengths:**
- Very user-friendly, low learning curve
- Great for comparing drawing revisions (addenda!)
- Auto-count saves time
- Good for general contractors managing multiple trades

**Limitations:**
- **Generic - not Division 8 specific**
- **No hardware knowledge built in**
- **Doesn't understand door schedules or hardware sets**
- **Still requires manual interpretation** of specs
- **No automatic spec parsing**
- **Pricey** (subscription model)

**What estimators still do manually:**
- Everything related to hardware specifications
- Building hardware sets
- Cross-referencing door types with hardware requirements
- Tracking prep requirements

---

### 3. **PlanSwift**
**What it does:**
- Digital takeoff with point-and-click measurement
- Drag-and-drop assemblies (materials + labor + waste)
- Customizable templates for different trades
- Excel integration
- Overlay comparisons for plan revisions
- Supports PDF, DWG, image files

**Strengths:**
- Very customizable
- Lower cost than OST (one-time $1,749 vs subscription)
- Drag-and-drop assemblies speed up pricing
- Trade-specific plugins available

**Limitations:**
- **Generic tool** - works for all trades but not specialized for Division 8
- **Windows only**
- **Doesn't read or parse specifications**
- **No built-in hardware database**
- **Manual data entry** for all door/hardware info

**What estimators still do manually:**
- Read specs and extract hardware requirements
- Build door schedules
- Create hardware sets
- Look up product codes

---

### 4. **Comsense** (Advantage & Enterprise)
**What it does:**
- **Division 8 SPECIFIC** - designed exclusively for door/frame/hardware distributors
- Full ERP system: Estimating → Detailing → Project Management → Accounting
- **Electronic price books** from 120+ brands (Allegion, ASSA ABLOY, etc.)
- **Hardware set creation** with product database
- **Import door schedules** from architects
- Automatic pricing based on discount structures
- Generate hardware sets, product summaries, submittals
- Coordinate door/frame/hardware prep information
- **Spec Writer module** - generates hardware specifications in Word

**Strengths:**
- **Industry-specific** - understands Division 8 workflows
- Built-in product catalogs with current pricing
- Can copy hardware sets between projects
- Automates pricing calculations
- Generates professional submittals

**Limitations:**
- **Steep learning curve** - "a bit pricey...but well worth it"
- **Expensive** 
- Estimators still do **manual takeoff on paper** for doors/frames in early stages
- **Still requires manual data entry** from drawings/specs into the system
- **Doesn't automatically read drawings or specs** - you must enter data
- Quote: "It takes a good bit of time to get that info in Comsense…at least fully & correctly…so I'm faster with a pen on that"

**What estimators still do manually:**
- Initial takeoff of doors and frames (on paper)
- Manual entry of door quantities and types into Comsense
- Read specs to determine hardware requirements
- Enter hardware set information
- Cross-reference drawings vs specs

---

### 5. **Emullion (e/PWS - Partner Works Studio)**
**What it does:**
- **Division 8 SPECIFIC** - similar to Comsense
- Full lifecycle management: Estimating → Detailing → Submittals → Purchase Orders
- **Digital price books** maintained by Emullion team
- **Import templates** - Excel worksheet where you paste architect data, save as .txt, import
- Automates pricing at "click of a button"
- Generate proposals automatically
- Track cost (estimated vs actual)
- Integration with accounting systems

**Strengths:**
- Division 8 specific
- Import templates for faster data entry
- Automated pricing
- Price book maintenance handled by vendor

**Limitations:**
- **Still requires copy/paste from architect documents into Excel template**
- **Manual data extraction** from drawings and specs
- **Doesn't automatically read PDFs or parse specs**
- Import process requires saving as .txt file (extra steps)

**What estimators still do manually:**
- Extract data from architect's drawings and specs
- Copy/paste into Excel template
- Verify accuracy of imported data
- Cross-reference specifications

---

### 6. **Excel**
**What it does:**
- Spreadsheets for calculations
- Custom formulas
- Material lists
- Cost tracking

**Strengths:**
- Universal, flexible
- Everyone knows how to use it
- Can integrate with other tools

**Limitations:**
- **100% manual data entry**
- No automation
- Error-prone
- No built-in construction knowledge

---

## KEY INSIGHTS: WHAT GAPS REMAIN?

### Gap #1: **Automatic Reading & Parsing of Construction Documents**
**The Problem:**
- All these tools require **manual data entry** from PDFs
- Estimators must **read and interpret** specs themselves
- No tool automatically extracts door schedules, hardware requirements, or spec sections
- Even Comsense and Emullion (Division 8 specific) require manual input

**What estimators say:**
- "I do all the HM doors & frames, wood doors, and all the prep work for them manually (on paper)" 
- "It takes a good bit of time to get that info in Comsense…at least fully & correctly…so I'm faster with a pen"
- With Emullion: "copy/paste the data from the architect" into Excel template

**Current state:** Estimators use Bluebeam/OST to count doors visually, then manually type everything into Excel or Division 8 software.

---

### Gap #2: **Specifications vs. Drawings Conflict Detection**
**The Problem:**
- Drawings and specs frequently contradict each other
- No tool automatically identifies conflicts
- Estimators must manually cross-reference both documents
- When conflicts found, must submit RFIs (Requests for Information)

**What estimators currently do:**
- Read both specs and drawings
- Notice discrepancies themselves
- Write RFIs manually
- Wait for architect's clarification

**Tools' limitations:**
- Bluebeam/OST: can overlay drawing versions but can't compare drawings to specs
- Comsense/Emullion: no conflict detection features

---

### Gap #3: **Hardware Schedule Extraction & Organization**
**The Problem:**
- Hardware schedules are often buried, incomplete, or poorly formatted
- No tool automatically extracts and organizes hardware requirements
- Estimators must manually piece together what hardware is needed

**Current workflow:**
- Search through 100+ page specs to find hardware sections
- Find (or not find) hardware schedule tables
- Manually extract hardware requirements
- Cross-reference with door types on drawings
- Build hardware sets manually (even in Comsense)

---

### Gap #4: **Addenda Change Tracking**
**The Problem:**
- Addenda arrive late (sometimes day before bid)
- Force estimators to redo work at the last minute
- Hard to track what changed between versions
- Risk of missing critical changes

**What tools offer:**
- Bluebeam: Overlay feature shows red/blue for changes
- OST: Similar overlay comparison (visual)

**What tools DON'T do:**
- **Don't automatically identify WHAT changed** in text-heavy specs
- **Don't extract changed hardware requirements**
- **Don't highlight impact on existing estimate**
- Overlay works great for drawings, but specs are text documents

---

### Gap #5: **Intelligent Spec Analysis**
**The Problem:**
- Specs are long (100-300 pages), dense, inconsistent
- Hardware specs buried in Division 8 sections (08 71 00, 08 81 00, etc.)
- Different architects format specs differently
- Estimators must read every word to find relevant info

**What estimators need:**
- Quick extraction of key requirements
- Hardware types required per door type
- Prep requirements
- Performance specs (fire rating, security level, etc.)

**What tools provide:**
- Nothing - all tools assume you've already read and understood the specs

---

## SUMMARY: THE OPPORTUNITY

**What existing tools DO well:**
1. Measure quantities from drawings (Bluebeam, OST, PlanSwift)
2. Store and price hardware once you know what you need (Comsense, Emullion)
3. Generate professional submittals and proposals (Comsense, Emullion)
4. Compare drawing versions visually (Bluebeam, OST)

**What NO tool does:**
1. **Automatically read and parse construction specifications** (the big gap!)
2. **Extract hardware requirements from specs**
3. **Detect conflicts between drawings and specifications**
4. **Intelligently track changes in text-based addenda**
5. **Understand natural language hardware descriptions** and convert to product codes

**The core problem:**
Even with Comsense/Emullion (the most advanced Division 8 tools), estimators are still:
- Reading PDFs manually
- Copying data by hand or copy/paste
- Interpreting specs themselves
- Cross-referencing multiple documents
- Doing data entry

**Where AI/LLMs could help:**
- Parse PDF specs automatically
- Extract door schedules and hardware requirements
- Identify spec vs drawing conflicts
- Summarize addenda changes
- Convert natural language descriptions to structured data
- Generate RFIs for conflicts

---

## FRESCO'S POSITIONING

Fresco already does "material takeoff" by "automatically reading construction drawings and specifications."

The gap Fresco fills:
- **Automatic reading** (vs manual)
- **AI-powered** understanding of construction docs
- Specifically for **Division 8**

This is EXACTLY the gap that all other tools have! Even Comsense and Emullion require manual data entry.

**For a lead magnet:**
We should target the pain points that:
1. Are NOT solved by existing tools
2. Are frequent and painful enough to be worth stopping work for
3. Can be solved with AI/document parsing
4. Lead naturally to Fresco's full product

**Best opportunities:**
1. **Spec Parser/Summarizer** - extract hardware requirements from 100+ page specs
2. **Drawing vs Spec Conflict Detector** - flag inconsistencies automatically
3. **Addenda Change Tracker** - identify what changed in text documents
4. **Hardware Schedule Extractor** - pull hardware tables from messy PDFs
5. **RFI Generator** - automatically draft RFIs for conflicts
