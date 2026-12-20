# JobHunt | Salary benchmarks and skill demand in Poland’s IT job market

What salary range should you expect for the type of contract you want? How does remote work compare with hybrid roles? If you already know Python, which skills do employers most often mention alongside it at your experience level?

I built this Power BI dashboard to help job seekers compare **22,252 unique IT job offers** listed on [JobHunt.pl](https://jobhunt.pl/) on 20 December 2026. You can narrow the results by contract, seniority and location, then explore the skills and salary ranges in the jobs that fit your search.

**Explore the Power BI report** · Download `jobhunt.pbix` from **Releases → v1.0.0** and open it in Power BI Desktop. The report is in Polish and includes the snapshot. No refresh is needed to explore it.

## How much does contract type matter when comparing salaries?

**Salary transparency varies considerably by contract type.** A complete salary range appeared in 69.5% of B2B offers and just 27.2% of employment contracts (*umowa o pracę*). As a result, B2B offers accounted for **36.5% of all listings but 73.3% of the listings used to calculate salary medians**.

| Contract | Offers | Complete ranges | Coverage | Median salary range (PLN/month) |
| --- | ---: | ---: | ---: | ---: |
| All contracts | 22,252 | 7,704 | 34.6% | 20,160–25,200 |
| B2B | 8,120 | 5,645 | 69.5% | 21,840–25,200 |
| Employment contract (*umowa o pracę*) | 5,344 | 1,456 | 27.2% | 14,000–20,000 |

The overall figure includes all six contract categories. The table breaks out B2B and employment contracts for comparison.

If you’re looking for an *umowa o pracę*, start with the **14,000–20,000 PLN** range calculated from 1,456 employment offers with complete salary information. Then select your experience level and skill to narrow the comparison. B2B and employment figures can differ in how they account for taxes and social contributions, so the gap between them does not tell you how much more you would take home.

![Skill rankings by demand and advertised salary](screenshots/dashboard-1.png)

## How do remote and hybrid roles compare for senior Python developers?

**Fully remote roles accounted for 496 of the 924 senior B2B offers mentioning Python (53.7%).** Their advertised salary ranges were close to those of hybrid roles.

| Work arrangement | Offers | Complete ranges | Median salary range (PLN/month) |
| --- | ---: | ---: | ---: |
| Remote | 496 | 377 | 23,520–28,560 |
| Hybrid | 365 | 268 | 23,865–29,400 |
| On-site | 48 | 40 | 25,200–29,820 |
| Unspecified | 15 | 4 | — |

The median upper bound for remote roles was **840 PLN (2.9%) lower** than for hybrid roles. The median lower bound differed by just 345 PLN. On-site roles had the highest advertised ranges, though only 40 listings provided complete figures.

If you prefer fully remote work, you could focus on those roles and still have more than half of these vacancies to consider. If you can commute, including hybrid roles adds 365 more options with similar advertised pay.

![Skill profile showing job offers and pay by location and work arrangement](screenshots/dashboard-2.png)

## Which skills appear alongside Python at different experience levels?

**SQL was the most frequent companion to Python at every named seniority level.** It appeared in 1,425 of the 3,889 Python offers. But while the share mentioning SQL declined from 45.8% for junior roles to 35.1% for senior roles, the share mentioning CI/CD nearly tripled.

| Skill mentioned alongside Python | Junior · 131 offers | Mid · 1,139 offers | Senior · 2,113 offers |
| --- | ---: | ---: | ---: |
| SQL | 45.8% | 40.3% | 35.1% |
| Git | 20.6% | 19.1% | 16.3% |
| CI/CD | 9.9% | 20.2% | 28.4% |

Across all Python offers, CI/CD ranked second. Looking only at the **131 junior offers** changes the picture. SQL appeared in 60, Git and Linux in 27 each, and CI/CD in 13.

If you’re preparing for a junior Python role and deciding what to practise next, SQL stands out. Git and Linux each appeared more than twice as often as CI/CD in junior listings. For senior roles, CI/CD moved ahead of both, appearing in 601 of 2,113 offers.

![Skill combinations showing companion skills and advertised pay for each pair](screenshots/dashboard-3.png)

## Explore your own job search

| Page | What to try |
| --- | --- |
| **Ranking umiejętności** | Start with all filters clear. Switch *Umowa* to *Umowa o pracę* and compare the salary range and coverage. Each scatter point represents a skill. Teal points exceed both the demand and pay medians. |
| **Profil umiejętności** | Select Python, Senior and B2B. Compare the remote share with the salary ranges by work arrangement. The contract breakdown stays visible across contract selections so you can compare alternatives. |
| **Kombinacje umiejętności** | Choose Python, clear contract and location filters, then switch *Doświadczenie* between Junior and Senior. Compare the order of Git and CI/CD. |

### How to read the figures

- Each offer counts once within a skill. An offer can mention several skills, so the percentages can add up to more than 100%. The Python comparison shows three levels and omits Lead and unclassified offers.
- The report calculates the median lower and upper bounds separately. Pay rankings use the median of individual offer midpoints. A valid range requires a positive lower bound and an upper bound at least as high.
- Salary statistics require at least 20 complete ranges **per group**. A city or skill pair can fall below that threshold even when the overall selection qualifies.
- The figures describe advertised pay in one snapshot. They cannot establish pay trends, accepted salaries or the effect of learning a skill.

<details>
<summary><strong>Power BI project, data model and refresh instructions</strong></summary>

### Open and refresh the project

**A fresh clone contains the report and model definitions without the loaded offer data.** You can inspect the code immediately. Populating the visuals requires a compatible JobHunt export, which is not included in the repository.

1. Clone the repository and open [jobhunt.pbip](jobhunt.pbip) in Power BI Desktop with Power BI project support enabled.
2. Create a `source_data` directory beside `jobhunt.pbip` and place all three files from the same export in it. Keep the supplied [reference_data](reference_data/) directory alongside it.
3. In Power BI Desktop, open **Transform data → Edit parameters**. Change `RootPath` from `C:\Users\virtual\desktop\jobhunt\` to the absolute path of your project folder. Include the trailing backslash, for example `C:\Projects\jobhunt\`.
4. Apply the changes and select **Refresh**. Check the snapshot timestamp in the footer and compare the unfiltered offer count on the first page with `offer_count` in the export.

### Expected source files

| File under `source_data/` | Required fields |
| --- | --- |
| `offers.parquet` | `canonical_offer_id`, `title`, `company`, `normalized_company_name`, `location`, `contract`, `work_type`, `seniority`, `monthly_pln_min`, `monthly_pln_max` |
| `offer_technologies.parquet` | `canonical_offer_id`, `technology`, `skill_type` |
| `report.json` | A JSON object with `source`, `offer_count`, `skill_row_count` and `snapshot_timestamp` |

Keep the raw export outside version control. The supplied `.gitignore` excludes the Power BI cache and local settings. Add `source_data/` to your local Git excludes before staging files.

### Inside the model

[Power Query](jobhunt.SemanticModel/definition/expressions.tmdl) standardises source values and applies the skill and location lookups. The [semantic model](jobhunt.SemanticModel/definition/) keeps one row per offer in `fact_offers` and uses bridge tables for skills and locations.

The combinations page uses two independent paths to filter offers. The calculated table [base_skills](jobhunt.SemanticModel/definition/tables/base_skills.tmdl) looks up the skill name for each offer–skill association. The slicer uses this table to select offers containing the base skill. The chart uses `dim_skills` and `bridge_offer_skills` to find offers that also contain each companion skill. Both paths filter the same fact table, so the existing salary and demand measures work for pairs.

The [DAX query files](jobhunt.SemanticModel/DAXQueries/) group analytical and formatting measures separately. The [report definition](jobhunt.Report/definition/pages/) contains the three pages, visual configurations and interactions.

</details>
