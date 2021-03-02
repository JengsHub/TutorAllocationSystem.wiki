[[_TOC_]]
# Domain class diagram
![Domain_Analysis_Diagrams_-_Class_diagram__combined_](uploads/048c5dcc228964225438d70add783176/Domain_Analysis_Diagrams_-_Class_diagram__combined_.png)

## Tutor Preference System (TPS)

- Data from TPS is used as the entry point into our system
- Outputs a CSV file
- Output from TPS is captured in the following classes: Preference, Staff and Availability

## Preference

- Stores high level information about a tutor&#39;s suitability to be allocated to particular Unit
- Attributes staff preference score &amp; lecturer preference score is the primary deciding factor in whether or not a tutor is selected or placed
  - staff preference score: indicate on a scale from 1 (most preferred) to 3 (least preferred) how much the tutor wants to teach the unit
  - lecturer preference score: indicate on a scale from 1 (least suitable) to 5 (very suitable) how much the lecturer of the unit prefers that tutor.

## Staff

- Stores more sensitive personal details of a staff member and is less likely to change with regard to the allocation period.
- Contains staff&#39;s availability information from the Availability class

## Availability

- Contains a staff member&#39;s available hours within teaching weeks

## Tutor Allocation System (TAS)

- TAS outputs a spreadsheet which is used to provide an initial allocation of tutors to activities
- It should also be noted that output\_pre.csv is a spreadsheet that provides predetermined allocations (by the lecturers) that are set before supplying information to TAS and thus takes priority over TAS output.

## Constraint

- Some common rules:
  - Consequent activities limitation (more than 4 hours)
  - Hour per day limitation (more than 8 hours per day)
  - Hour per week limitation (usually 30 hours)
  - Number of class per unit (usually 2-3 per TA)
  - Exception per unit basis
  - Number of activity per TA (usually 1-2 for new TA)
- The types of rules generally don&#39;t change; however the numbers in the rules are likely to. The system should check the allocations for any constraint violated (there could be hard and soft constraints) and suggest alternatives.

## Allocation and Allocations

- An Allocation essentially represents a single row in the output of TAS (i.e. one staff allocated to one activity). Allocations class is a collection of Allocation class objects.
- Allocations are first initialised based on the output from TAS.
- However, when designing we should also take into account the 2 main goals of our system:
  - The system should check the Allocations to see if all the business Constraints are followed, alerts the user and suggests fixes.
  - The system should allow for staff and lecturers to approve or reject each individual Allocation.

## Allocate+

- Allocate+ is a secondary source of data from &quot;student facing&quot; modules of the system
- Outputs a CSV file. It provides the most accurate data on the current available Activities and Units. Our system will need to check for updates from Allocate+ as it is quite frequent for a Unit or Activity to be added or removed and thus the Allocations need to be adjusted accordingly.

## Role

- Role is an abstract class. Which functions as a superclass for the following classes
  - Coordinator Class
  - Lecturer Class
  - TA Class
- Each staff member is either one of the three above types. It&#39;s also possible for Lecturers to be a TA in other units, and their permissions should be reflected per unit.
- The Role class uses the Permission class to determine the level of permission a particular user has.
- We have decided to go with composition over inheritance here because the Role of each Staff member is also dependent on which Unit they are in and composition gives better flexibility.

## Coordinator, Lecturer &amp; TA

- Each of these three classes represent a user&#39;s role in a particular unit enrolment
- A Coordinator is defined as a staff member performing the role of a Unit Coordinator
- A Lecturer is defined as a staff member performing the role of a Unit Lecturer
- A TA is defined as a staff member performing the role of a Teaching Associate

## Permission

- Permission determines what kind of operations a given staff member can do and what information they can view in a given unit.
- A fine-tuned permission system is probably needed on top of the role system because lecturers may decide to delegate their tasks (i.e. approving allocation) to a TA, who usually doesn&#39;t have that permission.

# Glossary

- Teaching Associate (TA):
 The most common role for staff, sometimes referred to as &#39;Tutor&#39; however their tasks are often more varied than just tutoring, examples being Marking, monitoring lectures, or coordinating workshops.
- Lecturer:
 Lecturer here defines the person who is lecturing the unit, not the title. This also often means they are responsible for offering/accepting/rejecting TA to Activity allocations.
- Staff:
 This refers to the pool of all people from the preferences list that are staff or candidates to be TA&#39;s and hence could become staff.
- Unit:
 A unit is a structured set of teaching, running activities for students that require TA&#39;s and Lecturer(s) to coordinate and run.
- Activity:
 Any scheduled teaching of the cohort, typically has a type such as &quot;Workshop&quot;, may require multiple TA&#39;s and may involve any number of students.
- Tutor Preference System (TPS):
 The source of preference data where TA&#39;s (And candidates) submit their preference for units with a ranking, and Lecturers (Usually) rank their preference/suitability for the candidates.
- Tutor Allocation System (TAS):
 An optimisation system that takes the preference data from TPS and generates a first draft. Typically not perfect and requires amending.
- TA Preference:
 A TA Candidate or Staff&#39;s submission of interest for a particular unit, often with a ranking and the hours they believe they can work. The TA usually ranks the unit 1-3, 1 being first, 3 being 3rd
- Lecturer Preference:
 The lecturers ranking of suitability for the TA&#39;s interested in their unit. The suitability is usually a number between 5 and 0. Highly suitable being 5 and 0 being unsuitable.
- Constraint:
 Any rule of employment that restricts how many, or which activities a person can take, such as &quot;Consequent activities limitation (more than 4 hours)&quot;

# References
For full domain analysis, you can refer to this document: [Domain_Analysis_Report.docx](uploads/51e1ebaa5661a2821d500bc80e1dd6ca/Domain_Analysis_Report.docx)