# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20VS%20Class%20Diagram.jpg)
This diagram was created in Visual Studio, but it is a feature that must be added during installation (Visual Studio Page).  The relationships (associations) must be added using the toolbox.  In doing that it adds more code to your classes.  Visual Paradigm is better.

## Console Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/wilsondwayne/ConsoleApp15/blob/master/ConsoleAppProject/Images/distance%20converter%20screenprt%201.png)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*
## Web App Screen Shots (16 Marks)
*A screen shot of the Web App version of the distance converter should be placed here*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 6.0 | 31,680 | 31,680| correct |
| 02 | Miles to Feet | miles = 3.0 | 15,840| 15,840 |correct  |
| 03 | Feet to Miles | feet = 10,000| 1.89| 1.8939393939... |incorrect|
| 04 | Feet to Miles | feet = 5,725 | 1.08 |1.084280303...  |incorrect |
| 05 | Miles to Metres | miles = 3.0 | 4,828.03 | 4,828.03 | correct|
| 06 | Miles to Metres | miles = 7.0 | 11,265.41 | 11,265.38 |incorrect |
| 07 | Metres to Miles | metres = 24.0 | 38,624.26 |38,624.15999...  |incorrect|
| 08 | Miles to Metres | metres = 5 | 8,046.72 | 8,046.72  |correct |
| 09 | Metres to Feet | metres = 6.0 | 19.69 | 19.68 |incorrect|
| 10 | Metres to Feet | metres = 1.0 | 3.28 | 3.28 |correct  |
| 11 | Feet to Metres | feet = 10.5 | 3.2| 3.2 |correct   |
| 12 | Feet to Metres | feet = 15 | 4.57 |4.57  |correct    |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message |  | |
| 02 | Invalid unit | choice = 55 | Error Message |  | |
| 03 | Invalid number | choice = "miles" | Error Message |  | |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation