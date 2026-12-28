# FaceStudio AI — বাংলায় সেটআপ

## আগে যা লাগবে
- Node.js 20 বা তার পরের সংস্করণ
- fal.ai অ্যাকাউন্ট এবং API key: https://fal.ai/dashboard/keys
- Node.js server চালাতে পারে এমন hosting (যেমন Render)

## Local / server setup
1. ZIP extract করো।
2. Terminal-এ project folder খুলে `npm install` চালাও।
3. `.env.example` কপি করে `.env` নামে রাখো।
4. `.env`-এ `FAL_KEY=তোমার_API_KEY` বসাও। API key কাউকে দেবে না।
5. `npm start` চালাও।
6. `http://localhost:3000` খোলো।

## Render-এ deploy করার ধারণা
1. পুরো project GitHub repository-তে upload করো (কখনো `.env` বা API key upload করবে না)।
2. Render-এ New Web Service তৈরি করে repository connect করো।
3. Build Command: `npm install`
4. Start Command: `npm start`
5. Environment Variables-এ `FAL_KEY` নামে key এবং value হিসেবে তোমার fal API key দাও।
6. Deploy শেষ হলে Render URL খুলে পরীক্ষা করো।

## গুরুত্বপূর্ণ
- fal.ai face-swap API: `fal-ai/face-swap`; target/base image ও swap face image আলাদা করে পাঠানো হয়।
- fal.ai usage free হবে এমন নিশ্চয়তা নেই; dashboard-এ বর্তমান pricing/credits দেখে নিও।
- API key কখনো frontend HTML/JavaScript-এ দেবে না।
- Production ব্যবহারে rate limit, login, abuse protection, upload cleanup এবং privacy policy যোগ করা উচিত।
- শুধু নিজের বা স্পষ্ট অনুমতি পাওয়া প্রাপ্তবয়স্ক ব্যক্তির ছবি ব্যবহার করো। কাউকে প্রতারণা বা অপমান করার মতো ভুয়া কনটেন্ট তৈরি কোরো না।
