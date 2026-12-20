# HBS ভোটার তথ্য কেন্দ্র

বাংলা ভাষার responsive voter-list PDF search prototype.

## বর্তমান সংস্করণ
- ব্রাউজারে PDF নির্বাচন করে embedded/selectable text পড়া।
- পড়া পৃষ্ঠাগুলোর লেখায় বাংলা/ইংরেজি শব্দ ও অঙ্ক মিলিয়ে খোঁজা।
- ফলাফলে PDF পৃষ্ঠা নম্বর ও সংশ্লিষ্ট পৃষ্ঠার লেখা দেখানো।
- PDF ফাইলটি ব্রাউজারের ভেতরেই প্রসেস হয়; এই prototype কোনো সার্ভারে PDF পাঠায় না।

## সীমাবদ্ধতা
- স্ক্যান করা/image-only PDF-এর জন্য বাংলা OCR এখনো যুক্ত হয়নি।
- এখনো একেকজন ভোটারের নির্ভুল structured record/card তৈরি হয় না।
- OCR বা layout parsing যোগ করার আগে নমুনা PDF-এর গঠন পরীক্ষা ও ফলাফল যাচাই প্রয়োজন।
- এটি কোনো সরকারি সেবা বা সরকারি ডেটাবেজ নয়।

## Privacy
এই repository public। এখানে কোনো আসল ভোটার PDF, ভোটারের ব্যক্তিগত তথ্য, password, API key বা database export commit করবেন না। বাস্তব ভোটার তথ্য ব্যবহারের আগে অনুমোদিত উৎস, আইনগত ভিত্তি, private storage, login/access control এবং audit log স্থাপন করতে হবে।


## প্রকাশনা
GitHub Pages-এর Source হিসেবে GitHub Actions নির্বাচন করা হয়েছে। `.github/workflows/pages.yml` দিয়ে `main` branch-এর পরিবর্তন স্বয়ংক্রিয়ভাবে প্রকাশ করা হবে।
