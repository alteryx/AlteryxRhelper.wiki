## Directory Structure
A common directory structure allows for consistency across tools while easing the automation of some development processes. The following structure should be followed:

- .gitignore - should include the following:
```
.Rproj.user
.Rhistory
.RData
.Ruserdata
*.bak
```
- app.min.css
- app.min.js
- ToolConfig.xml
- ToolGui.html
- ToolIcon.png
- Tool.Rproj
- Supporting_Macros - includes macro and supporting files and data
    - Data - yxdb files needed for macro to run as workflow
        - ToolData1.yxdb
        - ToolData2.yxdb
        - ToolData1.rds
        - ToolData2.rds
    - Helper_Macros - any macros used inside of the main macro and the data necessary for them to run as workflows
        - Data
            - Helper1.yxdb
            
        - Helper1.yxmc
        - Helper2.yxmc
    - Tool.yxmc - main macro
    - Tool1.R - R code used inside of macro (can be extracted with `AlteryxRhelper::extractRcode`)
    - README.Rmd
    - README.md
- Supporting_Files
    - Gui
        - App/
        - layout.html
        - overrides.yaml
        - README.Rmd
        - README.md
    - Samples - all samples and associated data files    
        - Data
             - Data1.yxdb
             - Data2.yxdb
        - Tool.yxmd
        - README.Rmd
        - README.md
    - Tests - all Alteryx-based tests (R unit tests should be in the appropriate R package) and associated data files
        - _tests.json
        - Data
             - Data1.yxdb
             - Data2.yxdb
        - Test.yxmd
        - README.Rmd
        - README.md
    - Help - help documentation; Rmd code can be inserted via `AlteryxRhelper::extractInputOutput` and `AlteryxRhelper::extractConfig`
        - README.Rmd
        - README.md
    - Notes - user notes
        - 01_Note.Rmd
        - 02_Note.Rmd
    - README.md