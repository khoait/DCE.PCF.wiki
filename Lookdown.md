# Overview 
![Compatible with Model Driven App](https://img.shields.io/badge/Model%20Driven%20App-742774?logo=powerapps&logoColor=white)
![Type Virtual](https://img.shields.io/badge/Type-Virtual-742774)
![Template Field](https://img.shields.io/badge/Template-Field-informational)
![Version 1.3.3](https://img.shields.io/badge/Version-1.3.3-success)
[![Sponsor on Github](https://img.shields.io/badge/Sponsor%20this%20component-323330?logo=githubsponsors)](https://github.com/sponsors/khoait)

Lookdown is a simplified way to reference data in a table in Model Driven App. The OOTB Lookup control requires users to type or click the search icon to open the dropdown list. Lookdown control saves users a click by opening a dropdown list right away. Hence it's best to use for simple reference/configuration table lookup. It also provides advanced features such as dynamic filter, grouping, and showing option icon.


<img src="https://github.com/user-attachments/assets/cfefd5e6-fc6d-48c4-94a1-7e1f21922f18" width="800" alt="lookdown component screenshot"/>



# Features
- 1-click dropdown
- Clean design
- Minimal configuration
- Options grouping
- Option icon with entity icon or record image
- Dynamic filtering
- Dynamic display text
- Advanced commands

# Component Props

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/f84afc67-93ec-4d64-9f1a-7448af15ee11" width="500" alt="component properties"/>


| Property             | Usage | Type            | Description |
| -------------------- | ------| --------------- | ----------- | 
| **Lookup Field***     | bound | Lookup          | The lookup field that the component is bound to |
| Custom Filter        | input | Single Line Text <br> Multiple Lines Text | Additional filter to be added to the Lookup view. Custom filter should be serialized as a FetchXML `<filter>` node. |
| Group By Field       | input | Single Line Text | The logical name of the column form the lookup table that is used to group the options |
| Option Display Template | input | Single Line Text | Dynamic template to display option text. |
| Selected Option Display Template | input | Single Line Text | Dynamic template to display selected option text. Default to option text if not provided. |
| Show Icon            | input | Enum <br> `None` `Use Entity Icon` `Use Record Image` | Whether to show an icon in option item. Default: None |
| Icon Size            | input | Enum <br> `Normal` `Large`  | Icon size applicable when showing icon. Default: Normal |
| Open Record Command  | input | Enum <br> `No` `Inline` `Dialog` | Show command button to open the lookup record. Default: No. |
| Quick Create Command | input | Enum <br> `Yes` `No` | Show command to quick create new option. Default: No. |
| Lookup Panel Command | input | Enum <br> `Yes` `No` | Show command to open the Lookup Panel. Default: No. |
| Language Pack Path   | input | Single Line Text | Path to a resx web resource, relative to the environment url (eg. /webresources/new_/resx/Lookdown.1033.resx), to be used as Language Pack. Default to English if not provided. |

** is a required prop


# Usage

## Simple Dropdown

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/e8c46390-7308-438d-8549-995fe49245cc" width="500" alt="simple dropdown" />


Show options as a normal dropdown. Data is retrieved from a view selected in the lookup field properties. The view definition will be used to sort and filter the dropdown list. If no view or more than one views are selected, the OOTB Lookup view will be used to retrieve data.

<img width="200" alt="lookup view" src="https://github.com/khoait/DCE.PCF/assets/8686497/33b54835-a904-4def-94c7-fd501749e06b">


> 📝 **Note**: There is no paging when loading data. The component will only load maximum 5000 records. This should be enough for most configuration/reference data table cases.

## Grouping

<img width="500" alt="lookdown grouping" src="https://github.com/khoait/DCE.PCF/assets/8686497/59d8182a-8c79-41b6-98db-951b66365d1b">


Grouping can be done by specifying a column in the lookup table to be used as group header.

> 📝 **Note**: The component does not attempt to order the groups. The groups are presented on a 'first come, first served' basis. For example if grouping by country, and the first row is for country 'Ireland', then the first displayed group will be 'Ireland'.

## Show Icon

### Table icon

<img width="500" alt="lookdown option table icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/44663fd9-d314-47cc-abd5-f484bebf109f">

If showing table icon, the Modern Image (.svg) will be used preferably if exists, otherwise if icon size is set to Large, 32x32 icon will be used if exists, else 16x16 icon will be used.

### Record image

<img width="500" alt="look down option record icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/5d308c1a-7c89-4f09-8122-c5cc2c622ceb">

The control will use the image from the Primary Image Attribute configured in the lookup table.

<img width="400" alt="look down option record icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/170dab21-dbdc-45fc-97af-7b4b3257ba4a">


### Large icon

<img width="500" alt="large icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/2e9a6a78-34fa-44d3-a1cd-4d68fb049a95">


## Dynamic Filter

When you want to filter data dynamically or depend on other fields on the form, you can use templating tokens to insert data to view filter dynamically.

Templating token syntax: `{{ field_logical_name_on_form }}`

With complex values such as a Lookup field, you can access its id or name using `{{ lookup_field.id }}` or `{{ lookup_field.name }}`

Templating tokens can be used in both **Lookup View filter** and **Custom Filter property**

> ❗ **Important**: the fields you want to insert to the Lookup View must be available on the form, either visible or invisible

### Use View Configuration

<img width="400" alt="view filter" src="https://github.com/khoait/DCE.PCF/assets/8686497/0dca33de-5c8f-4f7e-bbc8-f69887285a67">

The sample filter above shows how dynamic tokens can be inserted. The view is filtered for all counties with province value matching address line 3 or address line 4 on the Student form.

It's better to create an additional view to be used in the lookdown component so it won't affect other views. Because if users open a view with templating tokens directly, it will just show an empty view as tokens are treated as normal text values.

If you don't want empty views or want to reuse existing views and want to add a custom filter, you can use `Custom Filter` prop below.

### Use Custom Filter

<img width="400" alt="custom filter prop" src="https://github.com/khoait/DCE.PCF/assets/8686497/e857c3a5-60b8-4c09-81e1-b9e78d6717f5">

sample custom filter in the screenshot above:

```xml
<filter><condition attribute="storm_provincecode" operator="eq" value="{{ storm_provincecode }}"/></filter>
```
This adds an additional condition to filter for all counties that have the same province as the province field on the form.

You can add your custom filter node with templating tokens in the custom filter property of the component as a static text.

Or you can bind the custom filter property to a hidden field on the form, then use form script to populate the hidden field with a custom filter dynamically, the filter can even contain templating tokens if you want.

<img width="500" alt="custom filter prop" src="https://github.com/khoait/DCE.PCF/assets/8686497/8f42a60b-626f-49f3-a36a-35d02536e42f">

## Dynamic Option Display Text Template

Options text and selected option text can be dynamically configured using templating tokens.

Columns in the lookup table are used as templating tokens. For example, for a lookup to the Contact table, you can have different display text for options and selected options:

- Option Display Template : `{{ fullname }} ({{ emailaddress1 }})`
- Selected Option Display Template : `{{ fullname }} - {{ emailaddress1 }}`

If the selected option display template is not provided, option display template will be used.

If both templates are not provided, Primary Attribute of the lookup table will be used.

## Language

you can add your own language by passing a URL to a .resx web resource to the `Language Pack Path` property.

you can use the default English language pack here [PolyLookup.1033.resx](https://github.com/khoait/DCE.PCF/blob/main/LookdownComponent/Lookdown/strings/Lookdown.1033.resx) as the template to create a new resx web resource in your environment, then update the value in your language. 

you can use this VS Code extension to help you edit the resx web resource in a user interface https://marketplace.visualstudio.com/items?itemName=DominicVonk.vscode-resx-editor

For example, the resx web resource looks like this

```
https://<org>.crm.dynamics.com/WebResources/storm_/resx/Lookdown.1066.resx
```

the value passed to the `Language Pack Path` can be relative and won't need the environment part. it looks like this:
```
/WebResources/storm_/resx/Lookdown.1066.resx
```


## Limitation
- ❌ No paging for large dataset

# CHANGELOG
## 1.3.3
- fixed disabled style

## 1.3.1
- fixed minor bugs

## 1.3.0
- supports new look
- fixed a bug where dropdown doesn't refresh when dependent fields change
- added clear button

## 1.2.0
- added language support

## 1.1.0 
- Option display text template
- Open record, quick create, lookup panel commands

## 1.0.1
- fixed control display error in form editor

## 1.0.0
- First release


# TODO
1. ⏹️ Permission Handling
2. ⏹️ Error Handling
3. ✅ Localization
4. ⏹️ Unit tests