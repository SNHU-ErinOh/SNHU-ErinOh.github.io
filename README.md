# Erin Oh – ePortfolio

Welcome to my ePortfolio! This is my capstone project for CS 499 at Southern New Hampshire University (SNHU).

**Quick links:** [Code Review (video)](https://youtu.be/0_L03AhFVr0) · [Enhancement One](https://snhu-erinoh.github.io/enhancement-one.html) · [Enhancement Two](https://snhu-erinoh.github.io/enhancement-two.html) · [Enhancement Three](https://snhu-erinoh.github.io/enhancement-three.html) · [Project code](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard)

---

## Professional Self-Assessment

### Introduction

My name is Erin Oh. I started the Computer Science program at SNHU in October 2024. CS 499 is my last course. I work in data transformation. In my job, I clean data and move it to new places. Then people use the data for reports. In the future, I want to be a data architect. A data architect plans how a company keeps its data. A data architect decides where the data lives, how people use it, and who can see it.

This program changed the way I work. Before, I only checked if my code ran. Now, I also check if the answer is right. Code can run with no errors and still give a wrong answer. I now follow three rules:

1. Look at the real data before I trust my code.
2. Measure. Do not guess.
3. Give each user only the access it needs.

My ePortfolio shows these three rules in one real project. It also shows that I can build, test, and explain a full project by myself. I am ready to use these skills on a data team.

### Teamwork and Communication

A code review helps the whole team, not only the writer. At work, I moved six years of purchase data to a data lake. I cleaned the data in Databricks. Then I compared my total with the accounts payable amount in the Trial Balance. The numbers did not match. I looked at the cleaning code and found the problem. The code removed every comma. So, a European number like 100.000,00 became 100. I asked my team to change the rule, and the total was right again. This report is used for audits. One careful review stopped a wrong number from reaching an auditor.

Right now, I am working on an OCR project with other teams. In the past, people typed data from purchase invoice images by hand, and this data had many errors. Now, OCR reads the invoice images, and we use the OCR data to find these errors. I work with the procurement team and the indirect tax team. First, I met with the indirect tax team, and we decided together which invoice fields we need. My job is to clean the OCR results and check how accurate they are. When OCR read a value wrong, I collected the examples and sent them to the OCR team. The OCR team is now fixing these problems. I learned that clear examples help teams work together. When I show the exact wrong value, the other team can understand the problem and fix it fast.

In CS 499, I recorded a code review video for my peers and my manager. I also wrote my code so that other people can read it easily. Each file has one job, and each file has a short note at the top. My 104 automated tests show a reviewer that a change did not break anything. I also used my instructor's feedback in every milestone.

Good communication means giving each person the answer they need, in words they understand. The users of my dashboard train rescue dogs. They do not write code. So, I added a short line that explains each dog's score, such as "Breed 25 + Sex 20 + Age 26." I also added a chart that shows why some dogs are not on the list.

Some decisions belong to the business, not to the developer. In my scoring, a male dog can still rank high when the rule asks for a female dog. This is a business rule. So, I explained the good side and the bad side, and I asked for a decision. I did not choose alone.

### Data Structures and Algorithms

I pick the right tool for each job. When a program needs to find things fast, I use a dictionary or a set. They find a value in one step, even with a lot of data. When I need only the top 10 results, I use a heap. A heap does not sort all the data. It keeps only the top 10.

I also test the speed. I do not guess. In my capstone, I thought the heap would save the most time. But my test showed that most of the time was in a different step. So, now I test first, and then I fix the slowest part.

I always check the result with real data. Code can run with no errors and still give a wrong answer. In my capstone, my first search never found any Doberman dogs. The data spelled the name in a short way. I found this because I looked at the real data. I do the same at work. I always compare my total with a number I can trust.

### Software Engineering and Databases

I build software that is easy to read, test, and change. I split a program into small parts, and each part has one job. I also write automated tests. A test checks my code every time I change it. So, I can find a problem early, before a user finds it. Before I write code, I write pseudocode. It helps me plan each part and find problems early.

I plan my work in small steps. In CS 250, my team worked in one-week sprints. We picked tasks that we could finish in one week. In CS 499, I planned in the first week, and I finished one big change every week after that. When a problem came up, such as an old tool that did not work, I changed my plan and still finished on time.

Databases are the center of my career. A good database answers the question that the user really asks. I make the database do the work it is good at, such as finding and counting data. I also think about the cost of each choice. An index makes searching faster, but it uses more space. So, I keep only the indexes that a real search uses. At work, I use the same thinking when I prepare large data in Databricks for reports.

### Security

I think about security from the start. I ask three questions. What if someone steals a password? What if a user sends bad data? What if I make a mistake?

These questions guide my work. I never write a password in my code. I check every input before it reaches the database. I give each user only the access they need. This is called "least privilege." For example, my old dashboard user could do 25 actions, including delete. My new user can do only 1 action: read. So, even if someone steals its password, they cannot change or delete the data.

Security is part of my job, too. I work with real company data, such as purchase invoices and tax data. In the cloud, a wrong setting can open data to people who should not see it. A data architect decides who can see the data. So, for me, security is not an extra step. It is part of every design.

### My ePortfolio Artifacts

My ePortfolio uses one project from CS 340: the Grazioso Salvare Animal Rescue Dashboard. Grazioso Salvare is a company that trains rescue dogs. The dashboard helps the company find good dogs for training. I improved the same project three times. Each change made a different part of the project better.

- **Enhancement One: Software Design and Engineering.** I split one big file into five small files. I hid the password, blocked unsafe deletes, and added tests.
- **Enhancement Two: Algorithms and Data Structures.** I changed a simple yes-or-no filter into a score from 0 to 100. Now the dashboard shows the 10 best dogs first.
- **Enhancement Three: Databases.** I made the database search faster with an index. I also gave the dashboard a user that can only read data.

The three changes work together. Each one built on the one before it. The new file structure made it easy to add the scoring. The scoring showed me which data the database really needs to send. Together, they show how I grew from "the code works" to "the code is right, fast, and safe."

Below, you can watch my code review video. You can also see the original code, the improved code, and a narrative for each enhancement.

I am ready for the next step in my career. I want to use these skills to build data systems that people can trust.

---

## My Work

| Item | What you will find |
|---|---|
| [Code Review (video)](https://youtu.be/0_L03AhFVr0) | A review of the original CS 340 code in three categories, with my enhancement plan |
| [Original CS 340 code](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/tree/enhancement-one/original) | The code before any enhancements |
| [Enhancement One: Software Design and Engineering](https://snhu-erinoh.github.io/enhancement-one.html) | Narrative, figures, and code after Enhancement One |
| [Enhancement Two: Algorithms and Data Structures](https://snhu-erinoh.github.io/enhancement-two.html) | Narrative, figures, benchmark, and code after Enhancement Two |
| [Enhancement Three: Databases](https://snhu-erinoh.github.io/enhancement-three.html) | Narrative, figures, explain() results, and code after Enhancement Three |
| [Project code (final version)](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard) | The complete, final project on GitHub |
