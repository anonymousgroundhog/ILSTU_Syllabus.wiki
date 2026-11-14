# IT 360: Final Project Deliverables

## Project Overview

This final project requires you to develop a tool or script that addresses a specific problem in the field of digital forensics. You will be responsible for the entire project lifecycle, from conception and development to documentation and presentation. The goal is to apply the concepts learned in class to a practical, hands-on challenge.

**Total Points:** 150

Submission Guidelines

* Your entire project will be submitted as a single link to a public GitHub repository.
* You must add your instructor as a collaborator to the repository before the deadline.
* No other submission methods will be accepted.
* The repository must contain three core components: the programming project, a detailed written report, and a PDF copy of your presentation slides.
* The presentation is delivered **in person, in class**. Every student must present; a student who is absent on presentation day receives a zero for the presentation.

---

## Breakdown of Deliverables

### 1. GitHub Repository & Programming Project (75 Points)

This is the core of your project. Your repository should be well-organized and contain a functional digital forensics tool.

* **Functionality (45 points):** The tool must work as described and successfully perform a digital forensics task (e.g., metadata extraction, file carving, log analysis, etc.).
* **Code Quality (15 points):** Code should be clean, well-commented, and efficiently written.
* **Repository & README.md (15 points):** The repository must be logically structured. The README.md file in the root directory must contain a project overview, a list of features, and clear instructions on how to set up and run your tool.

### 2. Written Report (45 Points)

A detailed report documenting your project must be included in the repository, preferably in PDF format. The report should follow this structure:

* **Introduction (8 points):** What is the purpose of your project? What problem in digital forensics does it solve?
* **Technical Implementation (14 points):** Describe the technical details of your project. What languages, libraries, and techniques did you use, and why?
* **Results (8 points):** Provide a clear outline of the results your tool produces. Include sample outputs, screenshots, or generated reports.
* **Lessons Learned & Conclusion (15 points):** Conclude your report with a section on lessons learned. This section should detail what did and didn't work during your project development and what you would do differently in the future.

### 3. In-Class Presentation (30 Points)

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

The instructor will use the [IT 360 Presentation Grading Sheet](IT-360-Presentation-Grading-Sheet) during your presentation.

---

## Recommended GitHub Repository Structure

To maintain a clean and organized project, please follow this general folder structure within your repository:

* **`/your-project-name`**
  * `src/`
  * `main.py`
  * `module1.py`
  * *(other source code files)*


* `docs/`
  * `final_report.pdf`
  * `presentation_slides.pdf`
  * *(any other supporting documents or images for the report)*


* `data/`
  * `sample_evidence.dd`
  * *(any sample files your tool needs to run for a demo)*


* `.gitignore`
  * `LICENSE`
  * `README.md` (Must contain project overview and setup instructions)
  * `requirements.txt` (List of Python packages or other dependencies)

---

Grading Rubric

This rubric details how the final project will be evaluated. Each component will be assessed based on the quality and completeness of the work submitted.

| Criteria | Exemplary (Full Points) | Proficient (75%) | Developing (50%) | Unsatisfactory (<50%) | Points |
| --- | --- | --- | --- | --- | --- |
| **Programming Project (75 pts)** | | | | | |
| Functionality | Tool is fully functional, handles errors gracefully, and performs its forensic task effectively and efficiently. | Tool is functional and performs its core task, but may have minor bugs or unhandled edge cases. | Tool has significant bugs, is partially functional, or fails to complete its core task reliably. | Tool is non-functional, does not run, or fails to perform its intended task. | /45 |
| Code Quality | Code is exceptionally clean, well-commented, logically structured, and follows best practices. | Code is readable and adequately commented. The structure is logical. | Code is difficult to read, lacks sufficient comments, or is poorly structured. | Code is disorganized, uncommented, and difficult to comprehend. | /15 |
| Repository & README.md | Repository is perfectly organized. README.md is professional, comprehensive, and provides flawless setup/run instructions. | Repository is well-organized. README.md contains all required information and instructions are clear. | Repository is disorganized, or the README.md is missing key information or has unclear instructions. | Repository is a mess of files. README.md is missing or completely inadequate. | /15 |
| **Written Report (45 pts)** |  |  |  |  |  |
| Intro & Technical Details | Purpose is expertly defined. Technical explanation is thorough, insightful, and demonstrates a deep understanding of the concepts. | Purpose is clearly stated. Technical details are accurate and cover all necessary aspects of the implementation. | Purpose is unclear or poorly defined. Technical details are superficial or contain inaccuracies. | Purpose is not defined. Technical details are missing or fundamentally incorrect. | /22 |
| Results & Lessons Learned | Results are clearly presented and analyzed. Lessons learned section offers deep, insightful reflection on the project's challenges and successes. | Results are presented clearly. Lessons learned section effectively discusses what worked and what didn't. | Results are confusing or incomplete. Lessons learned section is superficial or simply lists problems without reflection. | Results are missing or incomprehensible. Lessons learned section is absent. | /23 |
| **In-Class Presentation (30 pts, per student)** |  |  |  |  |  |
| Content & Clarity | Presentation is engaging, professional, and explains the project with exceptional clarity. The 10-15 minute time limit is used effectively. | Presentation is clear, covers all required points, and adheres to the time limit. | Presentation is difficult to follow, misses key points, or is significantly over/under the time limit. | Presentation is unclear, unprofessional, and fails to explain the project. | /15 |
| Tool Demo | The demonstration is smooth, comprehensive, and effectively showcases the tool's full capabilities and outputs. | The demonstration is successful and clearly shows the tool's core functionality. | The demonstration is flawed, fails to show key features, or the tool crashes. | No demonstration is provided, or the tool does not work during the demo. | /15 |
| Attendance | Student is present and presents their portion in class. | — | — | **Student absent on presentation day: 0/30 for the presentation.** | Required |
| | **Total** |  |  |  |  | **/150** |

---