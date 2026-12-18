# ECO346-A4-FA24-BED-011
**QUESTION01**
For this assignment, I used PSLM 2019–20 data to study food insecurity across Pakistan. A household was considered food insecure if it reported 4 or more out of 8 FIES items. After removing 617 households with missing values, 18,939 households remained for analysis. I used household survey weights to calculate district-level food insecurity shares. The national weighted share was 12.89%, with Awaran having the highest rate (58.78%) and Khyber the lowest (0.66%). Out of 133 map units, 126 districts were successfully matched, while 7 areas were shown in grey due to missing data. The final choropleth map shows the differences in food insecurity across Pakistan.
![Food Insecurity Map](figures/q1_food_insecurity_map.svg)

**QUESTION02**
In this assignment, I used PSLM 2019–20 data to study food insecurity across Pakistan. After removing missing values, 18,939 households were included in the analysis. The national weighted food insecurity rate was 12.89%. Awaran had the highest share (58.78%), while Khyber had the lowest (0.66%). I also compared Quantile and Fisher–Jenks classification methods using five classes. I found Fisher–Jenks more useful because it highlights districts with very high food insecurity more clearly.
**Figures**
**FIGURE01**
![Food Insecurity Map](figures/q1_food_insecurity_map.svg)
**FIGURE02**
![Quantile vs Fisher-Jenks Comparison](figures/q2_quantile_vs_fisher_jenks.svg)

**QUESTION03**
## 3. Province Against District
The provincial results show that Balochistan has the highest food insecurity rate at 20.9%, followed by Sindh 13.8%, Punjab 12.7%, and Khyber Pakhtunkhwa 9.0%. However, province-level averages hide major differences between districts. For example, Awaran has 58.8% food insecurity, while Sherani has only 1.9%. Similarly, Layyah in Punjab has a much higher rate 41.0% than the provincial average. This shows that district-level data gives a clearer picture of food insecurity and helps identify areas that need more attention.
![Province vs District Comparison](figures/q3_province_vs_district.svg)

**QUESTION04**
Karak has 100 households, with 93 valid FIES responses. Its weighted food insecurity rate is 8.71%. It falls in Class 2 under both Quantile and Fisher–Jenks classifications. The estimate is reasonably reliable because it has more than 50 households. However, there is still some sampling uncertainty, with an approximate margin of error of ±6.1 percentage points. Therefore, its map colour should be considered an estimate, not an exact ranking.

**QUESTION05**
The redesigned ranked dot plot gives a clearer picture of food insecurity across districts compared to the original quantile map. It shows the actual food insecurity percentages of each district on the same horizontal scale, making it easier to compare differences. For example, it clearly separates districts with moderate food insecurity from extreme cases like Awaran, instead of placing them in the same darkest colour category. The plot also includes 95% confidence intervals and sample sizes, which help readers understand how reliable each district's estimate is. This is especially important for districts like Awaran and Sherani, where fewer than 50 households were surveyed. Their results may have greater sampling uncertainty. Another advantage is that every district gets equal visual importance, regardless of its geographical size. However, the dot plot also has some limitations. Unlike a map, it does not show the geographical location of districts, neighbouring patterns, or provincial boundaries. It also cannot show where the seven unsurveyed areas are located. Overall, the dot plot is better for comparing values, while the map is better for understanding geographical patterns.
![Ranked Dot Plot](figures/q5_redesign_dotplot.svg)
