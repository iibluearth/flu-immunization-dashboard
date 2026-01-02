# Flu Immunization Dashboard (Tableau)

## Project Background 
This project presents a **Flu Immunization Dashboard** built in **Tableau** using a synthetic electronic health record (EHR) dataset. The dashboard is designed to help stakeholders quickly understand **flu vaccination activity, seasonal trends, and patient coverage** across multiple years.

The focus is not on clinical outcomes, but on **population-level immunization monitoring**, similar to how public health or healthcare operations teams track vaccination uptake.

## Data Structure Overview
The dashboard is powered by a relational dataset modeled after real EHR systems, consisting of:

- **Patients** – demographic and geographic attributes
- **Encounters** – clinical visits linked to patients
- **Immunizations** – vaccination events (flu and non-flu)
- **Conditions** – diagnoses associated with encounters

For dashboard metrics:
- **Immunizations** serve as the source of truth for vaccination counts
- **Patients** are used to calculate unique coverage
- **Encounters** provide clinical context but are not used to count vaccines

This structure ensures vaccination metrics are not inflated by encounter volume.

## Insights Deep Dive
**Seasonal Trends**
- Flu vaccination activity begins rising in **early fall**
- Volume continues to increase through **late fall and into winter**
- Peak vaccination levels are sustained across the **fall–winter period**
- Activity gradually tapers off after winter, reflecting the end of the flu season

**Patient Coverage**
- The number of vaccinated patients is **significantly lower than total patients**, emphasizing coverage gaps
- Some patients appear in multiple seasons, indicating recurring preventive care behavior
- Deduplication at the **patient–season level** is critical for accurate rates

**Dashboard Interactivity**
The Tableau dashboard allows users to:

- Filter by **County**
- Compare **total flu shots vs unique vaccinated patients**
- Visually identify **peak vaccination periods**
- Distinguish flu immunizations from other vaccine types

## Recommendations

Based on the dashboard insights:

- Use **season-based reporting** when communicating flu vaccination performance
- Track both **total vaccinations and unique patients** to avoid misleading conclusions
- Pair vaccination volume with **coverage metrics** for more meaningful interpretation
- Maintain immunizations as a standalone fact table in healthcare analytics models

## Caveats & Assumptions

**Synthetic Dataset Notice**
The dataset used in this project was generated using a large language model (LLM) to simulate realistic electronic health record (EHR) data. All records are fictional and do not represent real patients, providers, or clinical events.

- All data is **synthetic** and created for learning and portfolio purposes
- Geographic data is present but **not used for regional analysis**
- Vaccines are identified using CPT codes and descriptions, which may vary in real systems
- The dashboard reflects simulated patterns, not real-world public health statistics

## Dashboard Purpose

This dashboard demonstrates:

- Healthcare data modeling fundamentals
- SQL-to-Tableau analytical workflows
- Flu season logic and time-based aggregation
- Clear communication of healthcare metrics to non-technical audiences

## Tools Used

- **SQL** – data modeling, joins, validation, aggregation
- **Tableau** – dashboard development and visualization
- **Synthetic EHR data** – healthcare analytics simulation

## Tableau Public Link 
🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/kayla.mann/viz/ImmunizationDashboard_17673072452820/HealthcareSystemFluShots2024)
