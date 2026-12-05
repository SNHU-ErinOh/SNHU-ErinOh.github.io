# Enhancement Two: Algorithms and Data Structures

[← Back to the ePortfolio home page](README.md)

**Artifact:** Grazioso Salvare Animal Rescue Dashboard (CS 340, Client/Server Development)

**Enhancement category:** Algorithms and Data Structures (CS 499 Milestone Three)

## Code

- [Code after Enhancement Two](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/tree/enhancement-two): the whole project at the end of this enhancement.
- [rescue_scoring.py](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/blob/enhancement-two/rescue_scoring.py): the rescue rules, the scoring algorithm, and the top 10 ranking with a heap.
- [benchmark_ranking.py](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/blob/enhancement-two/tools/benchmark_ranking.py): the speed test for the old filter, a full sort, and the heap.
- [What changed in Enhancement Two](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/compare/enhancement-one...enhancement-two): every line I changed, compared with Enhancement One.
- [Latest version of the project](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard): includes Enhancement Three.

## 1. Artifact Description

My artifact is the Grazioso Salvare Animal Rescue Dashboard. I created it in CS 340, Client/Server Development, in the summer 2026 term. The dashboard reads 10,000 animal records from the Austin Animal Center in a MongoDB database. The user clicks a rescue type, and the dashboard shows the matching dogs in a table, a breed chart, and a map. In Enhancement One, I changed the whole application from one notebook cell into five files that follow the MVC pattern.

For Enhancement Two, I focused on the search logic. This is the code that decides which dogs to show for Water Rescue, Mountain or Wilderness Rescue, and Disaster or Individual Tracking. In the original code, this logic was an if/elif chain with three MongoDB queries written directly in the code. Each query was a yes/no filter. A dog had to match the exact breed text, the exact sex, and an age range, or it was not shown at all. The results were also not in any order, so the user could not tell which dog was the best choice.

![The enhanced dashboard ranks the top 10 dogs for Water Rescue](images/e2-figure1.jpg)

*Figure 1. The enhanced dashboard ranks the top 10 dogs for Water Rescue. The summary line and the score_details column explain each result.*

## 2. Justification for Inclusion

I selected this part of the artifact because the search logic is the heart of the dashboard. It is the one feature that Grazioso Salvare uses to make a real decision: which dogs to choose for training. In my code review, I found two design problems. The rules were hard to change, and the yes/no filter had no "almost good" result. My instructor's feedback on my Module One plan said that the scoring system, dictionaries, heaps, and time complexity discussion showed a clear understanding of algorithm design, so I followed that plan.

Before I wrote any code, I checked how breed names are written in the real data. This showed three problems that the original queries could not handle (Table 1).

*Table 1. Breed names in the real data (5,589 dogs) compared with the original filter.*

| What I found in the data | Effect on the CS 340 filter |
|---|---|
| 18 dogs are purebred "Labrador Retriever" | Hidden, because the Water query only matched the exact text "Labrador Retriever Mix" |
| Crosses are written with a "/", such as "German Shepherd/Labrador Retriever" | Never found, because only exact names matched |
| The data uses the short name "Doberman Pinsch" | All 26 Doberman dogs could never be found by the Disaster query |

I improved the artifact by replacing the yes/no filter with a scoring algorithm. Every dog now gets a score from 0 to 100, and the dashboard shows the 10 best dogs first. These components show my skills in algorithms and data structures:

- **A dictionary for the rescue rules.** All rules now live in one dictionary, `RESCUE_RULES`, in a new file, `rescue_scoring.py`. Finding the rules for a rescue type takes O(1) time, and the if/elif chain is gone. The filter buttons are also built from this dictionary, so a new rescue type only needs one new entry, and its button appears by itself.
- **A frozenset for the preferred breeds.** Checking "is this breed preferred?" in a set takes O(1) time, but in a list it takes O(b) time, where b is the number of breeds. A frozenset also cannot be changed by mistake while the app runs, and a test checks this.
- **Breed matching that fits the real data.** The algorithm removes the word "Mix," splits crosses at the "/", and checks each part in the set. A small dictionary, `BREED_ALIASES`, changes "Doberman Pinsch" to the full name.
- **A scoring algorithm.** Each dog gets points for breed, sex, and age (Table 2). For age, a dog in the middle of the range gets 30 points, and the points go down in a straight line to 10 points at the edge. A new `score_details` column, such as "Breed 25 + Sex 20 + Age 26," explains each score to the user.
- **A heap for the top 10.** I used Python's `heapq.nlargest`. It keeps a heap of only 10 dogs while it looks through all dogs one time. This takes O(n log k) time, where n is the number of dogs and k is 10. Sorting every dog takes O(n log n) time. The Python documentation says that `nlargest` gives the same result as a stable sort, so dogs with the same score stay in the database order (Python Software Foundation, n.d.-a, n.d.-b).
- **Safe handling of bad rules and data.** The rules are checked once when the app starts, so a wrong rule, such as `min_age` larger than `max_age`, stops the app with a clear error instead of giving wrong scores. A missing or invalid breed or age gets 0 points instead of crashing the app. The number of dogs to return must be a positive whole number, and the original dog records are never changed.
- **Testing and measuring.** The number of automated tests grew from 35 to 80, and all of them pass. One test scores 2,000 random dogs and proves that the heap returns the same top 10 as a full sort for every rescue type. I also wrote a benchmark script to measure the speed (Table 3).

*Table 2. The scoring rules (maximum 100 points).*

| Part of the score | Points |
|---|---|
| Breed is exactly a preferred breed | 50 |
| A preferred breed is in a mix or cross | 25 |
| Sex matches the rule | 20 |
| Age is inside the range | 30 in the middle, down to 10 at the edge |
| Age is outside the range or missing | 0 |

The results show the improvement. The best Water Rescue dog is now Rosa, a purebred Labrador Retriever and an intact female, with 96 points. The original filter never showed her. In the Disaster list, 4 of the top 10 dogs are now Dobermans. Before, there were none.

![Four Doberman dogs appear in the top 10 for Disaster or Individual Tracking](images/e2-figure2.jpg)

*Figure 2. Four Doberman dogs now appear in the top 10 for Disaster or Individual Tracking.*

## 3. Course Outcomes

Yes, I met the outcomes that I planned in Module One for this enhancement.

**Design and evaluate computing solutions (algorithms and data structures).** I chose data structures for their time complexity (a dictionary and a frozenset for O(1) lookups, and a heap for O(n log k) ranking), wrote the Big O of each function in its docstring, and then measured the real speed. I also measured the trade-offs instead of only describing them (Table 3).

*Table 3. Benchmark results on my computer (fastest of five runs). Larger lists were made by copying the real dogs.*

| Dogs (n) | Old filter | Scoring | Full sort | Heap |
|---:|---:|---:|---:|---:|
| 5,589 | 1.1 ms | 16.9 ms | 0.5 ms | 0.3 ms |
| 55,890 | 3.2 ms | 172.9 ms | 7.8 ms | 3.2 ms |
| 558,900 | 33.7 ms | 1693.3 ms | 72.1 ms | 31.4 ms |

- **Heap and sort.** The heap was about two times faster than a full sort and always gave the same result. With the real data, the difference is only 0.2 ms. So, the main benefit of the heap is that it scales better and keeps only 10 dogs in memory.
- **Efficiency.** Scoring time grew by about 10 times each time the data grew by 10 times, which confirms that scoring is O(n). With the real data, scoring takes about 98% of the time. If I optimize this code again, the scoring step is the place to start, not the ranking step.
- **Speed and usefulness.** Scoring is about 15 times slower than the old filter. But 17 ms is too short for a user to notice, and the user now sees the best dogs in order, with an explanation, instead of a short list in no order.
- **Work in Python and work in the database.** The dashboard now reads all 5,589 dogs and scores them in Python. In Enhancement Three, I can reduce this with a `$match` stage in MongoDB.
- **Flexible and strict rules.** A dog that does not match the sex rule can still rank high. For example, Matty, a purebred Labrador Retriever and an intact male, ranks second for Water Rescue with 76 points. This helps the user find "almost good" dogs, but Grazioso Salvare may want the sex rule to be required. I would like to ask my instructor about this.

**Well-founded techniques and tools.** I used standard data structures from the Python standard library, pytest for automated tests, and timeit for the benchmark.

**Security mindset.** The rule checks, the safe handling of missing or invalid data, and the input check for the number of dogs prevent wrong results and crashes.

**Communication.** The summary line, the `score_details` column, and the updated README explain the results to a user who does not read code.

**Updates to my plan.** I made a few changes to my Module One plan:

- I changed the Water breed from "Labrador Retriever Mix" to the base breed "Labrador Retriever," so the scoring finds both purebred dogs and mixes.
- My plan said to check if a preferred breed name is inside the dog's breed. After I checked the data, I split crosses at the "/" and added the alias dictionary, because a simple text check would still miss "Doberman Pinsch."
- Dogs with 0 points are left out of the results.
- I added the benchmark script, which was not in my plan.

My outcome-coverage plan has no other changes. The databases outcome will be covered in Enhancement Three.

## 4. Reflection

This enhancement taught me that an algorithm should answer the user's real question. The old filter answered, "Does this dog pass every rule?" The client really needs to know, "Which dogs are the best?" Changing the question changed the whole design, from a filter to a score and a ranking.

The most important lesson was to look at the real data before I trust my code. In CS 340, my dashboard ran without errors, so I thought it worked. But when I checked the breed names in the data, I found that it hid every purebred Labrador and every Doberman. This was a silent error: the code ran, but the result was wrong. It reminded me of my job in data transformation, where one cleaning rule read European number formats wrong and made a report total incorrect.

I also learned the difference between Big O and real measurement. Before the benchmark, I expected the heap to be the biggest improvement. The numbers showed that scoring each dog takes almost all the time. Big O told me how the code grows, but only the measurement told me where the time really goes.

I faced several challenges. The first was my development environment. When I made a new virtual environment for this milestone, pip install failed because the python command started an older Python version. I fixed it by choosing the version with `py -3.13`, and I added this to the README so that other people do not have the same problem.

The second challenge was debugging. A one-letter typo in my alias dictionary ("doberman pinsc") made every Doberman get 0 points again, which was the same kind of silent error as in CS 340. I split the process into three steps (the alias, the preferred breed list, and the comparison), printed the value of each step, and compared it with the expected value. This showed exactly where the problem was. After this, I understood why automated tests are important, so I wrote a test for this case.

The third challenge was reading error messages. As a beginner, I made mistakes such as using parentheses instead of square brackets for a dictionary, leaving old import lines in a test file, and putting code outside of a function. I learned to read the last line of a traceback and the line number first, which helped me fix each problem quickly.

Running the dashboard with the real data also showed me new problems. The third dog in the Mountain list had already been euthanized, because the score only looks at breed, sex, and age. An algorithm does not understand what the data means unless I design it to. I did not change this in Enhancement Two, but I plan to filter by outcome type in Enhancement Three. Finally, I learned that professional code needs correct comments, too. I fixed several typos and changed "0(1)" to "O(1)" in my docstrings, because correct Big O notation is part of explaining my work clearly.

## References

Python Software Foundation. (n.d.-a). *heapq: Heap queue algorithm*. Python 3 documentation. https://docs.python.org/3/library/heapq.html

Python Software Foundation. (n.d.-b). *Sorting techniques*. Python 3 documentation. https://docs.python.org/3/howto/sorting.html

[← Back to the ePortfolio home page](README.md)
