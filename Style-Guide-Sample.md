_The following content is a sample Style Guide document created for a project in which I was the Lead Technical Writer. All proprietary information has been removed for the purposes of this writing sample._

***

**Table of Contents**

* [Introduction](#INTRODUCTION)
* [Formatting](#FORMTATTING)
    * [Bold](##Bold)
    * [Italics](##Italics)
    * [Code](##Code)
    * [Code Blocks](##Code_Blocks)
    * [Underline](##Underline)
    * [Lists](##Lists)
* [Syntax](#SYNTAX)
    * [UI Interactions](##UI_Interactions)
    * [Writing Steps](##Writing_Steps)
    * [Numbers](##Numbers)
    * [Roles](##Roles)
    * [Acronyms](##Acronyms)

# INTRODUCTION
This style guide is meant to provide standard guidance and examples for writing, editing, and styling documentation. This style guide should be applied to all instructional documentation such as build guides, user guides, test cases, Standard Operating Procedures, etc. It does not apply to Requirements Traceability Matrices.

This style guide does not include template branding or guidance, such as how to format headings, lists, paragraph spacing, etc. – this information is set up and explained in the templates themselves. The purpose of this style guide is to cover the writing and styling rules for the content written in our established, branded templates.

Technical Writers/Testers, Configuration Managers, and other documentation support personnel should reference this guide when drafting and editing materials to be finalized and delivered. As more examples or standards are discovered, the Lead Technical Writer and Configuration Manager will update this style guide and distribute to the appropriate team members.

***NOTE:** These standards are based on the Microsoft Manual of Style (MMOS), though there may be some deviation. Where the MMOS and this style guide conflict, this style guide takes precedence.

# FORMATTING
The following sections define the formatting standards for the content written within our project templates. Formatting for headings, lists, paragraph spacing, etc. is built-in to the templates and therefore, is not defined in this style guide. Refer to the templates for paragraph formatting standards.
## Bold
Bold clickable/selectable buttons, page objects, and menu items.
> Click the Directory Namespace tab.
## Italics
Italicize file locations, file names, page names, and field names.
> Alter the following lines in the _/etc/gitlab/gitlab.rb_ file relevant to organizational SMTP setup.
## Code
Use the Courier New font for code and commands.
> Log in to the _myfid-0_ container using the `kubectl exec` command.
## Code Blocks
Indent paragraphs for code blocks (longer than a single command or commands that extend past one line).
> Run the following command:

        /opt/radiantone/vds/bin/vdsconfig.sh set-property -name "specialSettings(SKIP_HOSTNAME_VERIFICATION)" -value "true"
## Underline
Use underline sparingly and only when absolutely necessary for emphasis or to avoid confusion and ambiguity.
> If the repository size limit needs to be changed, <u>at the Group level</u> (rather than the Global level as was done in the previous steps), navigate to **Admin > Settings > General**.
## Lists
For lists of items with an introductory word or phrase, bold the introductory word(s), followed by a dash.
> * **Compliance Manager** – automates access certifications
> * **Lifecycle Manager** – manages changes to access
> * **AI Services** – enables the delivery of Predictive Identity


# SYNTAX
The following sections define the syntactical standards for the content written within our project templates. Complying with these standards helps ensure documents written by multiple authors are consistent and concise. 
## UI Interactions
Buttons and other UI elements are "clicked;" list/menu items are "selected."
> Click the **Directory Namespace** tab.

> Select **ou (organizational unit)** from the **Level type** drop-down list.
#  
Don't include "button" or "menu item" - just the action and the item name.
> Click <strike>the</strike> **Save** <strike>button</strike>.
#  
“Right-click,” “double-click,” “drop-down” are hyphenated.
> Right-click **ou=idss** and select **Import LDIF**.
#  
Use “\>” for a series of menus/clicked items/screens.
> Navigate to **Admin > Settings > General**.
#  
"Select"/"de-select" a check box (two words) or radio button.
> Select the **read_registry** check box.
#  
"Enter" typed text; use quotations around the text to enter, if specified.
> Enter “o=authdata” in the **Naming Context** text box.
#  
"Navigate to" a site, location, or series of menu items/tabs to access a particular screen.
> Navigate to the file location using PowerShell.
## Writing Steps
Start all steps with the action, followed by the field name/page name (where applicable).
> Select **Role** from the **Entitlements** drop-down.
#  
Don’t reference the button/field/etc. location in the step unless there would be confusion without it (e.g., there are multiple Save buttons on the page, or the item isn’t immediately visible on the page).
> Click **Save** <strike>located at the bottom of the form</strike>.
#  
Make all lists parallel; start with the same word form and follow similar sentence structure, verb tense, etc.
> The following items have been configured in each MP’s SailPoint instance as part of the SAAR baseline template:
> * SailPoint Identity Attributes were updated to enable SailPoint Attribute Identity Mapping.
> * SAAR form fields were modified to only show signature and date block for all approvers.
> * Company Name and Contract Number fields were added to only show if user is a contractor.
#  
"Log in" (two words) is a verb; "login" (on word) is a noun.
> _Verb_: Navigate to the worker node and log in.

> _Noun_: Enter credentials in the login screen.
#  
Match the case of the UI, e.g., if the button is all lowercase, the reference to that button in the instructions should be lowercase.
> _If the button is all caps_: Click **OK**. 

> _If the button is lowercase_: Click **ok**.
#  
Delete unnecessary words, such as “in order to,” “that,” “as a result,” etc. If the sentence makes sense without the word or phrase, remove it.
> <strike>In order</strike> to submit a new request, click **Request Access**.

> Ensure <strike>that</strike> **Auto-save** is selected.

> <strike>As a result,</strike> the _Summary_ page displays.

## Numbers
Spell out numbers one through ten unless used in a series (references the same type of item) within a sentence or paragraph that contains larger numbers.
> Select between 1 to 16 roles.

> _or_

> Select up to four roles.
## Roles
Spell out "administrator," "developer/development," etc. instead of "admin," "dev," etc. unless it is in reference to text in the UI.
> _Role_: Log in as the Administrator.

> _UI Reference_: Click the **Admin** menu and select **Settings**.
## Acronyms
If an acronym is introduced earlier in the document, use the acronym in every instance thereafter (not the spelled-out form), except if referencing the UI and it's spelled out there.
> This solution will establish a federated identity governance service for DISA and its Mission Partners (MPs).

> _later in the document_

> This must be completed for each MP-specific instance of SailPoint desired.