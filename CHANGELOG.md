# MSME SAARTHI – Changelog

## v3.7 — 2 Jan 2027

### Added
- A+ button in the top bar for bigger text. Tap once for 115%, again for 130%, and a third time to go back to normal. The button reads A+, A++ and A− so you can see the step. The choice is kept on that phone or computer, and printed or PDF reports always print at normal size.

### Changed
- Update notice (the check on version.json that exists since v3.3) is more reliable:
  - After Update is pressed and the new version opens, the app shows "Updated: you now have version 3.7. Your saved projects are unchanged."
  - GitHub Pages can take up to about 10 minutes to send the new file to every phone. If Update is pressed in that time and the old file comes back, the message now says the new version is still reaching the website and to try again in about 10 minutes, instead of asking again with no explanation.
  - The extra text added to the address during an update is removed afterwards, so a home-screen shortcut keeps the plain address.
  - The message shows the short notes from version.json in English, Hindi or Punjabi, matching the app language (other languages show English).
- No change to any figure: all 76 demos give the same results as v3.6.

## v3.6 — 2 Jan 2027

### Changed
- The projections now run for the whole loan period: the loan tenure in years, at least 3 and at most 10. Profit and loss, balance sheet, cash flow, ratios, DSCR, break-even and the repayment summary show one column or row per year, and the balance sheet tallies in every year. DSCR (lowest and average) now covers every year of repayment. General Store demo, 5-year loan: lowest DSCR 1.27 (unchanged), average 1.71 over 5 years (was 1.45 over 3 years).
- Years 1 to 3 give exactly the same figures as v3.5 in all 76 demos.
- From Year 4, sales grow at a rate set on the Assumptions screen ("Yearly sales growth from Year 4"). Left blank, the app uses the Year 2 to Year 3 growth, capped at 5% and never below 0%. The Sales Projection section marks the extended years and says which rate was used.
- Executive Summary and Financial Interpretation give Year 1, Year 3 and the last year; the Methodology table shows the projection period and the growth rate from Year 4.
- For a loan longer than 10 years, the DSCR section says that the projections cover the first 10 years.
- Tables with more than 5 year columns scroll sideways on a phone and print in smaller type to fit an A4 page.
- The Zero-Difference Certificate now reads "₹0 difference in every projected year".

### Not changed in v3.6 (decisions for the owner)
- Working capital margin in the project cost is still 5% of sales even when the working capital loan asked for is smaller.
- Working capital borrowing in the balance sheet still grows with sales every year, above the limit asked for (with more years this grows further: General Store ₹50,000 in Year 1, ₹82,688 in Year 5).
- Tax default 0%; preliminary expenses are not written off.

## v3.5 — 2 Jan 2027

### Fixed
- The DEMO DATA label in the saved-projects list was grey text on red and could not be read. It is now white, and it no longer breaks across two lines on a phone.
- Opening a project and leaving without changing anything asked "Save your entries?". Blank fields filled in by the form no longer count as a change.
- The Home button left an open project without asking, and the Save button stayed in the top bar. Home now asks first when there are unsaved entries, then closes the project.
- The DSCR message contradicted itself: the viability check said "healthy" at 1.25 while the benchmark table wanted an average of 1.50 and a lowest year of 1.20. Now every year must be 1.25 or more and the average 1.50; the viability check shows a caution when the average is below 1.50 (General Store demo: lowest 1.27, average 1.45).
- The loan suggestion called anything above ₹10 lakh "above the Mudra limit". It now names Mudra Tarun Plus (₹10–₹20 lakh, for borrowers who have repaid an earlier Tarun loan).
- The video help text said "no internet needed"; the videos now load from the internet the first time (since v3.4).

### Changed
- Bank letter, Executive Summary, Financial Interpretation and Conclusion (English and Hindi) now state the actual repayment plan, for example "54 monthly instalments of ₹3,519 principal plus interest, after a moratorium of 6 months; first instalment about ₹5,419", with the average DSCR. The Indicative Equivalent EMI stays on the Loan Terms step and in the Repayment Schedule as an illustration.
- The letter uses the right word for the constitution: proprietor, partner, on behalf of (SHG/JLG), director, designated partner or authorised signatory.
- Dates in the letter, cover, certificate, footer and project list are written as DD-MM-YYYY (02-01-2027), so 2 January cannot be read as 1 February.
- Full report: the developer credit appears on the cover and at the end only (it appeared four times, including above the bank letter).
- When the fill guide is on, a suggestion that only repeats the "What to fill" line is hidden (it shows again when the guide is off).
- Project screens in Telugu, Tamil, Kannada, Marathi, Bengali, Gujarati, Malayalam and Odia now say that they are shown in English. Projects, Save and Back in the top bar follow the chosen language.
- Empty project list: a "Load sample projects" button.
- Phones: the top bar scrolls away instead of taking a quarter of the screen, the Open/Duplicate/Export/Share/Delete buttons sit under the project name, and the Listen and AI buttons sit above the wizard's Back and Next bar.

### Not changed in v3.5 (decisions for the owner)
- Projections and DSCR still cover 3 years, although most loans run 5 years or more (done in v3.6).
- Working capital margin in the project cost is still 5% of sales (₹84,000 in the General Store demo) even when the working capital loan asked for is smaller (₹50,000).
- Working capital borrowing in the balance sheet grows with sales (₹50,000, ₹62,500, ₹75,000) above the limit asked for.
- Tax default 0%; preliminary expenses are not written off; AI default model unchanged.
- The six video files (video-en.mp4, video-hi.mp4, video-pa.mp4, video-short-en.mp4, video-short-hi.mp4, video-short-pa.mp4) are unchanged from v3.4 and must sit beside index.html.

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
