# HHCA Data Migration & Management — Phase 1: Data Assessment

## Project Overview
Completed Phase 1 of the HHCA Data Migration & Management project, a hands-on Salesforce data migration exercise designed to simulate the assessment of legacy housing counseling data before importing it into Salesforce.

The business scenario involved consolidating three legacy datasets:

- **Clients:** 120 records
- **Counseling Sessions:** 150 records
- **Services:** 180 records

**Total: 450 records**

## What I Did

I used Microsoft Excel to assess the datasets and identify potential data-quality issues before beginning any data cleansing or migration.

### Steps Completed

1. **Data Inventory:** Reviewed the three datasets, their structures, fields, and record counts.

2. **Data Organization:** Consolidated the datasets into one assessment workbook, organized into separate worksheets, and converted the raw data ranges into Excel Tables.

3. **Data Profiling:** Created a Data Quality Profile to summarize findings by dataset, field, and quality dimension.

4. **Completeness Assessment:** Used Excel formulas to identify missing values and reviewed required fields.

5. **Uniqueness Assessment:** Used COUNTIF and SUMPRODUCT formulas, along with conditional formatting, to identify duplicate record identifiers.

6. **Referential Integrity Assessment:** Checked whether Client IDs referenced in Counseling Sessions and Services existed in the Clients dataset.

7. **Validity Assessment:** Reviewed date values, date sequences, ZIP Code formats, and other field requirements using Excel formulas and filters.

8. **Consistency and Accuracy Review:** Examined variations in county names, state values, service categories, contact information, and other fields. Flagged suspicious values and potential inconsistencies for further investigation.

9. **Issue Documentation:** Created an Issue Log to document identified issues, affected fields, and recommended actions.

10. **Assessment Conclusion:** Documented the assessment results, potential migration risks, and items requiring business-owner confirmation.

## Deliverables

- Data Assessment Workbook
- Data Quality Profile
- Issue Log
- Data Assessment Conclusion

## Key Learning Outcomes

Through this phase, I practiced:

- Data profiling and quality assessment.
- Excel formulas for identifying data-quality issues.
- Duplicate identification.
- Parent-child relationship checks.
- Data validation and consistency reviews.
- Documentation of migration risks and unresolved issues.

**Important:** No source records were modified during this phase. Data cleansing, standardization, transformation, and Salesforce import are planned for subsequent phases.

## Data Disclaimer

All records used in this project are fictional, synthetic practice data created for educational and portfolio demonstration purposes. They do not represent real clients, counseling sessions, or service records.

**Project Status:** Phase 1 — Data Assessment completed. Next: Phase 2 — Data Cleansing and Standardization.
