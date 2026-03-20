# Invoice Converter — Android App
### Bachitar Singh Lapran

Converts XLS / XLSX / CSV / PDF invoices to formatted Excel with GST & TDS.

---

## How to Build the APK (Step by Step)

### Step 1 — Create GitHub Account
- Go to **github.com** and sign up (free)

### Step 2 — Create a New Repository
1. Click **+** → **New repository**
2. Name it: `invoice-converter`
3. Set to **Public**
4. Click **Create repository**

### Step 3 — Upload these files
1. Click **uploading an existing file**
2. Drag ALL these files/folders into the browser:
   - `www/` folder (contains index.html)
   - `.github/` folder (contains workflows)
   - `package.json`
   - `capacitor.config.json`
   - `README.md`
3. Click **Commit changes**

### Step 4 — Wait for APK to build
1. Click **Actions** tab in your repository
2. You will see "Build Android APK" running (takes ~5 minutes)
3. When it shows ✅ green — APK is ready

### Step 5 — Download & Install APK
1. Click the **Actions** run → scroll down → **Artifacts**
2. Download **InvoiceConverter-APK**
3. Extract the zip → you get `app-debug.apk`
4. Send to your Android phone (WhatsApp/Email/Drive)
5. Open on phone → tap Install
6. Allow "Install from unknown sources" if asked

---

## Owner Rules (built into app)
| Owner  | Truck numbers ending in |
|--------|------------------------|
| BUNTY  | 2736, 2745, 2772       |
| ACCHAR | 2763                   |
| SONY   | All others             |

## Output Format
- Column J = Amount + 18% GST
- Column K = After 1% TDS (bold)
- Single challan: GST & TDS on data row directly
- Multiple challans: TOTAL row with subtotals
