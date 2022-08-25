Diesmal hatte sich Elsevier wirklich extrem viel Zeit gelassen. Aber endlich doch geschafft! 
Was mir die Möglichkeit gab, die Highlights des ersten Experimentbetriebs aus Sicht meines Projektes einfliessen zu lassen.

Hier also endlich mein Artikel über mein Big Data Projekt mit Forschungsdaten:

[Artikel](http://dx.doi.org/10.1016/j.fusengdes.2016.05.026)

[Volltext in der Open Access Version via](http://hdl.handle.net/11858/00-001M-0000-002C-2837-E)

Abstract:

ArchiveDB is the data archive for all scientific and technical data collected at the Wendelstein 7-X project.
It is a distributed system allowing continuous data archival. 
ArchiveDB has demanding requirements regarding performance efficiency (storage performance of 30 GB/s during experiments, expected storage amount of 1.4 PB/year), 
reliability (availability of 364 days/year), maintainability (testability) and portability (including change of hardware and software).
Data acquisition with continuous operation and high time resolutions (up to nanoseconds scale) for physics data is supported as well as long-term recording up to 
24hour/7days for operational data (~1Hz rate). 
Moreover, all results of data analysis are stored in the archive. Another challenge, uniform retrieval of measured and analyzed data, allowing time and 
structure information as selection criteria, is mastered as well.
The key concepts of data storage and retrieval are: (1) partitioning of incoming data in groups and stream, 
(2) chunking of data in boxes of manageable size covering a finite time period, and (3) indexing of data using absolute time as ordering and indexing criteria.
Continuous operation of the ArchiveDB software and hardware for various systems and components relevant to Wendelstein 7-X has been done 
successfully for several years, thus, showing that the key requirements are satisfied. 
The overall data amount so far has reached 7 Terabyte over 9 years of data taking.
Round-the-clock operation of the archive is in place since 5 years. Initial plasma operation OP1.1 of Wendelstein 7-X 
has been supported with no downtime during the whole experimental campaign.
The paper describes the software engineering concepts that have been used, consolidated and refined over the years of continuing productive ArchiveDB 
use and development. Changes in the underlying techniques, e.g. a change of the data store, have been encapsulated via an Application Programming Interface (API). 
This API unifies different implementations and is also suitable for data migration.

Keywords: Continuous Operation; Data Archive; Data Stream Management System; Big Data; Lambda Architecture; CoDaC; Java

[Weiterlesen](https://pure.mpg.de/rest/items/item_2376563_5/component/file_3212408/content)
