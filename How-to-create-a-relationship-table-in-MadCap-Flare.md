## ℹ️ About this article

This article provides step-by-step instructions for creating and using **relationship tables** in MadCap Flare—a DITA-based feature that helps you include dynamic related links in technical content. 

Unlike the official [MadCap Flare documentation](https://help.madcapsoftware.com/flare2025r2/Content/Flare/Step2-Authoring/Links/Relationship-Tables/Relationship-Tables.htm), this guide offers:

- A **real-world use case**
- A **simplified approach** for adding linked topics to your tables

As a **Senior Content Developer at Verint Systems, Inc.**, I introduced these features in our style guide and shared them during monthly documentation meetings as part of an initiative to streamline our authoring tool processes.

# 📝 Overview

In MadCap Flare, _relationship tables_ allow you to create groups of related topics and define how they link to each other. Unlike regular cross-references, links in relationship tables are dynamic. If a topic is removed, any reference to that topic gets updated automatically, eliminating errors resulting from broken links.

## Key concepts

---

![Relationship table concepts](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/fla_FGSG_rel_tables_concept.png "Relationship table concepts")

---



|Seq.#          |Description                                                   |Example|
|:--------------|:-------------------------------------------------------------|---------| 
|1              |Name of the relationship table. <br>For large guides, there should be one relationship table for each chapter. For smaller guides, up to 50 pages, you can use one relationship table for the entire guide.<br>Use the naming convention: **{product/application}_{area within application}_{name of table}.flrtb**.|**wfm_RM_setting_up_time_off_requests.flrtb**.
|2              |Row in the relationship table. <br>Each row encapsulates a specific subject, and that subject is described in multiple topics in a guide. |In the _Setting up time-off requests_ chapter, the subjects include _waitlists_, _settings_, _policies_, and _validation rules_. <br>Therefore, there is a row called **Waitlists**, another row called **Settings**, another row called **Policies**, and another row called **Validation Rules**.|                             |3              |                                                              |
|4              |                                                              |
|5              |                                                              |
|6              |                                                              |
|7              |                                                              |


In a relationship table:

- Every row 

- In every row, you drag and drop topics from your TOC to one of three columns, according to the topic type: concept, task, and reference. No more than six topics in a row (maximum 5 related topic links in a topic in the output).<br>For example, for the Waitlists row, there are two task topics: Enable waitlist feature, and Set up waitlist feature. In the Settings row, there is one task topic, Define time off settings, and one reference topic, Time off settings.

- By default, different topic types in the same row link to one another in your output. <br>For example, in the Policies row, there is a task topic, Create policies for time-off requests, and a reference topic, Time-off policy settings. Therefore,  in the output,  Create policies for time-off requests links to  Time-off policy settings. In turn,  Time-off policy settings links to Create policies for time-off requests.

- By default, the same topic types in the same row will not link to each other in your output. <br>For example, by default, in the Import Special Days row, the reference topics Special Days import file and Special Days import window will not link to each other.

- To link the same topic types in the same row to each other, you need to define those topics as a Family. Once you do that, the cell has a green shading, indicating the Family attribute. Topics in the same Family link to each other in your output. <br>For example, in the Validation Rules row, there are four reference topics, and they are defined as a Family. Therefore, in your output, each one of those reference topics links to the other reference topics defined in the Family (in addition to any other different topic types defined in the same row).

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




