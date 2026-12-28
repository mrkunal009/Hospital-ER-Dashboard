# Hospital Emergency Room Analytics Dashboard

A four-page Power BI dashboard redesign focused on emergency-room
workload, patient flow, waiting times, satisfaction, referrals, and
patient demographics.

> **Project attribution:** The source project documentation describes
> this as a redesign of an existing dashboard. Add the original
> creator's name and source link here before publishing, if applicable.
> Clearly distinguish your redesign work from the original work.

## Project Overview

The report analyzes a sample hospital emergency-room dataset covering
**1 April 2023 to 30 October 2024**, containing **9,216 patient
records**. It was developed in Microsoft Power BI Desktop using Power
Query, DAX measures, calculated columns, and a date table.

## Dashboard Pages

  -----------------------------------------------------------------------
  Page                                Purpose
  ----------------------------------- -----------------------------------
  Monthly View                        Review one selected month using
                                      year and month slicers.

  Consolidated View                   Explore trends across the full
                                      reporting period using a date-range
                                      slicer.

  Patient Details                     Inspect record-level information.
                                      This page must not be published
                                      with identifiable patient data.

  Key Takeaways                       Present six management-oriented
                                      insight cards. The source
                                      documentation describes these as
                                      fixed text, not filter-responsive
                                      insights.
  -----------------------------------------------------------------------

## Key Metrics

  ------------------------------------------------------------------------
  Metric                           Full-period value Interpretation
  --------------------- ---------------------------- ---------------------
  Total patients                               9,216 Number of unique
                                                     patients/records as
                                                     defined by the report
                                                     measure.

  Average wait time                     35.3 minutes Average of the
                                                     patient wait-time
                                                     field.

  Satisfaction score                       4.99 / 10 Average of available
                                                     ratings; only 27.3%
                                                     of visits have a
                                                     rating.

  Referred patients                            3,816 Rows with a
                                                     department referral
                                                     other than `None` or
                                                     blank.

  Seen within 30                               40.7% Share meeting the
  minutes                                            report's 30-minute
                                                     threshold.
  ------------------------------------------------------------------------

*Values are transcribed from the supplied project documentation and
should be revalidated after any data/model changes.*

## Dashboard Features

-   Monthly and full-period trend analysis.
-   Day-of-week and arrival-time heatmap analysis to explore workload
    patterns.
-   Waiting-time target analysis using a 30-minute threshold.
-   Admission-status and gender breakdowns.
-   Patient age-group analysis.
-   Department referral and demographic breakdowns.
-   KPI cards for patient volume, average wait, satisfaction, and
    referrals.
-   Patient-level detail page in the original report.

## Tools and Technologies

-   **Microsoft Power BI Desktop** --- report authoring and interactive
    visuals.
-   **Power Query** --- data import, type assignment, and text/value
    transformations.
-   **DAX** --- measures, calculated columns, and calendar table.
-   **CSV** --- source data format.

## Repository Structure

``` text
Hospital-ER-Dashboard/
├── README.md
├── .gitignore
├── docs/
│   ├── KPI_and_DAX_Documentation.md
│   └── DATA_PRIVACY.md
└── screenshots/
    └── (add reviewed, de-identified dashboard screenshots)
```

The PBIX and row-level source CSV are intentionally not included in this
starter repository. The supplied CSV contains patient identifiers and
names, and the PBIX may embed the same source data. Do not publish
either until the data has been appropriately de-identified, the report
has been rebuilt against the safe data, and the result has been
reviewed.

## How to View the Report

Once a reviewed, de-identified `.pbix` is added to the repository:

1.  Install Microsoft Power BI Desktop.
2.  Download the PBIX file from the repository.
3.  Open it in Power BI Desktop.
4.  If prompted, update the data source to the approved, de-identified
    dataset.
5.  Refresh and verify the report before using it.

## Limitations and Notes

-   The satisfaction score is based only on records with a recorded
    rating; the supplied documentation says 27.3% of visits were rated.
-   `Avg Wait Time` is formatted as text in the documented DAX measure.
    Use a numeric average measure for charts and calculations.
-   The documented `Waittime Interval` is derived from admission hour,
    so it represents arrival-time bands, not waiting-time bands.
-   The Key Takeaways page is documented as fixed text and may not
    respond to slicers.
-   The source documentation's patient-level table includes identifying
    fields. Keep that page private or redesign it to use
    non-identifying/aggregated data before public release.

## Future Improvements

-   Publish a de-identified PBIX and safe sample dataset, if permitted.
-   Add screenshots for all four report pages after checking that no
    patient information is visible.
-   Add a data dictionary and a documented data-quality workflow.
-   Make management takeaways filter-responsive where appropriate.
-   Add accessibility improvements, report navigation guidance, and a
    refresh checklist.

## Author

**Kunal Kumar**\
GitHub: [@mrkunal009](https://github.com/mrkunal009)

------------------------------------------------------------------------

*For portfolio and educational demonstration. This dashboard is not a
clinical decision-support system and should not be used to make
patient-care decisions.*
