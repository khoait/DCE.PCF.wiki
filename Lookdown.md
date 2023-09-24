# Overview 
![Compatible with Model Driven App](https://img.shields.io/badge/Model%20Driven%20App-742774?logo=powerapps&logoColor=white)
![Type Virtual](https://img.shields.io/badge/Type-Virtual-742774)
![Template Field](https://img.shields.io/badge/Template-Field-informational)
![Version 1.0.0](https://img.shields.io/badge/Version-1.0.0-success)
[![Sponsor on Github](https://img.shields.io/badge/Sponsor%20this%20component-323330?logo=githubsponsors)](https://github.com/sponsors/khoait)

Lookdown is a simplified way to reference data in a table in Model Driven App. The OOTB Lookup control requires users to type or click the search icon to open the dropdown list. Lookdown control saves users a click by opening a dropdown list right away. It also provides advanced features such as dynamic filter, grouping, and showing option icon.

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/c151a295-1655-4f13-8048-98159fdcd2cf" width="800" alt="lookdown component screenshot"/>


# Features
- 1-click dropdown
- Clean design
- Minimal configuration
- Options grouping
- Option icon with entity icon or record image
- Dynamic filtering

# Component Props

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/f84afc67-93ec-4d64-9f1a-7448af15ee11" width="500" alt="component properties"/>


| Property             | Usage | Type            | Description |
| -------------------- | ------| --------------- | ----------- | 
| **Bound Field***     | bound | Lookup          | The lookup field that the component is bound to |
| Custom Filter        | input | Single Line Text / Multiple Lines Text | Additional filter to be added to the Lookup view. Custom filter should be serialized as a FetchXML <filter> node. |
| Group By Field       | input | Single Line Text | The logical name of the column form the lookup table that is used to group the options |
| Show Icon            | input | Enum            | None / Use Entity Icon / Use Record Image. Whether to show an icon in option item. Default: None |
| Icon Size            | input | Enum            | Normal / Large. Icon size applicable when showing icon. Default: Normal |

** is a required prop


# Usage

## Simple Dropdown

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/e8c46390-7308-438d-8549-995fe49245cc" width="500" alt="simple dropdown" />

## Grouping

<img width="500" alt="lookdown grouping" src="https://github.com/khoait/DCE.PCF/assets/8686497/59d8182a-8c79-41b6-98db-951b66365d1b">

## Show Icon

### Table icon

<img width="500" alt="lookdown option table icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/44663fd9-d314-47cc-abd5-f484bebf109f">


### Record image

<img width="500" alt="look down option record icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/5d308c1a-7c89-4f09-8122-c5cc2c622ceb">

### Large icon

<img width="500" alt="large icon" src="https://github.com/khoait/DCE.PCF/assets/8686497/2e9a6a78-34fa-44d3-a1cd-4d68fb049a95">


## Dynamic Filter

### Use View Configuration


### Use Custom Filter

<img width="400" alt="custom filter prop" src="https://github.com/khoait/DCE.PCF/assets/8686497/e857c3a5-60b8-4c09-81e1-b9e78d6717f5">


<img width="500" alt="custom filter prop" src="https://github.com/khoait/DCE.PCF/assets/8686497/8f42a60b-626f-49f3-a36a-35d02536e42f">


## Limitation
- ❌ No paging for large dataset

# CHANGELOG

## 1.0.0 - _latest_ [![Latest Release](https://img.shields.io/badge/release-v1.0.3.0-success)](https://github.com/khoait/DCE.PCF/releases)
- First release


# TODO
1. Permission Handling
2. Error Handling