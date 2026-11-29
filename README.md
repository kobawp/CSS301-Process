# Graduation Learning Plan: Becoming an Entry-Level PCB Design Engineer

![Printed Circuit Board Layout](https://www.nutsvolts.com/uploads/articles/NV_1104_Johnson_large.jpg)
<sub>Image Source: Nuts & Volts Magazine ("NV_1104_Johnson_large", Nov. 2004)</sub>

> **Prepared for:** Husky student pursuing a job as an Entry-Level PCB Design Engineer  
> **Prepared by:** Kobe Huynh  
> **Date:** November 28, 2026  

## Table of Contents
- [Purpose](#purpose)
- [Selecting Upper-Division Electrical Engineering Electives](#selecting-upper-division-electrical-engineering-electives)
- [Mastering PCB Design Software](#mastering-pcb-design-software)
- [Building a Version-Controlled Hardware Portfolio](#building-a-version-controlled-hardware-portfolio)
- [Optimizing Your Engineering Resume](#optimizing-your-engineering-resume)
- [References](#references)

---

## Purpose

Landing an entry-level Printed Circuit Board (PCB) design role takes more than passing standard electrical engineering classes. Hiring managers and recruiters prefer hands-on experience and familiarity with industry workflows before graduation, because companies want new hires who can contribute to real hardware teams without extensive onboarding. Following these best practices helps you build practical design skills alongside your UW Bothell coursework, so you graduate ready to compete for entry-level PCB design positions. The purpose of this plan is to guide you through timing your electives during Junior and Senior year, learning Electronic Design Automation (EDA) tools, documenting personal projects, and optimizing your resume for recruiters.

---

## Selecting Upper-Division Electrical Engineering Electives

UW Bothell offers specialized electives in embedded systems, power electronics, and radio-frequency design only once per academic year. Each of them relies on specific junior-level prerequisites[^1]. Missing one prerequisite in junior year can push a needed senior elective back by an entire year. Hardware engineering teams look for graduates who understand switching power supplies, high-speed signal routing, and microcontroller interfacing rather than basic circuit theory alone.

Plan out quarter-specific electives two to three quarters ahead to avoid missing single-quarter offerings. For example, finishing B EE 332 and B EE 361 during junior year unlocks fall- or winter-only courses like B EE 425 (Microprocessor System Design) and B EE 450 (Power Electronics)[^1]. These courses cover the power regulation and signal integrity concepts which are used on almost every circuit board. 

Refer to Figure 1 to align this prerequisite chain with software training and hardware build milestones before the senior capstone.

**Figure 1: UWB Elective Prerequisite Sequence and PCB Milestone Schedule**
![UWB Elective Prerequisite Sequence and PCB Milestone Schedule](uwb-pcb-gantt-chart.png)

---

## Mastering PCB Design Software

Engineering teams use EDA software to turn circuit schematics into verified manufacturing files. Most job descriptions filter applicants by specific tool experience. Startups and smaller teams often use KiCad, while larger hardware companies usually run Altium Designer, so knowing only one tool limits your options. Companies expect entry-level PCB designers to handle schematic capture, footprint creation, and Design Rule Checks (DRC) without needing basic software training on the job.

Complete structured EDA training modules to build proficiency in both open-source and commercial layout EDA tools. For instance, working through the [LearnTube KiCad PCB Design Course](https://learntube.ai/learn/course/pcb-design-using-kicad)[^2] builds strong schematic-to-layout skills, while practicing in Altium Designer builds experience with the multi-layer routing and Gerber export workflows that are common in the engineering industry. 

---

## Building a Version-Controlled Hardware Portfolio

Hiring managers evaluate entry-level hardware applicants by looking at completed board designs instead of relying only on class lists. Public repositories that track schematic revisions, layout choices, and Bill of Materials (BOM) updates show recruiters that you know how to follow professional revision control and hardware debugging habits. During technical interviews, recruiters often open an applicant's repository and ask why specific components, trace widths, or ground planes were chosen.

Publish complete personal PCB projects on GitHub to show end-to-end board development. For example, uploading source schematics, 3D board renders, DRC logs, and oscilloscope test results for a custom two- or four-layer microcontroller board gives interviewers concrete proof of manufacturable layout skills.

---

## Optimizing Your Engineering Resume

Technical recruiters and Applicant Tracking Systems (ATS) scan resumes for specific hardware metrics, EDA software names, and lab testing skills rather than course titles. Dense paragraphs or vague class summaries hide your hands-on layout work during initial resume screening. Recruiters often spend less than a minute on a first pass, so generic lab descriptions blend in with other graduates.

Structure a one-page, single-column technical resume using the [r/EngineeringResumes Wiki](https://www.reddit.com/r/EngineeringResumes/wiki/index/)[^3] guidelines to quantify hardware outcomes with the STAR or XYZ bullet method. For example, replace vague class descriptions with specific project bullets, such as routing a four-layer STM32 board in Altium Designer with 50-ohm controlled impedance traces, while leaving out summary statements and placing dedicated Skills and Projects sections above Education.


---

## References

[^1]: University of Washington Bothell, "Electrical Engineering Course Descriptions," *UW.edu*, n.d. [Online]. Available: https://www.uwb.edu/stem/undergraduate/majors/bsee/courses. [Accessed Nov. 28, 2026].

[^2]: LearnTube, "PCB Design Using KiCad," *Learntube.ai*, n.d. [Online]. Available: https://learntube.ai/learn/course/pcb-design-using-kicad. [Accessed Nov. 28, 2026].

[^3]: r/EngineeringResumes Community, "Engineering Resumes Wiki," *Reddit.com*, n.d. [Online]. Available: https://www.reddit.com/r/EngineeringResumes/wiki/index/. [Accessed Nov. 28, 2026].

[word count: 644]
