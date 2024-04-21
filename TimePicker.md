# Overview 
![Compatible with Model Driven App](https://img.shields.io/badge/Model%20Driven%20App-742774?logo=powerapps&logoColor=white)
![Type Standard](https://img.shields.io/badge/Type-Standard-742774)
![Template Field](https://img.shields.io/badge/Template-Field-informational)
![Version 1.0.0](https://img.shields.io/badge/Version-1.0.0-success)
[![Sponsor on Github](https://img.shields.io/badge/Sponsor%20this%20component-323330?logo=githubsponsors)](https://github.com/sponsors/khoait)

TimePicker only displays the time part of a datetime field and supports quick values from a dropdown.

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/21a23553-1df1-4ebb-85be-b1646676c647" width="500" alt="time picker component screenshot"/>


# Features
- Supports new look
- Use date part from another DateTime field
- Placeholder
- Increment step
- Use 12-hour or 24-hour cycle
- Freeform
- Start hour, end hour

# Component Props

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/852cfc6b-df9d-4565-98a5-c99a98fdf2fe" width="500" alt="component properties"/>


| Property             | Usage | Type            | Description |
| -------------------- | ------| --------------- | ----------- | 
| **Bound Field***     | bound | DateTime        | The datetime field that the component is bound to |
| Date Anchor          | input | DateOnly / DateTime | The field that provide the date part for the control |
| Placeholder          | input | Single Line Text | The text that shows when no value is selected |
| Increment            | input | Whole number    | Time increments, in minutes, of the options in the dropdown |
| Use 12-hour cycle    | input | Enum            | Yes / No. Whether to use 12-hour cycle. Default: No. Use 24-hour cycle |
| Freeform             | input | Enum            | Yes / No. If yes, the TimePicker allows freeform user input, rather than restricting to the default increments. The input will still be restricted to valid time values. Default: No |
| Start Hour           | input | Whole number    | Start hour (inclusive) for the time range, 0-23 |
| End Hour             | input | Whole number    | End hour (exclusive) for the time range, 1-24 |

** is a required prop

# Usage

## Supports New Look

<img src="https://github.com/khoait/DCE.PCF/assets/8686497/fbf7afa8-c5a1-4766-8dfa-f64ef79cc7fb" width="500" alt="time picker in new look"/>

(TODO)

## Use date anchor for fixed date part
(TODO)

## Free input
(TODO)

### Set value to null
(TODO)

## Limitation
- ❌ Custom validation message

# CHANGELOG
## 1.0.0 - _latest_ [![Latest Release](https://img.shields.io/badge/release-v1.0.6.0-success)](https://github.com/khoait/DCE.PCF/releases)
- first release

# TODO