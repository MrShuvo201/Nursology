# NursiHub 2.0 — অনলাইন সার্ভার চালুর পরবর্তী ধাপ

বর্তমান ZIP-এ Supabase-এর ডেটাবেস কাঠামো ও নিরাপত্তা নীতির SQL প্রস্তুত করা হয়েছে। কিন্তু আপনার নামে Supabase project তৈরি বা live app connection করা হয়নি। সেটি করতে আপনার নিজের project URL এবং anon/public key প্রয়োজন হবে। `service_role` key কখনো দেবেন না।

## ১. Supabase Project তৈরি

1. Supabase-এ নিজের অ্যাকাউন্ট খুলে New project নির্বাচন করুন।
2. Project name দিন `nursihub`। শক্তিশালী Database password দিন এবং নিরাপদ জায়গায় রাখুন।
3. Project তৈরি হলে SQL Editor খুলুন।
4. ZIP-এর `supabase-schema.sql` ফাইলের সম্পূর্ণ SQL কপি করে SQL Editor-এ Run করুন।
5. Table Editor-এ `profiles`, `question_bank`, `quiz_attempts` তৈরি হয়েছে কি না দেখুন।

## ২. Authentication

1. Authentication → Providers থেকে Email চালু করুন।
2. শুরুতে Email OTP / Magic Link ব্যবহার করা সহজ।
3. Authentication → Users থেকে নিজের অ্যাকাউন্ট তৈরি করুন।
4. Users তালিকা থেকে নিজের User UID কপি করুন।
5. SQL Editor-এ চালান:

```sql
update public.profiles
set role = 'admin'
where id = 'এখানে-নিজের-UID';
```

নিজের UID ছাড়া অন্য কাউকে Admin করবেন না। অ্যাপের ফর্ম থেকে role পরিবর্তনের সুবিধা দেওয়া যাবে না।

## ৩. App-এর সাথে সংযোগ

পরবর্তী কোড ইন্টিগ্রেশনের জন্য প্রয়োজন হবে:

- Supabase Project URL
- Supabase anon/public key

এগুলো Project Settings → API থেকে পাওয়া যায়। `service_role` key নয়।

## ৪. অনলাইন হওয়ার পর যে কাজগুলো করতে হবে

- Email OTP / password login ও logout
- Profile তৈরি/আপডেট
- Local progress থেকে cloud-এ নিরাপদ sync
- Question bank admin CRUD
- প্রশ্নের verified/published workflow
- Attempt/result save ও global leaderboard
- Admin-only access control
- RLS policy, cross-account isolation ও mobile browser testing

## ৫. Privacy ও নিরাপত্তা

- শিক্ষার্থীর নাম, কলেজ, রোল ও ফলাফল ব্যক্তিগত তথ্য। প্রকাশ্য leaderboard চালু করার আগে শিক্ষার্থীর সম্মতি ও privacy notice লাগবে।
- Admin role কেবল database থেকে নির্ধারণ করতে হবে।
- Browser code-এ কখনো service_role key রাখা যাবে না।
- SQL schema চালানোর পর বাস্তব ব্যবহারকারীর অ্যাকাউন্ট দিয়ে RLS পরীক্ষা না করে production-এ প্রকাশ করবেন না।
