# Beyond AI Adoption
## AI Use, Workflow Integration and Implementation Challenges in Traditional U.S. Businesses

*COMM 1280 — Final Data Project*


### Creative Output

[Download the 2026 Industry Insights Report (PDF)](Beyond_AI_Adoption_Industry_Insights_Report.pdf)

The accompanying report presents the research findings,
industry comparisons, strategic implications and a
proposed AI implementation framework.
    
### Introduction

Artificial intelligence is often presented as a technology that can transform almost every business. However, much of the conversation around AI focuses on technology companies and knowledge-intensive industries. I wanted to understand what AI adoption looks like for businesses that make, distribute and sell physical goods.

My motivation for this project comes from a broader interest in AI product development. As AI tools become more accessible, I am interested in whether they address the everyday needs of traditional businesses, particularly smaller firms that may have fewer technical resources.

This project examines AI adoption in U.S. manufacturing, wholesale and retail businesses. Rather than simply measuring how many businesses use AI, it investigates where AI is used, how deeply it is integrated, what challenges businesses face and what benefits they report.

My initial hypothesis was that businesses with 100–249 employees would report higher AI adoption than businesses with 1–4 employees within the same industry. I also wanted to explore whether differences between industries persist when comparing businesses of similar sizes.

### 1. The adoption gap is not just about business size

![AI adoption by industry and business size](figures/01_adoption.png)

*Figure 1. Source: U.S. Census Bureau, Business Trends and Outlook Survey, survey period 202621.*

The data supports my initial hypothesis descriptively. Across all four selected industries, businesses with 100–249 employees report higher AI adoption than businesses with 1–4 employees.

However, industry differences are particularly noticeable.

Professional services consistently report higher AI adoption than manufacturing, wholesale and retail across all six employee-size groups. Even professional services firms with only 1–4 employees report an adoption rate of 42.4%, compared with 32.0% among manufacturing firms with 100–249 employees.

This suggests that company size alone may not explain differences in AI adoption.

![AI adoption with confidence intervals](figures/02_confidence_intervals.png)

*Figure 2. Error bars represent approximate 90% confidence intervals calculated using Census standard errors.*

Among businesses with 20–49 employees, 47.8% of professional services firms report using AI, compared with 31.1% of wholesale firms, 24.1% of retail firms and 23.0% of manufacturing firms.

The observed differences raise questions about whether the nature of a company's work influences how easily it can adopt AI. However, the data does not establish why these differences exist.

### 2. AI use is more common in marketing than in many operational functions

![AI use across business functions](figures/03_business_functions.png)

*Figure 3. Source: U.S. Census Bureau, 2026 AI Supplement. Industry-level estimates include businesses of different sizes.*

To better understand the industry adoption gap, I examined the business functions in which companies report using AI.

Sales and marketing have the highest reported AI usage estimates across manufacturing, wholesale and retail among the functions examined.

In manufacturing, the reported AI usage estimate is 12.8% for sales and marketing, compared with 3.4% for sourcing, supply chains and purchasing, 2.3% for quality management and 2.2% for the production of goods.

This distinction matters because the activities that define a manufacturing business extend far beyond marketing and administrative work.

For example, generating marketing content with AI may require relatively little integration with existing business systems. Applying AI to inventory management or quality control may require access to operational data, specialized knowledge and more reliable outputs.

These are possible explanations rather than mechanisms directly established by the survey.

Lower adoption in operational functions does not necessarily mean that businesses are underserved. Some tasks may have limited potential for AI, while others may require technologies that are not yet practical or economically viable.

### 3. Using AI does not mean fully integrating AI

![AI integration levels](figures/04_integration.png)

*Figure 4. Source: Federal Reserve, 2025 Small Business Credit Survey. Manufacturing AI users: n = 314; retail AI users: n = 208.*

AI adoption is often treated as a binary measure: a business either uses AI or it does not. However, this approach overlooks how deeply the technology is embedded in everyday work.

Among manufacturing firms using AI, 60% report that they are still experimenting with the technology. Another 34% report partial integration, while only 6% report full integration.

Retail businesses show a similar pattern. Approximately 62% report experimentation, while only 3% report full integration.

These findings suggest that AI adoption provides an incomplete picture of business transformation.

A company whose employees occasionally use a chatbot and a company that integrates AI into its operational systems may both be classified as AI users, despite having very different levels of implementation.

For AI product teams, attracting new users is therefore only one part of the challenge. Supporting businesses in moving beyond experimentation may be equally important.

### 4. Business relevance and implementation are major challenges

![Reasons for not adopting AI](figures/05_non_adoption.png)

*Figure 5. Source: Federal Reserve, 2025 Small Business Credit Survey. Manufacturing firms not planning to use AI: n = 245. Multiple responses were allowed.*

One of the most interesting findings is that businesses do not necessarily avoid AI because it is too expensive.

Among manufacturing firms that do not plan to use AI, 46% report that AI is not applicable to their business. Another 29% report difficulty finding suitable tools, while 18% identify cost as a reason.

This suggests that making AI cheaper or easier to access may not address every adoption barrier. Businesses also need to understand whether the technology can solve problems that matter to them.

The challenge of finding relevant tools appears among prospective users as well. Among manufacturing firms planning to use AI, 43% report difficulty finding tools that meet their business needs.

![AI implementation challenges](figures/06_implementation_challenges.png)

*Figure 6. Source: Federal Reserve, 2025 Small Business Credit Survey. Manufacturing AI users: n = 313. Selected challenges; multiple responses were allowed.*

Even after businesses begin using AI, implementation challenges remain.

Among manufacturing AI users, 51% report accuracy-related concerns and 45% report difficulty adapting tools to their business needs. Both are reported more frequently than cost, at 24%. However, 31% also report experiencing no challenges.

Together, these findings highlight the importance of business fit across different groups of firms.

Businesses considering AI need to identify suitable applications, while existing users may need support adapting those applications to their workflows.

These groups consist of different survey respondents and answer different questions. The results should not be interpreted as tracking the same businesses through successive stages of adoption.

### 5. Productivity improvements are more commonly reported than financial improvements

![Reported business outcomes](figures/07_business_outcomes.png)

*Figure 7. Source: Federal Reserve, 2025 Small Business Credit Survey. Question-specific sample sizes vary.*

Ultimately, the value of AI to a business depends on what the technology helps it achieve.

The survey results show that AI users frequently report productivity improvements. Among responding manufacturing firms, 62% report increased productivity. The corresponding estimate for retail firms is 68%.

However, improvements in other business outcomes are less commonly reported.

Only 23% of responding manufacturing firms report increased sales, and 14% report reduced labor costs. Among retail firms, the corresponding estimates are 30% and 12%.

This distinction is important because productivity improvements and financial improvements are not interchangeable.

For example, AI might help employees complete administrative tasks more quickly without immediately reducing payroll expenses or increasing revenue. Whether saved time creates additional business value depends on how that time is used and how the organization operates.

The survey does not measure the magnitude of these improvements, implementation costs or actual return on investment. It also cannot establish whether the same firms reporting productivity improvements experience financial improvements.

Nevertheless, the results suggest that AI adoption and employee productivity alone are insufficient measures of overall business value.

### 6. What can AI product teams learn from these findings?

The findings have several implications for AI product managers, developers and forward deployed engineers working with traditional businesses.

**Start with business problems rather than AI capabilities.**

When businesses report that AI is not relevant to their operations, product teams should investigate their existing challenges before proposing an AI solution. This could involve observing how employees manage inventory, process orders or communicate with suppliers.

**Design around existing workflows.**

The relatively low reported AI usage in several operational functions raises questions about how well AI tools fit industry-specific tasks. Rather than introducing another standalone application, product teams could investigate how AI might support processes within existing business systems.

**Build trust through accuracy and accountability.**

Accuracy is the most frequently reported challenge among the manufacturing AI users examined. Potential responses include output validation, human review and clear procedures for handling errors, especially in operational settings where mistakes may have significant consequences.

**Treat implementation as an organizational challenge.**

The prevalence of experimentation suggests that introducing software does not automatically transform a business. Implementation teams could investigate whether employee training, management support, clearer responsibilities and redesigned workflows help businesses integrate AI more effectively.

**Measure outcomes that matter to the business.**

Product teams should consider measures beyond adoption and engagement. Depending on the application, relevant indicators could include order-processing time, error rates, inventory turnover, implementation costs and customer satisfaction.

These recommendations are hypotheses for further product research rather than solutions whose effectiveness has been established by this project.

### Conclusion

This project began by examining how reported AI use varies across industries and business sizes, and what separate survey evidence reveals about workflow integration, implementation challenges and reported business outcomes.
                                                                                                                                                                                  
The findings reveal a more complicated picture. Traditional industries report lower AI adoption than professional services across the selected employee-size groups. AI use is more common in marketing than in many operational functions, and most surveyed manufacturing and retail AI users remain in the experimentation stage.

At the same time, many businesses report productivity improvements. However, the available aggregate data cannot establish whether these improvements are associated with particular levels of AI integration or whether they translate into measurable financial returns.
                                                                                                                                                                                  
The central challenge may therefore extend beyond making AI accessible. It also involves understanding which applications are relevant, how technology fits existing workflows and how businesses can evaluate its value.

For AI builders, the next question should not simply be how to increase adoption, but how to help businesses use technology in ways that address their actual needs.

### Methodology

This project uses aggregated survey data from three primary datasets:

- U.S. Census Bureau Business Trends and Outlook Survey.
- U.S. Census Bureau 2026 AI Supplement.
- Federal Reserve 2025 Small Business Credit Survey.

The main Census analysis compares four industries across six employee-size groups, producing 24 industry-size observations for survey period 202621.

The AI Supplement analysis examines 15 business functions across manufacturing, wholesale and retail, producing 45 industry-function observations.

The Federal Reserve analysis examines AI integration, adoption barriers, implementation challenges and reported business outcomes.

Data was cleaned and analyzed using Python and pandas. The visualizations were produced using matplotlib. Percentage-point differences and approximate 90% confidence intervals were calculated for selected Census estimates.

### Supplementary Analysis: Persistence of Industry Differences

![AI adoption across four survey periods](figures/08_adoption_trends.png)

*Figure 8. Source: U.S. Census Bureau, BTOS, survey periods 202621–202624. Businesses with 20–49 employees.*

Professional services report higher AI adoption estimates than manufacturing, wholesale and retail across all four selected survey periods.

This provides additional descriptive evidence that the observed industry differences are not limited to a single survey period. However, the short observation window and potential changes in survey wording limit conclusions about long-term adoption trends.

### Research Limitations

- The datasets contain aggregated survey estimates rather than individual company records.
- The surveys use different definitions, populations and collection periods.
- The Federal Reserve survey uses non-random sampling, which may introduce selection bias.
- Reported business outcomes are self-reported and do not establish causal effects.
- The Census AI Supplement includes businesses of different sizes and is not restricted to small businesses.
- Lower adoption does not necessarily indicate unmet demand or a commercially attractive opportunity.
- The analysis focuses on selected U.S. industries and should not be generalized directly to other countries.

### References

U.S. Census Bureau. Business Trends and Outlook Survey.

https://www.census.gov/hfp/btos/data_downloads

U.S. Census Bureau. 2026 AI Supplement.

Federal Reserve Banks. 2025 Small Business Credit Survey, industry-level employer firm data.

https://www.fedsmallbusiness.org/

The data cleaning process, analytical code and supporting datasets are available in the project's GitHub repository.