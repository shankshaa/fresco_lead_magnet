# Google Sheets Email Capture Setup Guide

## Step-by-Step Instructions

### Step 1: Create Your Google Sheet

1. Open a new browser tab and go to: https://sheets.google.com
2. Click "+ Blank" to create a new spreadsheet
3. Name it: "Addenda Tracker - Email Leads"

4. In Row 1, add these column headers:
   - A1: `Timestamp`
   - B1: `Email`
   - C1: `Source`
   - D1: `Browser`
   - E1: `First_Use_Date`
   - F1: `Signup_Date`

5. Optional: Format the sheet nicely
   - Bold the header row
   - Freeze the first row (View → Freeze → 1 row)
   - Auto-resize columns (double-click column borders)

---

### Step 2: Add Apps Script

1. In your Google Sheet, click: **Extensions → Apps Script**
2. You'll see a code editor with some default code
3. **Delete all the default code**
4. **Copy and paste this code exactly:**

```javascript
function doPost(e) {
  try {
    // Get the active sheet
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    
    // Parse the incoming data
    const data = JSON.parse(e.postData.contents);
    
    // Add a new row with the data
    sheet.appendRow([
      new Date(),                    // Timestamp (when email was captured)
      data.email,                    // Email address
      data.source || 'addenda_tracker',  // Source
      data.browser || 'Unknown',     // Browser info
      data.firstUseDate || '',       // When they first used the tool
      new Date().toISOString()       // Signup date/time
    ]);
    
    // Return success response
    return ContentService.createTextOutput(
      JSON.stringify({ 
        success: true,
        message: 'Email saved successfully'
      })
    ).setMimeType(ContentService.MimeType.JSON);
    
  } catch (error) {
    // Return error response
    return ContentService.createTextOutput(
      JSON.stringify({ 
        success: false, 
        error: error.toString() 
      })
    ).setMimeType(ContentService.MimeType.JSON);
  }
}

// Optional: Test function to verify it works
function testFunction() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  sheet.appendRow([
    new Date(),
    'test@example.com',
    'test',
    'Test Browser',
    new Date().toISOString(),
    new Date().toISOString()
  ]);
  Logger.log('Test row added successfully!');
}
```

5. **Save the project:**
   - Click the disk icon 💾 OR press Ctrl+S (Cmd+S on Mac)
   - Name it: "Email Capture API"

---

### Step 3: Deploy as Web App

1. Click the **Deploy** button (top right corner, blue button)

2. Click **New deployment**

3. Click the gear icon ⚙️ next to "Select type"

4. Choose **Web app**

5. Fill in the deployment settings:
   - **Description:** "Email capture endpoint"
   - **Execute as:** Me (your email will show)
   - **Who has access:** **Anyone** ← IMPORTANT!

6. Click **Deploy**

7. **Authorization Required** popup will appear:
   - Click "Authorize access"
   - Choose your Google account
   - Click "Advanced" (if it says the app is unverified)
   - Click "Go to Email Capture API (unsafe)" ← Don't worry, it's your own script!
   - Click "Allow"

8. **COPY THE WEB APP URL!**
   - You'll see a URL like: `https://script.google.com/macros/s/AKfycby...long-string.../exec`
   - Click the copy button 📋 OR select and copy it
   - **SAVE THIS URL** - you'll need it in the next step!

9. Click "Done"

---

### Step 4: Test the Script (Optional but Recommended)

Before integrating with your HTML, let's test if it works:

1. In the Apps Script editor, click the **Run** button (▶️)
2. Choose function: **testFunction**
3. Click Run
4. Go back to your Google Sheet
5. You should see a new row with test data!

If you see the test row → Success! Your script works.

---

### Step 5: Update Your HTML File

Now we'll update the HTML file to actually send emails to your Google Sheet.

1. Open `addenda-tracker.html` in a text editor
2. Press Ctrl+F (or Cmd+F) to search for: `handleEmailSignup`
3. Find this section (around line 800):

```javascript
const handleEmailSignup = async (email) => {
    // Store email locally
    localStorage.setItem('user_email', email);
    setIsSignedUp(true);
    setUserEmail(email);
    setShowEmailModal(false);

    // In production, send to Google Sheets
    console.log('📧 User signed up:', email);
    console.log('✅ In production, would save to Google Sheets/Mailchimp');

    // Now proceed with comparison
    await compareDocuments();
};
```

4. **Replace the entire function** with this updated version:

```javascript
const handleEmailSignup = async (email) => {
    // PASTE YOUR GOOGLE SCRIPT URL HERE:
    const GOOGLE_SCRIPT_URL = 'PASTE_YOUR_URL_HERE';
    
    // Store email locally
    localStorage.setItem('user_email', email);
    setIsSignedUp(true);
    setUserEmail(email);
    setShowEmailModal(false);

    // Send to Google Sheets
    try {
        const response = await fetch(GOOGLE_SCRIPT_URL, {
            method: 'POST',
            mode: 'no-cors', // Required for Google Apps Script
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                email: email,
                source: 'addenda_tracker',
                browser: navigator.userAgent,
                firstUseDate: localStorage.getItem('first_used_date') || new Date().toISOString(),
            })
        });
        
        console.log('✅ Email sent to Google Sheets:', email);
        
    } catch (error) {
        console.error('❌ Error saving email to Google Sheets:', error);
        // Continue anyway - don't block the user if storage fails
    }

    // Now proceed with comparison
    await compareDocuments();
};
```

5. **IMPORTANT:** Replace `'PASTE_YOUR_URL_HERE'` with your actual Google Script URL from Step 3!

6. **Save the file**

---

### Step 6: Test the Full Flow

1. Open `addenda-tracker.html` in your browser
2. Upload two PDF files (any PDFs will work for testing)
3. Click "Compare Documents"
4. Results will show
5. **Refresh the page** (this resets your "first use")
6. Upload files again and click "Compare Documents"
7. **Email modal should appear!**
8. Enter a test email (e.g., your own email)
9. Click "Get Access"
10. Open your Google Sheet
11. **You should see a new row with your email!** 🎉

---

## Troubleshooting

### Issue: No row appears in Google Sheet

**Solution 1:** Check the browser console (F12)
- Look for errors
- Make sure you see: "✅ Email sent to Google Sheets"

**Solution 2:** Verify the URL is correct
- Make sure you copied the ENTIRE URL (it's very long!)
- Make sure it ends with `/exec`
- Make sure there are no extra spaces

**Solution 3:** Check Apps Script permissions
- Go back to Apps Script editor
- Click Deploy → Manage deployments
- Make sure "Who has access" is set to "Anyone"

**Solution 4:** Test the script directly
- In Apps Script editor, run the `testFunction()`
- If a test row appears, the script works
- Problem is likely with the URL or HTML code

### Issue: Email modal doesn't appear

**Solution:**
- Clear your browser's Local Storage
- Press F12 → Application tab → Local Storage → Clear
- Refresh and try again

### Issue: "Authorization Required" error

**Solution:**
- This is normal for new scripts
- Click "Advanced"
- Click "Go to Email Capture API (unsafe)"
- Click "Allow"
- Your script will now have permission to write to the sheet

---

## What You Should See

**In Google Sheets:**
| Timestamp | Email | Source | Browser | First_Use_Date | Signup_Date |
|-----------|-------|--------|---------|----------------|-------------|
| 2/3/26 3:45 PM | mike@test.com | addenda_tracker | Mozilla/5.0... | 2/3/26 3:40 PM | 2026-02-03T20:45:00.000Z |

**In Browser Console:**
```
✅ Email sent to Google Sheets: mike@test.com
```

---

## Security Note

**Is this secure?**
- ✅ Your Google Script URL is public but safe
- ✅ Only accepts POST requests with email data
- ✅ No one can read/delete your sheet data
- ✅ Only you (sheet owner) can see the collected emails
- ⚠️ Anyone with the URL can submit data (but that's what we want!)
- ⚠️ Add rate limiting in production to prevent spam

**For production:**
Consider adding CAPTCHA or rate limiting to prevent abuse.

---

## Next Steps

Once this works:
1. ✅ You have a working email capture system!
2. Export emails to CSV: File → Download → CSV
3. Import to Mailchimp/email marketing tool
4. Set up automated welcome email sequence
5. Track conversion from email signup → Fresco demo request

---

## Quick Reference Card

**Your Google Sheet:**
[Link to your sheet - bookmark this!]

**Your Apps Script:**
Apps Script URL: [Your script editor URL]

**Your Web App URL:**
```
https://script.google.com/macros/s/YOUR_LONG_ID_HERE/exec
```

**To add more emails manually:**
Just add a row in the Google Sheet!

**To export emails:**
File → Download → Comma Separated Values (.csv)

**To stop collecting:**
Apps Script → Deploy → Manage deployments → Archive

---

That's it! Your email capture system is now live! 🚀
