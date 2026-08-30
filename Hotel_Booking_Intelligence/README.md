# Hotel Booking Intelligence & Cancellation Analytics

Power BI portfolio project focused on hotel booking demand, cancellation behaviour, guest patterns, pricing, room allocation and operational insights.

## Project Overview

This project transforms a public hotel booking dataset into a compact business intelligence solution designed for management-level analysis and portfolio presentation.

The report is built around three analytical areas:

1. **Executive Overview**
2. **Guest & Booking**
3. **Rooms & Revenue**

The dashboard combines Power Query data preparation, DAX measures, interactive filtering and business-focused visual storytelling.

## Dashboard Preview

### Executive Overview

![Executive Overview](screenshots/executive_overview.png)

Key metrics and insights include:

- Total Bookings
- Cancellation Rate
- Average ADR
- Average Lead Time
- Repeat Guest Rate
- Weekly Booking Demand vs Cancellations
- Hotel Mix
- Cancellation Rate by Market Segment
- Executive-level booking and cancellation insights

---

### Guest & Booking

![Guest & Booking](screenshots/guest_booking.png)

This page focuses on guest behaviour and booking characteristics:

- Repeat Guest Rate
- Average Lead Time
- Average Adults per Booking
- Average Children per Booking
- Average Special Requests
- Customer Type Mix
- Cancellation Rate by Customer Type
- Repeat Guest Rate by Customer Type
- Average Stay Pattern by Hotel
- Average Lead Time by Market Segment

---

### Rooms & Revenue

![Rooms & Revenue](screenshots/rooms_revenue.png)

This page focuses on room allocation, pricing and booking operations:

- Average ADR
- Average Booking Changes
- Average Special Requests
- Average Parking Spaces
- Average ADR by Assigned Room Type
- Cancellation Rate by Deposit Type
- Bookings by Distribution Channel
- Average ADR by Market Segment
- Average Special Requests by Room Type

## Business Questions

The report is designed to answer questions such as:

- How large is hotel booking demand and how much of it is cancelled?
- Which hotel type has the largest share of bookings?
- Which market segments show the highest cancellation risk?
- How does booking lead time vary across customer and market segments?
- Which customer types are more likely to cancel or return?
- How do City and Resort Hotels differ in stay patterns?
- How does ADR vary across room types and market segments?
- Which deposit types are associated with higher cancellation rates?
- Which distribution channels generate the most bookings?

## Tools & Technologies

- **Power BI Desktop**
- **Power Query**
- **DAX**
- **Data Modeling**
- **Interactive Slicers & Navigation**
- **Custom Power BI Theme**
- **GitHub Portfolio Documentation**

## Data Preparation

The dataset was cleaned and transformed in Power Query before analysis.

Important preparation steps included:

- promoting the first row to column headers,
- applying appropriate data types,
- correcting locale handling for decimal fields such as `adr`,
- preparing fields for KPI calculations and visual analysis.

For example, the ADR field is converted using an English-US locale so decimal values are interpreted correctly.

## Example DAX Measures

```DAX
Total Bookings =
COUNTROWS('hotel_booking_full')
```

```DAX
Cancellation Rate =
DIVIDE(
    SUM('hotel_booking_full'[is_canceled]),
    [Total Bookings]
)
```

```DAX
Average ADR =
AVERAGE('hotel_booking_full'[adr])
```

```DAX
Repeat Guest Rate =
DIVIDE(
    SUM('hotel_booking_full'[is_repeated_guest]),
    [Total Bookings]
)
```

```DAX
Avg Lead Time =
AVERAGE('hotel_booking_full'[lead_time])
```

Additional measures and project notes are stored in the `docs/` folder.

## Repository Structure

```text
Hotel_Booking_Intelligence/
│
├── Hotel_Booking_Intelligence.pbix
├── Hotel_Booking_Light_theme.json
│
├── docs/
│   └── dax_measures.md
│
└── screenshots/
    ├── executive_overview.png
    ├── guest_booking.png
    └── rooms_revenue.png
```

## Dataset

Public dataset:

**Hotel Booking Dataset — Kaggle**  
https://www.kaggle.com/datasets/mojtaba142/hotel-booking

The dataset contains hotel booking, guest, room, pricing, cancellation, market segment, distribution channel and operational variables.

## Portfolio Focus

This project is presented as a **Business Intelligence case study**, not only as a visualization exercise.

The main focus is on:

- KPI design
- business-oriented analysis
- cancellation analytics
- booking behaviour
- pricing analysis
- operational insights
- clear dashboard navigation
- recruiter-friendly report design

## Future Improvements

Potential extensions include:

- cancellation-risk prediction using Python / machine learning,
- estimated revenue analysis,
- drill-through pages for selected segments or room types,
- dedicated tooltip pages,
- deeper time-series analysis,
- Python / ML outputs consumed by Power BI through CSV, SQL or API layers.

## Author

Portfolio project developed as part of a broader analytics portfolio covering Power BI, data analytics, automation and applied AI.
