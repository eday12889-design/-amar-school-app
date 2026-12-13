আমার স্কুল — Android ও Windows Local App source
==============================================

ফিচার:
- শিক্ষার্থী, শ্রেণি, পরীক্ষা, বিষয়, নম্বর ও রেজাল্ট
- GPA/গ্রেড, মার্কশিট, প্রিন্ট/PDF
- শিক্ষার্থীর ছবি আপলোড; আইডি কার্ডে ছবি
- ব্যাকআপ JSON export/import
- অফলাইন ব্যবহার; ডেটা লোকাল ব্রাউজার/অ্যাপ স্টোরেজে

গুরুত্বপূর্ণ:
এই ZIP হলো সম্পূর্ণ সোর্স প্রজেক্ট। Android APK ও Windows EXE/installer
তৈরি করতে Android Studio/SDK এবং Windows build environment-এ build করতে হবে।
এখানে তৈরি সোর্স ফাইল সরাসরি ইনস্টলার নয়।

Android (APK) build:
1. Node.js LTS ও Android Studio ইনস্টল করুন।
2. এই ফোল্ডারে Terminal খুলুন:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. Android Studio থেকে Build > Build Bundle(s) / APK(s) > Build APK(s)।
4. তৈরি APK ফোনে ইনস্টল করুন। অ্যাপটি অফলাইনেও চলবে।

Windows installer build (Windows PC-তে):
1. Node.js LTS ইনস্টল করুন।
2. এই ফোল্ডারে Terminal খুলুন:
   npm install
   npm run dist:win
3. dist ফোল্ডারে Amar School Setup installer তৈরি হবে।

শুধু ব্রাউজারে পরীক্ষা:
www/index.html ফাইল Chrome-এ খুলুন।
Android-এ ওয়েব/PWA ইনস্টল করতে ফাইল নয়, HTTPS-এ হোস্ট করা PWA প্রয়োজন;
APK build নির্দেশনাই আসল offline Android app-এর জন্য প্রস্তাবিত।

ডেটা:
তথ্য ডিভাইসের local storage-এ থাকে। নিয়মিত Backup থেকে JSON ফাইল
ডাউনলোড করে নিরাপদ জায়গায় রাখুন। ব্রাউজার/অ্যাপের ডেটা মুছে ফেললে
ব্যাকআপ ছাড়া তথ্য ফেরত পাওয়া যাবে না।
