# Android Play Store + AdMob Build Guide (Auto Rush: Mumbai 3D)

Is game ko **Android APK / AAB** bana kar **Google Play Store** par publish karke **AdMob** se earn karne ke liye simple steps:

## Prerequisites (Apne PC / Laptop par)
1. **Node.js 18+** & **Android Studio** install karo
2. **Google Play Console** account banao (one-time \$25 fee)
3. **Google AdMob** account banao → App add karo → **Interstitial** + **Rewarded** Ad Unit IDs copy karo

## Step 1: Android Project Generate Karo
```bash
cd android-setup
npm install
npx cap add android
npx cap sync android
```

## Step 2: AdMob Plugin (Optional Earning Upgrade)
```bash
npm install @capacitor-community/admob
npx cap sync android
```
`index.html` mein **`window.AdMobBridge`** pehle se hooked hai:
- `window.AdMobBridge.showInterstitial()` → Restart par interstitial ad dikhayega
- `window.AdMobBridge.showRewarded()` → Game Over par **Watch Ad • Revive (1×)** reward dega

## Step 3: Signed `.aab` Build & Play Store Upload
1. Run `npx cap open android` (Android Studio khulega)
2. Menu: **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)**
3. Play Console par naya app banao:
   - **Privacy Policy URL:** `https://aashuvisvkarma.github.io/auto-rush-mumbai/privacy.html`
   - **Feature Graphic (1024×500):** `../cover-1280x720.jpg` ko resize karke lagao
   - **`.aab`** file upload karo → Review submit karo!
