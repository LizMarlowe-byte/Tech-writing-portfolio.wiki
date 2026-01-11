## ℹ️ About this article

As Senior Content Developer at Verint Systems, Inc., I wrote instructions for new processes in our style guide, and presented the new content at our regularly monthly doc meetings. As part of our ongoing initiative to incorporate enhanced features using our current authoring tool, MadCap Flare, I created this How To article that provides step-by-step instructions about why and how to use relationship tables, which is an enhanced, DITA-based feature for including related links in technical content.

Unlike the official MadCap Flare documentation for [relationship tables](https://help.madcapsoftware.com/flare2025r2/Content/Flare/Step2-Authoring/Links/Relationship-Tables/Relationship-Tables.htm), this article provides a more real-world use case and describes a clearer and easier way to include the linked topics in the table.

# 📝 Overview

In MadCap Flare, _relationship tables_ allow you to create groups of related topics and define how they link to each other. Unlike regular cross-references, links in relationship tables are dynamic. If a topic is removed, any reference to that topic gets updated automatically, eliminating errors resulting from broken links.

Usually, you create a relationship table for each chapter in your guide. However, for smaller guides, up to 50 pages, use a single relationship table.
The relationships you define in the tables get added as links to your topics through a relationship table proxy.

**Topics:**

* [Key concepts](#key-concepts)
* [UI Description](#ui-description)
* [Guidelines](#guidelines)

## Key concepts

In a relationship table:

- Every row encapsulates a specific subject, and that subject is described in multiple topics in a guide. <br>For example, in the Setting up time-off requests chapter, the subjects include waitlists, settings, policies, and validation rules. Therefore, there is a row called Waitlists, another row called Settings, another row called Policies, and another row called Validation Rules.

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




