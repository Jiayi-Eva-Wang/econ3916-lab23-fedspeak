# econ3916-lab23-fedspeak

# Reading the Fed: FOMC Minutes as Data

## Objective

I used text analysis to study how the language of FOMC meeting minutes changed over time and during major economic events.

## Methodology

- Loaded 243 FOMC meeting minutes from February 2, 2000, to July 29, 2026.
- Cleaned the text by converting it to lowercase, keeping letters only, removing stop words, and reducing words to their dictionary form.
- Built a TF-IDF matrix with 243 documents and 5,000 terms.
- Calculated net sentiment and uncertainty using Loughran-McDonald-style word lists.
- Plotted sentiment and uncertainty over time using a 12-month rolling average.
- Wrote a function, `tfidf_score()`, to calculate the TF-IDF score of a word in a document.
- Used TruncatedSVD to reduce the TF-IDF matrix to 50 components and applied K-Means to group the documents into three clusters.
- Compared net sentiment and uncertainty before and after March 2020.

## Key Findings

- The top terms by average TF-IDF were messrs, july, loan, january, october, september, august, march, june, and april.
- The mean net sentiment was 0.007020, and the mean uncertainty was 0.021718. The most negative meeting was December 16, 2008, with a net sentiment score of -0.0192.
- Net sentiment became negative during the 2008–2009 financial crisis and COVID-19. However, uncertainty did not show a clear increase during the 2013 taper tantrum or COVID-19. Net sentiment remained positive in 2022.
- The TF-IDF score of "coronavirus" in the March 15, 2020, meeting minutes was 0.01852. This shows how TF-IDF can identify important words in specific documents.
- The 50 components explained 74.3% of the variance. K-Means produced a silhouette score of 0.167. I also found that most meetings in the cluster of 27 documents took place at the beginning of the year.
- After March 2020, mean net sentiment decreased from 0.008107 to 0.003127, while mean uncertainty decreased slightly from 0.021894 to 0.021087. COVID-19, rising inflation, and interest rate hikes may help explain the change in sentiment.

Overall, I learned that text analysis can help identify changes in the Fed's language, but word counts alone cannot fully explain monetary policy.
