# Egypt Used Cars Market | Power BI Dashboard

This interactive report explores Egypt's used-car market. The project post describes turning raw market data into a dashboard for exploring prices, vehicle mix, mileage, locations, and listings.

## Data preparation

The LinkedIn post describes a Power Query workflow to remove duplicates, organize columns, handle missing values, clean price and mileage fields, extract model year from listing titles, and categorize transmission from vehicle features. Transmission cases without enough information are marked `Not Specified`.

The project adds `Has_AC`, `Has_PowerSteering`, `Has_RemoteControl`, and `Ad_ID` fields, and uses DAX to create dashboard KPIs.

## What the dashboard shows

- Car prices, makes, mileage, selling locations, and transmission types
- A map of Egypt showing listing locations using latitude and longitude

## Results reported in the post

- More than 24,000 listings
- Nissan Sunny was the most common model, with 694 listings; Hyundai had the most listings by make
- Silver cars were 20.15% of listings; automatic cars were about 58%
- Average price: about EGP 991.66 thousand
- Average mileage: about 157.6 thousand km
- Average age: about 12.87 years

These figures are reported in the [LinkedIn project post](https://www.linkedin.com/posts/amrsaberkhafagy_powerbi-dataanalysis-dataanalytics-ugcPost-7502295415661395968-m3AP/), not recalculated here.

## Open the report

Download `Egypt-Used-Cars-Market-PowerBI.pbix` from this repository and open it in Microsoft Power BI Desktop.
