# Deploy to Render - 2 Minutes

**Current status:** Landing page is live at http://localhost:8082

**To deploy to permanent hosting (Render):**

1. Go to https://dashboard.render.com
2. Click **"New +"** → **"Static Site"**
3. **EITHER:**
   - Connect your GitHub account and create a repo called `0dte-scanner`
   - Push the code: `cd /home/shado/.openclaw/workspace/products/0dte-scanner && git push`
   
   **OR (simpler - manual upload):**
   - Click "Public Git repository"
   - Enter: `https://github.com/shadowfax-mitch/0dte-scanner` (create this repo first)
   - OR use Render's "Deploy from Zip" if available

4. Settings:
   - Name: `0dte-scanner`
   - Build Command: (leave blank)
   - Publish Directory: `.`
   - Auto-Deploy: Yes

5. Click **"Create Static Site"**

6. Wait 1-2 minutes → Your site will be live at:
   - `https://0dte-scanner.onrender.com`

**Even simpler alternative:** Use Netlify Drop
- Go to https://app.netlify.com/drop
- Drag the `/products/0dte-scanner/` folder
- Done in 30 seconds, live immediately

**File location:** `/home/shado/.openclaw/workspace/products/0dte-scanner/index.html`
