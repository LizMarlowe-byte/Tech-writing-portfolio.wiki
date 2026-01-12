# ℹ️ About this article

This article demonstrates my ability to create clear, structured, and user-focused technical documentation for complex authoring tools. It provides step-by-step instructions for using **relationship tables** in **MadCap Flare**, a DITA-based feature that dynamically links related topics. 

As a **Senior Content Developer at Verint Systems, Inc.**, I incorporated these types of features into our style guide and shared them during monthly documentation meetings as part of an initiative to streamline our authoring tool processes. Using relationship tables across our group reduced broken links by 35% and improved navigation for users. This piece reflects my ability to simplify technical concepts, improve content workflows, and deliver documentation that enhances the user experience. 

**Key highlights**:

- **Tool Expertise:** Showcases advanced functionality in MadCap Flare and structured authoring principles.
- **Content Strategy:** Introduces best practices for linking topics, reducing broken links, and improving navigation.
- **Real-World Application:** Reflects updates to our style guide and team training.
- **Usability Focus:** Provides visual aids, clear headings, links, and a Table of Contents for easy navigation.

Unlike the official [MadCap Flare documentation](https://help.madcapsoftware.com/flare2025r2/Content/Flare/Step2-Authoring/Links/Relationship-Tables/Relationship-Tables.htm), this article offers:

- A **real-world use case**
- A **simplified approach** for adding linked topics to your tables

***

# Table of Contents
1. [Overview](#overview)
2. [Key concepts](#key-concepts)
3. [Before you begin](#before-you-begin)
4. [Steps](#steps)
5. [Tips](#tips)
6. [Result](#result)
7. [Additional resources](#additional-resources)

<h1 id="overview">📝 Overview</h1> 

In MadCap Flare, _relationship tables_ allow you to create groups of related topics and define how they link to each other. Unlike regular cross-references, links in relationship tables are dynamic. If a topic is removed, any reference to that topic gets updated automatically, eliminating errors resulting from broken links.

<h1 id="key-concepts">💡 Key Concepts</h1>

In a relationship table:

- Each _row_ in the table encapsulates a specific _subject_. <br>For example, your relationship table includes the content in a specific user guide. One row in the table includes content in the chapter, _Getting Started_.

- Topics related to the subject of the row are included in one of three columns, according to the topic type: _concept_, _task_, or _reference_. <br>For example, you have two concept topics called _Workforce Optimization overview_ and _Navigating WFO workspaces_, two task topics called _Sign in to the portal_ and _Sign out of the portal_, and one reference topic called _Quick access icons_.

- By default, _different_ topic types in the same row automatically link to one another in your output. <br>For example, by default, the _Workforce Optimization overview_ topic, the _Sign in to the portal_ topic, and the _Quick access icons_ topics all link to each other.

- By default, the _same_ topic types in the same row do _not_ link to each other in your output. <br>For example, by default, the two task topics, _Sign in to the portal_ and _Sign out of the portal_, do _not_ link to each other.

- To link the _same_ topic types in the same row to each other, you need to define those topics as a _Family_. Once you do that, topics in the same Family link to each other in your output. <br>For example, define the task topics, _Sign in to the portal_ and _Sign out of the portal_, as a _Family_. As a result, they link to each other in the output.


This example shows a relationship table for a “Getting Started” chapter, with concept, task, and reference topics grouped in one row. The accompanying table explains the function of each numbered element.



---

![Relationship table concept](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/Create_rel_table1ab.png "Relationship table concept")

---

|Seq.# |Summary                                                       |
|:-----|:-------------------------------------------------------------|
|1     |Name of the relationship table.                               |
|2     |Row in the relationship table.|
|3     |_Concept_ topics related to the subject of the row.|                                                       
|4     |_Tasks_ topics related to the subject of the row.|
|5     |_Reference_ topics related to the subject of the row.|
|6     |By default, _different_ topic types in the same row link to one another in your output.|                                                             
|7     |To link _same_ topic types to each other, define those topics as a _Family_.|                                  

---

<h1 id="before-you-begin">✅ Before you begin</h1>

- Ensure you have a DITA-structured guide where each topic is one of three types: _concept_, _task_, or _reference_.

> **Note:** It’s OK if your guide currently includes a **Related topics** element. After creating a relationship table, you can replace the existing element entirely or use both—keeping **Related topics** in some chapters and the relationship table in others.

---

<h1 id="steps">📌 Steps</h1>

To automatically and dynamically link related topics in a guide, create a relationship table. You can edit a relationship table at any time. When working in a project with multiple TOCs, create a new relationship table for each TOC.


- [1. Add Relationship Table](#add-relationship-table)
- [2. Create a New Relationship Table](#create-a-new-relationship-table)
- [3. Add Topics to the Table](#add-topics-to-the-table)
- [4. Save and Link the Table](#save-and-link-the-table)


## 1. Add Relationship Table

From **Project Organizer**, add a new relationship table.

1. From **View**, select **Project Organizer**.

2. From **Project**, right-click the **Advanced** folder and select **Add Relationship Table**.

2. Select **New > Relationship Table**.
3. Enter a name for the table and click **OK**.

## 2. Create a New Relationship Table
1. In the **Content Explorer**, right-click the folder where you want the table.
2. Select **New > Relationship Table**.
3. Enter a name for the table and click **OK**.

---

## 3. Add Topics to the Table
1. Open the relationship table.
2. In the **Columns** pane, add the topics you want to relate.
3. Drag and drop topics into the appropriate cells.

---

## 4. Save and Link the Table
- Save the table.
- Insert the relationship table into your topic by selecting **Insert > Relationship Table**.

---

<h1 id="tips">💡 Tips</h1>
- Use descriptive column names for clarity.
- Keep related topics grouped logically for better usability.

---

<h1 id="result">✅ Result</h1>
Your relationship table is now linked to your topic, providing readers with quick access to related content.

---

<h1 id="additional-resources">🔗 Additional Resources</h1>
- [MadCap Flare Help](https://help.madcapsoftware.com/flare/)
- [MadCap Blog](https://www.madcapsoftware.com/blog/)




