# Ankush Khanra · Analyst Portfolio

**Live site:** https://aarush20.github.io

A one-page portfolio for Business, Data and Product Analyst roles. It introduces me, highlights key numbers from my work, and walks through my main projects: what I asked, what I did and what I found.

## What's on the site
- **Intro:** MBA in Business Analytics (IIBS Bangalore) and B.Tech in Computer Science; SQL, Python and Power BI; available to join immediately.
- **Key numbers:** 663K mortgage applications analysed, 85.5% approval-prediction accuracy, 10,000 borrowers scored for default risk.
- **Projects**, each with its business question, approach, result and a link to the code:
  - [Mortgage loan approval analytics](https://github.com/Aarush20/Mortgage-Loan-Approval-Analytics-) (MBA thesis)
  - [Credit risk: probability of default](https://github.com/Aarush20/Credit_Risk_analysis_Project) (JPMorgan Chase virtual experience)
  - [Natural gas pricing and storage contract](https://github.com/Aarush20/Oil_Commodity_Pricing_Project) (JPMorgan Chase virtual experience)
  - [ShopEasy marketing analytics](https://github.com/Aarush20/Marketing_analysis_Project) (case study)
- **Skills, education and contact links**

## How it's built
A single `index.html` file with plain HTML, CSS and JavaScript, with no framework or build step. The small price chart on the gas project card is drawn in SVG from the project's monthly data. `.nojekyll` tells GitHub Pages to serve the files as they are.

## Updating the site
- **Contact links:** edit the `CONTACT` object (email, LinkedIn, GitHub) in the script at the bottom of `index.html`. Empty values are hidden.
- **Projects and text:** edit the HTML sections directly.
- Push to `main`, and GitHub Pages republishes the site within a minute or two.
