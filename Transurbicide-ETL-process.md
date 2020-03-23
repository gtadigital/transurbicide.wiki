The goal of Extract, Transform, Load (ETL) process is to take source data and transforms it into a format that can serve end user needs by selecting specific information, transforming and loading it to a data warehouse. 

To do that, ETL process typically intervene on the data architecture and structure to improve performance for specific types of goals.

The ETL pipeline developed for Transurbicide project has been defined as follows:

1. **Reference data**: create a set of entities able to manage all the informations that Transurbicide may contain. For example the informations related to a building: Function, Construction and Descturction date, Descriptions etc. In this project we are referring to [EasyDB platform](https://collections.gta.arch.ethz.ch/search)
2.  **Extract from data sources**: the basis is to extract data correctly and in a a machine readable format like XML or JSON
3. **Data Validation**: an automated process confirms whether data pulled from sources has the expected values.
4. **Transform Data**: The entities from the data source are mapped according to the CIDOC-CRM ontology
