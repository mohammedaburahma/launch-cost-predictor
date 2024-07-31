# SpaceX Launch Cost and Reuse Prediction

## Project Overview

In this project, we explore the commercial space industry with a focus on SpaceX's Falcon 9 rocket. SpaceX has revolutionized space travel by significantly reducing launch costs, primarily due to its innovative first-stage reuse strategy. This project involves creating a data-driven model to predict whether SpaceX will reuse the first stage of the Falcon 9 rocket and to estimate the cost of a launch.

## Scenario

With companies like Virgin Galactic, Rocket Lab, and Blue Origin making strides in space travel, SpaceX stands out for its achievements including:

- Sending spacecraft to the International Space Station
- Operating Starlink, a satellite internet constellation
- Conducting manned missions to space

One of the key reasons for SpaceX's cost efficiency is the reuse of the Falcon 9 first stage, which is cheaper compared to other providers. To gain a better understanding of Falcon 9's capabilities and cost structure, we analyze various data points related to launch outcomes and first-stage landings.

## Objectives

- **Data Gathering**: Collect data on SpaceX launches, including details about the rocket stages, payloads, and launch outcomes.
- **Data Analysis**: Create dashboards to visualize and analyze the data.
- **Prediction Model**: Develop a machine learning model to predict the likelihood of first-stage reuse and estimate launch costs.

## Dataset

The data used in this project is sourced from SpaceX's public API and a static JSON file containing historical launch data. The dataset includes information on flight numbers, launch dates, booster versions, payload masses, orbits, launch sites, and landing outcomes.

## Steps Involved

1. **Data Extraction**: Extract and preprocess data from the SpaceX API and static JSON files.
2. **Feature Engineering**: Define and compute features relevant to the prediction of first-stage reuse and launch costs.
3. **Data Analysis**: Create visualizations and dashboards to explore the relationships between features and outcomes.
4. **Model Training**: Train a machine learning model to predict first-stage reuse based on historical data.
5. **Cost Estimation**: Develop a model to estimate the cost of launches based on predicted outcomes.

## Tools and Libraries

- **Python**: Programming language used for data analysis and modeling.
- **Pandas**: For data manipulation and analysis.
- **Requests**: For making HTTP requests to retrieve data from the API.
- **Scikit-learn**: For machine learning modeling.

## Acknowledgements

- **Forest Katsch**: For providing diagrams and infographics on Falcon 9.
- **SpaceX**: For making launch data available through their API.
