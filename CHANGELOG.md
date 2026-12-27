# MSME SAARTHI – Changelog

## v3.4 — 27 Dec 2026

### Fixed
- Bank letter and Conclusion (English and Hindi) now show the working capital the applicant asked for. Before, they showed the Turnover Method estimate, so Term Loan + Working Capital did not add up to the total (General Store demo: ₹1,90,000 + ₹3,36,000 shown as ₹2,40,000).
- Term Loan + Working Capital always equals the Total Loan Requested:
  - only the term loan entered: working capital = total − term loan;
  - nothing entered: working capital = Turnover Method figure, capped at the total; term loan = the rest.
- New calculation check "Term Loan + Working Capital = Total Loan (bank letter)". If the applicant's own three figures don't add up, the report is blocked until they are corrected.
- Removed the Sales "Use this suggestion" button that worked backwards from the loan and could turn a project loss-making. The suggestion now explains the sales entered and can fill Years 2 and 3 at 10% growth.
- After Next or Back in the wizard, the page scrolls to the top of the new step.
- Top bar shows the screen name (Assumptions, Project Cost, Report) in place of a stale "5/5".

### Added
- Item-wise fixed assets on the Project Cost screen (type, description, quotation amount). When items are entered, the project cost is built from them, the report lists them, and a blank term loan is worked out as their cost less the promoter margin. New check: term loan cannot be more than the cost of the items listed.
- Optional fixed costs in ₹ a month on the Assumptions screen: salaries, rent, owner's household drawings, with a yearly increase %. When filled, they replace the % of sales figures and drawings as % of profit.
- On the Project Cost screen: the actual first and last instalment and the monthly interest payable during the moratorium.
- A warning on the Report screen when the project shows a loss or a DSCR below 1 (the report can still be printed).
- Printed report: A4 page frame, "Page X of Y", the business name at the top of each page, main sections starting on a new page, a Contents list after the cover, and an applicant's confirmation with place, date and signature lines at the end.
- Live "= ₹2.40 lakh" under amount fields; screen-reader labels on form fields; the app asks the browser to keep its saved data.
- Saved projects: search box and "Hide demos" when there are more than 5.
- "What's new" on the home screen.

### Changed
- The six videos are now separate files beside index.html (video-en.mp4, video-hi.mp4, video-pa.mp4, video-short-en.mp4, video-short-hi.mp4, video-short-pa.mp4) and load only when played. index.html drops from 15.2 MB to about 2.1 MB. A video needs internet the first time it plays.
- Home: three "Start here" tiles, all tools folded under "All tools". Role dashboards: a numbered 3-step path with the rest under "More tools".
- Project Report landing: New Project is the one primary button; Watch video and Practice mode beside it; the other buttons under "More options". Button labels show only the chosen language. The credit line appears once.
- Report year headings read Year 1, Year 2, Year 3 (in place of Current Yr / Following Yr / Next Yr).
- On phones: Video and Books are hidden from the top bar (both open from the screens), form fields stack in one column, and the Listen and AI buttons are hidden on the report screen.
- Shared HTML report copies all the app's styles.

### Not changed in v3.4
- Projections still cover 3 years; tax default stays 0%; working capital margin method, depreciation and preliminary expenses unchanged; AI Mentor default model unchanged.
