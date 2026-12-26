# ঘরের হিসাব | Ghorer Hisab (BDT)

A single-file, zero-dependency house construction and tin-shed estimation web app designed for **GitHub Pages** (`index.html`), with **Bangla / English** switching, **BDT (`৳`)** pricing, per-section **Submit** buttons with `localStorage` persistence, and empty-by-default input fields.

বাংলা ও ইংরেজি ভাষায় ব্যবহারযোগ্য একটি স্বয়ংসম্পূর্ণ ঘর ও বিল্ডিং হিসাবের ওয়েব অ্যাপ। এটি সরাসরি **GitHub Pages**-এ `index.html` হিসেবে প্রকাশ করা যায় এবং প্রতিটি সেকশনে **সাবমিট** করলে তথ্য ব্রাউজারে সংরক্ষিত থাকে।

---

## Features / বৈশিষ্ট্যসমূহ

- **Separate Section Tabs / আলাদা সেকশন বাটন:** Base (বেইজ), Column (কলাম), Beam (বিম), Slab (ছাদ), Brick & Block (ইট ও ব্লক), Tin-Shed (টিনসেট ঘর), and Full Summary (পূর্ণাঙ্গ সামারি)।
- **Submit & Persist / সাবমিট ও সংরক্ষণ:** Every section has its own **Submit** button and saves values in `localStorage` so switching tabs does not wipe your inputs.
- **Blank Inputs by Default / খালি ইনপুট ঘর:** No pre-filled/auto values—users enter their own measurements and market rates.
- **Concrete & Rebar Breakdown / রড, রিং ও কংক্রিট হিসাব:** Calculates rebar length/weight (`kg/m = d² / 162`), stirrups/rings, cement bags, sand (`cft`), and stone/khoa (`cft`) using dry volume (`1.54×`) and mix ratios (`1:2:4`, `1:1.5:3`).
- **Brick & Block Sizing / ইট ও ব্লকের আলাদা সাইজ:** Supports standard bricks (`9.5" × 4.5" × 2.75"`), `6"`/`4"` blocks, and custom dimensions with opening deductions.
- **Bilingual & BDT / বাংলা-ইংরেজি ও BDT (`৳`):** Instant language toggle, clipboard copy, and print/PDF support.

---

## GitHub Pages Deployment / গিটহাবে প্রকাশের নিয়ম

1. Create a new repository named `ghorer-hisab` on GitHub.
2. Upload your `index.html` (and this `README.md`) to the root branch.
3. Go to **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Open `https://<your-username>.github.io/ghorer-hisab/`.

---

## Project Structure / ফাইল কাঠামো

```text
ghorer-hisab/
├── index.html
└── README.md
```

---

## Disclaimer / সতর্কতা

Estimates are for planning purposes only. Always verify structural dimensions, rebar schedules, mix ratios, and local rates with a licensed civil engineer before construction.

---

## Developer / ডেভেলপার

**Mojnu Mia (মজনু মিয়া)**
