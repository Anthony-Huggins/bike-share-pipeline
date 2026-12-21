# Project Two: Production Databricks Pipeline

> Saved 2026-12-21 from https://stormsurge.skillstorm.com/courses/4112/assignments/45961 (login required).
> The wording is the page's own. Tables were rebuilt from the page text.
> Our brief: [project_brief.md](project_brief.md). If the two disagree, this page applies.

Due No Due Date Points 100 Submitting a website url

## Show Your Strength

You’ve made it to the next step in your quest for knowledge! In this challenge, you and a partner will develop and present a development project. Below you'll be given project requirements and will need to design and develop an enterprise solution.

Note: Your team must upload a link to your GitHub URL on this assignment page to earn credit.

## What We're Looking For

- Technical Architecture and Design
- Functional and Non-Functional Requirements Met
- Production Readiness: Parameterized, Reviewed, and Ready to Schedule
- Reliability: Edge Cases Handled and Re-runs Safe
- Structured Development Approach as a Team

## Production Data Pipeline on Azure Databricks

A Scheduled Medallion Pipeline, Built on Samples, Reviewed, Then Run at Full Scope, One Client per Team

## Project Overview

You and your partner are a two-person data engineering team at a consultancy, and you have been assigned one client. The client’s data comes from three directions: large public datasets, a feed of events that never stops arriving, and the client’s own records, which change from one period to the next.

The client wants a pipeline that runs on a schedule. Your brief says how often: every day, every week, or every month. Each run brings in what is new since the last one, refines it in three stages with PySpark on Azure Databricks, and leaves the result ready for the client’s analysts.

You will build it the way a production pipeline is built. You explore and develop on small samples. Your instructor acts as the Lead Data Engineer on the engagement and reviews your code before it touches the full data. Every notebook takes its settings as parameters, so that a scheduling tool can run the pipeline with nobody manually pressing run.

The pipeline must be dependable as well as correct. It will be run twice for the same period, sent the same file twice, sent records late, and stopped partway through a run. Its output must be right every time. (Idempotency!)

This page is the full set of requirements, and it is the same for every team. Your brief adds the client, the data, the schedule, and the questions.

## Phases and Milestones

The project has three phases. Each phase ends at a milestone, and the project closes with a presentation. Your instructor gives the date of each milestone in class.

| Phase | What your team does | Milestone that ends it |
|---|---|---|
| 1. Discover and design | Create your Azure resources and Trello board. Start collecting events. Pull a small sample of every source, explore it, and write the first version of the Design Package. | Design review: the first version of your Design Package is handed in, and comes back with comments. |
| 2. Build on a development sample | Build every step of the pipeline on a small development sample: ingest, Bronze, Silver, Gold, the views, change handling, history, the run log, and the parameters that let it run on a schedule. | Code review: the Lead Data Engineer reviews your pipeline. Passing it opens your pipeline cluster and the full data. |
| 3. Production runs, streaming, and hardening | Run the first full load and the scheduled runs that follow it. Load your event feed with Structured Streaming. Prove the seven reliability cases. Answer the client’s questions. | Final submission: all five components are handed in. |
|  | Present your solution, 15 to 20 minutes per team. | Presentation. |

## Your Client and Your Data

Each team receives one project brief. The brief gives you:

- The client, its business, and what it cares about.
- The schedule: how often the client needs the pipeline to run. The time between two runs is called a period in the rest of this page.
- The public datasets: where each one is published, how to download it in bulk, and how much of it to pull.
- The event feed: what it sends and how to connect to it.
- The client’s own records: every table and column, and how the records reach you.
- The questions the client wants answered. Your Gold layer exists to answer them.

The brief does not say what is wrong with the data. Finding that out is part of the job, so explore each source before you plan how to clean it.

Every brief has the same three kinds of source.

| Source | What it is | How it reaches your pipeline |
|---|---|---|
| Public datasets | At least two real, published datasets. They carry most of your volume. | Your pipeline downloads them, as bulk files or through an API, into your storage account. |
| Event feed | Events that keep arriving while you work. Depending on the brief, this is a live public feed or a generator supplied with the brief. A live public feed counts as one of the two public datasets. | The events are saved as small files in your storage account, a few at a time, for as long as the feed is running. Your pipeline loads them with Spark Structured Streaming. |
| Client records | The client’s own records, such as customers, accounts, or policies. Between one period and the next, rows are added, changed, and deleted. | Your brief says which: tables in an Azure SQL database that your pipeline reads from Databricks, or extract files delivered to your storage account each period. |

## Data Volume

Three sizes matter in this project, and your brief gives the first two for your client.

| What | Size | When you use it |
|---|---|---|
| The first full load | 10 to 50 GB of raw public data, out of 50 GB or more that the sources publish | Once, in Phase 3, after the code review |
| Each scheduled run after it | One period of new data, about 1 GB where the source allows | In Phase 3, after the full load |
| The development sample | No more than 500 MB across all your sources | All of Phases 1 and 2, and whenever you change code later |

- Cut the development sample so that it covers at least two periods and contains every kind of record your rules handle. A sample of one period cannot show that a second run works.
- The scope of a download is a parameter. Moving from the development sample to the full load means changing a parameter value, not rewriting code.
- The full load is downloaded from a Databricks notebook straight into your storage account. Only samples pass through your laptop.
- Download each file once and work from the saved copy, unless your brief says the source reissues it.

## The Client’s Records

Two things are supplied early in Phase 2. The setup script creates the client’s starting records. The next-period script moves them forward by one period: it adds new rows, changes some existing rows, and deletes a few. Run the next-period script whenever you want another period of changes. Your brief says whether the client’s calendar may run ahead of the real one.

If your brief has a client database, its tables live in a schema named src in your Azure SQL database. Your pipeline reads from src and never writes to it. If your brief delivers extract files, the scripts write them to your landing zone and your pipeline never changes them. The tables and columns are in your brief from the start, so your design can account for them before the scripts arrive.

## The Event Feed

If your brief has a live public feed, your team writes a collector: a short notebook that gathers new events from the feed and, on a timer, saves them as files in your storage account.

Start it as soon as your storage account exists, so events build up while you work on everything else. If your brief has a generated feed, the generator is supplied early in Phase 2 and writes the event files for you.

The feed does not have to be collected around the clock, so your event data will have gaps. Your pipeline must tolerate them, and your presentation must show where they are.

## Where You Work

Work moves through three places as it matures. Each has its own compute and its own limit on data.

| Place | Used for | Data allowed |
|---|---|---|
| Your laptop (Python and pandas) and your own Databricks Free Edition workspace | Discovery: pulling a first sample of each source, exploring it, and drafting transformations. | Small samples that you pull yourself and upload by hand. |
| The course workspace, on your development cluster | Development: building and testing every notebook of the pipeline. | The development sample only. |
| The course workspace, on your pipeline cluster | Production runs: the first full load and every scheduled run. | The full scope in your brief. Open to your team only after the code review is passed. |

- Free Edition costs the project nothing, so keep using it after development begins wherever it can do the job. It cannot reach your team’s storage account, your Key Vault, or most outside websites and databases, so anything that downloads data or reads a secret has to be developed in the course workspace.
- Move a notebook from Free Edition into the course workspace by exporting it and importing it, then commit it to your repository.
- pandas is for discovery. Nothing in the pipeline itself is written in pandas.
- Development and production are kept apart, so that a test can never change a production table. Use two top-level folders in your landing zone, dev and prod, and two sets of tables. One parameter chooses between them.

## Your Azure Environment

Your team creates and owns the resources below, in the East US region. Your team code is the letter t followed by your two-digit brief number: the team with brief 03 is t03. We will set these up as a group.

| Resource | Name | Holds |
|---|---|---|
| Resource group | rg-de-&lt;team&gt;-eus | Everything your team creates. |
| Storage account, with hierarchical namespace enabled | stde&lt;team&gt;eus | The landing zone, and the files behind your Bronze, Silver, and Gold tables. |
| Key Vault, with the permission model set to Vault access policy | kv-de-&lt;team&gt;-eus | Every password, key, and token your pipeline uses, each stored as a named secret. |
| Azure SQL server and database, General Purpose serverless with auto-pause on. Only if your brief has a client database. | sql-de-&lt;team&gt;-eus and sqldb-de-&lt;team&gt;-eus | Schema src: the client database, which your pipeline reads. |

- You will have access to two Databricks clusters: a development cluster from the start, and a pipeline cluster once the code review is passed. Teams do not create clusters of their own.
- Once your storage account exists, your instructor connects it to the workspace. From then on your notebooks read and write it by path, with no storage key.
- Once your Key Vault exists, your instructor connects it to the workspace as a secret scope named after your vault. Your notebooks ask the scope for a secret by name when they run. No password, key, or token is typed into a notebook or committed to GitHub.
- *Stop every collector and streaming query before you leave for the day. A cluster costs money for as long as something is running on it.

## How Your Team Works

- Track the work on a Trello board from the start of the project, with four lists: Backlog, In Progress, In Review, and Done.
- Each card has one owner and a sentence that says how you will know the work is finished.
- A card moves to Done only after the other partner has reviewed the work.
- Both partners must be able to explain every part of the pipeline. Divide the work, then review each other’s half.
- Your board is reviewed with your Design Package, at the code review, and in your presentation.

## The Pipeline at a Glance

The pipeline is a set of Databricks notebooks, numbered in the order they run. Each one reads from one layer and writes to the next. A step may be split across several notebooks as long as the numbering still shows the order.

Bronze, Silver, and Gold are Delta tables. Delta is the table format Databricks uses: the data sits as files in your storage account, and Spark can insert, update, and delete rows in it as it would in a database table.

| Notebook | Reads from | Writes to | What it does |
|---|---|---|---|
| 00_run_pipeline (optional) | The run’s parameters | The run log | Starts one run. It calls notebooks 01 to 05 in order, hands each the same parameters, and stops at the first one that fails. |
| 01_ingest | The public datasets | Landing zone (files in your storage account) | Downloads the period’s data and saves it exactly as it arrived. |
| 02_bronze | The landing zone and the client’s records | Bronze | Loads the raw data into tables unchanged, and records where and when each row came from. |
| 03_silver | Bronze | Silver | Cleans the data, removes duplicates, applies the changes in the client’s records, and keeps history. |
| 04_gold | Silver | Gold | Joins and aggregates Silver into tables shaped around the client’s questions. |
| 05_views | Gold | Lookup tables and views beside Gold | Creates the lookup tables for coded values and the views analysts query. Written in Spark SQL. |
| 06_analysis | The views | Query results | Answers the client’s questions. Written in Spark SQL. It is run when an answer is wanted and is not part of a scheduled run. |
| 07_reliability | A small set of test data | Test tables kept apart from your real ones | Proves the seven reliability cases. |

Ingest and Bronze are separate notebooks here. Why? Because downloading and loading into Bronze fail for different reasons, and you want to be able to rerun one without the other. 01_ingest fails when something outside breaks: the site is down, you hit a rate limit, the connection times out. 02_bronze fails when the team's own code is wrong, usually the schema. Because the files are already in the landing zone, fixing a Bronze bug means rerunning 02_bronze only. Without that split, every fix means downloading the 10–50 GB first load again. This is worth it because storage is cheap!

Gold stays in Delta in your storage account, and analysts query it through the views. Nothing is loaded into a database. A collector, if your brief needs one, is a notebook of its own outside the numbered run, because it keeps running while the pipeline does not.

# Phase 1 — ends at the design review

## Discovery and the Design Package

Start with the data, not the pipeline. Pull a small sample of every source to your laptop or into your Free Edition workspace and explore it with pandas or Spark: the types, the nulls, the duplicates, the values nobody warned you about. What you find decides how you clean.

The Design Package is your team’s plan and, by the end, the record of what you built. Its first version is due at the design review. Your instructor returns it with comments, and your team keeps building while it is being read. The package then grows with the pipeline: each later part is added when that part of the pipeline is designed, and the final version is part of your submission.

Two of the parts below are source-to-target mappings. A source-to-target mapping lists every column of a table you will build, the source column it comes from, and the rule that turns one into the other. Label each rule as a straight copy, a calculation, a lookup, an aggregation, or a complex rule.

### In the First Version

- For each public dataset and for the event feed: where it is published, how you will download or collect it, its file format, and what one record represents.
- The scope of the full load, with the number of rows and the size you expect, an estimate of how long the download takes, and what one period adds.
- How you will cut the development sample, and its size.
- What your samples showed: data types, nulls, duplicates, unexpected values, and every problem that will need a cleaning rule.
- An architecture diagram of the whole solution: every source, the landing zone, Bronze, Silver, Gold, and the views, with the notebook that performs each step.
- The folder layout of your landing zone.
- An Entity Relationship Diagram (ERD) for your Silver layer. It covers the public datasets, the event feed, and the client’s records listed in your brief.
- The mapping from the public datasets and the event feed into Silver.
- The list of build tasks that follows from the mapping. These become the first cards on your Trello board.

### Added by the Code Review

- The mapping from the client’s records into Silver, and from Silver into Gold.
- An ERD for your Gold layer.
- The client questions you will answer, and the Gold table that answers each one.
- What one scheduled run does, source by source: what counts as new, and how the run finds it.
- The parameters each notebook takes, with what each one means and its default value.
- The column or columns you partition Silver by, and why.
- The table that keeps history, the column that identifies a row in it, and the columns whose changes you track.
- At least one complex rule: a rule that takes several steps, or that has to be repeated until the result stops changing. Following a chain of corrections back to the record they correct is one. Merging records that describe the same customer under different spellings is another. Find one your client’s questions depend on, write its steps out in the mapping, and build it.

### In the Final Version

- How the streaming load works, when it runs, and where it keeps track of its progress.
- Every earlier part brought up to date, so that the package describes the pipeline you hand in.

# Phase 2 — ends at the code review

## Building the Pipeline on a Development Sample

Build the pipeline with PySpark and Spark SQL in Databricks notebooks, on your development cluster, against your development sample. By the end of this phase the whole pipeline works on the sample: a first load, a second period loaded on top of it, and the same period run again with nothing changed. Nothing in this phase runs on the full data.

## The Layers

### Landing Zone and Bronze — The Data as It Arrived

The landing zone is a folder in your storage account that holds every downloaded file and every event file exactly as it arrived. Organize it so that the source and the date are obvious from the folder path. That layout lets you reload one period without touching the rest.

Bronze holds the same data as tables, with nothing renamed, corrected, or dropped. Add two columns to every Bronze table: the file or table each row came from, and the time it was loaded. Bronze only grows. A load adds rows and never overwrites earlier ones. Read every source with a schema you wrote yourself, not one Spark guessed from the data. Where the shape of a JSON record changes from one record to the next, Bronze may hold each record as a single text column, and your schema is applied in Silver.

### Silver — Cleaned, Deduplicated, Partitioned

Silver holds one clean, trustworthy copy of every record. Enforce data types, handle nulls, remove duplicates, standardize formats such as dates and codes, and split the data into related tables with clear keys. A row that fails one of your rules is written to a quarantine table, a separate table for rejected rows, along with the rule it broke. No row is dropped without a record of it.

Silver must be partitioned. Partitioning a table stores its rows in separate folders by the value of a column, such as one folder per month, so that a query for one month reads only that folder. Choose the partition column for each large Silver table, and give your reason in the Design Package.

### Gold — Modeled for the Client

Gold holds fact tables, dimension tables, and summary tables shaped around the client’s questions, so that an analyst can answer one without writing complex joins. Gold is saved as Delta tables in your storage account and stays there.

05_views adds lookup tables for coded values and at least 3 views over Gold. 06_analysis is your proof of concept for the client: the queries that answer its questions, written against those views. Answer at least 5 of the questions in your brief. For each one, give the query, its result, and one or two sentences that say what the result tells the client. At least one answer must use the event feed, and at least one must be about an earlier date.

## Change Handling

After the first full load, each run must process only what is new or changed, and the pipeline must keep a record of what used to be true.

- Load incrementally. Keep a control table: a small table that records, for each source, the point up to which data has already been loaded. That stored point is called a watermark. Each run starts from the watermark and moves it forward only after the load has succeeded.
- Apply every kind of change. Each time the client’s records move forward a period, work out which rows are new, which changed, and which were deleted, and apply each to Silver. Unchanged rows are left alone. Doing the inserts, updates, and deletes against an existing table in one statement is called a merge.
- Keep history. At least one Silver table built from the client’s records keeps every past version of each row, with the dates that version was in effect and a flag on the current version. Data engineers call this a Type 2 slowly changing dimension. A table that keeps only the latest version of each row is Type 1, and your other tables built from the client’s records may be Type 1.
- Use the history. One of your answers must report what was true on an earlier date, which only the history table can tell you.

## Safe to Run Again

Every step after the download must leave exactly the same result when it is run a second time for the same period: no duplicate rows, no doubled totals, and no failure because a table already exists. Have each step replace what it wrote last time, or update the matching rows. It must never add the same rows on top. Bronze is the one exception, by design. It only grows, so Silver must still produce one clean copy of a record that Bronze holds twice.

## Built to Run on a Schedule

No scheduling tool is used in this project. You start each run yourself, by running 00_run_pipeline. Build the pipeline so that a scheduling tool, such as Azure Data Factory, could start the same run with the same parameters and need nothing else from you. Handing the pipeline to such a tool is the next step after this project.

- Every value that changes from run to run arrives as a parameter. In Databricks a notebook parameter is called a widget. Each widget has a default, so the notebook also runs when you open it by hand. No code is edited between one run and the next.
- Every notebook takes at least two parameters. env is dev or prod, defaults to dev, and decides which folders and tables the run uses. run_date is the date the run is working for. With a weekly or monthly schedule, it is the first day of that period.
- A notebook works out its dates from run_date, never from today’s date. That is what lets you repeat a run that failed last week, or load a period from last year.
- Paths and table names are built from the parameters in one cell at the top. None contains a person’s name or home folder.
- Every notebook runs from top to bottom with nobody watching: no cell to skip, no value to paste in, no step done by hand first. Anything that must exist, such as a table or a folder, is created by the notebook if it is missing.
- When a notebook cannot do its job, it stops with an error. Catch an error only to retry or to record the failure in the run log, and then raise it again. A notebook that prints a message and carries on looks like a success to whatever started it.
- Every notebook ends by handing back a short result: whether it succeeded, and how many rows it read and wrote. 00_run_pipeline reads each result and stops the run when a step fails.
- Exploration stays out of the pipeline. A cell that looks at rows or draws a chart belongs in a separate notebook.

## Run Log and Reconciliation

Keep a run log table with one row for every run of every step: the env and run_date it ran for, when it started and ended, what it read, what it wrote, how many rows went in and came out, and whether it succeeded. After each run, reconcile the counts. For a table loaded from Bronze into Silver, the rows read must equal the rows written plus the rows quarantined plus the duplicates removed. Where a step splits, flattens, or totals rows, write down the count you expect and check the result against it. The check is written into the notebook: a difference it cannot account for stops the run.

## Code Requirements

- Transformations use Spark’s built-in functions. A Python function of your own that Spark must apply row by row is allowed only where no built-in function can do the job, with a comment that says why.
- Data stays in Spark. Only small results meant for display are brought back into Python or pandas, and no transformation is written in pandas.
- Every notebook opens with a short description: what it does, what it reads, what it writes, and its parameters.
- Secrets are read from your secret scope when the notebook runs, and never printed.

## The Code Review

The code review is the one point in the project that stops you. Until it is passed, your team has no pipeline cluster and runs nothing on more than the development sample. Ask for it as soon as the pipeline works on the sample: move a card named “Code review” to In Review on your Trello board and book a time with the Lead Data Engineer. Both partners attend.

Bring:

- Your repository, with every notebook committed and reviewed by the other partner.
- Your run log from the development sample. It shows a first load, a second period loaded on top of it, and that second period run again with the row counts in Silver and Gold unchanged.
- A run started live from 00_run_pipeline, with nothing touched after the parameters are set.
- Your Design Package, with the parts due by the code review.

The Lead Data Engineer checks that:

- Every notebook is parameterized, and switching from the sample to the full scope changes parameter values only.
- A second run for the same period changes nothing.
- Each run loads only what is new, and the watermark moves only after a successful load.
- Every source is read with a written schema.
- Failures stop the run and reach the run log, and the counts reconcile.
- No secret, personal path, or hard-coded date is in the code.
- Nothing in the code will fall over at full size, such as bringing a whole table back into Python.
- Both partners can explain any notebook.

The review ends in one of two ways. Approved: your team is given its pipeline cluster and may run the full scope. Changes requested: you receive a list, fix it on the sample, and ask again. After approval, a notebook that is new or substantially changed gets a short follow-up review before it runs on the pipeline cluster.

# Phase 3 — ends at the final submission

## Production Runs, Streaming, and Hardening

After the code review the pipeline is trusted with the full data. Phase 3 runs it for real, adds the streaming load, and proves that the pipeline holds up when things go wrong.

## Production Runs

Production runs use env set to prod, on your pipeline cluster, started from 00_run_pipeline.

- Run the first full load: the scope in your brief, through to the views.
- Then make at least two scheduled runs, each for the next period. Move the client’s records forward a period before each one. Between one run and the next, change the value of run_date and nothing else.
- Then repeat the last run with the same run_date. The row counts in Silver and Gold must not change.
- Your run log is the evidence for all of it.
- When a production run fails, fix the cause on your development cluster against the sample, then run the period again. Code is never edited on the pipeline cluster.

## The Streaming Load

Structured Streaming is Spark’s way of loading data as it arrives: a query picks up new files as they land and remembers which ones it has already taken. Your event files must reach Bronze through a Structured Streaming query. Until that query is built, load the event files the same way you load any other file.

- The query loads every event file into Bronze. Bronze still holds the data as it arrived, so the query drops nothing and corrects nothing.
- It keeps track of its own progress, so that stopping and restarting it neither repeats a file nor skips one.
- How it runs is your design decision. It may run until you stop it, loading events within moments of their arrival. Or it may start with each scheduled run, load whatever has landed since the last one, and stop. Choose one, and give your reason in the Design Package in terms of what your client needs.
- Everything after Bronze keeps working as it did at the code review.

Duplicate events and late events are handled in 03_silver, which reads Bronze and keeps one copy of each event in the right place. A feed that is collected live repeats itself and delivers events out of order, so cases 2 and 3 below matter most once the stream is running.

## Reliability

Your pipeline must produce the required result in each of the seven cases below. Prove each one in 07_reliability, which causes the event, runs the affected steps, and shows the result. Prove them on a small set of test data that you build for the purpose, kept apart from your development and production tables, so that each case runs in minutes.

| # | Event | Required result |
|---|---|---|
| 1 | A step is run a second time for the same period. | Silver and Gold hold exactly what they held after the first run: no duplicate rows, no doubled totals, and no failure because a table already exists. |
| 2 | The same file or the same event arrives twice. | Silver holds one copy. |
| 3 | A record arrives late, after later records have been loaded. | The record is loaded, and every Silver and Gold figure that depends on it is corrected. |
| 4 | A record is malformed or breaks one of your rules. | The run completes. The record is in the quarantine table with the rule it broke. |
| 5 | A source adds, removes, or renames a column. | The pipeline handles the change, or stops with a message that names the column. It never loads values into the wrong columns. |
| 6 | A download is cut off, or the source asks you to slow down. | The download waits and retries a limited number of times. If it still fails, the run stops with an error, and no partial file is treated as complete. |
| 7 | A run fails partway through. | Running it again for the same period completes the work, with nothing repeated and nothing lost. |

## Unannounced Test

Once during Phase 3, your instructor will cause one of the seven events in your pipeline without telling you first. Your team then shows what the pipeline did and, if the result was wrong, what you changed to fix it.

## Deliverables

## Final Submission

The final submission closes Phase 3 and is handed in before the presentations. It has five components:

- Design Package — The final version, updated to match what you built, with the source-to-target mapping, the architecture diagram, and the Silver and Gold ERDs.
- Pipeline Notebooks — 00_run_pipeline to 05_views in your GitHub repository, including your collector if you wrote one and your Structured Streaming load.
- Run Log and Reliability Notebook — An export of your production run log, showing the full load, the scheduled runs, and the repeated run, together with 07_reliability, showing all seven cases.
- Analysis — 06_analysis, with the query, the result, and what it tells the client for each question you answered.
- Presentation — 15 to 20 minutes, given by both partners: your client and sources, your design decisions, a demo of one scheduled run, one reliability case shown live, your Trello board, the answers to your client’s questions, and what is left to do before a scheduling tool takes the pipeline over.

## Constraints & Notes

## Important Notes

- Stay within the scope in your brief. A different scope needs your instructor’s approval in the Design Package.
- Bronze, Silver, and Gold all exist as Delta tables in your team’s storage account. An Azure SQL database appears only as a source, and only in the briefs that have one.
- No scheduling or orchestration tool is used. Runs are started by hand through 00_run_pipeline, and the pipeline is built so that such a tool could start them instead.
- The development stack is PySpark and Spark SQL in Databricks notebooks. Plain Python is used only where Spark cannot do the job, such as calling an API, and it still runs in a Databricks notebook. pandas is used for discovery only.
- If your brief and this page disagree, this page applies. Tell your instructor so the brief can be corrected.
