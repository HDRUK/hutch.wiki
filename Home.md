# ℹ️ Overview
The purpose of this repository wiki is to contain:

- Hutch usage documentation
  - Installation and configuration guidance
- Hutch development documentation
  - Contribution guidance
  - Getting started developing
  - Integrating with external sources
  - Supporting documentation for integration targets
    - Activity Sources
    - Data Sources

Some of the above is currently aspirational, but content should improve over time.

# ➡️ Activity Sources

Activity Sources can be any source of "activity" that Hutch understands in order to execute against one or more configured Data Sources.

Today, the only activity is querying a criteria matching count within the target Data Sources, but in future this could be analytical queries, ML workflows, or any other sort of useful activity against a federated dataset.

## BC|OS (Rquest)

BC|OS is the initially targeted "Activity Source" system for Hutch.

During development of Hutch the team has gathered documentation on BC|OS, and augmented it with their own experience and findings.

[BC|OS (RQuest) REST API docs](BC%7COS-(RQuest)-REST-API-Docs)

# 🗃️ Data Sources

Data Sources provide the datasets against which Hutch will execute configured Activities.

## OMOP Common Data Model

The initially targeted "Data Source" schema for Hutch is the [OMOP CDM](https://github.com/OHDSI/CommonDataModel) 5.3.

[Sample Datasets for querying in the OMOP Common Data Model](Sample-OMOP-Data)