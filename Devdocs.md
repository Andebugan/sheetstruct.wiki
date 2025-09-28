# Models
## User

`User` must create an account to gain access to other app functions

`User` has `Name` (login), `Password`, `Email` (for future emailing functionality) and internal `id`  
Password can be reset without logging in

When logged in, user can change `Name`, `Password` and `Email`

User can delete account if needed

## `Sheet`

`Sheet` is container for `Component`

`Sheet` has `Name`, `Description` and `Template` flag that can be changed by `User`

Via sheet management menu `Sheet` can be:
- created - new empty `Sheet`
- deleted - first into bin, then after some time (around 30 days) - permanently
- renamed - self explanatory
- described - description edit
- imported - from correctly formatted json file, or from text (pasted string, like in Grafana)
- exported - as pdf/json files
- cloned - creates duplicate of existing sheet/template with different name
- changed to/from template

Besides aforementioned operations sheet management menu should allow filtering sheet collection by:
- name (fuzzy string search)
- change date (newest, oldest)
- template flag (true, false, any)

`Template` flag allows `Sheet` to be filtered and to appear as selectable template when new `Sheet` is created with `from template` option in which case new sheet will be cloned from it

## Component

`Component` is a building block from which `Sheet` contents are assembled in the sheet redactor

General properties of a `Component` are:
- `Name` - string display name
- `Description` - self explanatory
- `Template` flag - works similar to `Sheet` (components can be cloned and templated)
- `VarName` - variable name
- `VarType` - variable type
- `VarValue` - variable value

`Component` can be:
- selected/deselected, with multiselection support
- created - as empty from base ones or from template
- edited (changes of name, description, variable and variable value)
- resized
- moved
- cloned
- templated - works similar to `Sheet`
- deleted
- collapsed/uncollapsed (in collapsed name only name is visible, while description shows as tooltip on mouse hover)

There are several basic component types that can be combined together via container component to create more complex structures:
- number (integer[]/float[]) - can be defined as simple number, or number+step in which case it works as a counter
- flag (boolean[])
- text (string[])
- media (audio[]/image[]/gif[])
- container - special type of component that can contain other components as well as other container components (recursion should be possible)

Each type of component will be described later in greater detail

Important note: number of values that each basic component contains is specified by user and can be changed later

### Component variables

Each component (except for container and media) contains specific type of value (int/float/boolean/string) that can be referenced via variable name in other components

Components can use variables of other components inside one `Sheet` to generate their values via formulas

Variable can be referenced via `$VarName`, `$VarName[index]` (variable is multivalue, and number of values is greater that 1)

Variable can be used in variable values of other components or in text, recursive references are not allowed

If used in text after editing is finished variable names will be replaced with respective variable values

In order to avoid creation of homebrew language formulas can use be executed as JavaScript function that receives limited information about existing variables (in form of a dictionary VarName:VarValue), runs in secure context (worker, prohibit system calls, etc.) and returns information in form of changed dictionary

- number component - contains one or multiple float/int values; increase and decrease buttons become available if step is defined as non-zero number
- flag component - contains one or multiple boolean 
- text component - contains text, rendered as markdown
- media component - contains images/audio/gif
- action component - executes variable on press like a button in order to perform some action on other components
- container - contains other components, works as mini sheet, can contain other containers

# Architecture

Proposed app architecture contains at least to components:
- frontend service - SPA responsible for UI/UX
- backend services - collection of several microservices (instead of monolith for practice and future scaleability) that provide:
  - user account actions
  - sheet management actions
  - component actions (for specific sheet)

# Deployment

For MVP:
1. simple docker container for selfhosting (database included)
2. docker-compose for multicontainer deployment

# UI/UX

## Landing page

Should contain:
- app name/version
- sign in/sign up menus

"reset password" menu is planned, but will be implemented later (due to it requiring working mail server integration)

tmp_replace(./images/landing-page.drawio.png)

## Settings page

Should contain:
- user account settings/management:
    - account deletion button
    - login/password rename menu

tmp_replace(./images/user-management.drawio.png)

## Sheet management page

Should contain:
- sheet action menu (create/delete/edit/etc)
- sheet search/filtering menu

tmp_replace(./images/sheet-management.drawio.png)

## Sheet building page

Should contain:
- component action menu (create/create from template/etc)
- component window
- limited sheet actions (rename/clone/export/save as template)

tmp_replace(./images/sheet-building.drawio.png)

## Components

All components should be derived from general component that has menus which should allow users to use basic component actions (resize, edit, move, clone, etc)

tmp_replace(./images/components.drawio.png)

