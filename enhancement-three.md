# Enhancement Three: Databases

[← Back to the ePortfolio home page](README.md)

**Artifact:** Grazioso Salvare Animal Rescue Dashboard (CS 340, Client/Server Development)

**Enhancement category:** Databases (CS 499 Milestone Four)

## Code

- [Code after Enhancement Three](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/tree/enhancement-three): the whole project at the end of this enhancement.
- [callbacks.py](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/blob/enhancement-three/callbacks.py): the three-step read, the sort and hint, and the aggregation pipelines for the charts.
- [database.py](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/blob/enhancement-three/database.py): `read()` with sort and hint, and the read-only `aggregate()` method.
- [README](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/blob/enhancement-three/README.md): the explain() results and the setup commands for the indexes, the role, and the users.
- [What changed in Enhancement Three](https://github.com/SNHU-ErinOh/CS-499-Capstone-Grazioso-Dashboard/compare/enhancement-two...enhancement-three): every line I changed, compared with Enhancement Two.

## 1. Artifact Description

My artifact is the Grazioso Salvare Animal Rescue Dashboard. I created it in CS 340, Client/Server Development, in the summer 2026 term. The dashboard reads 10,000 animal records from the Austin Animal Center in a MongoDB database. The user clicks a rescue type, and the dashboard shows the matching dogs in a table, a breed chart, and a map. In Enhancement One, I changed the whole application from one notebook cell into five files that follow the MVC pattern. In Enhancement Two, I replaced the yes/no filter with a scoring algorithm that ranks the top 10 dogs for each rescue type.

For Enhancement Three, I focused on the MongoDB database and how the dashboard uses it. The original design worked, but it used the database in a basic way. There were no indexes, so every search examined all 10,000 documents, even when only 17 matched. With 10,000 records, this takes only a few milliseconds. But the data keeps growing, and the cost of a full scan grows with the size of the data. With much larger data, the user would wait longer, and a search could even time out. Also, each rescue button sent all 5,589 full dog records to Python, although the scoring needs only a few fields. Finally, the dashboard only reads data, but it logged in with a user that could also change and delete every record.

![The enhanced dashboard for Mountain or Wilderness Rescue](images/e3-figure1.jpg)

*Figure 1. The enhanced dashboard for Mountain or Wilderness Rescue. The summary line counts only the 5,377 available dogs, and the new outcome chart, counted by MongoDB, shows which outcomes are excluded.*

## 2. Justification for Inclusion

I selected the database part of this artifact because the whole dashboard depends on MongoDB, and data is the center of my career. I work in data transformation, and I want to become a data architect, a person who plans where data lives, how it is used, and who can see it. In my code review, I found three problems: there were no indexes, the dashboard sent much more data to Python than it needed, and the dashboard logged in with a user that could change and delete every record. I followed my Module One plan to add indexes, aggregation pipelines, and separate users, but I measured each step with explain() and changed the plan when the measurements showed a better design.

I measured each query with `explain("executionStats")` before and after each change (Table 1).

*Table 1. explain() results before and after Enhancement Three.*

| Query | Plan | Documents examined | Returned | Time |
|---|---|---:|---:|---:|
| Enhancement Two: all dogs, all fields, no index | COLLSCAN | 10,000 | 5,589 | 32 ms |
| Step 1: available dogs, 4 fields, `rescue_candidates` index | PROJECTION_COVERED | **0** | 5,377 | 11 ms |
| Step 1 with sort only (MongoDB chose `rec_num_1`) | PROJECTION_SIMPLE | 10,000 | 5,377 | 21 ms |
| Step 1 with sort and hint | SORT | **0** | 5,377 | 15 ms |
| Step 3: top 10 full records by `rec_num` | FETCH | 10 | 10 | 2 ms |

![explain() for the first read step, before and after](images/e3-figure2.jpg)

*Figure 2. explain() for the first read step. Without an index, MongoDB examined all 10,000 documents. With the rescue_candidates index, it returned the same 5,377 dogs and examined 0 documents.*

I improved the artifact with these components, which show my skills in databases:

- **An index designed for the real query.** My Module One plan had an index on `breed`, `sex_upon_outcome`, and `age_upon_outcome_in_weeks`. It reduced the original CS 340 Water Rescue query from 10,000 documents to 17. But after Enhancement Two, the dashboard no longer runs that query. I found that `score_animal()` reads only 3 of the 16 fields, so I designed one compound index, `rescue_candidates`, that holds every field the first step needs. MongoDB now answers this step from the index alone (a covered query) and opens no documents (MongoDB, n.d.-d).
- **A three-step read.** Step 1 reads only `rec_num` and the 3 scoring fields of every available dog. Step 2 scores the dogs in Python with my Enhancement Two algorithm. Step 3 reads the full records of the top 10 dogs only. Before I chose `rec_num` as the identifier, I checked the data with an aggregation pipeline: `animal_id` has 138 duplicated values, but `rec_num` has none. A unique index on `rec_num` also refuses a second import of the same data.
- **Leaving out dogs that cannot be trained.** I counted the outcome types of the dogs with a pipeline and decided, as a business rule, to leave out 212 dogs whose outcome is Euthanasia, Died, Missing, or Disposal. MongoDB removes them with `$nin` before the scoring.
- **A predictable order.** Without a sort, MongoDB does not promise any order (MongoDB, n.d.-b). When I added the indexes, the order of tied dogs changed, and even the 10th dog changed. I added a sort by `rec_num`. Then explain() showed that MongoDB chose the wrong index and examined all 10,000 documents, so I added a `hint()`. If the index is missing, `read()` logs a warning and runs the query without the hint.
- **Aggregation pipelines.** The "Reset (all animals)" pie chart had 817 slices, because Python counted every breed in 10,000 records. A `$facet` pipeline now returns the top 10 breeds and the total in one small document (MongoDB, n.d.-a), and an "Other breeds" slice keeps the chart at 100%. A new outcome chart is counted by a `$group` pipeline and shows which outcomes are left out.
- **Least privilege.** The old dashboard user had the `readWrite` role, which allows 25 actions, including `remove` and `dropCollection`. I created a custom role, `animalsReadOnly`, that allows only `find` on only the `animals` collection (MongoDB, n.d.-c), and a user, `dashboard_reader`, for the dashboard. A separate user, `shelter_admin`, can change data.
- **Defense in depth.** My new `aggregate()` method checks every stage and refuses `$out` and `$merge`, which write data. I also tested the database role without this check: MongoDB refused `$out`, delete, update, insert, and `dropIndex` with "Unauthorized" (Figure 5).
- **Testing.** The number of tests grew from 80 to 104. mongomock ignores index hints, so I wrote a small fake collection that raises the same error that I saw in mongosh.

The results show the improvement. For Mountain or Wilderness Rescue, the third dog in Enhancement Two was a Siberian Husky that had been euthanized. It is now left out, and every tied dog is in record order (Figure 3). The pie chart for all animals has 11 readable slices instead of 817 (Figure 4).

![Mountain or Wilderness Rescue in Enhancement Two](images/e3-figure3a.jpg)

![Mountain or Wilderness Rescue in Enhancement Three](images/e3-figure3b.jpg)

*Figure 3. Mountain or Wilderness Rescue in Enhancement Two (top) and Enhancement Three (bottom). The euthanized Siberian Husky in third place is left out.*

![The pie chart for all animals before](images/e3-figure4a.jpg)

![The pie chart for all animals after](images/e3-figure4b.jpg)

*Figure 4. The pie chart for all animals before (817 slices) and after (top 10 breeds and "Other breeds," counted in MongoDB).*

![The dashboard_reader user cannot write](images/e3-figure5.jpg)

*Figure 5. The dashboard_reader user can count the dogs, but MongoDB refuses every write.*

## 3. Course Outcomes

Yes, I met the outcomes that I planned in Module One for this enhancement.

**Design and evaluate computing solutions.** I measured every change with explain() instead of guessing, and I chose the design from the measurements (Table 1). I also managed these trade-offs:

- **Indexes use space and slow down writes.** Every insert or update must also change each index. I measured the index sizes and dropped three indexes that no query used, which reduced the total from about 1,020 KB to about 496 KB. The dashboard reads much more often than the shelter adds animals, so the two remaining indexes are worth it.
- **A sort costs a little time.** Sorting the 5,377 candidates in memory changed the time from 11 ms to 15 ms. In return, tied dogs are always in the same order, and a new index can no longer change the top 10.
- **Storing the scores** in the database would make reading faster. But the scores could become out of date when the rules change, and a read-only dashboard user could not save them. So, I kept the scoring in Python, where the rules live.
- **The breed chart for all animals** is now counted by MongoDB, so it no longer follows the table's "filter data" box. In return, Python no longer receives 10,000 records just to draw one chart.

**Well-founded techniques and tools.** I used standard MongoDB tools: compound and unique indexes, explain(), projections, a covered query, `sort()` and `hint()`, aggregation pipelines with `$group`, `$facet`, and `$count`, and a custom role. I tested the code with pytest and mongomock, and I wrote a small fake collection where mongomock could not copy MongoDB's behavior.

**Security mindset.** The dashboard user went from 25 allowed actions to 1. If its password is stolen, an attacker can read the animal data but cannot change, delete, or drop it. The `aggregate()` method and the database role are two separate layers that both stop writes (defense in depth). I also tested the role safely, with commands that could do no harm even if my setup was wrong. Finally, the unique index on `rec_num` protects the data from a second import.

**Communication.** The new outcome chart and the summary line explain to a user who does not read code why the dashboard ranks 5,377 dogs instead of 5,589. I also updated the README so that another developer can create the same indexes, role, and users.

**Updates to my plan.** I made these changes to my Module One plan:

- My plan had an index on `animal_type` and a compound index on `breed`, `sex_upon_outcome`, and `age_upon_outcome_in_weeks`. These indexes were designed for the CS 340 queries, but the dashboard stopped running those queries in Enhancement Two. So, I designed `rescue_candidates` for the query that the dashboard runs now, and I dropped the planned indexes after I measured them.
- I added the three-step read, the unique index on `rec_num`, and the filter that leaves out unavailable dogs. The last two ideas came from problems that I found in Enhancement Two.
- I added the sort and the hint after I found that an index changed the order of tied dogs.
- I planned the built-in `read` role, but I used a custom role, because it allows only `find` on only the `animals` collection.
- I kept the old `aacuser` account for now, so I can still run my Milestone Three version for comparison. The dashboard no longer uses it, and I will remove it before I finalize my ePortfolio.

My outcome-coverage plan has no other changes. With this enhancement, all five course outcomes have evidence in my ePortfolio. What remains is to apply my instructor's feedback to all three enhancements and to write my professional self-assessment.

## 4. Reflection

This enhancement taught me that a database is not only a place to store data. A good database design answers the question that the application really asks, and it lets the database do the work it is built for, such as finding, counting, and protecting data.

The most important lesson was to measure before I trust my plan. My Module One plan had indexes for the CS 340 queries, and the first measurement looked good: the Water Rescue query went from 10,000 documents examined to 17. But my dashboard no longer runs that query. When I looked at my current code, I found that the scoring reads only 3 of the 16 fields, and I designed a new index for the query that the dashboard really runs. Without explain(), I would have kept an index that helped nothing.

I also learned that MongoDB does not promise any order unless I ask for one. When I compared my results with the screenshot in my Milestone Three narrative, the tied dogs were in a different order, and the 10th Water Rescue dog had changed from *Catalina to Precious. I had not changed my code at all. One new index changed the result. This was a silent error, like the "Doberman Pinsch" problem in Enhancement Two. When I added a sort, explain() showed a second surprise: MongoDB chose the wrong index and opened all 10,000 documents. I learned that the query planner does not always choose the best plan, and that I must check its choice.

Checking the real data helped me again. I almost used `animal_id` as the identifier because of its name, but an aggregation pipeline showed 138 duplicated values. I also found that the top 10 breeds cover only 6,142 of the 10,000 animals, so a chart of only those breeds would show wrong percentages. Security also became more concrete for me. I knew that the old user was too powerful, but when I listed its 25 actions, including `dropCollection`, I understood the real risk. I also learned to test security with commands that do no harm even if my setup is wrong.

I faced several challenges. The first challenge was understanding indexes. At first, I thought an index was a second table that I had to keep up to date. I learned that it is a sorted list attached to the collection, and that MongoDB updates it by itself on every write, which is why indexes slow down writes. My first projection test also surprised me: MongoDB still opened 5,589 documents, because no single index held every field that the query needed.

The second challenge was working with two terminals. Several times, I typed a mongosh command in PowerShell or a Python command in mongosh. I also started in a copied project folder while my old virtual environment was still active. I learned to check the prompt before every command, and I named my terminals.

The third challenge was debugging the tests. Four tests failed with `KeyError: 'rec_num'`. I read the traceback from the bottom up and found that my sample data did not have the same fields as the real data. Later, a new test found a typo in my own sample data ("Acoption"). The older tests could not find it, because `$nin` lets any value through that is not on the list. Finally, when I checked my zip file, the file dates showed that I had not updated `.env.example`. I learned that a final check must include configuration files and documentation, not only code.

These lessons fit my career goal. A data architect decides where data lives, how it is used, and who can see it. In this enhancement, I practiced all three: I designed indexes for real queries, moved the counting into the database, and gave each user only the access that it needs.

## References

MongoDB. (n.d.-a). *$facet (aggregation)*. MongoDB Manual. https://www.mongodb.com/docs/manual/reference/operator/aggregation/facet/

MongoDB. (n.d.-b). *cursor.sort() (mongosh method)*. MongoDB Manual. https://www.mongodb.com/docs/manual/reference/method/cursor.sort/

MongoDB. (n.d.-c). *db.createRole() (mongosh method)*. MongoDB Manual. https://mongodb.com/docs/manual/reference/method/db.createrole/

MongoDB. (n.d.-d). *Query optimization*. MongoDB Manual. https://www.mongodb.com/docs/manual/core/query-optimization/

[← Back to the ePortfolio home page](README.md)
