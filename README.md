<div align="center">

# Emirates Aviation Intelligence 2021 to 2025

### Flights, fleet and passenger experience in one interactive report.

**A Power BI-style dashboard on a synthetic aviation workbook: 30,000 flights, 20,000 survey responses and 4,000 maintenance work orders.**

</div>

<p align="center">
  <img src="assets/02-overview.png" alt="Overview page with five KPI cards, a route map from Dubai, a flight trend chart and seat utilisation" width="92%" />
</p>

<p align="center">
  <a href="https://momahmoud02.github.io/emirates/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Synthetic data, as noted below.</sub>
</p>

---

## About the project

This portfolio project turns one aviation workbook into a four-page report that moves from the big picture to the detail behind it: how many flights ran and how on time they were, what the fleet and its maintenance look like, and how passengers rated the journey.

It includes a route map from Dubai, animated charts, and four filters (period, region, airport, aircraft) that update the pages.

> **Data note:** The flight, passenger-feedback and maintenance rows are **synthetic simulations** created for analytics practice. They are not Emirates operational data and the figures are not real Emirates figures. On-time % is the share of flights with status "On Time". Average delay is departure delay. Currency is AED.

> **Trademark note:** Company names and logos belong to their owners. They appear here only to give a personal portfolio sample a recognisable context. There is no affiliation with or endorsement by the company.

## Report at a glance

| | |
| :--- | :--- |
| **Report pages** | 4 (Home, Overview, Operations & Fleet, Passenger Experience) |
| **Filters** | Period, Region, Airport, Aircraft, with Reset |
| **Period** | 2021 to 2025 |
| **Records** | 30,000 flights, 20,000 survey responses, 4,000 work orders |
| **Fleet in the data** | 90 aircraft, 29 destinations |
| **Data type** | Synthetic |

## What the dashboard shows

| Page | Question it answers |
| :--- | :--- |
| **Home** | What is this report and what are the headline numbers? |
| **Overview** | How many flights, how punctual, where do they go, and how did it trend by year? |
| **Operations & Fleet** | What does the fleet look like and what does maintenance cost? |
| **Passenger Experience** | How satisfied are passengers, by class, delay and trip purpose, and what do they raise? |

## Key numbers from the data

| Metric | Value |
| :--- | :--- |
| Flights | 30,000 |
| Passengers | 8.80 M |
| On-time performance | 49.3% overall, from 46.5% in 2021 to 50.4% in 2025 |
| Average departure delay | 19.9 minutes |
| Seat utilisation | 75.0% average seat factor |
| Largest destination region | East Asia & Australasia, 27.6% of flights (Europe 24.0%) |
| Average satisfaction | 3.81 out of 5 (First 4.42, Economy 3.68) |
| Satisfaction by delay | 3.90 on time, 3.74 minor delay, 3.56 major delay |
| Responses naming an issue | 43.0% (8,599 of 20,000) |
| Top feedback categories | Cabin Service 21%, Baggage 17%, Delay 17% |
| Maintenance | 4,000 work orders, 66.9% completed, AED 81.1 M cost |
| Fleet | 90 aircraft: 55 owned, 35 leased, average build year 2017 |

What stands out in this synthetic data: punctuality improved each year, and satisfaction is lower as delays get longer and as cabin class goes down. The gap between the best and worst delay group is small, which is worth testing before drawing conclusions.

## Method

1. **Read and check the workbook.** Row counts and totals were checked against the source before building visuals.
2. **Define the measures.** On-time %, average delay, seat factor, satisfaction and maintenance cost are defined once and reused across pages.
3. **Respect each table's grain.** The maintenance table has no region or airport, so its visuals follow the Year and Aircraft filters only. The page says so.
4. **Design the story.** A Home page leads into three analytical pages, each with KPI cards first and detail below.
5. **Label the data.** Every page footer states that the data is synthetic.

## Pages

| Home | Overview |
| :---: | :---: |
| ![Home](assets/01-home.png) | ![Overview](assets/02-overview.png) |

| Operations & Fleet | Passenger Experience |
| :---: | :---: |
| ![Operations and Fleet](assets/03-operations-fleet.png) | ![Passenger Experience](assets/04-passenger-experience.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`assets/`](assets/) | Screenshots of the four pages. |
| `README.md` | This file. |

---

## الملخص بالعربي

داشبورد بشكل Power BI على داتا طيران **تجريبية** (مش بيانات تشغيل حقيقية)، من 2021 لـ 2025.

- **٤ صفحات:** الرئيسية، نظرة عامة، العمليات والأسطول، تجربة الراكب.
- **فلاتر:** الفترة، المنطقة، المطار، نوع الطيارة، وزرار Reset.
- **أهم الأرقام:** 30,000 رحلة، 8.80 مليون راكب، الالتزام بالمواعيد 49.3% (من 46.5% في 2021 لـ 50.4% في 2025)، ومتوسط رضا الركاب 3.81 من 5.
- **الصيانة:** 4,000 أمر شغل، 66.9% اتنفذ، بتكلفة 81.1 مليون درهم في الداتا.
- **ملاحظة:** رضا الركاب بيقل مع طول التأخير ومع نزول الدرجة (الأولى 4.42 والاقتصادية 3.68).

الداتا محاكاة للتدريب على التحليل، ومفيش أي ارتباط بالشركة.
