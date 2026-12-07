# TeleCloud Web — তোমার Telegram-ই তোমার Cloud Storage

TeleCloud Web হলো সম্পূর্ণ browser-ভিত্তিক একটি web app, যা তোমার **নিজের Telegram account**-কে personal cloud storage হিসেবে ব্যবহার করে। কোনো server নেই, কোনো backend নেই — তোমার browser সরাসরি Telegram-এর সাথে কথা বলে (MTProto protocol, GramJS library দিয়ে), আর সব file জমা থাকে তোমার Telegram-এর **Saved Messages**-এ। তাই storage কার্যত unlimited — Telegram যত জায়গা দেয়, তত।

## যা যা লাগবে: api_id ও api_hash

Telegram-এ login করার জন্য তোমার নিজের **api_id** আর **api_hash** লাগবে। পাওয়া একদম ফ্রি, এক মিনিটের কাজ:

1. Browser-এ যাও: **my.telegram.org**
2. তোমার phone number দিয়ে login করো (Telegram app-এ code আসবে)
3. **API development tools**-এ click করো
4. একটা app তৈরি করো (নাম/platform যা খুশি দিলেই হবে) — তাহলেই **api_id** (একটা সংখ্যা) আর **api_hash** (লম্বা code) পেয়ে যাবে
5. TeleCloud Web-এর প্রথম screen-এ ওই দুটো আর তোমার phone number বসিয়ে **Connect & send code** চাপো → Telegram-এ আসা code দাও → 2FA password থাকলে সেটাও দিতে বলবে

⚠️ api_hash কাউকে দিও না — এটা তোমার app-এর secret। TeleCloud Web এগুলো শুধু তোমার browser-এর local storage-এ রাখে; অন্য কোথাও পাঠায় না।

## কীভাবে চালাবে

**সহজ পথ:** এই folder-এর **index.html** ফাইলটা browser-এ খুললেই চলবে (double-click / file হিসেবে open)।

**ভালো পথ (iPhoneসহ সব device থেকে ব্যবহারের জন্য):** folder-টা ফ্রি **GitHub Pages**-এ host করে দাও — তাহলে একটা link পাবে, যেকোনো device-এর browser থেকে খোলা যাবে:

1. GitHub-এ নতুন একটা repository বানাও (যেমন `telecloud-web`)
2. এই folder-এর সব ফাইল (index.html, bundle.js, README.md) upload করো
3. Repo-র **Settings → Pages**-এ গিয়ে branch থেকে publish চালু করো
4. যে link-টা পাবে (https://তোমার-নাম.github.io/telecloud-web/) সেটাই তোমার personal cloud-এর ঠিকানা — iPhone-এ Safari দিয়ে খুলে "Add to Home Screen" করে নিলে app-এর মতোই ব্যবহার করা যাবে

একবার login করলে session browser-এ থেকে যায় — প্রতিবার code দেওয়া লাগে না। অন্য browser/device-এ প্রথমবার আবার code দিয়ে login করতে হবে। বের হতে চাইলে উপরের **⏻ (logout)** button — session মুছে যাবে।

## Features

- **Upload** — একসাথে অনেক file বাছাই করা যায়, আবার drag & drop-ও চলে; প্রতিটা file-এর আলাদা progress দেখায়
- **2 GB-এর বড় file** — Telegram-এর per-file limit 2 GB; তার চেয়ে বড় file app নিজে থেকেই টুকরো করে (split) আপলোড করে, download-এর সময় আবার এক file হয়ে নামে — তোমাকে কিছু করতে হয় না
- **Gallery ও List view** — ছবি/video-র thumbnailসহ gallery grid, অথবা compact list
- **Folder** — upload-এর সময় folder বাছাই করা যায়, পরে যেকোনো file-এর ⋮ menu থেকে folder বদলানোও যায়। Folder আসলে প্রতিটা file-এর caption-এ লেখা একটা tag — তাই Telegram app খুললেও Saved Messages-এ fileগুলো দেখা যাবে
- **Favourites** — ★ star দিয়ে পছন্দের file আলাদা রাখা যায়
- **Search ও Sort** — নাম দিয়ে খোঁজা; date/size/name অনুযায়ী সাজানো
- **Rename, Move, Delete, Download** — প্রতিটা file-এর ⋮ menu-তেই সব
- **Vault** — "Vault" নামের folder-টা 4-digit PIN দিয়ে lock থাকে (প্রথমবার খুললেই PIN set করতে বলবে)
- উপরে মোট file সংখ্যা আর মোট কত GB জমা হলো তা দেখায়

## সৎ সীমাবদ্ধতা (আগে থেকে জেনে রাখো)

1. **Telegram ছাড়া খোলে এমন public share link সম্ভব নয়।** Saved Messages একদম private জায়গা — server ছাড়া সেখানকার file-এর public link তৈরি করা যায় না। "Copy Telegram link" যে link দেয়, তা শুধু **তোমার নিজের Telegram app-এর ভেতরে** ওই file-টা খুলবে; অন্য কারো কাজে আসবে না।
2. **Phone gallery-র auto-backup এই web version-এ নেই।** Browser থেকে phone-এর gallery নিজে নিজে পড়া যায় না — file তোমাকেই বাছাই করে upload করতে হবে।
3. **Vault-এর PIN শুধুই interface-এর lock, encryption নয়।** PIN এই app-এ file লুকিয়ে রাখে মাত্র; Telegram app খুললে Saved Messages-এ সব file এমনিতেই দেখা যাবে। সত্যিকারের গোপনীয়তার জন্য Telegram-এর উপর ভরসা রাখতে হবে, এই PIN-এর উপর নয়।
4. **Per-file limit 2 GB** (Telegram free account-এর নিয়ম) — বড় file split হয়ে যায় বলে ব্যবহারে বাধা নেই, শুধু download-এর সময় সব টুকরো নামতে একটু বেশি সময় লাগতে পারে।
5. Saved Messages-এ গিয়ে file-গুলোর **caption হাতে edit কোরো না** — folder/star-এর তথ্য caption-এই থাকে, বদলে দিলে app-এ folder/star হারিয়ে যেতে পারে (file নিজে ঠিকই থাকবে)।
6. এই app দিয়ে upload করা হয়নি এমন file-ও (আগে থেকে Saved Messages-এ থাকা document) list-এ দেখা যাবে — সেগুলোও download/delete করা যায়।

## Privacy এক নজরে

- কোনো server নেই — page-টা শুধু static file; data যায় কেবল তোমার browser ↔ Telegram-এর মধ্যে
- api_id, api_hash, session — সব শুধু তোমার browser-এর local storage-এ
- Logout করলে session মুছে যায়; চাইলে browser-এর site data clear করলেও সব মুছবে
