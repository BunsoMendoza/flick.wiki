This document addresses what data will be used inside the project and how that data will be presented to the "business logic" part of the program. Specifically, this document is about the POJO classes and NOT about the SQL tables. When creating this design, model developers should start to think about how things might be represented in the database, but no implementation-specific decisions are made at this point.

What important data entities need to be tracked by this program?

What fields make up each of those entities? What are the data types for those fields?

How many entities will the program need to store/retrieve over its lifetime?

What are the relationships between the entities that need to be tracked?

How frequently will the program need to access each type of stored entity?

What kind of searches will the program need to perform in order to access each type of stored entity?