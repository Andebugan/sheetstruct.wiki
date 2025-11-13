# Models
## User

`User` must create an account to gain access to other app functions

`User` model:
- `id`: `GUID` - internal unique id
- `Name`: `string`
- `Password`: `secure string`
- `Email`: `string`

When logged in, user can change `Name`, `Password` and `Email`

Password can be reset without logging in

User can delete account if needed

## Sheet

`Sheet` is container for `Component`

`Sheet` has `Name`, `Description` and `Template` flag that can be changed by `User`

`Sheet` model:
- `id`: `GUID` - internal unique id
- `uid`: `GUID` - creator user id
- `Name`: `string`
- `Description`: `string`
- `Template`: `boolean`
- `LastWriteTime`: `datetime` - last time this sheet was edited (for sorting)
- `Components`: `Component[]` - list of com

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

`Component`:
- `id`: `GUID` - unique component id
- `uid`: `GUID` - unique creator user id
- `sid`: `GUID` - unique sheet id, if component is tied to specific sheet
- `Name`: `string` - component name
- `Description`: `string` - component description
- `Template`: `boolean` - template flag
- `VarName`: `string` - name/formula of component variable
- `VarType`: `enum` - type of the component varible
- `VarValue`: `byte[]` - byte array, containing variable value, it should be decoded in correspondance to variable type
- `Style`: `string` - string, containing encoded style **parameters** (sheet position, component size, etc)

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

# API

- API designed to be compliant with standard REST
- auth and access to protec resources via JWT tokens
- first API must be based on v1 root (`api/v1/...`)

API handle template:

---

`/url` **METHOD** - description

**request headers**:

**responce headers**:

**parameters**: None

**request body**:
```JSON
```

**responce body**:
```JSON
```

**status codes**:
- `200 OK`
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `500 Internal Server Error`
- `501 Not Implemented`

---

## Util

`/health` **GET** - health check handle

**parameters**: None

**status codes**:
- `200 OK`

## User

`/user` `GET` - get's current user info

**request headers**:
- `Authorization: Bearer JWT`

**responce body**:
```JSON
{
    "id": "GUID",
    "Name": "string",
    "Email": "string"
}
```

**status codes**:
- `200 OK` - successfully found user info
- `401 Unauthorized` - authentication did not pass
- `500 Internal Server Error` - server exception

---

`/user` `DELETE` - deletes current user

**request headers**:
- `Authorization: Bearer JWT`

**status codes**:
- `200 OK` - successfully deleted user
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - user was not found
- `500 Internal Server Error` - server exception

---

`/user` `PATCH` - changes user data

**request headers**:
- `Authorization: Bearer JWT`

**request body**:
```JSON
{
    "Name": "string",
    "Email": "string"
    "Password": "string"
}
```

**status codes**:
- `200 OK` - successfully updated user
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - user was not found
- `500 Internal Server Error` - server exception

---

`/user` `POST` - creates new user

**request body**:
```JSON
{
    "Name": "string",
    "Email": "string"
    "Password": "string"
}
```

**status codes**:
- `201 Created` - successfully created new user
- `409 Conflict` - user with specified Name/Email already exists
- `500 Internal Server Error` - server exception

---

`/user/auth` `POST` - authentication, uses POST to securely pass login and password

**request body**:
```JSON
{
    "Name": "string",
    "Email": "string"
    "Password": "string"
}
```

**responce headers**:
- `Authorization: Bearer JWT`

**status codes**:
- `200 OK` - authentication successfull
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - user was not found
- `500 Internal Server Error` - server exception

---

`/user/reset` `POST` - resets password

**request body**:
```JSON
{
    "Name": "string",
    "Email": "string"
}
```

**status codes**:
- `200 OK` - reset letter was sent successfully, if user exists
- `500 Internal Server Error` - server exception

`404 Not Found` status code is not recommended to prevent user exposure

## Sheet

`/sheets` `GET` - returns filtered collection of sheets that are avaliable to current user, filter **parameters** are passed as url params

**request headers**:
- `Authorization: Bearer JWT`

**parameters**:
- `template` `boolean`:
    - `true` - show only templates in results
    - `false` - hide templates from results
    - `null` - show templates in results
- `newest` `boolean`:
    - `true` - sorts by last write time descending
    - `false` - sorts by last write time ascending
    - `null` - default sort (by name)

**responce body**:
```JSON
{
    "sheets": [
        {
            "id": "GUID",
            "uid": "GUID",
            "Name": "string",
            "Description": "string",
            "Template": "boolean"
        },
    ]
}
```

**status codes**:
- `200 OK` - successfully returned sheet collection
- `400 Bad Request` - malfromed parameter string
- `401 Unauthorized` - authentication did not pass
- `500 Internal Server Error` - server exception

---

`/sheet` `POST` - create new sheet

**request headers**:
- `Authorization: Bearer JWT`

**request body**:
```JSON
{
    "Name": "string",
    "Description": "string",
    "Template": "boolean"
}
```

**status codes**:
- `201 Created` - successfully created new sheet
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}/clone` `PUT` - create clone from another sheet

**request headers**:
- `Authorization: Bearer JWT`

**status codes**:
- `201 OK` - successfully created sheet clone
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find original sheet info
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}` `GET` - get sheet data

**request headers**:
- `Authorization: Bearer JWT`

**responce body**:
```JSON
{
    "id": "GUID",
    "uid": "GUID",
    "Name": "string",
    "Description": "string",
    "Template": "boolean"
}
```

**status codes**:
- `200 OK` - successfully found sheet information
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find sheet info
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}` `DELETE` - delete sheet

**request headers**:
- `Authorization: Bearer JWT`

**status codes**:
- `200 OK` - successfully deleted sheet
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find sheet info
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}` `PATCH` - update sheet

**responce body**:
```JSON
{
    "uid": "GUID",
    "Name": "string",
    "Description": "string",
    "Template": "boolean"
}
```

**status codes**:
- `200 OK` - successfully updated sheet information
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find sheet info
- `500 Internal Server Error` - server exception

## Component

`/sheet/{sid}/component` `POST` - create new component

**request headers**:
- `Authorization: Bearer JWT`

**request body**:
```JSON
{
    "Name": "string",
    "Description": "string",
    "Template": "boolean",
    "VarName": "string",
    "VarType": "enum",
    "VarValue": "byte[]",
    "Style": "string"
}
```

**status codes**:
- `201 Created` - successfully created new component
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}/component/{cid}/clone` `PUT` - create new component from existing template

**request headers**:
- `Authorization: Bearer JWT`

**status codes**:
- `201 Created` - successfully created component clone
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find original component info
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}/components` `GET` - get all components inside specific sheet

**request headers**:
- `Authorization: Bearer JWT`

**request body**:
```JSON
{
    "components": [
        "id": "GUID",
        "sid": "GUID",
        "Name": "string",
        "Description": "string",
        "Template": "boolean",
        "VarName": "string",
        "VarType": "enum",
        "VarValue": "byte[]",
        "Style": "string"
    ]
}
```

**status codes**:
- `200 OK` - successfully returned component info
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find parent sheet
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}/component/{cid}` `GET` - get specific component

**request headers**:
- `Authorization: Bearer JWT`

**request body**:
```JSON
{
    "id": "GUID",
    "sid": "GUID",
    "Name": "string",
    "Description": "string",
    "Template": "boolean",
    "VarName": "string",
    "VarType": "enum",
    "VarValue": "byte[]",
    "Style": "string"
}
```

**status codes**:
- `200 OK` - successfully returned component info
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find parent sheet/component
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}/component/{cid}` `DELETE` - delete specific component

**request headers**:
- `Authorization: Bearer JWT`

**status codes**:
- `200 OK` - successfully returned component info
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find parent sheet/component
- `500 Internal Server Error` - server exception

---

`/sheet/{sid}/component/{cid}` `PATCH` - update specific component

**request body**:
```JSON
{
    "sid": "GUID",
    "Name": "string",
    "Description": "string",
    "Template": "boolean",
    "VarName": "string",
    "VarType": "enum",
    "VarValue": "byte[]",
    "Style": "string"
}
```

**status codes**:
- `200 OK` - successfully updated component info
- `400 Bad Request` - malfromed request body
- `401 Unauthorized` - authentication did not pass
- `404 Not Found` - unable to find parent sheet/component
- `500 Internal Server Error` - server exception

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

![](./images/login.drawio.png)

## Settings page

Should contain:
- user account settings/management:
    - account deletion button
    - login/password rename menu

![](./images/settings.drawio.png)

## Sheet management page

Should contain:
- sheet action menu (create/delete/edit/etc)
- sheet search/filtering menu

![](./images/sheet-manage.drawio.png)

## Sheet building page

Should contain:
- component action menu (create/create from template/etc)
- component window
- limited sheet actions (rename/clone/export/save as template)

![](./images/sheet-build.drawio.png)

## Components

All components should be derived from general component that has menus which should allow users to use basic component actions (resize, edit, move, clone, etc)

![](./images/component.drawio.png)
