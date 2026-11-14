## Cybersecurity Final Project: Deliverables & Submission Guidelines (Revised)

This document outlines the final deliverables, submission instructions, and grading criteria for your cybersecurity final project. The project is your opportunity to apply the concepts and skills learned throughout this course to a practical, hands-on challenge.

---

## Project Deliverables

Your entire project will be submitted as a **single GitHub repository**. This repository must contain everything needed to understand, run, and evaluate your work, including a PDF copy of your presentation slides. The presentation itself is delivered **in person, in class** (see Part 3).

### Part 1: Your GitHub Repository

Your repository must be well-organized and contain the following:

* **Source Code:** All source code (e.g., .py, .java, .c, etc.), preferably in a `src/` or `app/` folder. Code must be clean and well-commented.
* **README.md File:** The project homepage, which must include:
  * A clear description of the project's purpose.
  * A list of all dependencies and libraries required.
  * Step-by-step instructions for setup and execution.
  * A usage guide with examples.
* **.gitignore File:** A file specifying which files and directories Git should ignore.



### Part 2: Final Writeup

A **5-7 page report** in PDF format must be included in the repository, preferably in a `docs/` or `report/` folder. The report must contain:

1. Introduction & Purpose ("The What") 
2. Technical Implementation ("The How") 
3. Justification & Analysis ("The Why") 
4. Conclusion 

### Part 3: In-Class Presentation (30 Points)

> **Important change:** The final project presentation is delivered **in person, in class**. A recorded video is **no longer accepted** and will not be graded.

#### Attendance Requirement — Read Carefully

* **Every student must present in class.** If you work in a group, each group member must be present and must speak during the group's presentation.
* **A student who is not present for their presentation receives a zero (0/30) for the presentation component.** There is no recorded, remote, or make-up option.
* The presentation grade is **individual**. One member's absence does not lower the grade of the members who present, and a group cannot present "on behalf of" a missing member.
* Arrive **before class starts** on presentation day. Groups present in the order announced by the instructor, and you are expected to stay for and respect your classmates' presentations.

#### Format & Timing

* **Length:** 10–15 minutes per group, followed by a few minutes of questions from the instructor and class.
* **Speaking time:** Divide the time so that **each member presents a meaningful portion** (e.g., problem/background, architecture and code, live demo, results). Each student should be able to answer questions about the part they presented.
* **Slides:** Prepare a short slide deck (roughly 8–12 slides). Add a PDF copy of your slides to the `docs/` folder of your repository **before** presentation day.
* **Equipment:** Test your laptop, display adapter (HDMI/USB-C), and any software on the classroom setup beforehand. Technical problems on the day are not an excuse for a missing demo — have a backup plan (see below).

#### Required Content

Your presentation must cover:

1. **Introduction & Problem** — What problem does your project address, and why does it matter?
2. **Architecture & Key Code** — A brief walkthrough of how the tool is designed and the most important parts of the code. Do not read code line-by-line.
3. **Live Demonstration** — Run your tool **live** in front of the class, walking through its main features and showing real output.
4. **Results & Conclusions** — What your tool produces, how well it works, its limitations, and what you learned / would do differently.

#### Demo Backup Plan

Live demos can fail. Bring a backup: screenshots or a short screen recording of the tool working, embedded in your slides. Use it **only** if the live demo fails — showing the backup in place of a working live demo will reduce your demonstration score.

#### Professionalism

* Dress and speak as you would for a professional briefing.
* Rehearse as a group and practice your timing; going significantly under or over time will cost points.
* Be ready to answer questions about your design decisions, the tools/libraries you chose, and any limitations.

#### Presentation Grading (30 Points, graded per student)

* **Content & Clarity (15 points):** The student clearly and professionally explains their portion of the project (purpose, design, results) within the time limit.
* **Tool Demonstration (15 points):** The live demonstration works and effectively shows the tool's core functionality and output; the student can answer questions about it.
* **Absent on presentation day:** 0/30.

The instructor will use the [IT 359 Presentation Grading Sheet](IT-359-Presentation-Grading-Sheet) during your presentation.

---

## Recommended GitHub Repository Structure

A well-organized repository is a key part of a professional project.

| File/Folder | Description |
| --- | --- |
| `your-project-name/` | Root directory |
| `├── .gitignore` | Ignores files like virtual environments, compiled code, etc. |
| `├── README.md` | Your project's main documentation and user guide. |
| `├── requirements.txt` | Lists all dependencies (or package.json, pom.xml, etc.). |
| `├── src/` | For all your source code. |
| `└── docs/` | For all supporting documentation. |
| `    ├── Final_Writeup_LastName.pdf` | Your final report. |
| `    └── Presentation_Slides.pdf` | PDF copy of your in-class presentation slides. |

Note: You may include other folders like `data/` or `tests/` as needed.

---

## Submission Instructions

1. Create a **public** GitHub repository and push all project files.
2. Add a PDF copy of your presentation slides to `docs/` before presentation day.
3. Verify the repository is public and all files are accessible.
4. Copy the URL for your main repository page for submission.
5. **Attend class on presentation day and present in person.** Every student must present; a student who is absent receives a zero for the presentation.

---

## Grading Rubric (150 Points Total)

| Component | Criteria | Points |
| --- | --- | --- |
| **GitHub Repository** (60 Points) | **Functionality:** Program runs, is free of major bugs, and achieves goals. | 30 |
|  | **Code Quality & Repo Structure:** Code is well-commented/organized; repo is well-structured. | 15 |
|  | **README & Documentation:** Clear, comprehensive setup and usage instructions. | 15 |
| **Final Writeup** (60 Points) | **Purpose & Introduction:** Problem and goals are clearly defined. | 15 |
|  | **Technical Explanation:** Implementation explained with depth and accuracy. | 23 |
|  | **Justification & Analysis:** Rationale demonstrates critical thinking. | 22 |
| **In-Class Presentation** (30 Points, per student) | **Clarity of Explanation:** Purpose, function, and results explained clearly in person. | 15 |
|  | **Effectiveness of Demonstration:** Live in-class demo successfully showcases capabilities. | 15 |
|  | **Absent on presentation day:** Student receives 0 for the presentation component. | 0 |
