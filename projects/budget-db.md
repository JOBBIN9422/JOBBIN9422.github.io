---
title: Budget Database
layout: default
---

## Background
I decided to start tracking my spending and income manually not long after I got my first job. I built a template budget sheet
in Google Sheets which charted all of my income and expenses across my checking and savings accounts. Every two weeks (my 
pay period), I'd create a new sheet from this template and log all of my spending. Over time, I changed and added things
to the sheet, but the core logging format stayed the same. This made it pretty straightforward to consolidate all of my
spending into a database. 
 
But why? I recently lost my job which made me want more concrete data on how much I'm spending and what I'm spending it on. 
That gave me the idea to combine all of my spending data over the past ~7 years into a SQL database, which makes it a lot
easier to answer questions like "how much am I spending per month on average on groceries?" via SQL queries. 

### Attempt 1: Google Apps Script + CSV Parser
My first approach was to write a tool using Google Apps Script which crawled all of my budget sheets, extracted all of their
transactions, and combined them into a single master spreadsheet. I then wrote a basic C# tool using [CsvHelper](https://joshclose.github.io/CsvHelper/)
which would parse all of the transactions in the master sheet and insert them into a SQLite database.

Unfortunately, this approach had a lot of caveats. Firstly, the Google Apps Script tool (which was scheduled to run nightly) would 
frequently hit the six minute execution timeout, in spite of my attempts to optimize it. This meant my master sheet would either
turn up blank or have stale/missing data. Since I was using a CSV parser to extract all of the data from the master sheet, I had to 
manually download and parse four CSVs any time I wanted to update my DB (one credit and one debit CSV for my checking and savings accounts, each).
Since this approach had a lot of inconsistency and manual intervention, I had to rework it a bit. 

### Attempt 2: Google Sheets API in C#
My next approach was to let the C# tool parse my sheets directly via the Google Sheets API. This would take the CSV parser
out of the workflow, meaning I wouldn't have to manually download and read several files any time I wanted to update the DB.
At first, I made my C# tool parse the master Google sheet, but this wasn't really viable due to the issues I mentioned earlier,
so I made the tool parse my individual budget sheets directly instead. That had the benefit of completely cutting out the unreliable
Google Apps script and master sheet, and also consolidating my workflow into one application.

### The Database
The database consists of two tables, each with a shared schema that includes all of the columns of my budget sheet:
- **Amount**: Decimal, the monetary amount of the transaction.
- **Date**: Datetime, the date of the transaction. 
- **Category**: NVARCHAR, the category of the transaction (Groceries, Shopping, etc).
- **Notes**: NVARCHAR, details about the transaction. 
- **ID**: NVARCHAR, the primary key used to identify a transaction. An MD5 hash consisting of all above values, the CSV row number, and the name of the source file.
- **SourceFilename**: NVARCHAR, the name of the Google sheet which contains this transaction.
- **TransactionType**: VARCHAR, an enum which indicates whether the transaction is a debit or credit. 

### The Libraries

### The WinForms Tool

### The Command-Line Tool

#### Containerizing It