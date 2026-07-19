# 🔍 User Journey Funnel Analysis

> Analyzing **10,000 user sessions** across 4 funnel stages to identify drop-off points and optimize conversion rates.

---
🔗 [View Live Report](https://docs.google.com/spreadsheets/d/e/2PACX-1vTugZI-NkgTs78Dg6pejMUn_UH5N1HZrel0MyRvG21speGa6z-GRjepvVKrWVQpqw/pubhtml)

![Funnel Chart](funnel_chart.png)
---
## 📋 Project Overview

This project analyzes a complete user journey funnel — from first Visit through Signup, Add to Cart, and Purchase — breaking down performance by device, traffic source, and geography to surface high-impact optimization opportunities.

---

## 🚦 Funnel Overview

| Stage | Users | Drop-off Rate |
|-------|-------|--------------|
| Visit | 7,425 | — |
| Signup | 1,135 | **84.7%** ⚠️ |
| Add to Cart | 782 | 31.1% |
| Purchase | 658 | 15.9% |

> **Biggest leakage point:** Visit → Signup, where 84.7% of visitors leave without signing up.

---

## 📱 Device Performance

| Device | Total Users | Purchases | Purchase Rate |
|--------|------------|-----------|--------------|
| Desktop | 3,272 | 455 | **13.9%** ✅ |
| Tablet | 836 | 44 | 5.3% |
| Mobile | 5,892 | 159 | **2.7%** 🔴 |

> **Key insight:** Mobile drives 59% of traffic but converts **5× worse** than Desktop.

---

## 📣 Traffic Source Performance

| Traffic Source | Total Users | Purchases | Purchase Rate |
|---------------|------------|-----------|--------------|
| Email | 1,018 | 165 | **16.2%** ✅ |
| Direct | 985 | 104 | 10.6% |
| Organic Search | 2,992 | 220 | 7.4% |
| Referral | 512 | 32 | 6.3% |
| Paid Ads | 2,524 | 105 | 4.2% |
| Social Media | 1,969 | 32 | **1.6%** 🔴 |

> **Best channel:** Email at 16.2% — **10× better** than Social Media.

---

## 🌍 Location Performance

| Location | Total Users | Purchases | Purchase Rate |
|----------|------------|-----------|--------------|
| Australia | 724 | 58 | **8.0%** ✅ |
| USA | 2,500 | 163 | 6.5% |
| India | 2,958 | 192 | 6.5% |
| Germany | 806 | 52 | 6.5% |
| UK | 1,228 | 79 | 6.4% |
| Brazil | 495 | 30 | 6.1% |
| Singapore | 589 | 35 | 5.9% |
| Canada | 700 | 49 | 7.0% |

---

## 💡 Key Findings

1. **84.7% drop at Visit → Signup** — The signup form is the single biggest conversion barrier.
2. **Mobile converts 5× worse than Desktop** — Despite being 60% of traffic, mobile UX is broken.
3. **Email is the highest-converting channel** at 16.2% — far ahead of any other source.
4. **Social Media converts at only 1.6%** — Paid social spend has extremely poor ROI.
5. **Cart → Purchase drop of 15.9%** — Trust and pricing transparency are likely blockers.

---

## 🛠️ Fix Recommendations

| # | Problem | Fix | Expected Impact |
|---|---------|-----|----------------|
| 1 | 84.7% drop at Visit → Signup | Reduce signup form to 3 fields only | +15% more signups |
| 2 | Mobile converts 5× worse than Desktop | Redesign checkout for mobile screens | +20% mobile conversions |
| 3 | Social Media traffic converts at 1.6% | Stop paid social ads, invest in Email campaigns | Save ad budget, improve ROI |
| 4 | Cart → Purchase drop of 15.9% | Add trust badges and show price upfront | +10% purchase completions |
| 5 | Email traffic converts best at 16.2% | Scale email marketing campaigns | 2× revenue from existing users |

---

## 🏆 Top Recommendation

> **Fix the mobile checkout experience.**
>
> 60% of all traffic comes from mobile, but it converts 5× worse than desktop. Redesigning the mobile checkout flow is the single highest-impact change available — no additional traffic needed, just better conversion of existing visitors.

---

## 📂 Dataset

The raw data (`funnel_data` sheet) contains **10,000 user records** with the following fields:

| Column | Description |
|--------|-------------|
| `user_id` | Unique user identifier |
| `event` | Entry event type |
| `device` | Device type (Desktop / Mobile / Tablet) |
| `location` | Country |
| `traffic_source` | Acquisition channel |
| `date` | Session date |
| `stage_reached` | Deepest funnel stage reached |

---

## 🗂️ File Structure

```
├── User_Journey_Funnel_Analysis.xlsx
│   ├── funnel_data          # Raw session data (10,000 rows)
│   ├── Funnel Drop-off Analysis
│   ├── Device Analysis
│   ├── Traffic Source Analysis
│   ├── Location Analysis
│   ├── Fix Recommendation
│   └── Summary
├── funnel_chart.png         # Funnel visualization
└── README.md
```

---

*Analysis based on a sample of 10,000 user sessions.*
