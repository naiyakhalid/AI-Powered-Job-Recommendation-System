# AI-Powered Job Recommendation System

A content-based job recommender. It ranks LinkedIn job postings by how closely their descriptions match a candidate's skills, using TF-IDF text features and cosine similarity.

## Business problem

Job seekers can face thousands of postings and struggle to find the ones that fit their skills. This project ranks postings so the most relevant roles appear first, and it shows which skills employers mention most often.

## Dataset

LinkedIn Job Postings dataset on Kaggle, by arshkon (https://www.kaggle.com/datasets/arshkon/linkedin-job-postings).

- 123,849 postings in total
- 123,842 postings remain after removing the 7 postings with no description
- Used fields: job title, company name and job description

## Method

1. **Cleaning:** removed postings with no description. Missing company names were labelled "Not specified" rather than deleted.
2. **Demonstration profile:** a list of data and analytics skills, used as the candidate.
3. **TF-IDF:** converted all descriptions and the profile into numerical vectors, with 384,200 terms.
4. **Cosine similarity:** measured how closely each posting matches the profile.
5. **Ranking:** sorted postings by similarity score.
6. **Title filter:** kept postings whose titles mention data, analytics, ML, BI or related words (7,998 postings).
7. **Profile comparison:** ran a BI-focused profile and a data-science profile to check that the results change with the input.
8. **Skill demand:** measured the share of postings that mention each skill.

## Results

- **Demonstration profile:** the top 10 matches across all postings were all BI or Power BI roles. The top score was 0.425.
- **Profile comparison:** a BI-focused profile returned 10 of 10 BI roles in its top matches. A data-science profile returned 10 of 10 data-science or ML roles.
- **Title filter:** of the top 10 filtered matches, 9 were BI roles and 1 was a data-science role.
- **Skill demand:** Excel appears in 14.6% of postings, SQL in 4.2%, Python in 3.8%, and Power BI in 0.9%.
- 12,650 postings (10.2%) are exact repeats of another posting on title, company and description.

## Key findings

- The ranking follows the skills in the profile. Candidates should list their full skill set.
- Excel is the most mentioned skill of the nine analysed, more than SQL or Python. It was not in the demonstration profile.
- Rare, specific skills such as Power BI can dominate the matches, because TF-IDF gives more weight to uncommon terms.
- Some postings appear more than once in the results, with identical scores.

## Limitations

- The profile is a demonstration. A real application would use a candidate's CV text.
- Matching uses shared keywords. It does not understand meaning, so a skill described in different words would be missed.
- Results have not been formally evaluated. No precision or accuracy figure is reported yet.
- 12,650 postings (10.2%) are repeats and are not yet removed, so some matches appear more than once.
- The title filter uses titles only, so it can include roles that are not data-focused (for example, "Data Entry").

## Next steps

- Remove duplicate postings before ranking.
- Label the top 10 matches for a profile as relevant or not, and report precision at 10.
- Use a candidate's CV text as the profile.
- Test semantic matching with sentence embeddings, so skills described in different words are matched.
- Extract skills from postings automatically, rather than using a fixed list.

## Files

- `ai-powered-job-recommendation-system.ipynb`: the full analysis, with comments
- `job-top-recommendations.png`: top matches for the demonstration profile
- `job-profile-comparison.png`: top matches for a BI profile and a data-science profile
- `job-skill-demand.png`: share of postings that mention each skill

## How to run

1. Download the LinkedIn Job Postings dataset from Kaggle.
2. Open the notebook in Kaggle or Jupyter, and make sure the dataset path matches your setup.
3. Choose **Run All**.
4. The charts are saved as PNG files in the working folder.

**Libraries:** pandas, numpy, scikit-learn, matplotlib.

## Author

Naiya Khalid. Master's in Data Science, Porto, Portugal.

- LinkedIn: https://www.linkedin.com/in/naiya-khalid-510981130
- Kaggle: https://www.kaggle.com/naiyakhalid
- Portfolio: https://naiya-khalid-portfolio.lovable.app/
