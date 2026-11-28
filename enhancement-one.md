# Enhancement One: Software Design and Engineering

[← Back to the ePortfolio home page](README.md)

**Artifact:** Grazioso Salvare Animal Rescue Dashboard (CS 340, Client/Server Development)

**Enhancement category:** Software Design and Engineering (CS 499 Milestone Two)

## Code

- [Original CS 340 code](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/tree/enhancement-one/original): the CRUD module and the Jupyter notebook before any enhancement. The old hard-coded password was replaced with "REMOVED" before I published it.
- [Enhanced code after Enhancement One](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/tree/enhancement-one): the five MVC files, the `.env` settings, and 35 automated tests.
- [Latest version of the project](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard): includes Enhancements Two and Three.

## 1. Artifact Description

My artifact is the Grazioso Salvare Animal Rescue Dashboard. I created it in CS 340, Client/Server Development, in the summer 2026 term (June to August 2026). Grazioso Salvare is a company that trains dogs for search and rescue. The dashboard reads 10,000 animal records from the Austin Animal Center in a MongoDB database. The user clicks a rescue type, such as Water Rescue, and the dashboard shows the matching dogs in a table, a breed chart, and a map. The original version had two files: a Python CRUD module and a Jupyter notebook. All the dashboard code was inside one notebook cell.

![The enhanced dashboard running with all 10,000 records](images/e1-figure1.jpg)

*Figure 1. The enhanced dashboard running on my computer with all 10,000 records.*

## 2. Justification for Inclusion

I selected this artifact because it is a complete application with a database, a user interface, and program logic. This makes it a good project to show software design skills. In my code review, I found that the original code worked, but it had serious design and security problems. All the code was in one cell, the password was written in the code, the delete method could erase every record with an empty query, errors were only printed, and there were no tests.

I improved the artifact by changing the design of the whole application, not just cleaning up the code. These components now show my skills:

- **MVC structure:** I split the notebook into five files. `database.py` is the Model, `layout.py` is the View, and `callbacks.py` is the Controller. `config.py` loads the settings, and `app.py` connects the parts. Each file has one job, so the code is easier to read, test, and change.
- **Security:** The password is now in a `.env` file, and `.gitignore` keeps it off GitHub. The password is also hidden when the settings are printed. `update()` and `delete()` now refuse an empty query, so one mistake cannot erase all 10,000 animals. The dashboard only runs on this computer (127.0.0.1). I also turned on MongoDB access control and created a new password, so the old CS 340 password no longer works.

![MongoDB refuses a user who has not logged in](images/e1-figure2.jpg)

*Figure 2. With access control on, MongoDB refuses to show data to a user who has not logged in.*

- **Error handling and logging:** Errors are written to a log file and raised as a `DatabaseError`. The app checks the database connection at startup with a 5-second timeout, and if the login fails, it stops with a clear message. The connection is always closed at the end.
- **Testing:** I wrote 35 automated tests with pytest. The tests use mongomock, a fake database, so they never change real data. All 35 tests pass.

![All 35 automated tests pass](images/e1-figure3.jpg)

*Figure 3. All 35 automated tests pass.*

- **Bug fixes and cleanup:** The map now uses column names instead of column numbers 13, 14, 4, and 9, and the user can select any row. I also removed old FIXME comments and unused imports, fixed the misspelled word "occured" (now "occurred"), and added a header and docstrings to every file.

![The Water Rescue filter shows 17 matching dogs](images/e1-figure4.jpg)

*Figure 4. The Water Rescue filter shows 17 matching dogs on two pages.*

![Selecting a different row moves the map marker](images/e1-figure5.jpg)

*Figure 5. Selecting a different row moves the map marker. In CS 340, the map could only show the first row.*

## 3. Course Outcomes

Yes, I met the outcomes I planned in Module One for this enhancement.

- **Collaborative environments:** Small files, clear names, comments, a README, and automated tests make it easy for another developer to understand and review my code.
- **Well-founded techniques and tools:** I used the MVC pattern, environment variables, logging, pytest, mongomock, a virtual environment, and a `requirements.txt` file. These are common tools in industry.
- **Security mindset:** I removed the password from the code, blocked dangerous empty queries, limited the dashboard to this computer, and made errors safe.

I also made progress on the communication outcome, because my comments, README, and this narrative explain my work for different readers. I have one update to my plan. My CS 340 Codio environment is closed, so I moved the project to MongoDB and Python on my own computer, as my instructor approved. This changed my tools, but not my enhancement plan. I kept the rescue rules in their original form, because I will redesign them in Enhancement Two.

## 4. Reflection

This enhancement taught me that good design makes code easier to trust. In CS 340, I only checked that the dashboard worked. Now I think about what happens when something goes wrong, such as a wrong password or an empty query. I learned how to separate code into layers, how to keep secrets out of code, and how to write tests. One important lesson was dependency injection. My `AnimalShelter` class can accept a fake database client, so I can test it without a real server.

I faced several challenges. My Codio environment was closed, so I had to set up MongoDB on Windows by myself. The mongosh and mongoimport tools were not found at first, and I had to learn how the Windows PATH works. My Python version was 3.8, which is too old, so I created a virtual environment with Python 3.13. The `jupyter_dash` package is no longer supported, so I changed the app to use standard Dash. I did not have the original data file, so I found the same CS 340 file in public GitHub repositories, checked that three copies were identical, and told my instructor about the source. When I first ran the dashboard, the login failed. I found that my VS Code terminal still held an old password value from before I updated the `.env` file, so I opened a new terminal and the login worked.

I also had to decide what belonged to this enhancement and what belonged to later ones. Finally, Dash shows a warning that DataTable will be removed in a future version, so I plan to replace it with dash-ag-grid. These challenges were difficult, but solving them gave me more confidence that I can set up, design, and test a real application on my own.

## Reference

Southern New Hampshire University. (n.d.). *CS 499 code review checklist*.

[← Back to the ePortfolio home page](README.md)
