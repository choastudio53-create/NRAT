# ORRIN RAS — Backendless Android Demo

এটি Android ফোনে Android Code Studio/Android IDE দিয়ে খোলার জন্য একটি Java 17 project starter।

## অন্তর্ভুক্ত নিরাপদ ফিচার
- ব্যবহারকারী নিজে Runtime চালু/বন্ধ করেন।
- দৃশ্যমান Android Foreground Service notification।
- Bot token Android Keystore দিয়ে local encryption করে সংরক্ষণ।
- একটি নির্দিষ্ট numeric Telegram Admin Chat ID allowlist।
- শুধু `/help`, `/status`, `/battery` read-only command।
- কোনো camera, microphone, SMS, contacts, file access বা hidden-control feature নেই।
- কোনো boot receiver বা stealth persistence নেই।

## গুরুত্বপূর্ণ
- APK-এর মধ্যে Bot Token hardcode করা হয়নি। অ্যাপ চালু করে temporary demo token নিজে লিখুন।
- Telegram Bot Token গোপন credential। APK থেকে runtime memory/config extraction-এর ঝুঁকি পুরোপুরি দূর হয় না।
- শুধুমাত্র নিজের নিয়ন্ত্রণাধীন demo bot ব্যবহার করুন এবং demonstration শেষে BotFather থেকে token revoke করুন।
- Bot-এর polling (`getUpdates`) চালাতে bot-এর webhook আগে থেকে configured থাকলে polling কাজ নাও করতে পারে। নিজের demo bot-এর webhook configuration পরীক্ষা করুন।
- Android-এর Force Stop, reboot, Doze, vendor battery manager বা network loss service বন্ধ করতে পারে। এই starter auto-start বা reboot persistence দাবি করে না।
- Target SDK 32 রাখা হয়েছে compatibility-oriented starter হিসেবে। Play Store distribution বা নতুন Android release-এর জন্য target SDK ও foreground-service policy update এবং পরীক্ষা প্রয়োজন।

## Project খুলবেন যেভাবে
1. ZIP extract করুন।
2. Android Code Studio থেকে `ORRIN_RAS_Backendless` folder open/import করুন।
3. Gradle sync সম্পন্ন হতে দিন।
4. Build/Run করুন।
5. App-এ temporary demo Bot Token এবং নিজের numeric Admin Chat ID দিন।
6. `START VISIBLE RUNTIME` চাপুন।
7. Telegram থেকে `/help`, `/status`, `/battery` পরীক্ষা করুন।

## Build requirements
- Android Gradle Plugin 8.9.2
- Gradle 8.11.1 বা compatible wrapper/runtime
- JDK 17
- Android SDK Platform 35

যদি Android Code Studio-তে plugin version resolve না হয়, IDE-তে থাকা supported AGP version অনুযায়ী root `build.gradle`-এর version পরিবর্তন করতে হবে।

## সীমাবদ্ধতা
এটি একটি minimal educational demo starter, production-ready remote management product নয়। Service polling এবং command replies network availability-এর ওপর নির্ভরশীল। Device status তথ্য কেবল configured Admin Chat ID-তে পাঠানো হয়।
