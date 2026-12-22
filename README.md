# AI-Powered Job Recommendation System

A content-based job recommender. It ranks LinkedIn job postings by how closely their descriptions match a candidate's skills, using TF-IDF text features and cosine similarity.

## Business problem

Job seekers can face thousands of postings and struggle to find the ones that fit their skills. This project ranks postings so the most relevant roles appear first, and it shows which skills employers mention most often.

## Dataset

LinkedIn Job Postings dataset on Kaggle, by arshkon (https://www.kaggle.com/datasets/arshkon/linkedin-job-postings).

- 123,849 postings in total
- 123,842 postings remain after removing 7 postings with no description
- 111,192 postings remain after removing 12,650 exact duplicates (same title, company name and description)
- Fields used: job title, company name and job description

## Method

1. **Cleaning:** removed 7 postings with no description. Missing company names (1,719) were labelled "Not specified" rather than removed.
2. **Deduplication:** removed 12,650 exact repeats, keeping the first copy. This leaves 111,192 postings.
3. **Demonstration profile:** a list of data and analytics skills (Python, SQL, Machine Learning, Data Analysis, Data Visualization, Power BI, Forecasting, Statistics, Scikit-learn), used as the candidate.
4. **TF-IDF:** converted the 111,192 descriptions and the profile into numerical vectors (English stop words removed). The vocabulary has 384,200 terms.
5. **Cosine similarity:** measured how closely each posting matches the profile.
6. **Ranking:** sorted postings by similarity score.
7. **Title filter:** kept postings whose titles mention data, analytics, ML, scientist, analyst, business intelligence or BI. This leaves 7,438 postings. TF-IDF and similarity were then recalculated on this set.
8. **Profile comparison and precision:** ran a BI profile and a data-science profile on the filtered set, and labelled the top 10 results for each profile.

## Results

- **Demonstration profile:** the top 10 matches across all 111,192 postings were all BI or Power BI roles. The top score was 0.423.
- **Profile comparison (filtered set):** the BI profile's top 10 had 10 BI titles. The data-science profile's top 10 had 10 titles mentioning data science or ML. Top scores: 0.563 (BI profile) and 0.367 (data-science profile).
- **Title filter:** of the top 10 filtered matches for the demonstration profile (top score 0.373), 8 were BI roles and 2 were data-science or ML roles.
- **Precision@10:** 90% for the BI profile and 90% for the data-science profile. Each figure is based on 10 results, labelled by the author against a written rule (relevant = a data, analytics, BI or ML role that asks for at least two of the profile's skills).
- **Skill demand (111,192 postings):** Excel 15.1%, SQL 4.2%, Python 3.7%, Forecasting 2.5%, Statistics 1.6%, Machine Learning 1.4%, Tableau 1.1%, Power BI 0.9%, scikit-learn 0.1%.
- **Repeats:** 12,650 exact duplicates (10.2% of 123,842) were removed. 3,365 postings still share a description with another posting under a different company or title (reposts). These are kept.

## Key findings

- The ranking follows the skills in the profile. Candidates should list their full skill set.
- Excel is the most mentioned of the nine skills analysed. It is not in the demonstration profile.
- Power BI appears in under 1% of postings but dominates the BI matches. TF-IDF gives more weight to uncommon terms, which is a likely reason. This has not been tested directly.
- Removing exact duplicates was necessary before ranking, because the same posting otherwise appeared more than once.

## Limitations

- The profile is a demonstration. A real application would use a candidate's CV text.
- Matching uses shared keywords. It does not understand meaning, so a skill described in different words would be missed.
- Precision@10 is based on 10 results per profile, labelled by one person. It is an indication, not a measure of general accuracy.
- The 3,365 reposts remain in the data.
- The title filter uses titles only. It can include roles that are not data-focused (for example, "Data Entry").
- The skill list is fixed, so skills outside it are not measured.

## Next steps

- Remove reposts, after checking that they are true duplicates.
- Label a larger sample (for example, 50 results per profile), ideally with a second labeller.
- Use a candidate's CV text as the profile.
- Test semantic matching with sentence embeddings, so skills described in different words are matched.
- Extract skills from postings automatically, instead of using a fixed list.

## Files

- `ai-powered-job-recommendation-system.ipynb`: the full analysis, with comments
- `job-pipeline.png`: the method diagram
- `job-top-recommendations.png`: top matches for the demonstration profile
- `job-profile-comparison.png`: top matches for a BI profile and a data-science profile
- `job-skill-demand.png`: share of postings that mention each skill

## How to run

1. Download the LinkedIn Job Postings dataset from Kaggle.
2. Open the notebook in Kaggle or Jupyter. The dataset path is `/kaggle/input/datasets/arshkon/linkedin-job-postings/postings.csv`.
3. Choose **Run All**.
4. The charts are saved as PNG files in the working folder.

**Libraries:** pandas, numpy, scikit-learn, matplotlib.

**Kaggle notebook:** [add your latest Kaggle link here]

## Author

Naiya Khalid. Master's in Data Science, Porto, Portugal.

- LinkedIn: https://www.linkedin.com/in/naiya-khalid-510981130
- Kaggle: https://www.kaggle.com/naiyakhalid
- Portfolio: https://naiya-khalid-portfolio.lovable.app/
