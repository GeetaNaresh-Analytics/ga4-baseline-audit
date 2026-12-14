# GA4 Baseline & Conversion Rate Optimization (CRO) Audit

**Website:** TSinfo Technologies (`https://tsinfotechnologies.com`)  
**Audit Window:** November 9, 2026 – December 6, 2026 (28 Days)  
**Data Source:** Google Analytics 4 (Default Enhanced Measurement)  

---

## 1. 28-Day Baseline Metrics Summary

During the 28-day pre-implementation window, the property recorded **4,032 total events** across **903 active users**, entirely driven by out-of-the-box GA4 Enhanced Measurement:

| Event Name | Event Count | % of Total Events | Total Users | % of Active Users | Events per User |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `page_view` | 1,201 | 29.79% | 901 | 99.78% | 1.34 |
| `session_start` | 1,049 | 26.02% | 901 | 99.78% | 1.17 |
| `first_visit` | 883 | 21.90% | 883 | 97.79% | 1.00 |
| `user_engagement` | 600 | 14.88% | 375 | 41.53% | 1.66 |
| `scroll` (90% depth) | 291 | 7.22% | 258 | 28.57% | 1.13 |
| `click` (outbound) | 8 | 0.20% | 8 | 0.89% | 1.00 |
| **Total** | **4,032** | **100%** | **903** | **100%** | **4.48** |

---

## 2. Key Diagnostic Insights

1. **97.8% New Visitor Acquisition Ratio:**  
   Out of 903 active users, **883 were first-time visitors (`first_visit`)**. Because nearly all traffic consists of new prospects discovering the brand for the first time, first-impression clarity and above-the-fold trust signals are critical.
2. **Low Engagement Rate (41.5%):**  
   Only **375 out of 903 users** triggered a `user_engagement` event (staying >10 seconds, viewing 2+ pages, or converting). Over half of incoming traffic bounces before meaningfully exploring the site's Microsoft 365 offerings.
3. **71.4% Pre-Footer Drop-Off (`scroll` Analysis):**  
   Only **258 users (28.57%)** scrolled to the 90% page depth marker. Placing primary conversion forms or critical trust guarantees exclusively at the bottom of the page leaves over 70% of visitors unexposed to them.
4. **Zero Internal Conversion Visibility:**  
   The 8 recorded `click` events only capture outbound exits (such as external social links or `wa.me`). Internal consultation buttons, service demo requests, and interactive UI tabs had **zero event tracking**, creating a complete attribution blind spot.

---

## 3. UX & CTA Optimization Recommendations

* **Consolidate Competing CTAs:** Replace the 7+ scattered inline CTA banners (*"Book your assessment"*, *"Discuss a process"*, *"Request a demo"*, *"Book a call"*) with one unified primary action: **"Book a Free Consultation"** in the sticky navigation bar, hero section, and footer.
* **Reduce US Enterprise Buyer Friction:** Move the international (`+91`) WhatsApp button out of the primary hero section and prioritize calendar booking or a short project inquiry form aligned with US Eastern/Pacific business hours.
* **Elevate Above-the-Fold Proof Points:** Place security and ownership guarantees (*"You own 100% of the code"*, *"Data never leaves your Microsoft 365 tenant"*, *"US time-zone overlap"*) directly adjacent to the hero CTA so the 71% of users who don't reach the bottom still see them.
* **Deploy Custom GTM Event Tracking:** Implement a `cta_click` event capturing `cta_text`, `cta_location`, and `page_path` to measure click distribution and Before-vs.-After conversion lift.
