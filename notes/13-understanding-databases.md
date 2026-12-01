## Data Concepts

Data and information are assets, like cash, equipment, or employees. Data is a resource that helps a business succeed, but not all data is equally important.

|Type|Details|
|---|---|
|Critical data|Customer information, financial records; essential to protect and maintain|
|Non-critical data|Less sensitive but still useful in daily operations|

Recognizing which data is critical lets a business focus on what matters when making decisions.

### Getting Value from Data

- Data capture and collection: is it good data (example: tracking website visits or customer purchases)
- Data correlation: finding connections between data points (example: highest sales come from certain regions)
- Reporting: clear, actionable insights that help businesses decide what to do next

### Data Monetization

Companies can sell or exchange data (example: customer behavior insights) to other businesses. It must be done carefully, considering privacy and legal concerns.

- Targeted advertising: selling insights to advertisers who want to reach specific groups
- Analytics services: helping other companies understand their own customers

### Data Analytics

Turns raw data into something understandable and useful. Companies spot trends, predict future outcomes, and make smarter decisions.

Example: a retail business predicts which products will be in high demand in certain seasons, which improves inventory decisions, saves money, and maximizes profit.

### Big Data

Massive amounts of data so large that traditional tools can't handle it. Sources: social media, sensors, online transactions. Companies use it to uncover patterns and insights they couldn't see before.

Example: a healthcare provider analyzing millions of patient records to find trends that could improve treatments.

## Introduction to Databases

### Flat-File Storage

Example: teacher Eliza tracks Math students (names, demographic information, test scores, notes on improvement or discipline) to see how students are doing during the semester.

- Grade book: handwritten list of names, grades, and other information; called flat-file storage
- Spreadsheet (example: Microsoft Excel): same idea, works well for one classroom (15 students)
- Scaling: 4 periods and 60 students = 60 rows, one per student, with columns such as last name, first name, quiz scores, exam scores, standardized test scores
- Principal level: 10 teachers, 15 subjects, about 50 students per subject; master spreadsheet built from every teacher's spreadsheet (brute force)
- District or state level: spreadsheets don't work, lots of work and potential for errors at every level

### Database

Once data collection needs to scale up, a database is the preferred tool. In a basic sense it functions like a giant spreadsheet. The underlying structure is a table, but it scales up much more easily.

- Handles exceptionally complex information
- Handles input from many people at the same time
- Can be designed to respond to questions about any combination of data stores, called queries

### Database Terms

|Term|Meaning|
|---|---|
|Table|Underlying structure of a database|
|Record|A row; the basic building block of a database (example: one student)|
|Column|A type of data to record (last name, first name, midterm grade, standardized test scores, etc.)|
|Field|A cell, where a row and column intersect; each record contains one or more fields with specific types of information|
|Query|A question about the data|

Example: a teacher logs in from her classroom and updates her students' records, another teacher updates his students' records in the same database at the same time, and the principal runs a query on the student records for the district.

## Database Details

### Relational Database

A typical database has many tables, each holding a specific set of information. Each table links to one or more tables according to how they relate. Relational databases are used all over the real world, store huge amounts of information, and return queries quickly.

Example: a student gradebook database on the main school server, accessible to all teachers to enter grades, used by the principal to track students through the semester and year to year and to report progress to the district and state.

### Keys

- Primary key: a unique element that distinguishes each record (example: a record number or ID, since students can share names like John Smith)
- Foreign key: a primary key used in another table
- Each table has its own unique primary key plus multiple fields (field headers)

### Example Tables

|Table|Fields / Role|
|---|---|
|Student|ID (primary key), last name, first name, date of birth|
|Classes|ID (primary key), name, description, teacher ID (foreign key, one teacher per class)|
|Teachers|ID (primary key), last name, first name|
|Enrollment|Links students and classes using the student ID and class ID (foreign keys)|
|Assignments|Includes total points and earned points fields (numbers)|

Each component of the database is broken out into its own table, then the tables are linked according to how they relate. That linking is why it is a relational database. Separate tables make it fast and efficient.

### Constraints and Schema

- Constraint: determines the type of data allowed in a field (example: name fields are characters/strings; total points and earned points are numbers/integers only)
- Schema: all these elements together; they must be correct up front for the database to work well

### Queries

Queries run questions about fields in tables and show the results.

- Example: a principal checks math standardized test scores for the last three years
- Usually run through a form set up by the database designer
- Underneath, the form uses SQL (Structured Query Language)
- SQL command: select, which chooses datasets (example: math standardized test scores for year one, year two, etc.)


### Storage and Persistence

- Storage: where the data lives
- Persistence: keeping data safe even if the system loses power or restarts

|Type|Structure|Details|
|---|---|---|
|Relational (SQL)|Tables and rows|Easy to retrieve and update; stricter consistency checks help accuracy|
|NoSQL|Documents or key-value pairs|Ideal for rapidly changing data or large volumes of unstructured data|

Both types ensure data is saved and backed up.

Consistency check example: verifying that a customer's billing address in a database matches the shipping address in the order system.

### Availability

|Option|Details|
|---|---|
|Cloud storage|Highly available and scalable, access from anywhere|
|Local storage (own servers)|Faster access and control, but needs more maintenance and may not be accessible remotely|
|Online database|Data constantly accessible, often through the internet|
|Offline database|Stored locally, no internet needed; useful in secure environments or where connectivity is limited|

