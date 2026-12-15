# Grokking Relational Database Design

<p align="center">
    <img src="course-overview.svg" alt="Course Cover" width="600">
</p>

## Table of Contents

- [Course Overview](#-course-overview)
- [Who This Course Is For](#-who-this-course-is-for)
- [What You'll Learn](#-what-youll-learn)
- [Where to Get the Code Examples](#-where-to-get-the-code-examples)
- [Weekly Content & Interactive Assignments](#-weekly-content--interactive-assignments)
- [Join the Discussion](#-join-the-discussion)
- [Stay Connected & Support the Course](#-stay-connected--support-the-course)

## 📘 Course Overview

Grokking Relational Database Design started as [a book published by Manning Publications](https://mng.bz/PRER) in April 2025 (I am the lead author of the book; [more about me](https://qhao.info)). Starting in August 2025, I have gradually expanded the book into **a full open-access course** with video lectures, quizzes, and hands-on database design projects. This means the comprehensive educational material is now freely available to anyone interested in mastering professional database design.

This course offers a deep dive into relational database design principles, best practices, and real-world applications. The curriculum starts by covering the minimum necessary of **SQL**, then dives into core concepts of relational database design, including **entity-relationship (ER) modeling**, **normalization**, **indexing strategies**, and **query optimization**. This course is organized into eight weekly modules. Each week includes curated lecture videos, quizzes, and hands-on coding labs with automated feedback to ensure practical mastery. You can:

- [Binge watch the full playlist](https://www.youtube.com/playlist?list=PL3fg3zQpW0k4UO9eBDLdroADnB18ZAOgj)
- Or follow along with [the course structure below](#-weekly-content--interactive-assignments)
- Or jump into topics that interest you most using [the content table below](#-weekly-content--interactive-assignments)

While the video lectures are designed to be self-contained for modular learning, the book provides a more cohesive experience by tracing a single, complex design example and its intricate nuances across multiple chapters. If you wish to explore these advanced details in depth, you can [purchase the book here](https://mng.bz/PRER).

If you find this course helpful, consider giving this repo a star ⭐️, sharing it with your network, and subscribing to [**@StructuredCS on YouTube**](https://www.youtube.com/@structuredcs). Your support helps more learners discover quality, accessible resources.

## 🧠 Who This Course Is For

This course is designed for anyone who wants to master the principles of relational database design and build robust, efficient data architectures. It's particularly useful for:

- Aspiring Back-End Developers who need to move beyond simple CRUD operations to design scalable database schemas.
- Data Analysts or BI Professionals who want to understand the structure underlying the data they query and report on.
- Self-taught Programmers looking to fill critical gaps in database theory and best practices.
- Bootcamp Graduates who received only a surface-level introduction to databases and want a deeper, professional understanding of normalization and modeling.
- Computer Science Students who find traditional database courses too abstract and want a practical, hands-on approach directly tied to real-world projects.

The prerequisites are minimal:

- A basic understanding of data and information concepts.
- Familiarity with the idea of tables, rows, and columns (e.g., how data is structured in a spreadsheet).
- A willingness to learn foundational SQL (we will cover the necessary minimum in the first module).
- Access to a computer with an internet connection and the ability to install a free, common Relational Database Management System (RDBMS) like PostgreSQL or MySQL.

## 🎯 What You'll Learn

By the end of this course, you will have a solid understanding of:

- Core relational database theory: The fundamental concepts of the Relational Model, including domains, tuples, relations, and schemas.
- The database design lifecycle: How to approach a new design project from requirements gathering through logical and physical implementation.
- Data modeling: How to develop entities, relationships and RT diagrams to represent data requirements visually.
- Data types & keys: Choosing appropriate data types for different kinds of data to optimize storage and performance; Understanding primary keys, foreign keys, and candidate keys to enforce data integrity and relationships.
- Relationship implementation: Modeling and enforcing relationships, including one-to-one, one-to-many, and the critical many-to-many relationships.
- Normalization techniques: Applying Normal Forms (1NF, 2NF, 3NF, BCNF) to eliminate redundancy, prevent update anomalies, and ensure a logical schema design.
- Integrity constraints: Utilizing SQL constraints (e.g., NOT NULL, UNIQUE, CHECK, DEFAULT) to maintain data quality and validity at the database level.
- Performance tuning: Strategies for effective indexing and practical techniques for query optimization derived from schema design choices.

## 💾 Where To Get the Code Examples

All code examples used in the video lectures and assignments are available in the repo that accompanies the book [Grokking Relational Database Design](https://mng.bz/PRER):

- [GitHub Repository for Grokking Relational Database Design](https://github.com/Neo-Hao/grokking-relational-database-design)

## 🧪 Weekly Content & Interactive Assignments

This course is more than just lecture videos — it's a full learning experience designed to help you truly master relational database design. Each week comes with:

- A set of lecture videos (YouTube playlist)
- One or more quizzes
- Other assignments such as database design and implementation exercises

| Week        | Topic                                | Videos                                                                                            | Assignments                                                                                                           |
| ----------- | ------------------------------------ | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Week&nbsp;1 | Introduction to SQL                  | [Relational Databases for Beginners — Tables, Entities, Keys & SQL](https://youtu.be/p5W4cVlVKqQ) |                                                                                                                       |
|             |                                      | [SQL Filtering & Aggregation](https://youtu.be/RyWW2L_JkMQ)                                       |                                                                                                                       |
|             |                                      | [SQL Table Commands](https://youtu.be/0P6L8DND9mc)                                                | [Quiz 1](https://docs.google.com/document/d/1mSTq1SG95EhFbo76O0npRQvVeG0CYqWGbRSFUt79n7o/edit?usp=sharing)            |
| Week&nbsp;2 | Querying related tables              | [Foreign Keys in SQL](https://youtu.be/2y5-FCxPprU)                                               |
|             |                                      | [How SQL JOINs Work](https://youtu.be/4fV73YNISck)                                                | [Quiz 2](https://docs.google.com/document/d/124zhvOYAAM-CMtpjJS796FAtwXEJCfmv0oD0ynzriek/edit?usp=sharing)            |
|             |                                      | [How to learn SQL on your own](https://youtu.be/-C_qRP_GgJ0)                                      |                                                                                                                       |
| Week&nbsp;3 | Overview of database design          | [Database Design Goals](https://youtu.be/oQ8ZSdCjW2g)                                             |                                                                                                                       |
|             |                                      | [Database Design Lifecycle](https://youtu.be/yGZrgtzMg24)                                         |                                                                                                                       |
|             |                                      | [From Real-World Ideas to Tables](https://youtu.be/KCXdUeL9uis)                                   | [Quiz 3](https://docs.google.com/document/d/1ncB9W9wnSYa34WHh3ls5D8QJ0Pq0cr6VU-xWpwwUD5Q/edit?usp=sharing)            |
| Week&nbsp;4 | Entities, attributes, and data types | [Primary Key, Candidate Key, and Super Key](https://youtu.be/2xiICTdpblk)                         | [Quiz 4](https://docs.google.com/document/d/1YbfLeU9WXXLWFP4Bs6WSQIejZmvw5WlkXCb9IaJazLE/edit?usp=sharing)            |
|             |                                      | [Don't Use the Wrong SQL String Type](https://youtu.be/prj-JgZrTXw)                               |                                                                                                                       |
|             |                                      | [The FLOAT Mistake That Crashed a Stock Exchange](https://youtu.be/aADY0-KQWSA)                   |
|             |                                      | [SQL Date and Time Types Explained](https://youtu.be/yTZoDGACZHs)                                 | [Quiz 5](https://docs.google.com/document/d/1Ovw6qLgP1iCat2UHCjGRWdLgfhK8KprZIFstyC-fo-Q/edit?usp=sharing)            |
| Week&nbsp;5 | Relationships                        | [Connecting Entities in an ER Diagram](https://youtu.be/eEnz_UqfHco)                              |                                                                                                                       |
|             |                                      | [One-to-One Relationships](https://youtu.be/-_Hd_GPQOhQ)                                          |                                                                                                                       |
|             |                                      | [One-to-Many Relationships](https://youtu.be/wio0Nzzs7ws)                                         | [Quiz 6](https://docs.google.com/document/d/1yxHbHpghFsUBjo1DOar1zM2bWRdewMiwMalBIOZDEfM/edit?usp=sharing)            |
|             |                                      | [Many-to-Many Relationships](https://youtu.be/E7bBB64dWR8)                                        | [Assignment&nbsp;1](https://docs.google.com/document/d/1M4kFbziIFx3Gx1fa7isF7msmTLk-IDwE1kB9gHEwuOs/edit?usp=sharing) |
|             |                                      | [Strong vs Weak Entities](https://youtu.be/xidQ3qJTpdk)                                           | [Quiz 7](https://docs.google.com/document/d/1cpQ84IX9PKwUB5eqPJiVvQVZO-zF3HPT-mhTZPqAf4Y/edit?usp=sharing)            |
| Week&nbsp;6 | Normalization                        | [First Normal Form - Primary Keys and Atomic Values](https://youtu.be/TBl15NIWY7M)                |                                                                                                                       |
|             |                                      | [Second Normal Form - Partial Keys and Functional Dependencies](https://youtu.be/4clZ-n-gTc0)     |                                                                                                                       |
|             |                                      | [Third Normal Form - Transitive Dependencies](https://youtu.be/LXDYA6e4Scg)                       |                                                                                                                       |
|             |                                      | [The Untold Story of BCNF](https://youtu.be/rAu91apIU5M)                                          | [Quiz 8](https://docs.google.com/document/d/14ipf_2HhrR4ZjHY89rN0ZV7M4abGOkjSZaO9pXmcs4A/edit?usp=sharing)            |
| Week&nbsp;7 | Constraints                          | [Primary Key vs Unique Constraints](https://youtu.be/jh3XCEnPMY8)                                 |                                                                                                                       |
|             |                                      | [Foreign Key Constraints - ON DELETE & ON UPDATE](https://youtu.be/ZpQIwA47NRM)                   |                                                                                                                       |
|             |                                      | [Other Constraints: NOT NULL, DEFAULT, and CHECK](https://youtu.be/vkk1yjVb40w)                   | [Quiz 9](https://docs.google.com/document/d/1ghW_vhM6EBjpZwaLyD5Esi3DQa8_DwiQjXaqxfi80sU/edit?usp=sharing)            |
| Week&nbsp;8 | Security and Optimization            | [Access Control, Hashing & Encryption](https://youtu.be/ioW_2FOcvL0)                              |                                                                                                                       |
|             |                                      | [B-Tree vs Full-Text Indexes](https://youtu.be/_pKudLsENYg)                                       | [Assignment&nbsp;2](https://docs.google.com/document/d/1QBV7v6-tvk2qj0TJWwx4MZjL_cxHbQUJyj9pwfWHNeM/edit?usp=sharing) |
|             |                                      | [B+ Tree Insertion and Deletion](https://youtu.be/rBdDNG6ExL4)                                    |                                                                                                                       |
|             |                                      | [Denormalization](https://youtu.be/NPGEDDr5MUo)                                                   | [Quiz 10](https://docs.google.com/document/d/1VXB7rMIFFMoED3MzUf0ryfPOZFKoeSF8aGDjv2ImDN4/edit?usp=sharing)           |

The answers and sample solutions for the quizzes and writing assignments are provided in the [answers.md](answers.md) file for your reference. Please try to solve each question on your own before looking at the answers.

## 💬 Join the Discussion

If you're working through the labs or lectures and want to discuss challenges, ideas, or solutions with others:

- [Start a GitHub Discussion in this repo](https://github.com/StructuredCS/grokking-relational-database-design/discussions)
- [Leave a comment on the relevant YouTube video](https://www.youtube.com/@structuredcs)
- [Or tag me on LinkedIn if you're sharing your progress](https://www.linkedin.com/in/qiang-hao-4984023b/)

## 🙌 Stay Connected & Support the Course

If you find this course helpful, consider giving this repo a star ⭐️, sharing it with your network, and subscribing to [**@StructuredCS on YouTube**](https://www.youtube.com/@structuredcs). Your support helps more learners discover quality, accessible resources. A like, a share, or a comment goes a long way. If you know someone who might benefit from this course — a fellow learner, colleague, or friend preparing for interviews — feel free to share [the playlist](https://www.youtube.com/playlist?list=PL3fg3zQpW0k4UO9eBDLdroADnB18ZAOgj) or this GitHub repo with them.

## 📜 License & Attribution

This course is licensed under the [MIT License](LICENSE). Feel free to use, modify, and share the content as long as you provide appropriate credit. The course materials come from various sources, including my own lectures and resources from other educators. I have made every effort to credit the original authors and sources of the materials used in this course. If you notice any omissions or errors, please let me know so I can correct them. The materials are provided for educational purposes only, and I encourage you to adapt them for your own learning or teaching purposes.
