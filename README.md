# bhavishya-vedic-privacy<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Privacy Policy for the Bhavishya Vedic Android application.">
<title>Privacy Policy | Bhavishya Vedic</title>
<style>
:root{color-scheme:dark;--bg:#0b0821;--card:#171333;--gold:#f1c40f;--text:#f4f1ff;--muted:#c7c1dc;--line:#393253}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at top,#21164b 0,#0b0821 58%);color:var(--text);font:16px/1.7 Arial, sans-serif;padding:24px}
main{max-width:900px;margin:24px auto;background:rgba(23,19,51,.96);border:1px solid var(--line);border-radius:18px;padding:clamp(22px,5vw,48px);box-shadow:0 18px 60px #0008}
header{text-align:center;border-bottom:1px solid var(--line);padding-bottom:22px;margin-bottom:28px}
h1{color:var(--gold);font-size:clamp(28px,5vw,40px);margin:0 0 8px}
h2{color:#f7d75b;font-size:20px;margin:28px 0 8px}
p,li{color:var(--muted)}
a{color:#f7d75b;overflow-wrap:anywhere}
.small{font-size:14px;color:#aaa2c8}
.notice{border-left:3px solid var(--gold);padding:12px 16px;background:#ffffff09;border-radius:8px}
footer{border-top:1px solid var(--line);margin-top:32px;padding-top:18px;color:#aaa2c8;font-size:14px}
</style>
</head>
<body>
<main>
<header>
<h1>Bhavishya Vedic</h1>
<div><strong>Privacy Policy</strong></div>
<p class="small">Last updated: 25 December 2026</p>
</header>

<p>This Privacy Policy explains how the Bhavishya Vedic mobile application (“App”) handles information when you use it. Please read it before using the App.</p>

<h2>1. Information You Enter</h2>
<p>The App asks you to enter details such as your name, father's name, family/gotra, ancestral village, current village, birthplace village, gender, date of birth and time of birth. These details are used by the App to generate its kundli, matchmaking and related entertainment reports.</p>
<p>Based on the current app implementation, these form details and the bundled Madhya Pradesh village dataset are processed on your device for report generation and village matching. The village-matching process does not send your GPS coordinates or village lookup requests to Supabase. The App does not provide a user account or profile-upload feature in this implementation.</p>

<h2>2. Location Information</h2>
<p>The App requests access to your device location to determine coordinates and support nearby-village matching. Location processing for this matching is performed locally on your device. GPS coordinates are not sent to Supabase for this village lookup. You can control or revoke location permission through your Android device settings; some location-based features may not work without it.</p>

<h2>3. Google Play Billing and Purchase Verification</h2>
<p>The App uses Google Play Billing to unlock the report through the in-app product <strong>kundli_report_once</strong>. Google Play handles the purchase and its payment methods under Google's own terms and privacy policy.</p>
<p>After a purchase, the App sends purchase-verification information to its Supabase Edge Function so the purchase can be checked before the report is unlocked. The verification request includes the product ID, purchase token and order ID (if available). The App's current verification request does not include the personal form fields or GPS coordinates.</p>
<p>For details about how Google handles billing information, please review <a href="https://policies.google.com/privacy" target="_blank" rel="noopener noreferrer">Google's Privacy Policy</a>.</p>

<h2>4. Local Device Storage</h2>
<p>The App may store limited technical values in your device's local browser/app storage, such as a generated device identifier and local village-matching choices, to support app operation and consistent results. These values are stored locally by the App and are not an account profile.</p>

<h2>5. Service Providers and Data Sharing</h2>
<p>The App uses Supabase for server-side Google Play purchase verification. Based on the current implementation, the form details and GPS coordinates used for local report and village matching are not sent to Supabase. We do not sell your personal information. Google Play and Supabase process information as needed to provide their respective services and are subject to their own policies.</p>

<h2>6. Data Retention and Deletion</h2>
<p>Information processed locally may remain in the App's local storage until it is cleared by the App, Android app-data controls, or by uninstalling the App. Purchase records may be retained by Google Play and the purchase-verification service as required for transaction verification, security, accounting or legal obligations. The App does not currently provide an in-app account or profile deletion function.</p>

<h2>7. Children's Privacy and Age Requirement</h2>
<p>The App is intended only for people who are 18 years of age or older. It is not designed for children under 18, and we do not knowingly seek to collect personal information from children.</p>

<h2>8. Security</h2>
<p>We take reasonable steps within the App's design to limit the information transmitted to the services it uses. However, no method of electronic storage or transmission is completely secure. Please avoid entering information you do not wish to use for generating a report.</p>

<h2>9. Entertainment Disclaimer</h2>
<p>Kundli, matchmaking, partner-name, village and marriage-timing outputs are algorithmically generated and are provided for entertainment, cultural interest and general information. They are not guaranteed predictions, certified astrological events, or professional, legal, financial or marriage advice.</p>

<h2>10. Changes to This Policy</h2>
<p>We may update this Privacy Policy when the App's features or applicable requirements change. The updated policy will be published at this page with a revised “Last updated” date.</p>

<h2>11. Contact</h2>
<p>If you have questions or privacy requests about this policy, contact the Bhavishya Vedic app developer through the contact details shown on the App's Google Play Store listing.</p>

<div class="notice"><strong>Important:</strong> This policy describes the current implementation reviewed in the supplied app file. If the app later adds analytics, advertising, cloud storage of report inputs, account registration, or other data collection, this policy should be updated before those features are released.</div>

<footer>© 2026 Bhavishya Vedic. All rights reserved.</footer>
</main>
</body>
</html>
