:warning: **DISCLAIMER**  
Although this user guide is based on a real open-source application, it was created for portfolio purposes only. Some content may be modified or adapted to demonstrate technical writing skills and might not fully reflect the current or accurate functionality of the application. For accurate and up-to-date information, please refer to the application's official project repository and documentation.

***

# Table of Contents
1. [Introduction to Docmost](#introduction-to-docmost)
2. [Getting Started with Docmost](#getting-started-with-docmost)
3. [Managing workspaces](#managing-workspaces)
4. [Managing spaces](#managing-spaces)
5. [Managing pages](#managing-pages)
6. [Defining permissions](#defining-permissions)

# Introduction to Docmost

Document is an open-source collaborative wiki that provides easy and robust content creation and real-time collaboration.

**Topics**:

* [Overview](#overview)
* [Workspaces, spaces, and pages](#workspaces-spaces-and-pages)
* [Target audience](#target-audience)
* [Key features](#key-features)

## Overview

Docmost allows multiple users to work on the same page in real time without overwriting the content of other users. It is an open-source collaborative wiki that provides an alternative to Notion and Confluence. Docmost allows you to create, collaborate and share knowledge with dedicated collaborators. You can use Docmost to manage a wiki, knowledge base, or even project documentation.

Using Docmost, you can create areas of collaboration, or _Spaces_, for different teams, projects or departments with defined permissions for each Space. Spaces allow you to organize and optimize your collaboration work. You can also publicly share specific pages, allowing anyone with a link to view them.

Using a rich text editor with built-in support for multiple diagramming tools, you can easily create highly professional and visually appealing content in Docmost. You can also import and export pages in Markdown and HTML formats.

## Workspaces, spaces, and pages

In Docmost, A **_workspace_** is the top-level entity for organizing your documentation and collaboration efforts. It includes all of your content, user roles, and permissions. 

Within a workspace, you can create multiple **_spaces_**. Spaces are dedicated, organized areas within your workspace that group together documents, permissions, and collaborators by project, team, or purpose.  

Within a space, you can create and manage individual documents, or **_pages_**, which contain the content itself.

![Workspaces, spaces, and pages](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost8.png "Workspaces, spaces, and pages")

For example, you want to create a wiki that holds content related to your organization, divided by departments. 

Here's what you do:

* Create a _workspace_ and call it the name of your organization, such as **Acme Corp**. 
* Within your workspace, create a _space_ for each department, such as **HR**, **R&D**, and **Finance**. 
* Within each space, create _pages_ related to the activities in the department, such as **Annual Goals**, **Dev Roadmap**, and **Planning & Analysis**.

![Workspaces, spaces, and pages](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost10.png "Workspaces, spaces, and pages")

## Target audience

This guide is designed for users who want to create and share content in a wiki format and collaborate with other users.

## Key features

- **Collaborative real-time, rich text editor**: Work together with other defined users on the same pages in real time. With built-in support for _Draw.io_, _Excalidraw_ and _Mermaid_ diagramming tools, add highly professional graphics to your content.
- **Highly organized collaboration areas**: Create Spaces to organize your wiki pages by team, projects, or departments for easy and targeted collaboration.
- **Permissions management**: Control access to content by defining permissions for all users. Define permissions for individual users or groups of users, simplifying access across your workspace.
- **History and version control**: Track all changes with a comprehensive version history.
- **Optimized search functionality**: Quickly and easily find the information you need with powerful search capabilities.
- **File import and export integration**: Import and export pages in Markdown and HTML formats using Zip import, Notion import, and Confluence import.

# Getting Started with Docmost

Set up your account for our Cloud-hosted version of Docmost. Then, set up your profile and preferences.

**Topics**:

* [Set up your account](#set-up-your-account)
* [Set your profile settings and preferences](#set-your-profile-settings-and-preferences)

## Set up your account

Set up your account for the cloud-hosted version of Docmost, which provides you with web-based, thin client access through your browser. 

> **Note:** To install the enterprise version of Docmost, refer to the [Docmost enterprise installation instructions](https://docmost.com/docs/installation/).

**Procedure**
1. [Create your workspace](https://app.docmost.com/create?utm_medium=installation).

2. From the **Create workspace** screen, do one of the following:
    * Select **Signup with Google** and select a Google account (depends on available Google accounts).**
    * Enter your name, email and password, and select **Create workspace**.**

---


![Create workspace screen](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost2.png "Create workspace")


---


As soon as you create your workspace, the system displays the Docmost Home screen. By default, it creates a General Space and adds you as the first member.

---


![Docmost Home Screen](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost1.png "Docmost home screen")


---


## Set your profile settings and preferences

After setting up your Docmost account, define your profile settings and preferences.

**Procedure**

1. From the <img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost3.png" alt="My workspace icon" title="My workspace icon" width="16" height="16"> **My workspace** drop-down list, select **My profile**.


---


![My profile](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost4.png "My profile")


---


2. From the **My Profile** page, you can update your name, email, and password.


---


![Update My Profile](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost5.png "Update My Profile")


---


|Setting        |Description|
|:--------------|:----------| 
|Name           |Your profile name.
|Email          |Your email address.
|Password       |Allows you to change your password.
|2-step verification|Allows you to set up two-factor authentication. Select **Add 2FA method** and follow the instructions to set up this authentication method.

3. From the <img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost3.png" alt="My workspace icon" style="border: 2 px solid #000; border-radius: 8 px;" title="My workspace icon" width="16" height="16"> **My workspace** drop-down list, select **My preferences**.

---


![My Preferences](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost6.png "My Preferences")


---


4. From the **My Preferences** page, select a theme, language, full page width preference and default page edit mode. 

---


![Update My Preferences](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost7.png "Update My Preferences")


---


|Setting|Description|
|:------|:----------| 
|Theme  |Color scheme used in the application: <ul><li>**Light**: Application has a light color scheme.</li><li>**Dark**: Application has a dark color scheme.</li><li>**System settings**: Application maintains the default color scheme.</li></ul>
|Language|Language used on the user interface. Docmost supports 12 languages.
|Full Page Width|Page width used by the application.
|Default page edit mode|Default page mode: <ul><li>**Edit**: Default page mode is **Edit**, which provides for a seamless editing experience.</li><li>**Read**: Default page mode is **Read**, which provides more security when using the application. To make any changes in this mode, you need to manually change the mode to **Edit**.</li></ul>

# Managing workspaces

A **_workspace_** is the top-level entity for organizing your documentation and collaboration efforts. It includes all of your content, user roles, and permissions. Create and customize your workspace, and invite others to collaborate within each workspace.

**Topics**:

* [Define workspace settings](#Define-workspace-settings)
* [Invite members for workspace collaboration](#invite-members-for-workspace-collaboration)

## Define workspace settings

Customize the default workspace according to your needs. You can change the icon, name, and hostname for your workspace.

1. From the <img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost3.png" alt="My workspace icon" title="My workspace icon" width="16" height="16"> **My workspace** drop-down list, select **Workspace settings**.

---

![Workspace settings](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost11.png "Workspace settings")

---

2. On the **General** screen, update your workplace settings:
   - To change the default icon, click the default icon, select **Upload image**, browse and select the icon you want.
   - To change the name of your workspace, edit the text in this field.
   - To change your hostname, select **Change hostname**, change the name of your hostname, and select **Change hostname** again. (You _cannot_ change the domain name, **.docmost.com**.)

---

   ![Workspace settings applied](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost13.png "Workspace settings applied")

---

|Setting          |Description|
|:----------------|:----------| 
|Icon             |Customized icon associated with your workspace.  
|Name             |Name of your workspace. For example, if you want your workspace to include content for your organization, change the value in this field to the name of your organization.
|Hostname         |Hostname of your workspace.


3. Select **Save**.

   Your workspace name and icon have now been updated in the application.

---


![Workspace name and icon updated](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost14.png "Workspace name and icon updated")


---

## Invite members for workspace collaboration

Invite people to collaborate in your workspace. 

1. From your workspace drop-down list, select **Manage members**.


---


![Manage members](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost15.png "Manage members")


---

> 💡 **Tip:** Alternatively, from the left pane, under **Settings** and **Workspace**, select **Members**.


2. From the **Members** page, select **Invite members**.

3. On the **Invite new members** screen, complete the fields:
   - In the **Invite by email** field, enter the email addresses of the people with whom you want to collaborate on the workspace. After each email address, type a comma or enter a space. You can enter up to 50 email addresses.
   - In the **Select role** field, select either the Admin or Member role for all selected users. 
> **Note:** If you want to assign different roles to different members, complete these steps for members for whom you want to assign the same role. Then, repeat these steps for members for whom you want to assign a different role. 
   - In the **Add to groups** field, enter the groups for which you want the invited members to have access. (If you have _not_ created any groups yet, leave this field blank. You can add members to groups at a later time.)

---


<img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost16.png" alt="Invite new members" style="border: 2px solid #000; border-radius: 8px; padding: 4px;">


---

|Field          |Description|
|:--------------|:----------| 
|Invite by email  |Valid email addresses of the people with whom you want to collaborate on the workspace.
|Select role   |Role for all invited members:<ul><li>**Admin**: Can invite and delete members, edit workspace settings, manage spaces and users within the workspace, and assign roles to all members. The Admin role _cannot_ delete the workspace.</li><li>**Member**: Has access to assigned spaces and can contribute content based on specific permissions.</li></ul> 
|Add to groups |Groups for which you want the invited members to have access.

          
 4. Select **Send invitation**.

    The system sends an email invite to all valid email addresses.

 5. From the **Members** page, on the **Pending** tab, view all invited members who still need to accept their invitation.

---


![Email invite for workspace collaboration](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost17.png "Email invite for workspace collaboration")


---

|Field          |Description|
|:--------------|:----------| 
|Email          |Email of the member to which the system sent the invitation.
|Role           |Role or set of permissions assigned to the member (either **Admin** or **Member**). For details about **Admin** and **Member** roles, see [Invite members for workspace collaboration](#invite-members-for-workspace-collaboration).
|Date           |Date when the invitation was sent. (If sent less than 24 hours ago, it displays the amount of time passed since the invitation was sent. For example, 45 minutes ago.)
|...            |Allows you to resend or revoke the invitation for the invited member.


 6. From the **Members** page, on the **Members** tab, view all invited members who have accepted their invitation.

---


![Members tab](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost19.png "Members tab")


---

|Field          |Description|
|:--------------|:----------| 
|User           |Name and email of the member of the workspace.
|Status         |Status of the member, which can be either **Active** or **Inactive**. **Inactive** members have _not_ logged into the workspace for at least 30 days.
|Role           |Role of the member, which can be one of the following:<ul><li>**Owner**: Can perform all operations related to the workspace, including inviting and deleting members, editing workspace settings, managing spaces and users within the workspace, assigning roles to all members, and deleting the workspace.</li><li>**Admin**: Can invite and delete members, edit workspace settings, manage spaces and users within the workspace, and assign roles to all members. The Admin role cannot delete the workspace.</li><li>**Member**: Has access to assigned spaces and can contribute content based on specific permissions.</li></ul>
|...            |Allows you to delete the member.


# Managing spaces

Within a workspace, you can create multiple **_spaces_**. Spaces are dedicated, organized areas within your workspace that group together documents, permissions, and collaborators by project, team, or purpose. You can invite members to spaces and manage their permissions. You can also export spaces.

**Topics**:

* [Create a space](#Create-a-space)
* [Edit space settings](#Edit-space-settings)
* [Add members to a space](#add-members-to-a-space)
* [Remove members from a space](#remove-members-from-a-space)
* [Export a space](#Export-a-space)
* [Delete a space](#Delete-a-space)

## Create a space

Within your workspace, create a new space. After you create a space, you become the Space Admin with Full Access permissions, including adding and removing members, and editing content in the space.

1. From your workspace drop-down list, select **Workspace settings**.
2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.
3. From the **Spaces** screen, select **Create space**.
4. On the **Create space** screen, complete the fields.

---

![Members tab](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost20.png "Members tab")

---

|Field            |Description|
|:----------------|:----------| 
|Space name       |Name of the space. For example: **Human Resources**.
|Space slug       |Slug for the space, which identifies the page in a unique, user-friendly way. For example: **HR**.
|Space description|Optional description of the purpose of the space. For example: **Includes pages related to annual goals, projections, new hiring requirements, and meeting minutes.** 

5. Select **Create**.

   The system creates the new space. You are now the Space Admin with Full Access permissions, including adding and removing members, and editing content in the space. 

---

![Create a new space](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost21.png "Create a new space")

---

## Edit space settings

After creating a space, you can easily edit a space's settings.

1. From your workspace drop-down list, select **Workspace settings**.
2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.
3. From the **Spaces** screen, select the space for which you want to edit settings.

---


![Select space to edit](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost24.png "Select space to edit")


---

4. On the following screen, select the **Settings** tab.
5. From **Settings**, update the **Icon**, **Name**, **Slug**, or **Description** fields. For more information on these fields, see [Create a new space](#create-a-new-space).

---

![Update space settings](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost22.png "Update space settings")

---

6. Select **Save**.

   The system updates the settings.


## Add members to a space

Add members to a space for collaboration, and define permissions for each member.

1. From your workspace drop-down list, select **Workspace settings**.
2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.
3. From the **Spaces** screen, select the space for which you want to edit settings.

---


![Select space to edit](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost24.png "Select space to edit")


---

4. On the following screen, select the **Members** tab. 
5. From **Members**, select **Add space members**.
6. On the **Add space members** screen, in the **Add Members** field, search for and select the users you want to add as members to the space.
7. In the **Select role** field, select the role or set of permissions you want for the selected members:
   - **Full access**: Full access permissions to all space settings and pages.
   - **Can edit**: Can create and edit pages in the space.
   - **Can view**: Can view pages in the space but _cannot_ edit them.

---

![Add members to a space](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost23.png "Add members to a space")

---

8. Select **Add**.

   The system adds the selected users as members to the space with the defined role. 

> **Note:** If you want to assign different roles to different members, complete these steps for members for whom you want to assign the same role. Then, repeat these steps for members for whom you want to assign a different role. 



## Remove a member from a space

## Export a space

## Delete a space


# Managing pages

Within a space, you can create and manage individual documents, or **_pages_**, which contain the content itself. Create pages. <description about what to do with pages.>

**Topics**:

* [Create a page](#Create-a-page)
* [Move a page](#Move-a-page)
* [Copy a page](#copy-a-page)
* [Create a page hierarchy](#create-a-page-hierarchy)
* [Place a page in the sidebar](#Place-a-page-in-the-sidebar)
* [Import a page](#Import-a-page)
* [Export a page](#Import-a-page)











