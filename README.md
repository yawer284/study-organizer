# Study Organizer (Linux)

A local-first study planner and motivational dashboard built for Linux to organize university courses (lectures and labs), prioritize backlog topics, and recommend effective study techniques.

---

## 1. Requirements Analysis (SRS)

<details>
<summary><b>Click to expand Functional & Non-Functional Requirements</b></summary>

### Functional Requirements

#### User Requirements
1. A student can add a new course and specify whether it consists of lectures only or both lectures and labs.
2. A student can set the exam date and priority level for each course.
3. A student can add individual lectures and labs under each course and update their difficulty and completion status.
4. A student can view personalized recommendations showing **what to study next** and **how to study** each topic.
5. A student can log completed study sessions and rate their level of understanding.
6. A student can view a motivational dashboard displaying progress bars, exam countdowns, daily study streaks, and earned points.

#### System Requirements
1. The system shall maintain a database of courses storing course attributes (`course_name`, `structure_type`, `exam_date`, `priority_level`).
2. The system shall validate course structure before saving a study item by preventing `lab` items from being added to courses marked as `lecture_only`.
3. The system shall store lecture and lab records linked to their parent course, tracking each item's `title`, `difficulty`, `estimated_duration`, and `status`.
4. The system shall generate a prioritized daily study list by applying a ranking algorithm that evaluates exam proximity, course priority, item difficulty, and incomplete backlog items.
5. The system shall assign a recommended study technique by matching the item's type (`lecture` vs. `lab`), difficulty, and status against predefined study rules.
6. The system shall record study session logs (`date`, `duration`, `understanding_score`) and automatically update the item's status to `needs_review` if the understanding score is below `3`.
7. The system shall calculate and display real-time completion percentages (separated for lectures and labs), consecutive study streak days, and experience points (XP).

### Non-Functional Requirements
* **Portability:** The application should run smoothly on Linux operating systems such as Ubuntu.
* **Performance:** The dashboard and daily study recommendations should load within 2 seconds.
* **Usability:** The interface should allow adding a course or logging a study session in fewer than 3 clicks.
* **Reliability:** All courses, study items, and session logs must be stored reliably in a local database with zero data loss.
* **Maintainability:** The architecture should be modular to allow adding new study techniques or dashboard widgets easily.

</details>

---

## 2. System Behavior (Activity Diagram)

![Activity Diagram](Docs/Activity%20Diagram.png)

---

## 3. Use Case Modeling

### Use Case Diagram
![Use Case Diagram](Docs/Use%20case%20diagram.png)

### Use Case Descriptions

<details>
<summary><b>Click to expand Detailed Use Case Descriptions (UC1 – UC3)</b></summary>

#### Use Case 1: Add Course
* **Identifier and Name:** UC1 Add Course
* **Initiator:** Student
* **Goal:** Allow the student to register a new course, define its structure (lectures only or lectures and labs), and add its study items.
* **Precondition:** The Study Organizer application is open and running on the student's Linux system.
* **Postcondition:** The course, its lectures, and any optional labs are saved in the local database, and study priorities are updated.
* **Assumptions:** We assume the student knows the course name, exam date, and syllabus topics (lectures and labs).
* **Main Success Scenario:**
  1. The student selects the "Add Course" option.
  2. The system displays the course creation form.
  3. The student enters the course name, exam date, priority level, and selects the course structure type (`Lecture Only` or `Lecture + Lab`).
  4. The student adds the course lectures (`Add Lectures`).
  5. The system validates the entered data and saves the course record to the database.
  6. The system recalculates study priorities and confirms that the course was added.
* **Extensions:**
  * **4.a** The student selects the `Lecture + Lab` structure type (`Add Labs`).
    * **4.a.1** The system enables the lab entry section.
    * **4.a.2** The student enters the lab titles and difficulty levels, then proceeds to step 5.
  * **5.a** The student enters an empty or duplicate course name.
    * **5.a.1** The system displays an "Invalid or Duplicate Course Name" error message and asks the student to re-enter the details.

---

#### Use Case 2: View Dashboard
* **Identifier and Name:** UC2 View Dashboard
* **Initiator:** Student
* **Goal:** Enable the student to monitor their academic progress, exam countdowns, and daily study streak, while viewing personalized recommendations on what and how to study.
* **Precondition:** The Study Organizer application is running and at least one course with study items exists in the database.
* **Postcondition:** The dashboard displays updated completion rates, streak counters, and a prioritized daily study plan.
* **Assumptions:** We assume the local system date is accurate so exam countdowns and daily streaks are calculated properly.
* **Main Success Scenario:**
  1. The student opens or navigates to the main dashboard.
  2. The system retrieves all courses and incomplete study items from the database.
  3. The system ranks incomplete items based on exam proximity, course priority, and difficulty (`View Study Recommendations`).
  4. The system assigns a recommended study method (such as Active Recall, Feynman Technique, or Hands-on Practice) to each top item.
  5. The system displays course progress bars (separated for lectures and labs), exam countdowns, study streak, and the top recommended tasks.
* **Extensions:**
  * **2.a** No courses or study items exist in the database.
    * **2.a.1** The system displays an empty-state welcome screen and prompts the student to add a new course.

---

#### Use Case 3: Log Study Session
* **Identifier and Name:** UC3 Log Study Session
* **Initiator:** Student
* **Goal:** Allow the student to record a completed study session for a lecture or lab, rate their understanding, and update their progress metrics.
* **Precondition:** The student has selected an incomplete lecture or lab from the dashboard or course view.
* **Postcondition:** The study session is stored in the database, the item status is updated (`Completed` or `Needs Review`), and XP and study streaks are updated.
* **Assumptions:** We assume the student has finished studying the selected topic before logging the session.
* **Main Success Scenario:**
  1. The student selects a lecture or lab and clicks "Log Study Session".
  2. The system displays the session logging form.
  3. The student enters the session duration in minutes and submits a rating for their understanding from 1 to 5 (`Rate Understanding`).
  4. The system verifies that the understanding score is 3 or higher.
  5. The system saves the session record, marks the study item as `Completed`, awards XP, and updates the daily study streak.
* **Extensions:**
  * **3.a** The student enters an invalid duration (zero or negative minutes).
    * **3.a.1** The system displays an "Invalid Duration" message and asks the student to enter a valid number of minutes.
  * **4.a** The student submits an understanding score below 3 (`Flag Item for Review`).
    * **4.a.1** The system marks the study item status as `Needs Review` instead of `Completed` and increases its priority for future study plans.
    * **4.a.2** The system still saves the study duration to update the daily study streak.

</details>

## 4. System Interaction (Sequence Diagram)

![Sequence Diagram](Docs/Sequence%20Diagram.png)

## 5. System Structure (Class Diagram)

![Class Diagram](Docs/Class%20Diagram.png)

## 6. Data Flow Diagrams

### Context Diagram
![Context Diagram](Docs/Context.png)

### Level-0 Data Flow Diagram (DFD)
![Level-0 DFD](Docs/DFD.png)