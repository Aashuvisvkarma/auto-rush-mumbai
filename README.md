# Auto Rush: Mumbai 3D — Upload & Earning Guide

Ye folder 100% upload-ready hai! Ismein external CDN nahi hai, mobile touch controls included hain, aur CrazyGames / Poki SDK ad hooks (`window.AdBridge`) pehle se wired hain.

## Files Included
- `auto-rush-mumbai-upload.zip` — Seedha **itch.io / CrazyGames / Yandex Games** par drag-and-drop upload karne ke liye (`index.html` root par hai)
- `index.html` — Complete standalone 3D WebGL game
- `cover-1280x720.jpg` — CrazyGames / Poki / Social cover banner
- `cover-630x500.jpg` — itch.io recommended cover image

## Copy-Paste Listing Details
- **Title:** Auto Rush: Mumbai 3D
- **Short Tagline:** Dodge decorated trucks, collect Cutting Chai boost & rack up the highest Mumbai auto meter fare!
- **Genre:** Racing / Endless Runner / Arcade / 3D
- **Tags:** `3d`, `racing`, `endless`, `india`, `mumbai`, `traffic`, `mobile-friendly`, `html5`
- **Controls:**
  - Desktop: `A/D` or `←/→` Steer · `W/↑` Gas · `S/↓` Brake · `SPACE` Chai Boost · `H` Horn · `C` Camera · `P` Pause
  - Mobile: Drag/Swipe left-right anywhere on screen or tap on-screen buttons

## Kahan Upload Karke Earning Karni Hai?

### 1. itch.io (Sabse Easy, 2 Minute Mein Live)
1. https://itch.io/developers par free account banao → **Upload new project**
2. **Kind of project:** `HTML`
3. **Upload files:** `auto-rush-mumbai-upload.zip` upload karo → check ✅ **This file will be played in the browser**
4. **Embed options:** Viewport `1280 × 720`, check ✅ **Mobile friendly** & ✅ **Fullscreen button**
5. **Cover Image:** `cover-630x500.jpg` upload karo
6. **Pricing:** `$0 or donate` (tips/earning chalu ho jayegi) → **Save & Publish**

### 2. CrazyGames (Best Web Ad Revenue Share)
1. https://developer.crazygames.com par sign up karo → **Submit a game**
2. `auto-rush-mumbai-upload.zip` upload karo aur `cover-1280x720.jpg` thumbnail lagao
3. Submit karne ke baad CrazyGames portal SDK automatically detect ho jayega (`AdBridge` pehle se `midgame` aur `rewarded` **Watch Ad → Revive 1×** hooks ke saath ready hai!)
4. Note: Agar CrazyGames SDK `<script>` add karne ko kahe, to `index.html` ke `<head>` mein unka official `<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>` tag paste kar dena — baaki code pehle se connected hai.

### 3. Apni Free Live Website (Netlify Drop)
1. https://app.netlify.com/drop par jao
2. Poora `auto-rush-mumbai` folder ya `auto-rush-mumbai-upload.zip` drag-and-drop karo
3. 10 seconds mein tumhe live `https://...netlify.app` link mil jayega jise WhatsApp/Instagram/YouTube par share kar sakte ho!
