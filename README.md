# TeleCloud Web — তোমার Telegram-ই তোমার Cloud Storage

TeleCloud Web হলো সম্পূর্ণ browser-ভিত্তিক একটি web app, যা তোমার **নিজের Telegram account**-কে personal cloud storage হিসেবে ব্যবহার করে। কোনো server নেই, কোনো backend নেই — তোমার browser সরাসরি Telegram-এর সাথে কথা বলে (MTProto protocol, GramJS library দিয়ে), আর সব file জমা থাকে তোমার Telegram-এর **Saved Messages**-এ (চাইলে নিজের যেকোনো group/channel-কেও storage হিসেবে বাছাই করা যায়)। তাই storage কার্যত unlimited — Telegram যত জায়গা দেয়, তত।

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
2. এই folder-এর সব ফাইল (index.html, bundle.js, manifest.webmanifest, sw.js, icon গুলো, README.md) upload করো
3. Repo-র **Settings → Pages**-এ গিয়ে branch থেকে publish চালু করো
4. যে link-টা পাবে (https://তোমার-নাম.github.io/telecloud-web/) সেটাই তোমার personal cloud-এর ঠিকানা

একবার login করলে session browser-এ থেকে যায় — প্রতিবার code দেওয়া লাগে না। অন্য browser/device-এ প্রথমবার আবার code দিয়ে login করতে হবে। বের হতে চাইলে উপরের **⏻ (logout)** button — session মুছে যাবে।

### 📱 App হিসেবে install (PWA) — V2-তে নতুন

GitHub Pages-এর মতো https link থেকে খুললে TeleCloud Web ফোনে **আসল app-এর মতো install** করা যায় — home screen-এ icon আসবে, browser-এর address bar ছাড়া পুরো screen-এ খুলবে:

- **iPhone (Safari):** link-টা Safari-তে খোলো → নিচের **Share (⬆)** button → **Add to Home Screen** → Add। Home screen-এ "TeleCloud" icon এসে যাবে।
- **Android (Chrome):** link-টা Chrome-এ খোলো → ⋮ menu → **Install app / Add to Home screen** → Install।

আরেকটা সুবিধা: একবার খোলার পর app-এর খোলসটা (shell) ফোনে cache হয়ে থাকে — **internet না থাকলেও app খুলবে আর সর্বশেষ sync হওয়া file-এর list দেখাবে** (উপরে "offline" লেখা bannerসহ, যাতে বোঝা যায় এটা পুরনো list)। Offline অবস্থায় upload/download করা যাবে না — শুধু list দেখা যাবে।

> খেয়াল রেখো: PWA install আর offline সুবিধা শুধু http/https link থেকে খুললেই কাজ করে; folder থেকে file হিসেবে খুললে (file://) এগুলো ছাড়াই বাকি সব feature ঠিকঠাক চলবে।

## Features

- **Upload** — একসাথে অনেক file বাছাই করা যায়, আবার drag & drop-ও চলে; প্রতিটা file-এর আলাদা progress দেখায়
- **2 GB-এর বড় file** — Telegram-এর per-file limit 2 GB; তার চেয়ে বড় file app নিজে থেকেই টুকরো করে (split) আপলোড করে, download-এর সময় আবার এক file হয়ে নামে — তোমাকে কিছু করতে হয় না
- **Gallery ও List view** — ছবি/video-র thumbnailসহ gallery grid, অথবা compact list
- **Folder** — upload-এর সময় folder বাছাই করা যায়, পরে যেকোনো file-এর ⋮ menu থেকে folder বদলানোও যায়। Folder আসলে প্রতিটা file-এর caption-এ লেখা একটা tag — তাই Telegram app খুললেও Saved Messages-এ fileগুলো দেখা যাবে
- **Favourites** — ★ star দিয়ে পছন্দের file আলাদা রাখা যায়
- **Search ও Sort** — নাম দিয়ে খোঁজা; date/size/name অনুযায়ী সাজানো
- **Rename, Move, Delete, Download** — প্রতিটা file-এর ⋮ menu-তেই সব
- উপরে মোট file সংখ্যা আর মোট কত GB জমা হলো তা দেখায়

### V2-র নতুন professional features

- 🔐 **আসল encrypted Vault (AES-GCM encryption)** — Vault folder-এ upload করা file browser-এই **encrypt হয়ে তারপর** Telegram-এ ওঠে। Key তৈরি হয় তোমার দেওয়া **passphrase** থেকে (PBKDF2 দিয়ে) — key কোথাও save থাকে না, শুধু যতক্ষণ Vault খোলা আছে ততক্ষণ memory-তে থাকে। এমনকি file-এর আসল নামটাও encrypted অংশের ভেতরে থাকে — Telegram-এর দিকে তাকালে শুধু "🔒 Encrypted file" লেখা দেখা যাবে। Download/player-এর সময় browser-এই decrypt হয়।
  - ⚠️ **সবচেয়ে জরুরি সতর্কবার্তা: passphrase ভুলে গেলে encrypted Vault file চিরদিনের জন্য হারিয়ে যাবে।** Key কারো কাছেই নেই — TeleCloud-এর কাছেও না, Telegram-এর কাছেও না। কোনো "forgot password" নেই। Passphrase-টা কোথাও নিরাপদে লিখে রাখো।
  - Passphrase কমপক্ষে 6 অক্ষরের হতে হবে; লম্বা ও অদ্ভুত passphrase মানেই শক্তিশালী encryption।
  - **পুরনো V1 file:** V1-তে PIN দিয়ে রাখা Vault fileগুলো আগের মতোই PIN দিয়ে খুলবে (ওগুলো encrypted নয় — শুধু interface-এ লুকানো)। নতুন upload থেকে সব Vault file encrypted হবে।
- ⏸ **Pause/Resume সহ transfer** — upload/download চলার সময় যেকোনো transfer **Pause** করে আবার **Resume** করা যায়; মাঝপথে কোনো টুকরো (chunk) fail হলে app নিজে থেকেই কয়েকবার আবার চেষ্টা করে (retry), Telegram-এর "একটু অপেক্ষা করো" (flood wait) নির্দেশও নিজে সামলায়। Fail হয়ে থেমে গেলে **Retry** চাপলে যেখানে থেমেছিল সেখান থেকেই আবার শুরু হয়।
  - সীমা: এই resume শুধু **একই session-এর ভেতরে** কাজ করে — browser tab বন্ধ করে ফেললে বা page reload করলে চলমান transfer আবার গোড়া থেকে শুরু হবে (browser-এ File ধরে রাখা আর Telegram-এর upload state save করে রাখা সম্ভব নয়)।
- ▶ **Built-in player / viewer** — video বা audio file-এর ▶ button চাপলেই app-এর ভেতরেই player খুলে যায়; ছবিতে চাপলে বড় করে দেখা যায়, ⏮ ⏭ দিয়ে আগের/পরের ছবিতে যাওয়া যায় (slideshow)। Player প্রথমে Telegram থেকে file-টা download করে (progress দেখায়), তারপর চালায় — বড় video-তে পুরোটা নামা পর্যন্ত একটু অপেক্ষা করতে হবে।
- 👥 **Shared folder (storage home বাছাই)** — উপরের **⚙ Settings** থেকে storage হিসেবে Saved Messages-এর বদলে তোমার নিজের যেকোনো **group বা channel** (যেখানে তুমি post করতে পারো) বাছাই করা যায়। তাহলে সেই chat-টাই হবে cloud folder — পরিবার বা team-এর সবাই মিলে একই জায়গায় file রাখা ও দেখার জন্য।
  - ⚠️ group/channel-এ রাখা file **সেই chat-এর সব member দেখতে পাবেন** — এটাই এই feature-এর উদ্দেশ্য। ব্যক্তিগত file-এর জন্য Saved Messages-ই ব্যবহার কোরো।
  - Settings থেকে যেকোনো সময় আবার Saved Messages-এ ফিরে যাওয়া যায়; প্রতিটা storage-র file list আলাদা।
- 📱 **PWA install ও offline list** — উপরের install অংশটা দেখো।

## সৎ সীমাবদ্ধতা (আগে থেকে জেনে রাখো)

1. **Telegram ছাড়া খোলে এমন public share link সম্ভব নয়।** Saved Messages একদম private জায়গা — server ছাড়া সেখানকার file-এর public link তৈরি করা যায় না। "Copy Telegram link" যে link দেয়, তা শুধু **Telegram app-এর ভেতরে** ওই file-টা খুলবে।
2. **Phone gallery-র auto-backup এই web version-এ নেই।** Browser থেকে phone-এর gallery নিজে নিজে পড়া যায় না — file তোমাকেই বাছাই করে upload করতে হবে।
3. **Vault passphrase ভুলে গেলে encrypted file আর কখনোই ফেরত পাওয়া যাবে না** — উপরের সতর্কবার্তাটা আবার পড়ো। আর V1-এর PIN-wala Vault file encrypted নয়, শুধু এই app-এর interface-এ লুকানো থাকে; Telegram app খুললে সেগুলো এমনিতেই দেখা যাবে।
4. **Transfer resume শুধু একই session-এ** — tab বন্ধ/reload হলে চলমান upload/download গোড়া থেকে শুরু হবে (উপরে ব্যাখ্যা করা আছে)।
5. **Per-file limit 2 GB** (Telegram free account-এর নিয়ম) — বড় file split হয়ে যায় বলে ব্যবহারে বাধা নেই, শুধু download-এর সময় সব টুকরো নামতে একটু বেশি সময় লাগতে পারে। Player-এ বড় video চালাতেও পুরো file-টা আগে নামতে হয়।
6. Storage chat-এ গিয়ে file-গুলোর **caption হাতে edit কোরো না** — folder/star/encryption-এর তথ্য caption-এই থাকে, বদলে দিলে app-এ folder/star হারিয়ে যেতে পারে (file নিজে ঠিকই থাকবে; encrypted file-এর caption বদলালেও ভেতরের data ঠিক থাকে, শুধু app সেটাকে Vault file হিসেবে চিনতে পারবে না)।
7. এই app দিয়ে upload করা হয়নি এমন file-ও (storage chat-এ আগে থেকে থাকা document) list-এ দেখা যাবে — সেগুলোও download/delete করা যায়।

## Privacy এক নজরে

- কোনো server নেই — page-টা শুধু static file; data যায় কেবল তোমার browser ↔ Telegram-এর মধ্যে
- api_id, api_hash, session — সব শুধু তোমার browser-এর local storage-এ
- Vault-এর encryption key শুধু browser-এর memory-তে থাকে, passphrase কোথাও save হয় না (শুধু passphrase ঠিক আছে কিনা যাচাই করার একটা check-value থাকে)
- Logout করলে session মুছে যায়; চাইলে browser-এর site data clear করলেও সব মুছবে
