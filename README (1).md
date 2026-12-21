# Biology Regents companion

Free practice for the NYS Life Science: Biology Regents exam. It has nine units. Each unit has flashcards, a self-check, models to build, and Regents-style questions based on real data.

The whole site is one file: `index.html`.

## Change the countdown date

1. Open `index.html` on GitHub and click the pencil (Edit this file).
2. Press Ctrl+F (Command+F on a Mac) and search for `EXAM DATE`.
3. Change the date and time in the line below it:

   ```
   const EXAM='2027-01-29T08:00:00-05:00';
   ```

   The order is year-month-day, then `T`, then the time on a 24-hour clock. End with `-05:00` for a January exam and `-04:00` for a June or August exam.
4. Click **Commit changes**. The site updates in a few minutes.

## Link to one step

Add one of these to the end of the site's address:

| Ending | Opens |
| --- | --- |
| `#u4-cards` | Unit 4 flashcards |
| `#u4-check` | Unit 4 self-check |
| `#u4-models` | Unit 4 models |
| `#u4-regents` | Unit 4 Regents practice |
| `#progress` | My progress |

Change `u4` to any unit from `u1` to `u9`.

## Student progress

Progress saves only in each student's browser, on that device. The site does not collect or send any student information. Students can copy a progress report from **My progress**.

## Credits

Guide page numbers match the Biology Regents Review guide by Science with Ms. Zap. The guide itself is not included here. Data sources are listed at the bottom of the site. This site is not made by the NYS Education Department.
