The backend applications architecture supports the data ingestion, and the maintenance of the graphQL API. 

## Data Ingestion

The data ingestion process involves transforming input data from various sources into a standardized output format. Here’s a breakdown of how this process typically works:

**Input Data Sources:** 
Data can originate from various researchers/data generators who share the data with the platform. Each source may have its own format and structure.

**Data Ingestion:** 
The first step of this is usually bringing the raw data into an AWS environment that is accessible to our ingestion workflows. Once the data is available, it needs to be transformed into a standardized format that the CryoET application can surface uniformly across its different datasets. 




## Architecture diagram

<img width="1500" alt="CryoET Architecture Diagram V1 0" src="https://github.com/chanzuckerberg/cryoet-data-portal-backend/assets/14958785/0b28d26f-e6ea-48fd-a9fd-ab44d94fc4b3">

Please find the link to the architecture diagram [here](https://www.figma.com/board/detNDlCcfgIWldTIbNU74X/CryoET-Architecture-Diagram-V1.0?node-id=0-1&t=Z9gE7KA8ouCu2blp-1).

## Account Setup

The backend of the cryoET is distributed across three different AWS accounts for different purposes:

1. dev account 
 - it hosts all the data processing
 - it includes the dev and staging environments
2. public account 
- it hosts the publicly accessible s3 bucket and the data
3. prod account
- it hosts the production environment for the frontend and the graphql API
