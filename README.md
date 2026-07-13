# Project 4 - Splunk Fundamentals and Search Lab

## Overview

This project focuses on learning the fundamentals of Splunk and understanding how SOC analysts search and analyze logs. The objective is to understand indexes, fields, statistics, and visualizations that are used during investigations.

---

## Objectives

* Understand Splunk indexes
* Learn the difference between source and sourcetype
* Explore important fields
* Use table command
* Count events using stats
* Identify top hosts
* Visualize events over time

---

## Environment

* Splunk Enterprise 10.4
* DetectionLab
* Windows Event Logs
* Sysmon Logs

---

## Searches Performed

### Search all indexes

```spl
index=*
```

### Display selected fields

```spl
index=* | table host source sourcetype
```

### Count all events

```spl
index=* | stats count
```

### Find top hosts

```spl
index=* | top host
```

### Plot events over time

```spl
index=* | timechart count
```

### View indexes and event counts

```spl
| eventcount summarize=false index=*
```

---

## Concepts Learned

### Index

Stores events and log data.

### Source

Indicates where the log originated.

Examples:

* /var/log/auth.log
* WinEventLog:Security

### Sourcetype

Describes the type of data.

Examples:

* syslog
* XmlWinEventLog
* powershell

### Table

Displays selected fields in a structured format.

### Stats

Performs calculations on events.

### Top

Shows the most common values.

### Timechart

Displays activity trends over time.

---

## Skills Gained

* Splunk Search Processing Language (SPL)
* Event analysis
* Field identification
* Statistical analysis
* Visualization
* SOC analyst fundamentals

---

## Screenshots

The screenshots folder contains:

1. Search all indexes
2. Host, source and sourcetype table
3. Event count
4. Top hosts
5. Timechart visualization
6. Index event count

---

## Outcome

Successfully learned the fundamentals of Splunk and established a foundation for authentication investigations, threat hunting, Sysmon analysis, and dashboard creation.
