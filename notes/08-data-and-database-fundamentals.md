## Data and Information as Assets

Information is often one of a business's most valuable assets (product plans, customer records). If it falls into the wrong hands it can damage reputation, injure customers, and cause financial losses. IT professionals protect it, and the first step is recognizing that data and information have value to the business, like vehicles, buildings, and equipment.

### Data vs Information

| Term | Meaning |
|---|---| 
| Data | Raw facts that systems and processes generate and collect; example: a thermometer in a factory recording a temperature every 10 minutes into a spreadsheet, each reading is one fact |
| Information | Data that has been processed and analyzed and put in the context of the business so it is useful; example: a plot of the temperatures shows the equipment spikes to dangerous levels around 2 p.m. every afternoon |

Acting on that information is a data-driven business decision.

### Critical vs Non-Critical Data

| Type | Details |
|---|---|
| Critical data | Financial records, customer details, confidential business plans; if lost or stolen it can cause financial losses, legal issues, and reputation damage |
| Non-critical data | Doesn't pose the same immediate risk if something goes wrong |

Knowing which is which helps decide how to protect data, where to store it, and who gets access. It focuses resources where they are needed most.

### Data-Driven Decision Process

- Capture and collect data that may have meaning to the business (customers, products, operating environment)
- Correlate: analyze to find the meaningful information in it
- Report to business leaders so they can make data-driven decisions

### Data Monetization

Using data to achieve measurable economic benefits.

- Direct: selling data to third parties
- Indirect: using data to improve marketing strategies, enhance operations, or create personalized customer experiences that increase sales or reduce costs

---

## Big Data and Analytics

### The 3 Vs of Big Data

| V | Meaning |
|---|---|
| Volume | Data collection at incredible scale, often terabytes and beyond, challenging traditional processing |
| Velocity | Speed at which new data is generated and moved; real-time processing lets companies decide quickly from the latest information |
| Variety | All formats: structured numeric data in traditional databases, unstructured text, emails, videos, audio, stock ticker data, financial transactions |

### Analytics

The process of discovering and interpreting patterns in data. Merges statistical analysis, data science, and predictive modeling to extract valuable information for decision making.

| Type | Details |
|---|---|
| Descriptive | Describes your data; example: what proportion of customers are female, how many are repeat customers |
| Predictive | Uses existing data to predict future events; example: model how customers respond to direct mail, then adjust the day sent, message content, font size, or paper color to improve response |
| Prescriptive | Optimizes behavior by simulating many scenarios; examples: best allocation of marketing dollars, optimizing an automated manufacturing process |

---

## Databases

A database is a central repository for data, storing information in organized tables so many people can access it at the same time. Files (spreadsheets, word processing documents, text files) can hold data too, but databases offer advantages.

### Four Advantages (Exam)

- Multiple concurrent users: everyone can store and retrieve data at the same time, with the database managing concurrent access
- Scalable: grows with the data, from a small departmental database to an enormous one serving thousands
- Speed: designed to find and retrieve data quickly, searched with SQL (structured query language), no hunting through files
- Variety of data: text, numeric data, photos, videos, and other binary files

If an exam question about storing data includes these elements, a database is the answer. Databases structure data into tables, and each row is a database record. Data not organized into tables may fit better in a flat file.

### Using a Database

- Create it: a computer acts as the database server and does all the processing; hard drives physically store the data
- Persistence: permanent storage of data (hard drives make database storage permanent)
- Get data in: import existing datasets (CSV files, spreadsheets) into tables, or users enter data directly through a web application or other means
- Queries: questions users ask of the database, written in SQL
- Reports: predefined queries run regularly; example: a query of all sales in the last 24 hours, run every night to make a PDF or spreadsheet and automatically send it to sales managers

---

## Data Availability

How quickly and reliably users can access data regardless of their physical location. High availability is critical for continuous operation and real-time decisions.

### Cloud vs Local Storage

| Option | Details |
|---|---|
| Cloud storage | Data on remote servers managed by a service provider; scalable and accessible from anywhere; ideal for fluctuating needs and remote teams; cost efficient (less upfront hardware); needs internet access |
| Local storage | Hardware owned by the company and maintained in a data center; full control over data and infrastructure; potentially better security and performance (reduced latency); suits rapid data access and high security needs; higher initial costs and physical space requirements |

### Online vs Offline Databases

| Option | Details |
|---|---|
| Online | Constantly connected to a network; real-time interaction; essential for systems that need up to the minute data (online retailing platforms, operational dashboards) |
| Offline | Usable without a network connection; users query, update, and manipulate data, with changes stored locally and synchronized to the central database when the network is back; helpful where networks are unreliable |

---

## Structured and Unstructured Data

### Structured Data

Data organized into well-defined tables. Found in spreadsheets and relational databases, and it is the most common form for analytics.

- Relational databases have many tables, each about a single type of person, object, or event
- Designers create relationships between tables to describe how the data interacts
- Example schema: Adventure Works, a Microsoft database mimicking a bicycle manufacturing company; each box is a table, each arrow is a relationship between two tables

### Unstructured Data

Data that doesn't fit neatly into the table model: photographs, video recordings, word processing documents.

- Most data in the world today is unstructured, with no defined fields
- Often comes from machine data sources: IoT devices, smartphones, tablets, personal computers, servers (digital footprints of their activity)
- Organizations that use their unstructured data well may gain a competitive edge

Data sits on a spectrum, from highly structured (database table) to highly unstructured (audio recording), with room in between for data that has some structure and some unstructured elements.

---

## Database Tables and Keys

Relational databases organize data into tables, and each table covers a single subject (example: a customers table has no inventory, weather, or store phone data).

| Term | Meaning |
|---|---|
| Field | A column; one characteristic of the table subject (first name, last name, street address) |
| Record | A row; one instance of the table subject (one customer) |

This source calls a column a field. The earlier database notes called each cell a field.

### Keys

Every table has at least one key. Keys organize information in tables and define relationships between tables.

| Key | Details |
|---|---|
| Primary key | The most important field; uniquely identifies each record; every row must have a unique value; the database enforces this with a constraint that blocks two rows with the same primary key value |
| Foreign key | Defines relationships between tables; a primary key from another table used in this table |

### Constraints

Technical and business rules that define which values can be entered in a column.

- Unique primary key values is a constraint
- Example: limit birthdays for a living person to dates within the last 120 years

### Foreign Key Example

An orders table has order number as its primary key and a customer ID field that references the customers table. Order 2 was placed by customer number 10001, and that value lets you combine information from both tables. Customer ID is the primary key of the customers table and a foreign key from the orders table to the customers table.

---

## Non-Relational Databases

Most databases are relational, but non-relational databases serve specialized storage needs. They give up some relational constraints for speed and performance gains.

| Type | Details |
|---|---|
| Key-value store | Semi-structured, lightweight; doesn't have to be organized into tables; needs only a key to index the data and one or more values; each record can have different values and different numbers of values; efficient storage and very fast retrieval; used where data is simple and fast access matters most |
| Document store | Stores larger documents (HTML, JSON, XML) indexed by a key; similar to key-value stores but optimized for large documents |

Example: Amazon DynamoDB (key-value store) with employee ID as the key and other fields as values. Different people have different numbers of skills; one person has only 2 skill items, with no third skill item.

Exam: no implementation details needed, just know they exist.

---

## Backups

Business continuity: activities designed to keep a business running through adversity.

- Small incidents (single system failure) to catastrophes (earthquake, tornado)
- Human-made disasters (terrorist attack, hacker intrusion)
- Core security concept: the primary control that supports availability
- Three key information security objectives: confidentiality, integrity, availability

Disaster recovery: a subset of business continuity; restores the business to normal operations as quickly as possible after a disruption. It may include immediate measures that get operations working temporarily, but isn't finished until the organization is completely back to normal.

Backups are probably the most important part of a disaster recovery plan, because most businesses are built around data (proprietary designs, customer lists, information databases). They are a fail-safe for technology failure, human error, natural disaster, and accidental or intentional deletion or modification.

### Backup Methods

| Method | Details |
|---|---|
| Copy files | Simplest, but manual and error prone |
| Magnetic tape | Traditional and still very common; LTO (linear tape open) tapes; difficult to manage |
| Disk to disk | Write data from the primary disk to external hard drives set aside for backup; can be in a separate facility so one disaster doesn't hit both sites |
| Flash drives / SD cards | Easy transportability of crucial files |
| Cloud | Write backups to cloud vendors (AWS, Microsoft Azure); geographic diversity from separately managed facilities; providers usually back up their own systems too; needs internet access, and data is stored on the provider's servers |

### Verifying Backups

Regularly verify backups. This applies to cloud providers and to customers using a provider's backup mechanism.

- Built-in verification: modern backup software can validate a backup right after it is made; bare bones, since you rely on the same software; often turned off because it was never enabled or takes too long
- Check logs: many organizations never read the logs where backup errors are recorded
- Alerts: configure backup software to notify administrators when a backup fails
- Better: have any error automatically create an incident in your IT service management system
- Even better: use code that verifies the backup report arrives each day, so silent failures get noticed

### Restoration Tests

| Test | Details |
|---|---|
| File restore | Ask for a single file from a specific date; someone not involved in the backup process (such as an IT manager) picks the file and date at random; do regularly |
| Server or service restore | Restore a server or an entire service from backup; simulates a real disaster where a system is rebuilt from backups; do periodically |

Both give administrators, IT managers, and business leaders confidence that the business can restore operations after a critical disaster.
