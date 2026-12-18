# How Do Climate Risks Impact London Urban Livability?
## 📌 Project Description
This dashboard explores how climate-related risks—specifically building heat exposure and flood vulnerability—vary across London boroughs, and whether canopy cover (tree coverage) plays a meaningful role in mitigating those risks.

By combining spatial maps, borough-level metrics, and correlation analyses, the dashboard provides a visual narrative of how urban greenery intersects with climate resilience. It highlights which boroughs face the greatest risks, which benefit from higher canopy coverage, and where strategic green infrastructure could improve livability.

## 🔗 [Link to Tableau Public Dashboard](https://public.tableau.com/views/CanopyCoverageandtheRiskofBuildingHeatandFloodRiskinLondon/CanopyxHeatMap?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
<img width="1465" height="1017" alt="Dashboard_Screenshot" src="https://github.com/user-attachments/assets/b162d238-4811-4d92-87ef-ae0180e9f6f8" />

## 📊 Data Sources
### This dashboard is built using publicly available London environmental datasets, including:

- London Borough Canopy Cover Data – % tree coverage by borough
- Building Heat Risk Index – measures relative exposure to urban heat
- Flood Risk Properties Dataset – % of properties at risk of flooding
- Geospatial Boundary Files – London borough shapefiles for mapping

### Data Preparation Steps Included:

1. Standardizing borough names across datasets  
2. Joining canopy cover, heat risk, and flood risk tables using borough identifiers  
3. Normalizing risk metrics to comparable percentage scales  
4. Cleaning missing values and ensuring consistent geographic boundaries  
5. Creating borough-level aggregates for visualization  


### 🧮 Key Calculations
#### Several calculated fields and logic components support the dashboard’s insights:

#### Heat Risk Ranking %  
- Converts raw heat exposure scores into percentile rankings for easier comparison across boroughs.

#### Flood Risk %  
- Calculates the proportion of properties at risk relative to total properties in each borough.

#### Correlation Lines (Trend Lines)  
- Added to scatter plots to show the relationship between canopy coverage and:

#### Building Heat Risk & Flood Risk
- These trend lines help reveal whether tree coverage has a mitigating effect.

#### Color-Coded Risk Categories
- Custom bins and color palettes highlight high-risk vs. low-risk boroughs on the maps.

## 📈 Results & Key Findings

The analysis highlights the potential of urban green infrastructure to mitigate climate-related risks and improve urban livability across London.

- **Building Heat Risk:** Increasing tree canopy coverage alone may have a limited impact on building heat risk. However, trees and vegetation can help mitigate the urban heat island effect through shading and evapotranspiration, particularly in densely populated urban areas.
- **Flood Risk Mitigation:** Parks incorporating flood storage infrastructure, such as reservoirs and stormwater retention systems, could substantially reduce flood vulnerability for residential and commercial properties in high-risk boroughs.
- **Stormwater Management:** Trees and green spaces improve soil permeability, intercept rainfall and reduce surface runoff, helping alleviate pressure on drainage systems and surrounding waterways.
- **Climate Resilience:** Strategic investment in green infrastructure can help London adapt to increasing climate-related risks associated with global warming.

### 💡 Recommendations

- Prioritise tree planting in densely built-up boroughs with low canopy coverage and high heat exposure.
- Redesign suitable existing parks to incorporate flood storage and sustainable drainage systems.
- Use borough-level climate risk indicators to inform targeted investments in green infrastructure.

### Conclusion

While increasing canopy coverage alone is unlikely to eliminate building heat or flood risks, combining strategic tree planting, park expansion and sustainable water management presents a multifaceted approach to strengthening London's climate resilience and creating a healthier, more sustainable and livable urban environment.
