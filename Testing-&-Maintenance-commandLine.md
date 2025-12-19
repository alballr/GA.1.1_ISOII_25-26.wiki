# 1. Introduction
This project will be used to manage the correct use of the command line for the testing exercises, that wawy guaranteeing that the introduced data will be of the correct type.

This was implemented by Alba on the branch [commandLineUI](https://github.com/alballr/GA.1.1_ISOII_25-26/tree/commandLine_UI).

The information regarding the testing phase can be seen in this pdf:
[ISO2-2025-GrupoA11-Testing-P0.pdf](https://github.com/alballr/GA.1.1_ISOII_25-26/blob/commandLine_UI/doc/ISO2-2025-GrupoA11-Testing-P0.pdf)
In addition, in the corresponding reports we can see that a 100% coverage was reached:
### **jacoco report**
<img width="1449" height="105" alt="image" src="https://github.com/user-attachments/assets/b566159d-2dad-409c-97c9-9e226dad6e9d" />
<img width="1120" height="350" alt="image" src="https://github.com/user-attachments/assets/65960c2d-ebfd-4e66-a86f-2a37589c3633" />

### **surefire report**

<img width="1637" height="158" alt="image" src="https://github.com/user-attachments/assets/0ac69728-2630-414e-abaf-0479a4c6d874" />

# 2. Exploratory analysis of changes

## 2.1 FindBugs analysis 
FindBugs reported two bugs in the class commandLine:

**Bug 1**
Details: DM_DEFAULT_ENCODING
Priority: High
Category: I18N
Description: Found reliance on default encoding in new es.uclm.esi.iso2.axx.command_Line_Interface.commandLine(): new java.util.Scanner(InputStream)

This bug explains that, when creating the scanner, there is a dependency on the default input encoding, since Java would use the encoding of the operating system on which the program is running (different for Windows, Linux, Mac...). Therefore, the program may behave differently depending on the system where it is run.

**Bug 2**
Details: NM_CLASS_NAMING_CONVENTION
Priority: Medium
Category: BAD_PRACTICE
Description: The class name es.uclm.esi.iso2.axx.command_Line_Interface.commandLine doesn't start with an upper case letter.

This bug shows a bad practice error, which is that the commandLine class should start with a capital C since this is a convention in Java naming convention.

## 2.2 PMD analysis
In the PMD anaylisis we can se the following violations in the commandLine class:
<img width="864" height="891" alt="image" src="https://github.com/user-attachments/assets/e32951af-0406-45a8-ab4b-cc75daf2b962" />
<img width="852" height="314" alt="image" src="https://github.com/user-attachments/assets/344d680e-a14a-482c-8d28-b6417f0eac5b" />

As a summary most of this violations just show inconsistencies in the naming of variables that can make them confusing and therefore  reduce readability and long-term maintainability.

The main categories of PMD violations include:
* Unnecesary boolean comparisons
* Very short or unclear variable names
* Variables that could be declared final
* DD-anomaly warnings related to bad use of variables and innecessary assignations.

## 2.3 Checkstyle analysis
There's a total of 93 errors recognised in the code. Here's the summary made by the plugin:
<img width="589" height="570" alt="image" src="https://github.com/user-attachments/assets/f8cb9f4d-4174-41bb-829f-93b2df4e6a00" />

# 3. Priority criterion
The priority of maintenance actions is determined using the following criteria:

Impact on program correctness
Risk of runtime errors
Effect on maintainability
Effort required to apply the change
Priority levels:

* **1 (High):** Correctness bugs affecting execution
* **2 (Medium):** Structural and maintainability issues
* **3 (Low):** Cosmetic and style improvements
* **- (Not executed ): Not taken into account for maintenance plan

# 4. Feasibility analysis

|change | Type | Priority | Reason |
| -- | -- | -- | -- |
| DM_DEFAULT_ENCODING |  | 1 | Important mistake regarding compatibility and internationalization
| DesignForExtension | | 1 | Variables, methods and classes not declared final or protected for future extension
| VisibilityModifier | | 1 | Visibility problem regarding the scanner, not protected
| NeedBraces | | 2 | Absence of {} in if/else clauses. Good modification for code clarity and legibility.
| RightCurly| | 2 | Incorrect placement of }. Good modification for code clarity and legibility.
| TypeNaming/ NM_CLASS_NAMING_CONVENTION | | 3 |  name of class not appropiate to java convention. Not important but good to modify.
| Javadocs| | 3 | Javadoc not present in the project. Important for documentation and future manteinance but not critical.
| WhitespaceAfter/arround| | 3 | Missing spaces in the code. Not critical but good for code clarity
| DD- anomaly | | - | Problem regarding innecesary variable assignation. Not real problem, doesn't affect our code.
| RegexpSingleline| | - | Unused spaces at the end of line. Not important nor affects clarity
| FileTabCharacter| | - | Use of spaces instead of tabs. Impact in style and legibility but not important.
| FinalParameters | | - | Problem regarding output variable method. Not really important nor a true error
| SimplifyBooleanExpression/ unnecessary comparisons | | - | problems regarding while (flag == true). Not practical to simplify
| Law of demeter | | - | These violations don't really affect the code.

# 5. Task assignment to developers
Due to the simplicity of the class, the whole corrections will be assigned to just one developer.
