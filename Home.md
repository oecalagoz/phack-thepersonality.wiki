_Creator: **Ömer Emre Can Alagöz**_ _Supervisor: **Michele Nuijten**_
***
Tilburg University, Department of Methodology and Statistics
***
_Project: Creating a Shiny application to illustrate p-hacking behaviours in psychological research_

***

**## Aim:**
Aim of this project was providing an application for social sciences students/researchers to show them how some basic and common behaviours could dramatically change the statistical results. Using real-world datasets and also providing some brief information regarding when and why these behaviours could be harmful to the research forms the didactic part of the application. People, especially students, who do not know much about these issues are expected to be intrigued with this introductory real-life examples; and ones with some basic knowledge are expected to comprehend their effect through practising these p-hacking behaviours.
***

**## Method & Procedure:**
The project was started with deciding on the topic of research and identifying databases. After deciding on personality research, databases examined and candidate datasets were investigated thoroughly to see if they are suitable for the purpose of the application. Simultaneously, which p-hacking behaviours will be implemented were also decided. These are including control variables without substantial reasons, increasing the number of predictors in the regression analysis, removing outliers blindfolded, and measuring a variable by using different indicators of the construct. Subsequently, selected raw datasets were cleaned and prepared for further steps. For the design of the application, what kind of a user interface will be used was decided. It includes panels on sides containing the input options (e.g. removing outlier or adding a predictor) and an output section in the middle of the page which contains a graph, a table, and a verdict section to present how changing these inputs affect the statistical results, mainly the p-value and the direction of the effect. Then, these p-hacking options were coded by using the R language. This step involves creating functions, implementing conditional terms, and HTML adaptations. As intended at the beginning of the study, these options are available in the application; the application is ready to serve as a didactic and illustrative example of p-hacking within the psychological research.
