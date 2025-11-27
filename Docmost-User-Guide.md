:warning: **DISCLAIMER**  
This user guide is based on a real open-source application and was created exclusively for portfolio purposes. Some content has been modified to showcase technical writing best practices and might not represent the application’s current functionality. For accurate and up-to-date information, refer to the official project repository and documentation for the application.

***

# Table of Contents
1. [Introduction to Docmost](#introduction-to-docmost)
2. [Getting Started with Docmost](#getting-started-with-docmost)
3. [Managing workspaces](#managing-workspaces)
4. [Managing spaces](#managing-spaces)
5. [Managing groups](#managing-groups)
6. [Managing pages](#managing-pages)

# Introduction to Docmost

Document is an open-source collaborative wiki that provides easy and robust content creation and real-time collaboration.

**Topics**:

* [Overview](#overview)
* [Workspaces, spaces, and pages](#workspaces-spaces-and-pages)
* [Key features](#key-features)
* [Target audience](#target-audience)

## Overview

Docmost allows multiple users to work on the same page in real time without overwriting the content of other users. It is an open-source collaborative wiki that provides an alternative to Notion and Confluence. You can use Docmost to manage a wiki, knowledge base, or even project documentation.

Docmost allows you to create, collaborate and share knowledge with dedicated collaborators or members. Create areas of collaboration, or _Spaces_, for different teams, projects or departments with defined permission levels for each individual member or group of members. You can also publicly share specific pages, allowing anyone with a link to view them.

Using a rich text editor with built-in support for multiple diagramming tools, you can easily create highly professional and visually appealing content in Docmost. You can also import and export pages in Markdown and HTML formats.

---


![Docmost Home Page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost36a.png "Docmost Home Page")


---


## Workspaces, spaces, and pages

In Docmost, a **_Workspace_** is the top-level entity for organizing your documentation and collaboration efforts. It includes all your content, user roles, and permissions. 

Within a Workspace, you can create multiple **_Spaces_**. Spaces are dedicated, organized areas within your workspace that group together pages, documents, permissions, and members by project, team, or purpose.  

Within a Space, you can create and manage individual documents, or **_Pages_**, which contain the content itself.

![Workspaces, Spaces, and Pages](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost8.png "Workspaces, Spaces, and Pages")

For example, you want to create a wiki that holds content related to your organization, divided by departments. 

Here's what you can do:

* Create a **_Workspace_** and call it the name of your organization, such as **Acme Corp**. 
* Within your Workspace, create a **_Space_** for each department, such as **Human Resources**, **Research & Development**, and **Finance**. 
* Within each Space, create **_Pages_** related to the activities in the department, such as **Annual Goals**, **Dev Roadmap**, and **Planning & Analysis**.

![Example: Workspaces, Spaces, and Pages](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost10.png "Example: Workspaces, Spaces, and Pages")

## Key features

- **Collaborative real-time, rich text editor**: Using a rich text editor with powerful formatting features, work together with other defined users on the same pages in real time.
- **Highly organized collaboration areas**: Create _Spaces_ to organize your wiki pages by team, projects, or departments for easy and targeted collaboration.
- **Permissions management**: Control access to content by defining permissions for all users. Define permissions for individual users or groups of users, simplifying access across your workspace.
- **History and version control**: Track all changes with a comprehensive version history.
- **Optimized search functionality**: Quickly and easily find the information you need with powerful search capabilities.
- **File import and export integration**: Import and export pages in Markdown and HTML formats using Zip import, Notion import, and Confluence import.

## Target audience

This guide is designed for users who want to create and share content in a wiki format and collaborate with other users.

# Getting Started with Docmost

Set up your account for our Cloud-hosted version of Docmost. Then, set up your profile and preferences.

**Topics**:

* [Set up your account](#set-up-your-account)
* [Set your profile settings and preferences](#set-your-profile-settings-and-preferences)

## Set up your account

Set up your account for the cloud-hosted version of Docmost, which provides you with web-based, thin client access through your browser. 

> **Note:** To install the enterprise version of Docmost, refer to the [Docmost enterprise installation instructions](https://docmost.com/docs/installation/).

**Procedure**

1. To create your workspace, go to the [Create workspace](https://app.docmost.com/create?utm_medium=installation) page in Docmost.

2. From the **Create workspace** screen, do one of the following:
    * Select **Signup with Google** and select a Google account (depends on available Google accounts).
    * Enter your name, email and password, and select **Create workspace**.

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


2. From the **My Profile** page, update the following:

   - Your profile name.

   - Your email address.

   - Your password.

   - _Optional_. To set up two-factor authentication, select **Add 2FA method** and follow the instructions to set up this authentication method.


---


![Update My Profile](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost5.png "Update My Profile")


---

3. From the <img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost3.png" alt="My workspace icon" style="border: 2 px solid #000; border-radius: 8 px;" title="My workspace icon" width="16" height="16"> **My workspace** drop-down list, select **My preferences**.

---


![My Preferences](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost6.png "My Preferences")


---


4. From the **My Preferences** page, set the following:

   - In the **Theme** field, select the color scheme used in the application: **Light**, **Dark**, or **System settings**, which is the default color scheme.

   - In the **Language** field, set the language used on the user interface. Docmost supports 12 languages.

   - In the **Full Page Width** field, set the page width of the application.

   - In the **Default page edit mode** field, select one of the following:

     - **Edit**. Provides for a seamless editing experience.

     - **Read**: Provides more security when using the application. To make any changes in this mode, you need to manually change the mode to **Edit**.

---


![Update My Preferences](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost7.png "Update My Preferences")


---

# Managing workspaces

A **_workspace_** is the top-level entity for organizing your documentation and collaboration efforts. It includes all of your content, user roles, and permissions. Create and customize your workspace, and invite others to collaborate within your workspace.

**Topics**:

* [Define workspace settings](#Define-workspace-settings)
* [Invite members to a workspace](#invite-members-to-a-workspace)
* [Resend invitation to a member](#resend-invitation-to-a-member)
* [Revoke invitation to a member](#revoke-invitation-to-a-member)
* [Delete a member from a workspace](#delete-a-member-from-a-workspace)

## Define workspace settings

Customize the default workspace according to your needs. You can change the icon, name, and hostname for your workspace.

1. From the <img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost3.png" alt="My workspace icon" title="My workspace icon" width="16" height="16"> **My workspace** drop-down list, select **Workspace settings**.

---

![Workspace settings](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost11.png "Workspace settings")

---

2. On the **General** screen, update your workplace settings:

   - To change the default icon, click the icon and select **Upload image**. Then, browse and select the icon you want.

   - To change the name of your workspace, edit the text in this field. For example, if you want your workspace to include content for your organization, change this value to the name of your organization.

   - To change your hostname, select **Change hostname**. Change the name of your hostname, and select **Change hostname** again. (You _cannot_ change the domain name, **.docmost.com**.)

---

   ![Workspace settings applied](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost13.png "Workspace settings applied")

---

3. Select **Save**.

   Your workspace name and icon have now been updated in the application.

---


![Workspace name and icon updated](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost14.png "Workspace name and icon updated")


---

## Invite members to a workspace

Invite people to collaborate in your workspace. Before sending the invitation, you can assign the invited members to either an **Admin** or **Member** role. In addition, you can assign the members to groups for which you want them to have access.

1. From your workspace drop-down list, select **Manage members**.


---


![Manage members](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost15.png "Manage members")


---

> 💡 **Tip:** Alternatively, from the left pane, under **Settings** and **Workspace**, select **Members**.


2. From the **Members** page, select **Invite members**.

3. On the **Invite new members** screen, complete the fields:

   - In the **Invite by email** field, enter the email addresses of the people with whom you want to collaborate on the workspace. After each email address, type a comma or enter a space. You can enter up to 50 email addresses.

   - In the **Select role** field, select one of the following roles for all selected users:

     - **Admin**: Can invite and delete members, edit workspace settings, manage spaces and users within the workspace, and assign roles to all members. The Admin role _cannot_ delete the workspace.

     - **Member**: Has access to assigned spaces and can contribute content based on specific permissions. 

    - In the **Add to groups** field, enter the groups for which you want the invited members to have access. (If you have _not_ created any groups yet, leave this field blank. You can add members to groups at a later time.)

> [!NOTE]
> If you want to assign different roles to different members, complete these steps for members for whom you want to assign the _same_ role. Then, repeat these steps for members for whom you want to assign a _different_ role.

---


<img src="https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost16.png" alt="Invite new members" style="border: 2px solid #000; border-radius: 8px; padding: 4px;">


---
          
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
|Date           |Date when the invitation was sent. (If sent less than 24 hours ago, the system displays the amount of time passed since the invitation was sent. For example, 45 minutes ago.)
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

## Resend invitation to a member

After sending an invitation to a member, you can resend the invitation. This is helpful if you have not received a response from the member.

1. From your workspace drop-down list, select **Manage members**.

2. On the **Members** page, select the **Pending** tab.

3. For the member for whom you want to resend the invitation, click the three dots next to their name (**...**), and select **Resend invitation**.

---

![Resend invitation](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost25.png "Resend invitation")

---

   The system resends the invitation to the selected member.


## Revoke invitation to a member

After sending an invitation to a member, you can revoke the invitation. This is helpful when an invitation was accidentally sent to the wrong person.

1. From your workspace drop-down list, select **Manage members**.

2. On the **Members** page, select the **Pending** tab.

3. For the member for whom you want to resend the invitation, click the three dots next to their name (**...**), and select **Revoke invitation**.

---

![Revoke invitation](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost26.png "Revoke invitation")

---

4. At the system prompt, select **Revoke** to confirm deleting the invitation.

   The system revokes the invitation to the selected member, and removes the invited member from the **Pending** tab.


## Delete a member from a workspace

You can delete a member from a workspace.

1. From your workspace drop-down list, select **Manage members**.

2. On the **Members** page, select the **Members** tab.

3. For the member you want to delete from the workspace, click the three dots next to their name (**...**), and select **Delete member**.

---

![Delete member](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost27.png "Delete member")

---

4. At the system prompt, select **Delete** to confirm deleting the member.

   The system deletes the member from the workspace. They no longer appear under the **Members** tab.
  

# Managing spaces

Within a workspace, you can create multiple **_spaces_**. Spaces are dedicated, organized areas within your workspace that group together documents, permissions, and collaborators by project, team, or purpose. You can invite members to spaces and manage their permissions. You can also export spaces.

**Topics**:

* [Create a space](#Create-a-space)
* [Edit space settings](#Edit-space-settings)
* [Add members to a space](#add-members-to-a-space)
* [Remove a member from a space](#remove-a-member-from-a-space)
* [Export a space](#Export-a-space)
* [Delete a space](#Delete-a-space)

## Create a space

Within your workspace, create a new space.

1. From your workspace drop-down list, select **Workspace settings**.

2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.

3. From the **Spaces** screen, select **Create space**.

4. On the **Create space** screen:

   1. In the **Space name** field, type the name of the space. For example: **Human Resources**.

   2. In the **Space slug** field, type the slug for the space, which identifies the page in a unique, user-friendly way. For example: **HR**.

   3. In the **Space description** field, type the purpose of the space. For example: **Includes pages related to annual goals, projections, new hiring requirements, and meeting minutes.**

   4. Select **Create**.

---

![Members tab](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost20.png "Members tab")

---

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

Add individual members to a space for collaboration, and specific permission levels for each member.

> [!NOTE]
> If you want to add multiple users to a space simultaneously, [create a group](#create-a-group) and then [add the entire group as a space member](#grant-group-access-to-a-space).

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

> [!NOTE]
> If you want to assign different roles to different members, complete these steps for members for whom you want to assign the same role. Then, repeat these steps for members for whom you want to assign a different role. 


## Remove a member from a space

You can remove a member from a space.

1. From your workspace drop-down list, select **Workspace settings**.

2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.

3. From the **Spaces** screen, select the space for which you want to edit settings.

---


![Select space to edit](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost24.png "Select space to edit")


---

4. On the following screen, select the **Members** tab.

5. For the member you want to remove from the space, click the three dots next to their name (**...**), and select **Remove space member**.

---

![Remove member](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost28.png "Remove member")

---

4. At the system prompt, select **Remove** to confirm removing the member from the space.

   The system removes the member from the space. They no longer appear under the **Members** tab.


## Export a space

You can export a space in both Markdown and HTML formats for backup, migration, or offline use. Exporting a space allows you to have external access to all content within a space, including all pages and attachments.

1. From your workspace drop-down list, select **Workspace settings**.

2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.

3. From the **Spaces** screen, select the space you want to export.

---


![Select space to export](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost24.png "Select space to export")


---

4. On the following screen, select the **Settings** tab.

5. From the **Export space** section on this screen, select **Export**.

---


![Select Export](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost29a.png "Select Export")


---

6. From the **Export space** screen, select the following:

   1. From the **Format** drop-down list, select the format in which you want to export the space: either **Markdown** or **HTML**.

   2. To include all attachments in the space in the exported file, move the toggle for **Include attachments** to the **On** position.

   3. Select **Export**.

---


![Select Export space options](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost30a.png "Select Export space options")


---

7. Save the .zip file locally.

   Your exported file has been saved successfully.

## Delete a space

If you no longer need a space, you can delete it. For example, you created a space for a small group of members and they have merged into a bigger group that belongs to a different space.

:warning: **Deleting a space deletes all pages, comments, attachments and permissions associated with the space permanently. You _cannot_ undo this action.**


1. From your workspace drop-down list, select **Workspace settings**.

2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.

3. From the **Spaces** screen, select the space you want to delete.

---


![Select space to delete](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost24.png "Select space to delete")


---

4. On the following screen, select the **Settings** tab.

5. From the **Delete space** section on this screen, select **Delete**.

---


![Select Delete](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost31.png "Select Delete")


---

6. At the system prompt, type the name of the space you want to delete and select **Confirm** to delete the space.

This system deletes the space, including all of its pages, comments, attachments and permissions.

# Managing groups

_Groups_ allow you to manage user permissions for multiple users simultaneously. Instead of assigning roles and privileges to individual users, assign them to a group, simplifying access control across your workspace.

All users are assigned to a default group called **Everyone**.

> [!NOTE]
> Only users with **Admin** or **Owner** roles can manage groups, including creating, editing and deleting groups.

**Topics**:

* [Create a group](#create-a-group)
* [Edit group settings](#edit-group-settings)
* [Grant group access to a space](#grant-group-access-to-a-space)
* [Add a member to a group](#add-a-member-to-a-group)
* [Remove a member from a group](#remove-a-member-from-a-group)
* [Delete a group](#delete-a-group)

## Create a group

Create a group to manage user permissions for multiple users simultaneously.

**Procedure**

1. From your workspace drop-down menu, select **Workspace settings**.

2. From the left pane, select **Groups**.

3. From **Groups**, select **Create group**.

4. On the **Create group** screen:

   1. In the **Group name** field, type the name of the group. For example: **Core Engineering Team**.

   2. In the **Group description** field, type a description for the group. For example: **Developers working on the core features for the NovaBuild release.**

   3. In the **Add group members** field, search for and enter the members you want to add to the group. (You can also add members at a later time.)

   4. Select **Create**.

---


![Create group](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost47.png "Create group")


---

On the **Manage Group** screen, the system displays the group.

---


![Group created](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost48.png "Group created")


---

## Edit group settings

After creating a group, you can edit the group's name and description. This is helpful if the name or purpose of the group changed after you created it.

**Procedure**

1. From your workspace drop-down menu, select **Workspace settings**.

2. From the left pane, select **Groups**.

3. From **Groups**, select the group you want.

4. On the **Manage Group** screen, from the three dots (...) on the top right, select **Edit group**.

---


![Edit group](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost49.png "Edit group")


---

5. On the **Edit group** screen, update the **Group name** and **Group description** fields and select **Save**.

---


![Edit group name and description](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost50.png "Edit group name and description")


---

The system saves your updates.

## Grant group access to a space

Instead of adding _individual_ members to a space, you can add _groups_. Assign a specific set of permissions to the entire group. This functionality makes it easy to grant multiple users access and ensure they have the correct permissions for working in the space.

**Procedure**

1. From your workspace drop-down menu, select **Workspace settings**.

2. From the left pane, under **Settings** and **Workspace**, select **Spaces**.

3. From the **Spaces** screen, select the space for which you want to grant group access.

4. From the **Members** tab, select **Add space members**.

5. On the **Add space members** screen:

   1. From the **Add members** field, search for and select the group to which you want to grant access to the space.
 
   2. From the **Select role** field, select one of the following permission levels:

      - **Full access**: Has administrative access to all space settings and pages, and full editing privileges.

      - **Can edit**: Can create and edit pages in the space, but _cannot_ access space settings.

      - **Can view**: Can view all page content but _cannot_ edit any content.

   3. Select **Add**.

---


![Add space members](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost51.png "Add space members")


---

  The system adds the group as a member to the space.

---


![Group added as a space member](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost52.png "Group added as a space member")


---

>[!NOTE]
> If a user has been added as an individual member and as a group member to the same space with different permission levels, the highest permission level applies. For example,  Alex Smith has been added as a member to the space, **Research & Development**, with **Can View** permissions. Alex has also been added to the group, **Core Engineering Team**, which has **Can Edit** permissions to this space. Therefore, Alex has edit privileges for this space. 

## Add a member to a group

After creating a group, you can easily add a member to the group.

**Procedure**

1. From your workspace drop-down menu, select **Workspace settings**.

2. From the left pane, select **Groups**.

3. From **Groups**, select the group you want.

4. On the **Manage Group** screen, select **Add group members**.

5. From the **Add group members** field, search for and enter the users you want to add to the group.

6. Select **Add**.

---


![Add group member](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost53.png "Add group member")


---

The system adds the member to the group.

## Remove a member from a group

If needed, you can easily remove a member from the group.

**Procedure**

1. From your workspace drop-down menu, select **Workspace settings**.

2. From the left pane, select **Groups**.

3. From **Groups**, select the group you want.

4. On the **Manage Group** screen, find the member you want to remove.

5. From the three dots (**...**) next to their name, select **Remove group member**.

6. To confirm removing the member from the group, select **Delete**.

---


![Remove group member](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost54.png "Remove group member")


---

The system removes the member from the group.

## Delete a group

If needed, you can delete a group.

**Procedure**

1. From your workspace drop-down menu, select **Workspace settings**.

2. From the left pane, select **Groups**.

3. From **Groups**, select the group you want to delete.

4. On the **Manage Group** screen, from the three dots (...) on the top right, select **Delete group**.

---


![Delete group](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost55.png "Delete group")


---

5. To confirm deleting the group, select **Delete**.


The system deletes the group.



# Managing pages

Within a space, you can create and manage individual documents, or **_pages_**, which contain the content itself. Each page should contain specific content for the space, such as a department's budget, project roadmap, or annual goals.

**Topics**:

* [Create a page](#Create-a-page)
* [Move a page to a different space](#move-a-page-to-a-different-space)
* [Copy a page to a different space](#copy-a-page-to-a-different-space)
* [Duplicate a page in the same space](#duplicate-a-page-in-the-same-space)
* [Import a page](#Import-a-page)
* [Export a page](#Import-a-page)

## Create a page

Create a page, which contains content within a space. For example, for the Human Resources space, you can create a page that describes the department's annual goals.

1. From the Home page, select the space for which you want to create a page.

---


![Select space to create a page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost32.png "Select space to create a page")


---

2. From the left pane, select **+ New page**. 

---


![New page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost33.png "New page")


---

3. On the new page, type a title for the page, such as **Annual Goals**.

4. Add content to the page. You can use the editing bar to apply headings, alignment, text formatting, links and comments.  

---


![Add content to the page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost34.png "Add content to the page")


---

5. Once you have added content, you can share the page with other members of the space, manage comments, and do other actions related to the page (including but not limited to move, export, print, and view page history).

---


![Manage the page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost35b.png "Manage the page")


---

|Number|Description|
|:-----|:----------| 
|1     |Sets the page edit mode, as described in [Set your profile settings and preferences](#Set-your-profile-settings-and-preferences).
|2     |Shares the page with other members of the space.
|3     |Displays the **Comments** pane.
|4     |Displays the Table of Contents of the page (defined by applied headings).
|5     |Provides additional options, including: <ul><li>**Copy link**: Copies the link to the page for sharing with other users.</li><li>**Full width**: Toggles to the full page width.</li><li>**Page history**: Displays a history of page versions.</li><li>**Move**: Moves the page to another space.</li><li>**Export**: Exports the page to an external file.</li><li>**Print PDF**: Prints a PDF of the page.</li><li>**Move to trash**: Deletes the page (moves to Trash).</li></ul>  
|6     |Displays **Open** and **Resolved** comments on the page.
|7     |Allows you to **Edit**, **Resolve**, and **Delete** comments on the page.

## Move a page to a different space

You can easily move a page to a different space. This is helpful if the content on the page is more suitable for a different space. 

**Procedure**

1. From the Home page, select the space for which you want to move a page.

2. From the list of pages displayed in the space, select the page you want to move.

3. From the left pane, hover the mouse over the page, select the three dots and select **Move**.

---


![Move the page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost37.png "Move the page")


---

4. From **Move page**, select the space to which you want to move the page and select **Move**.

---


![Select the space to move the page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost38.png "Select the space to move the page")


---

   The system moves the page to the selected space.

## Copy a page to a different space

You can easily copy a page to a different space. This allows you to include the same content in multiple spaces, if needed.

**Procedure**

1. From the Home page, select the space for which you want to copy a page.

2. From the list of pages displayed in the space, select the page you want to copy.

3. From the left pane, hover the mouse over the page, select the three dots and select **Copy to space**.

---


![Copy to space](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost39.png "Copy to space")


---

4. From **Copy page**, select the space to which you want to copy the page and select **Copy**.

---


![Select the space to copy the page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost40.png "Select the space to copy the page")


---

   The system copies the page to the selected space.

## Duplicate a page to the same space

You can duplicate a page to the same space. This is helpful if you want to create a page that is similar to an existing page with some slight modifications. Duplicate the page, and then modify the duplicated page as needed.

**Procedure**

1. From the Home page, select the space for which you want to duplicate a page.

2. From the list of pages displayed in the space, select the page you want to duplicate.

3. From the left pane, hover the mouse over the page, select the three dots and select **Duplicate**.

---


![Duplicate page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost41.png "Duplicate page")


---

   The system duplicates the page in the same space, naming it: **Copy of <page name>**. For example, if you duplicated a page called **Annual Goals**, the duplicated page is named: **Copy of Annual Goals**.

---


![Copy page to the same space](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost42.png "Copy page to the same space")


---

## Import a page

You can import pages to a specific space in HTML and Markdown formats. You can also import pages from Notion and Confluence. This allows you to add pages sourced from external content in your space, and share the content with all space members.

**Procedure**

1. From the Home page, select the space for which you want to import a file.

2. From the left pane, hover the mouse over the **Pages** heading, select the three dots and select **Import pages**.

---


![Import pages](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost45.png "Import pages")


---

3. From **Import pages**, select the type of page you want to import:

   - **Markdown**: Imports a page in Markdown format.

   - **HTML**: Imports a page in HTML format.

   - **Notion**: Imports a Notion page.

   - **Confluence**: Imports a Confluence page.

4. Select **Upload file**, and select the page you want to upload (in the selected format).

---


![Upload file](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost46.png "Upload file")


---

   The system imports the file into the selected space.

## Export a page

You can export a page in either Markdown or HTML format for external use. You can select whether to include all subpages and attachments in the exported file.

**Procedure**

1. From the Home page, select the space for which you want to export a page.

2. From the list of pages displayed in the space, select the page you want to export.

3. From the left pane, hover the mouse over the page, select the three dots and select **Export page**.

---


![Export page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost43.png "Export page")


---

4. From **Export page**, select the following:

   1. From **Format**, select whether to export the file in **Markdown** or **HTML** format.

   2. From **Include subpages**, to include all subpages in the exported file, toggle to **On**. 
   
   3. From **Include attachments**, to include all attachments in the exported file, toggle to **On**.

   4. Select **Export**.

---


![Select options for exported page](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/DocMost44.png "Select options for exported page")


---

5. Save the exported file as a .zip file in the selected location.









