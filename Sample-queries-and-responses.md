### Five sample queries and responses
#### Regional analysis
``` Ask a question or exit with X: Which region has the best sales performance? ```

`According to the provided data, West is listed as having a total profit of 08418.45 with an overall revenue (sales) amounting to 25457.82 during Superstore's operation period from 2014 - 2017. Therefore, the region West has had the best sales performance based on these figures alone and considering profit margins are not a direct metric for total revenue or total profits achieved by regions in this dataset.`


Answer quality analysis:
This answer is correct because region_analysis.txt has a line that says
* “Best performin region was West making total of 725457.82 $ sales and 108418.45 $ profit with profit margin of 14.94 %”.

The similarity search correctly found the relevant chunk for the question. This query did not contain any
metadatas.

***

#### Categorical analysis
`Ask a question or exit with X: which sub-category had the highest profit margin?`

`The Items in Sub-category Labels (main category: Office Supplies) had a higher profit margin of 44.42%. This information is based on the given data where it states that these items made 2,486.31 in sales and generated a ,546.25 profit with a total discount given being 5.00. In comparison, Items in Sub-category Tables (main category: Furniture) had negative profits of -7,725.48 from the revenue made by sales worth 06,965.53 with a total discount given at 83.35$. Hence, Office Supplies sub-category is conclusively identified as having the highest profit margin among its counterparts based on this data between January and December of Superstore's operation in 2014 - 2017 timeframe.`

Answer quality analysis:

The answer is based on the following lines in category_analysis.txt:
* Items in sub-category Labels (main category: Office Supplies) had highest profit margin of 44.42 %
* Items in sub-category Labels (main category: Office Supplies) made 12486.31 $ in sales and 5546.25 $
profit, while the total discount given was 25.0 $, total profit margin: 44.42 %
* Items in sub-category Tables (main category: Furniture) made 206965.53 $ in sales and -17725.48 $
profit, while the total discount given was 83.35 $, total profit margin: -8.56 %


Therefore, the answer is correct and the similarity search managed to find the correct chunks even though
the query did not contain any metadatas for filtering.

***

`Ask a question or exit with X: Which sub-category had highest discount?`

`According to your provided information within a retail sales analyst's role for Superstore during their operation between 2014 and 2017, Binders are identified as having received the highest discount in comparison with other items. Specifically mentioned is that Binders had the greatest discount of 67.00 within the Office Supplies category at Superstore's retail environment during those years (Superstore Sales Analyst Report: 2014-2017).`

Answer quality analysis:
The category_analysis.txt has a sentence:
* Items in sub-category Binders (main category: Office Supplies) had highest discount of 567.0 $

The generated answer is correct and the similarity search retrieved relevant chunk successfully.


***

#### Annual analysis/ Trend analysis
`Ask a question or exit with X: what was the annual profit margin in 2017 and 2016?`

`The annual profit margins for Superstore are as follows based on the provided information: In 2016, Superstore made a total of 09205.6 million in sales with an annual profit of 1795.17 million, which gives us a profit margin of 13.43%. The following year, in 2017, the company generated 33215.26 million from total sales and earned a net income (profit) of 3439.27 million. This results in an annual profit margin for that year being 12.74%. These figures were specifically stated as insufficient data when looking at the monthly context, but they are sufficient to answer this question within the provided time frame without relying on external information or assumptions beyond October-December and January of each respective years.`

Answer quality analysis:

File trend_analysis.txt contains two lines:
* Annually in 2017 company made 733215.26 $ in sales and 93439.27 $ in profit, having a profit margin of: 12.74 %.
* Annually in 2016 company made 609205.6 $ in sales and 81795.17 $ in profit, having a profit margin of: 13.43 %

While these lines were corrrectly found, repeated testing showed inconsistent results. Occasionally, the
language model would favour monthly sales data instead of summarised annual reports. The correct answer
is expected since the query has two metadata tags “2016” and “2017”.


***
#### Comparative analysis
`Ask a question or exit with X: Compare Technology vs. Furniture sales trends`

`As a retail analyst for Superstore during the period of 2014-2017 without access to any knowledge beyond this provided information, I am unable to compare technology versus furniture sales directly since there is insufficient data on technological items within your context. However, I can provide an analysis based solely on the available data for subcategories under 'Furniture' which includes Furnishings (91705.16 $ in sales and 13059.14 $ profit), Tables (-206965.53 $ in sales with -8335.48 $ loss considering a discount of 83.35 $ given, hence the negative sign indicating losses) which includes Furnishings and Chairs (328449.1 $ in sales and 26590.17 $ profit with a total discount of 105.0 $), but not Tables alone as it also involves furniture sub-category data, specifically for Furnishing items within Table category that are already accounted separately from the provided context under 'Furnishings'. A more accurate and comprehensive comparison between Technology sales trends and Furniture sales would require a similar detailed breakdown of tech-related data for Superstore within your specified time frame (2014 - 2017). If you can provide this, I could then offer meaningful insights into their respective performance. Until such information is provided or if further details are needed outside the given context about technology sales at supermarket between these years, any attempt to draw conclusions would be speculative and less reliable without concrete data on tech product categories from Superstore during this period of time in question.`

Answer quality analysis:

The category_analysis.txt files contains several similar following lines:
* Items in sub-category Furnishings (main category: Furniture) made 91705.16 $ in sales and 13059.14 $ profit, while the total discount given was 132.4 $, total profit margin: 14.24 %
* Items in sub-category Copiers (main category: Technology) made 149528.03 $ in sales and 55617.82 $ profit, while the total discount given was 11.0 $, total profit margin: 37.2 %


Considering that the query has two metadata filters: “Technology” and “Furniture”, that are included in the
similarity search, it is suprising how the search results didn’t include anything technology related. I think the
issue here is the retrieval parameter k=3, which returns three most relevant chunks. I changed the k values
from 5 to 3, to keep the language models context window small as it was occasionally running really slow.
