---
title: "Predictive Refresh Components"
author: "Dylan Blanchard"
date: "June 30, 2016"
output: html_document
---

This document provides a description of the steps towards 'refreshing' a predictive tool. This document is limited to 'refresh' components, and thus, new tools and tool-specific feature changes are beyond the scope of this document.

## Directory Structure
A common directory structure allows for consistency across tools while easing the automation of some development processes. The following structure should be followed:

- .gitignore 
- app.min.css
- app.min.js
- ToolConfig.xml
- ToolGui.html
- ToolIcon.png
- Tool.Rproj
- Supporting_Macros
    - Data
        - ToolData1.yxdb
        - ToolData2.yxdb
        - ToolData1.rds
        - ToolData2.rds
    - Helper_Macros
        - Data
            - Helper1.yxdb
            
        - Helper1.yxmc
        - Helper2.yxmc
    - Tool.yxmc
    - Tool1.R
    - README.Rmd
    - README.md
- Supporting_Files
    - Gui
        - App/
        - layout.html
        - overrides.yaml
        - README.Rmd
        - README.md
    - Samples    
        - Data
             - Data1.yxdb
             - Data2.yxdb
        - Tool.yxmd
        - README.Rmd
        - README.md
    - Tests
        - _tests.json
        - Data
             - Data1.yxdb
             - Data2.yxdb
        - Test.yxmd
        - README.Rmd
        - README.md
    - Help
        - README.Rmd
        - README.md
    - Notes
        - 01_Note.Rmd
        - 02_Note.Rmd
    - README.md
       
        
## UI Refresh
1. Convert existing UI elements to HTML/JS via `AlteryxRhelper::createPluginFromMacro()`
2. Evaluate UI components for re-design, particularly to make them more digestable for 'Annie'
3. Add tooltips/change text/components as determined by __2__
4. If needed: create/request additional widgets

## Backend Refresh
1. Code abstraction
    a. Create comparison test in Alteryx using the _test_ tool. This should be a simple comparison just to ensure the output of the new macro matches the output of the old one.
    b. Move all `'%Question%'` constant definitions to the top of program.  
    c. Reduce code to a `payload > toolNameProcess > results` sequence. This is effectively wrapping the exisisting block of code into a function call where the parameters are determined by the question constant. Ensure comparison test runs successfully. The function `AlteryxRhelper::makeInput` can 
    d. Abstract backend code to functions. Add to appropriate package (e.g. 'AlteryxPrescriptive, AlteryxSim, AlteryxPredictive').
    e. Write unit tests for functions.
    f. Refactor backend code where necessary. Ensure unit tests pass
    g. Get code reviewed
    h. If _d_ exposed more functionality, update UI accordingly. __NOTE__ : If previous tool is to be replaced rather than deprecated, names for interface elements, inputs, and outputs should remain identical to previous ones for purposes of backwards compatibility.
2. Feature enhancement - on a tool-by-tool basis
3. Metadata - if at all possible metadata should be accurately preserved by use of standard Alteryx tools instead of via `AlteryxFullUpdate`

## Backend Refresh Step-by-step Simple Example
Existing tool:
```
data <- read.Alteryx("#1")

col <- '%Question.columnName%'

newDf <- data.frame(cumsum(data[, col]))
names(newDf) <- col
write.Alteryx(newDf,1)
```

Step 1.b
```
col <- '%Question.firstColumnName%'

data <- read.Alteryx("#1")

newDf <- data.frame(cumsum(data[, col]))
names(newDf) <- col
write.Alteryx(newDf,1)
```

Step 1.c
```
library(AlteryxRhelper)

config <- list(
  columnName = dropdownInput('%Question.columnName%', 'x')
)

inputs <- list(
  data1 = read.Alteryx2("#1")
)

payload <- list(
  config = config,
  inputs = inputs
)

process <- function(payload) {
  columnName <- payload[['config']][['columnName']]
  data <- payload[['inputs']][['data1']]
  newDf <- data.frame(cumsum(data[, columnName]))
  names(newDf) <- columnName
  newDf
}

result <- process(payload)

write.Alteryx(result,1)
```

Step 1.d
```
library(AlteryxRhelper)
library(AlteryxPredictive) 

config <- list(
  columnName = dropdownInput('%Question.columnName%', 'x')
)

inputs <- list(
  data1 = read.Alteryx2("#1")
)

payload <- list(
  config = config,
  inputs = inputs
)

result <- process(payload)

write.Alteryx(result,1)
```
Inside AlteryxPredictive Package:
```
#' Apply cumsum to desired column of incoming data
#' 
#' @param data incoming dataframe
#' @param columnName name of column to apply cumsum to
#' @return dataframe with 1 column - named columnName - with cumsum results
process <- function(payload) {
  columnName <- payload[['config']][['columnName']]
  data <- payload[['inputs']][['data1']]
  newDf <- data.frame(cumsum(data[, columnName]))
  names(newDf) <- columnName
  newDf
}
```

Step 1.e. 
Inside AlteryxPredictive Package:
```
test_that ("process function returns dataframe with proper dimensions", {
  config <- list(
    columnName = 'x'
  )
  inputs <- list(
    data1 = data.frame(x = 1:5, y = 11:15)
  )
  payload <- list(
    config = config,
    inputs = inputs
  )
  expect_that(process(payload), is_a("data.frame"))
  expect_that(dim(process(payload)), equals(c(5,1)))
})
```

Step 1.f. 
```
library(AlteryxRhelper)
library(AlteryxPredictive) 

config <- list(
  columnName = dropdownInput('%Question.columnName%', 'x')
)

data <- list(
  data = read.Alteryx2("#1")
)

payload <- list(
  config = config,
  data = data
)

result <- process(payload)

write.Alteryx(result,1)
```
Inside Alteryx Predictive:
```
#' Apply function to desired column of incoming data
#' 
#' @param data incoming dataframe
#' @param columnName name of column to apply function to
#' @param f function to apply
#' @return dataframe with 1 column - named columnName - with f results
applyFToCol <- function(data, columnName, f = cumsum) {
 newDf <- data.frame(f(data[, columnName]))
 names(newDf) <- columnName
 newDf
}

#' Function to take payload and execute cumsum function on payload
#' 
#' @param payload list with config and inputs
#' @return dataframe with 1 column
process <- function(payload) {
  applyFToCol(
    data = payload[['inputs']][['data1']],
    columnName = payload[['config']][['columnName']]
  )
}
```

## Rally Components
* _Theme_: Predictive Refresh
    + _Feature_: Tool
        + _Story_: UI Refresh
            + _Task_: Convert existing UI to HTML/JS
            + _Task_: UI update planning
            + _Task_: Change existing components based on planning
            + _Task_: Create/Request Additional Widgets
            + _Task_: Incorporate Additional Widgets into UI
            + _Task_: UI/UX Approval
        + _Story_: Code Refresh
            + _Task_: Create comparison test
            + _Task_: Move `'%Question%'` constants
            + _Task_: Convert to `payload > process > results` sequence
            + _Task_: Abstract code to functions. 
            + Above steps not all complete until comparison test passes
            + _Task_: Write function unit tests
            + _Task_: Refactor backend code where appropriate
            + Above steps not all complete until unit tests pass
            + _Task_: Code Review - assigned to someone other than tool creator
            + _Task_: Integrate with UI refresh
        + _Story_: Report Refresh
        + _Story_: Feature enhancement
            + Tasks vary by tool
        + _Story_: Metadata - where possible, avoid the use of AlteryxFullUpdate code
            + Varies by tool
            + _Task_: Review - Assigned to someone other than tool creator
        + _Story_: Hardening
            + _Task_: Request Icon
            + _Task_: QA Powow
            + _Task_: UI/UX Review
            + _Task_: Help Review
        + _Story_: Regression Test - not owned by tool maker
        + _Story_: Icon - CS
        + _Story_: Help file - CS