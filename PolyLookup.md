# Overview 

PolyLookup is a multi-select control in Model Driven App. It allows users to select one or more items from a list of options.

PolyLookup control supports various types of relationships such as OOTB N-N relationship, custom N-N relationship, and N-N using Connection table.

**Compatible**: ✅ Model Driven App

**Type**: Virtual

**Template**: Field

**Version**: 1.0.12. [Download](https://github.com/khoait/DCE.PCF/releases)

# Features
- Supports various types of N-N relationships
- Clean design
- Minimal configuration
- Optionally output selected as text

# Component Props

<img src="https://user-images.githubusercontent.com/8686497/222184714-ee39699d-532e-4cf2-9351-5a0df7dd30ea.png" width="400" />

| Property               | Usage | Type            | Description |
| ---------------------- | ------| --------------- | ----------- | 
| **Bound Field***       | bound | SingleLine.Text | The field to host the control and output value |
| **Relationship Type*** | input | Enum            | Many to many / Custom N-N / Connection. _Only Many-to-many is supported in v1.0.10_ |
| **Relationship Name*** | input | SingleLine.Text | the many-to-many relationship name |
| **Output Selected***   | input | Enum            | Whether the control should output selected items as text |
| Sort By                | input | SingleLine.Text | Sort suggestions by attribute name with direction (asc/desc). Default: the Primary Name Attribute of 
| Item Limit             | input | Whole.None      | Maximum number of selected items |
| Allow Quick Create     | input | Enum (Yes/No)   | Enable or disable the Quick Create button |

** is a required prop

# Usage

## Example

<img src="https://user-images.githubusercontent.com/8686497/222137928-3ede4dc2-4276-4afc-9d9c-57d181e30365.png" width="800" />

## Empty state

<img src="https://user-images.githubusercontent.com/8686497/222136641-497d0d84-4901-4129-acd6-1b8ef1cba8fc.png" width="400" />

"Course Categories" is automatically retrieved from Table Plural Name

## Suggestions

### Empty search term
<img src="https://user-images.githubusercontent.com/8686497/222142259-1c6b9291-8201-499e-9f0c-1416f468fde2.png" width="400" />

When user first clicks on the control and the search term is empty, it will load the first 50 records from the associated table.

The page size 50 is retrieved from the user's from personal settings.

<img src="https://user-images.githubusercontent.com/8686497/222157230-98d375d0-0d2b-4660-b50f-999f0f6b8bb0.png" width="400" />

### Search

<img src="https://user-images.githubusercontent.com/8686497/222158545-85bd2d75-5517-4a59-a8ae-5e36d4a7ebae.png" width="400" />

When user starts typing, the control will search for records having Primary Name Attribute starts with the search term from the associated table.

There is a 100ms delay before the control starts searching.

### Sorting

<img src="https://user-images.githubusercontent.com/8686497/222450351-e9599918-e56f-4996-a8f3-025472e83f6a.png" width="400" />

The suggestion list can be sorted by one or more attributes in the associated table other than the default Primary Name attribute. This is helpful when you have a list of options that are not alphabetically sorted. List of sort attributes should be a comma-separated string and the sorting direction, ascending or descending, can be configure by adding `asc` or `desc` after the attribute name. For example, `storm_sortnumber, storm_name desc`

<img src="https://user-images.githubusercontent.com/8686497/222451361-23968397-c99c-4bfc-942f-545f527e4912.png" width="400" />

### Quick Create

<img src="https://user-images.githubusercontent.com/8686497/223473749-43e76637-5153-44a5-af84-41f716297a74.png" width="400" />

The Quick Create button helps users quickly create a new option right in the current form without navigating away.

#### Quick Create Form
The Quick Create button can open the table's Quick Create Form, if **"Allow Quick Create" is enabled** in table settings and **a Quick Create form is created**.

> **Important**: an additional requirement for Quick Create Form to display is that there must be a lookup to the associated table and the lookup field is required. After you verified that the Quick Create Form is shown correctly by clicking the Quick Create button, you can safely delete the lookup field if you don't need it.

If "Allow Quick Create" isn't enabled, the main form will be used as a dialog.

## Selected items

Selected items are retrieved from the underlying relationship. When user selects an item from the suggestion list, the control will create a new associated record in the relationship. And when user remove an item from the selected items, the control will delete the associated record in the relationship.

## Disabled State

When the field is set as read-only in form designer, the control is disabled respectively.

<img src="https://user-images.githubusercontent.com/8686497/222163408-64884fba-0473-4b89-91e5-a5c8ddc04796.png" width="400" />

## Output selected items as text

The control can output the selected items as a comma-separated string to the Bound Field. When the selected items are changed, output will be updated accordingly.

You can leverage this feature to handle the change event of the output field to add more logic when selected items are changed.

This can be enabled optionally in the control properties.

<img src="https://user-images.githubusercontent.com/8686497/222165377-60823008-8f46-40f2-bc52-4836399f1461.png" width="400" />

# CHANGELOG
## 1.0.12
- Added Quick Create button

## 1.0.11
- Added page limit prop

## 1.0.10
- First release


# TODO
1. Permission Handling
2. Error Handling