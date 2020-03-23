The goal of Extract, Transform, Load (ETL) process is to take source data and transforms it into a format that can serve end user needs by selecting specific information, transforming and loading it to a data warehouse. 

To do that, ETL process typically intervene on the data architecture and structure to improve performance for specific types of goals.

The ETL pipeline developed for Transurbicide project has been defined as follows:

- **Reference data**: create a set of entities able to manage all the informations that Transurbicide may contain. For example the informations related to a building: Function, Construction and Descturction date, Descriptions etc. In this project we are referring to [EasyDB platform](https://collections.gta.arch.ethz.ch/search)
- **Extract from data sources**: the basis is to extract data correctly and in a a machine readable format like XML or JSON
- **Data Validation**: an automated process confirms whether data pulled from sources has the expected values.
- **Transform Data**
	- Mapping: XML data from EasyDB are mapped according to the CIDOC-CRM ontology using the application profile CIDOC-Cpr, Creative Process Representation. Mapping process is done using 
	[Mapping Memory Manager 3M tool](https://github.com/isl/Mapping-Memory-Manager). At this stage a test RDF file is created an validated.
	- X3ML to RDF: the resulting X3ML mapping file is then applied to the entire dataset by using [X3ML engine](https://github.com/isl/x3ml) creating the main RDF knowledge graph CIDOC/CRM compliant.
- **Data Ingestion**: The resulting RDF knowledge graph is then uploaded into [Research Space Platform](https://rds-dev.swissartresearch.net/resource/Demo).
- **Implementation of the Research Space environment**: To visualize and make available to the end users the semantic data specific templates and fields are created:
	- Fields: field definitions provide an abstraction over the RDF Knowledge Graph by specifying complex path patterns via SPARQL query language.

		- The field definitions can be used to instruct the authoring form how to read and update atomic values within the graph. 
		- They can be used to specify certain validation constraints such as datatypes, cardinalities or pattern matches against existing database entries.
	- Templates: can be used to define generic views which are being automatically applied to entire sets of instance, for example, to all instances of type Building aka E22_Man-Made_Object.
- **Semantic data visualization and use via Research Space platform** 

