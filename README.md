# Grokking Relational Database Design

<p align="center">
    <img src="course-overview.svg" alt="Course Cover" width="600">
</p>

## Table of Contents

- [Course Overview](#-course-overview)
- [Who This Course Is For](#-who-this-course-is-for)
- [What You'll Learn](#-what-youll-learn)
- [Why It Still Matters to Learn Algorithm Analysis](#-why-it-still-matters-to-learn-algorithm-analysis)
- [Weekly Content & Interactive Assignments](#-weekly-content--interactive-assignments)
- [Join the Discussion](#-join-the-discussion)
- [Stay Connected & Support the Course](#-stay-connected--support-the-course)

## 📘 Course Overview

**Grokking Relational Database Design** started as [a book published by Manning Publications](https://mng.bz/PRER) in 2024 (I am the lead author of the book; [more about me](https://qhao.info)). Starting in mid-2025, I have gradually expanded the book into **a full open-access course** with video lectures, quizzes, and hands-on database design projects. This means the comprehensive educational material is now freely available to anyone interested in mastering professional database design.

This course offers a deep dive into relational database design principles, best practices, and real-world applications. The curriculum starts by covering the minimum necessary of **SQL**, then dives into core concepts of relational database design, including **entity-relationship (ER) modeling**, **normalization**, **indexing strategies**, and **query optimization**. This course is organized into eight weekly modules. Each week includes curated lecture videos, quizzes, and hands-on coding labs with automated feedback to ensure practical mastery. You can:

* [Binge watch the full playlist](https://www.youtube.com/playlist?list=PL3fg3zQpW0k4UO9eBDLdroADnB18ZAOgj)
* Or follow along with [the course structure below](#-weekly-content--interactive-assignments)
* Or jump into topics that interest you most using [the content table below](#-weekly-content--interactive-assignments)

If you find this course helpful, consider giving this repo a star ⭐️, sharing it with your network, and subscribing to [**@StructuredCS on YouTube**](https://www.youtube.com/@structuredcs). Your support helps more learners discover quality, accessible resources. 

## 🧠 Who This Course Is For

This course is designed for anyone who wants to master the principles of relational database design and build robust, efficient data architectures. It's particularly useful for:

* Aspiring Back-End Developers who need to move beyond simple CRUD operations to design scalable database schemas.
* Data Analysts or BI Professionals who want to understand the structure underlying the data they query and report on.
* Self-taught Programmers looking to fill critical gaps in database theory and best practices.
* Bootcamp Graduates who received only a surface-level introduction to databases and want a deeper, professional understanding of normalization and modeling.
* Computer Science Students who find traditional database courses too abstract and want a practical, hands-on approach directly tied to real-world projects.

The prerequisites are minimal:

* A basic understanding of data and information concepts.
* Familiarity with the idea of tables, rows, and columns (e.g., how data is structured in a spreadsheet).
* A willingness to learn foundational SQL (we will cover the necessary minimum in the first module).
* Access to a computer with an internet connection and the ability to install a free, common Relational Database Management System (RDBMS) like PostgreSQL or MySQL.

## 🎯 What You'll Learn

By the end of this course, you will have a solid understanding of:

* Core relational database theory: The fundamental concepts of the Relational Model, including domains, tuples, relations, and schemas.
* The database design lifecycle: How to approach a new design project from requirements gathering through logical and physical implementation.
* Data modeling: How to develop entities, relationships and RT diagrams to represent data requirements visually.
* Data types & keys: Choosing appropriate data types for different kinds of data to optimize storage and performance; Understanding primary keys, foreign keys, and candidate keys to enforce data integrity and relationships.
* Relationship implementation: Modeling and enforcing relationships, including one-to-one, one-to-many, and the critical many-to-many relationships.
* Normalization techniques: Applying Normal Forms (1NF, 2NF, 3NF, BCNF) to eliminate redundancy, prevent update anomalies, and ensure a logical schema design.
* Integrity constraints: Utilizing SQL constraints (e.g., NOT NULL, UNIQUE, CHECK, DEFAULT) to maintain data quality and validity at the database level.
* Performance tuning: Strategies for effective indexing and practical techniques for query optimization derived from schema design choices.

## 🧪 Weekly Content & Interactive Assignments

This course is more than just lecture videos — it's a full learning experience designed to help you truly master relational database design. Each week comes with:

* A set of lecture videos (YouTube playlist)
* One or more quizzes
* Other assignments such as database design and implementation exercises

<table style="width: 100%; border-collapse: collapse;">
  <thead>
    <tr>
      <th style="width: 10%; border: 1px solid #ccc; padding: 8px;">Week</th>
      <th style="width: 30%; border: 1px solid #ccc; padding: 8px;">Topic</th>
      <th style="width: 35%; border: 1px solid #ccc; padding: 8px;">Videos</th>
      <th style="width: 25%; border: 1px solid #ccc; padding: 8px;">Assignments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 1</td>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Introduction to SQL</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/p5W4cVlVKqQ">Relational Databases for Beginners — Tables, Entities, Keys & SQL</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/RyWW2L_JkMQ">SQL Filtering & Aggregation</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1mSTq1SG95EhFbo76O0npRQvVeG0CYrWGbRSFUt79n7o/edit?usp=sharing">Quiz 1</a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/0P6L8DND9mc">SQL Table Commands</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>

    <tr>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 2</td>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Querying related tables</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/2y5-FCxPprU">Foreign Keys in SQL</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/4fV73YNISck">How SQL JOINs Work</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/124zhvOYAAM-CMtpjJS796FAtwXEJCfmv0oD0ynzriek/edit?usp=sharing">Quiz 2</a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/-C_qRP_GgJ0">How to learn SQL on your own</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>

    <tr>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 3</td>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Overview of database design</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/oQ8ZSdCjW2g">Database Design Goals</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/yGZrgtzMg24">Database Design Lifecycle</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/KCXdUeL9uis">From Real-World Ideas to Tables</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1nc9W9wnSYa34WHh3ls5D8QJ0Pq0cr6VU-xWpwwUD5Q/edit?usp=sharing">Quiz 3</a></td>
    </tr>

    <tr>
      <td rowspan="4" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 4</td>
      <td rowspan="4" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Entities, attributes, and data types</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/2xiICTdpblk">Primary Key, Candidate Key, and Super Key</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1YbfLeU9WXXLWFP4Bs6WSQIejZmvw5WlkXCb9IaJazLE/edit?usp=sharing">Quiz 4</a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/prj-JgZrTXw">Don't Use the Wrong SQL String Type</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/aADY0-KQWSA">The FLOAT Mistake That Crashed a Stock Exchange</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/yTZoDGACZHs">SQL Date and Time Types Explained</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1Ovw6qLgP1iCat2UHCjGRWdLgfhK8KprZIFstyC-fo-Q/edit?usp=sharing">Quiz 5</a></td>
    </tr>

    <tr>
      <td rowspan="5" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 5</td>
      <td rowspan="5" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Relationships</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/eEnz_UqfHco">Connecting Entities in an ER Diagram</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/-_Hd_GPQOhQ">One-to-One Relationships</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/wio0Nzzs7ws">One-to-Many Relationships</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1yxHbHpghFsUBjo1DOar1zM2bWRdewMiwMalBIOZDEfM/edit?usp=sharing">Quiz 6</a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/E7bBB64dWR8">Many-to-Many Relationships</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1M4kFbziIFx3Gx1fa7isF7msmTLk-IDwE1kB9gHEwuOs/edit?usp=sharing">Assignment 1</a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/xidQ3qJTpdk">Strong vs Weak Entity</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1cpQ84IX9PKwUB5eqPJiVvQVZO-zF3HPT-mhTZPqAf4Y/edit?usp=sharing">Quiz 7</a></td>
    </tr>

    <tr>
      <td rowspan="4" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 6</td>
      <td rowspan="4" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Normalization</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/TBl15NIWY7M">First Normal Form - Primary Keys and Atomic Values</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/4clZ-n-gTc0">Second Normal Form - Partial Keys</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/LXDYA6e4Scg">Third Normal Form - Transitive Dependencies</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/rAu91apIU5M">The Untold Story of BCNF</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/14ipf_2HhrR4ZjHY89rN0ZV7M4abGOkjSZa0pXmcs4A/edit?usp=sharing">Quiz 8</a></td>
    </tr>

    <tr>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 7</td>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Constraints</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/jh3XCEnPMY8">Primary Key vs Unique Constraints</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/ZpQIwA47NRM">Foreign Key Constraints - ON DELETE & ON UPDATE</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/vkk1yjVb40w">Other Constraints: NOT NULL, DEFAULT, and CHECK</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1ghW_vhM6EBjpZwaLyD5Esi3DQa8_DwiQjXaqxfi80sU/edit?usp=sharing">Quiz 9</a></td>
    </tr>

    <tr>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Week 8</td>
      <td rowspan="3" style="border: 1px solid #ccc; padding: 8px; vertical-align: top;">Security and Optimization</td>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/ioW_2FOcvL0">Access Control, Hashing & Encryption</a></td>
      <td style="border: 1px solid #ccc; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/_pKudLsENYg">B-Tree vs Full-Text Index</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1QBV7v6-tvk2qj0TJWwx4MZjL_cxHbQUJyj9pwfWHNeM/edit?usp=sharing">Assignment 2</a></td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;"><a href="https://youtu.be/NPGEDDr5MUo">Denormalization</a></td>
      <td style="border: 1px solid #ccc; padding: 8px; white-space: nowrap;"><a href="https://docs.google.com/document/d/1VXB7rMIFFMoED3MzUf0ryfPOZFKoeSF8aGDjv2ImDN4/edit?usp=sharing">Quiz 10</a></td>
    </tr>
  </tbody>
</table>

The answers and sample solutions for the quizzes and writing assignments are provided in the [answers.md](answers.md) file for your reference. Please try to solve each question on your own before looking at the answers.

## 💬 Join the Discussion

If you're working through the labs or lectures and want to discuss challenges, ideas, or solutions with others:

* [Start a GitHub Discussion in this repo](https://github.com/StructuredCS/grokking-relational-database-design/discussions)
* [Leave a comment on the relevant YouTube video](https://www.youtube.com/@structuredcs)
* [Or tag me on LinkedIn if you're sharing your progress](https://www.linkedin.com/in/qiang-hao-4984023b/)

## 🙌 Stay Connected & Support the Course

If you find this course helpful, consider giving this repo a star ⭐️, sharing it with your network, and subscribing to [**@StructuredCS on YouTube**](https://www.youtube.com/@structuredcs). Your support helps more learners discover quality, accessible resources. A like, a share, or a comment goes a long way. If you know someone who might benefit from this course — a fellow learner, colleague, or friend preparing for interviews — feel free to share [the playlist](https://www.youtube.com/playlist?list=PL3fg3zQpW0k4UO9eBDLdroADnB18ZAOgj) or this GitHub repo with them.

## 📜 License & Attribution

This course is licensed under the [MIT License](LICENSE). Feel free to use, modify, and share the content as long as you provide appropriate credit. The course materials come from various sources, including my own lectures and resources from other educators. I have made every effort to credit the original authors and sources of the materials used in this course. If you notice any omissions or errors, please let me know so I can correct them. The materials are provided for educational purposes only, and I encourage you to adapt them for your own learning or teaching purposes.