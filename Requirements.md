# Iteration 1: Requirements

## Table of Contents:
* [Team Squadroid Members](https://github.com/akgvn/PrepMaster/wiki/Requirements#team-squadroid)
* [Vision Statement](https://github.com/akgvn/PrepMaster/wiki/Requirements#vision-statement)
* [Feature List](https://github.com/akgvn/PrepMaster/wiki/Requirements#feature-list)
* [Domain Analysis](https://github.com/akgvn/PrepMaster/wiki/Requirements#domain-analysis)
* [UML Use Case Diagram](https://github.com/akgvn/PrepMaster/wiki/Requirements#uml-use-case-diagram)
* [Key Use Cases](https://github.com/akgvn/PrepMaster/wiki/Requirements#key-use-cases)
* [UI Sketches](https://github.com/akgvn/PrepMaster/wiki/Requirements#ui-sketches)
* [Architectural Vision](https://github.com/akgvn/PrepMaster/wiki/Requirements#architectural-vision)

## Team Squadroid:
* Abdulkerim Güven (201711033)
* Vural Can Şişman (201611055)
* Mustafa Kayhan Arıcan (201611004)
* Mustafa İpek (201611031)

## Vision Statement

Our goal is to help Preparatory School students learn and remember English words more efficiently.

PrepMaster will accomplish this by enabling students to study English in short bursts on their smart phone, everyday.
Students will use PrepMaster everyday to go over the English words they learned in school that week, and if there is need, to study earlier weeks' words.

PrepMaster will use SuperMemo algorithm to make sure students retain their knowledge of words.

## Feature List
* Practicing English words
	* Multiple choice questions
	* Filling the blanks
	* Word - meaning matching
* Keeping statistics
	* Individual Correct / False statistics for students.
	* Leaderboards for ranking best students.
* Timing the particular questions for helping individual students to remember the words they've had problems with in the past using the SuperMemo reminding algorithm.
* (Optional) Real-time quiz for students with teacher preparing the questions and deciding the start/end times.
* (Optional) Dictionary functionality.

## Domain Analysis

In our school, Preparatory School is comprised of 4 sections (A1, A2, B1, B2) and each section is comprised of 8 weeks. Each week has a number of words that a student must learn. These words later show up in quizzes and exams.


## UML Use Case Diagram
![UML Use Case Diagram](uml.png "UML Use Case Diagram")

## UI Sketches

![UI Sketches](ui.png "PrepMaster UI")



## Key Use-Cases
### Practicing English Words
1. User launches the app and logs in.
2. User picks the option for practicing.
3. User decides what kind of practice that they want to do and starts practicing.
4. App requests and downloads latest study data from the server.
5. App shows the question.
6. User answers the question (multiple-choice, filling the blanks etc.).
7. App checks correctness of the answer.
8. Correctness info gets logged to the database.
9. Reminding algorithm calculates when to remind the user for studying a particular word.

## Architectural Vision
**Frontend:** Java for Android Development, XML for design.

**Backend:** PHP

**Database:** MySQL

**Deployment:** Android Studio & Google Play Store

**Other Tools:**
* Git & Github for Source Control
* Eclipse, Sublime Text, Visual Studio Code for editing code
