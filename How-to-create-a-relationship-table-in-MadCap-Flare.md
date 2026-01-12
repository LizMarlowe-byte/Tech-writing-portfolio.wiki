## ℹ️ About this article

This article provides step-by-step instructions for creating and using **relationship tables** in MadCap Flare—a DITA-based feature that helps you include dynamic related links in technical content. 

Unlike the official [MadCap Flare documentation](https://help.madcapsoftware.com/flare2025r2/Content/Flare/Step2-Authoring/Links/Relationship-Tables/Relationship-Tables.htm), this guide offers:

- A **real-world use case**
- A **simplified approach** for adding linked topics to your tables

As a **Senior Content Developer at Verint Systems, Inc.**, I introduced these features in our style guide and shared them during monthly documentation meetings as part of an initiative to streamline our authoring tool processes.

# 📝 Overview

In MadCap Flare, _relationship tables_ allow you to create groups of related topics and define how they link to each other. Unlike regular cross-references, links in relationship tables are dynamic. If a topic is removed, any reference to that topic gets updated automatically, eliminating errors resulting from broken links.

## Key concepts

In a relationship table, the key concepts include the following:

- Each _row_ in the table encapsulates a specific _subject_. For example, your relationship table includes the content in a specific user guide. One row in the table includes content in the chapter, _Getting Started_.

- Topics in your content related to the subject of the row are included in that row in one of three columns, according to the topic type: _concept_, _task_, and _reference_. For example, in the _Getting Started_ row, you have two concept topics called _Workforce Optimization overview_ and _Navigating WFO workspaces_, two task topics called _Sign in to the portal_ and _Sign out of the portal_, and one reference topic called _Quick access icons_.

- By default, _different_ topic types in the same row automatically link to one another in your output. For example, by default, in the _Getting Started_ row, the _Workforce Optimization overview_ topic, the _Sign in to the portal_ topic, and the _Quick access icons_ topics all link to each other.

- By default, the _same_ topic types in the same row do _not_ link to each other in your output. For example, by default, in the _Getting Started_ row, the two task topics, _Sign in to the portal_ and _Sign out of the portal_, do _not_ link to each other.

- To link the _same_ topic types in the same row to each other, you need to define those topics as a _Family_. Once you do that, topics in the same Family link to each other in your output. For example, in the _Getting Started_ row, once you define the task topics, _Sign in to the portal_ and _Sign out of the portal_, they will link to each other in the output.

---

![Relationship table concepts](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/fla_FGSG_rel_tables_concept_updated.png "Relationship table concepts")

---



|Seq.# |Description                                                   |Notes and Examples |
|:-----|:-------------------------------------------------------------|---------|
|1     |Name of the relationship table.                               |Use the naming convention: **{product/application} _ {area within application} _ {name of table}.flrtb**. For example: **wfm_RM_setting_up_time_off_requests.flrtb**.|
|2     |Row in the relationship table. Each row encapsulates a specific subject. Each subject is typically described in multiple topics in a guide. |In the _Setting up time-off requests_ chapter, the subjects include _waitlists_, _settings_, _policies_, and _validation rules_. <br>Therefore, create the following rows: **Waitlists**, **Settings**, **Policies**, and **Validation Rules**.|                             
|3 |_Concept_ topics related to the subject of the row.| These can include overviews and other types of concept topics. If there are no concept topics for the subject defined by the row, leave this field blank. |                                                          
|4 |_Tasks_ topics related to the subject of the row.|For example, in the _Policies_ row, there is a task topic, _Create policies for time-off requests_. |              
|5 |_Reference_ topics related to the subject of the row.|For example, in the _Settings_ row, there is one reference topic, _Time off settings_.|           |6 |Same topic topics in the same row manually linked together as a _Family_.|By default, the _same_ topic types in the same row will _not_ link to each other in your output. To link the _same_ topic types in the _same_ row to each other, you need to define those topics as a _Family_. Once you do that, the cell has a green shading, indicating the **Family** attribute. Topics in the same **Family** link to each other in your output. |                                                             
|7 |By default, different topic types in the same row link to one another in your output.|For example, in the _Policies_ row, there is a task topic, _Create policies for time-off requests_, and a reference topic, _Time-off policy settings_. Therefore,  in the output,  _Create policies for time-off requests_ links to  _Time-off policy settings_. In turn,  _Time-off policy settings_ links to _Create policies for time-off requests_. |                                  

For example, by default, in the Import Special Days row, the reference topics Special Days import file and Special Days import window will not link to each other.



- 

## 

## Guidelines

---

## ✅ Prerequisites
List what the user needs before starting.  
Example:  
- MadCap Flare installed  
- An existing project with topics  

---

## 📌 Steps
Use numbered steps with clear actions and screenshots if possible.

### 1. Open Your Project
From the **Project Organizer**, select the project where you want to add the relationship table.

### 2. Create a New Relationship Table
1. In the **Content Explorer**, right-click the folder where you want the table.
2. Select **New > Relationship Table**.
3. Enter a name for the table and click **OK**.

---

### 3. Add Topics to the Table
1. Open the relationship table.
2. In the **Columns** pane, add the topics you want to relate.
3. Drag and drop topics into the appropriate cells.

---

### 4. Save and Link the Table
- Save the table.
- Insert the relationship table into your topic by selecting **Insert > Relationship Table**.

---

## 💡 Tips
- Use descriptive column names for clarity.
- Keep related topics grouped logically for better usability.

---

## ✅ Result
Your relationship table is now linked to your topic, providing readers with quick access to related content.

---

### 🔗 Additional Resources
- [MadCap Flare Help](https://help.madcapsoftware.com/flare/)
- [MadCap Blog](https://www.madcapsoftware.com/blog/)




