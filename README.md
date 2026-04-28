# EXP-20

Aim

To perform comprehensive data cleaning, exploratory data analysis (EDA), and geospatial visualization on a global COVID-19 dataset using Python.

Theory

This experiment demonstrates an end-to-end data analysis and predictive modeling workflow using COVID-19 data. It follows the data science lifecycle, starting with data collection and cleaning, then performing exploratory analysis to identify trends (such as the rise in confirmed cases), and finally applying modeling techniques to predict future outcomes.

By combining libraries for data manipulation, visualization, and machine learning, raw pandemic data is converted into meaningful insights, such as identifying high-risk regions and forecasting trends like recovery or mortality rates.

Parameter Explanation (Global Choropleth Map)
locations = "Country/Region": Specifies the column containing country names.
locationmode = "country names": Matches these names with Plotly’s internal country database.
color = "Confirmed": Determines the color intensity based on confirmed cases.
color_continuous_scale = "reds": Uses a gradient from light red (low values) to dark red (high values).
range_color = [0, 10000000]: Fixes the color scale range to ensure consistency across visualizations.

A second map is created using:


color = "Recovered"
color_continuous_scale = "greens"

This enables easy comparison between confirmed and recovered cases globally.

India Choropleth Map (Custom GeoJSON)

Unlike global maps, Indian state-level visualization requires external geographic data. A GeoJSON file containing state boundaries is downloaded using urllib.request.urlopen() and converted into a Python dictionary with json.load().

Data Preparation
The dataset is filtered to include only rows where Country/Region = "India".
A separate DataFrame is created for analysis.
State-level insights are explored using:
nunique() to count unique states
unique() to list all states
A new column Active cases is computed for deeper analysis.
Key Parameters in px.choropleth() (India Map)
geojson = india_geojson: Provides state boundary shapes.
featureidkey = "properties.NAME_1": Matches state names in GeoJSON.
locations = "Province/State": Links dataset states to map boundaries.
color = "Confirmed": Controls color intensity.
hover_name = "Province/State": Displays state name on hover.
hover_data = {"Confirmed": True, "Recovered": True, "Active": True}: Shows additional details.
color_continuous_scale = "Reds": Applies color gradient.
title: Sets map title.
labels = {"Confirmed": "Confirmed Cases"}: Renames legend label.
Key Pandas Functions Used
pd.read_csv(): Load dataset
data.head(): View initial rows
data.drop(): Remove unwanted data
data.info(): Display structure and null values
astype(): Change data types
max(): Find maximum values
data[condition]: Filter data
value_counts(): Count occurrences
nunique(): Count unique values
unique(): List unique values
groupby(): Group data
sum(): Aggregate values
reset_index(): Reformat grouped data
sort_values(): Sort data
fillna(): Handle missing values
iloc[]: Access by position
values[0]: Extract scalar value
shape: Get dataset dimensions
copy(): Create a duplicate DataFrame
Key Plotly Commands Used
px.choropleth(): Create choropleth maps
locations: Geographic column
locationmode: Matching mode
geojson: Custom boundaries
featureidkey: Matching key
color: Data-driven coloring
color_continuous_scale: Color gradient
range_color: Fixed scale range
hover_name: Tooltip title
hover_data: Additional tooltip data
fig.update_geos(): Adjust map view
fig.update_layout(): Customize layout
fig.show(): Display visualization
Conclusion

This experiment highlights the effectiveness of Python in handling large datasets (over 300,000 rows). Through data cleaning and transformation, raw COVID-19 records were converted into meaningful insights.

Geospatial visualization helped in understanding the global spread of the pandemic, while feature engineering (such as calculating active cases) provided deeper insights beyond total case counts.

The study shows that although confirmed cases indicate the overall scale of the pandemic, metrics like active cases and recovery rates are more useful for assessing the current healthcare situation in different regions.
