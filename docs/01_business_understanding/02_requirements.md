# Requirements

This document contains the business, functional, non functional, data and operations requirements of our system. 

## Business requirements

* **BR1** Predict the monthly rent.
* **BR2** Mark the listings as overpriced, fair or underpriced.
* **BR3** Show how much individual features add to the final rent.

## Functional requirements

* **FR1** Accept the features of a property as input for prediction.
* **FR2** Validate the input against the value ranges and categories seen in the dataset.
* **FR3** Predict the monthly rent of the listing.
* **FR4** Label given rent as under-priced, fair or over-priced based on the error range of the prediction.
* **FR5** Show features that influenced the prediction most.
* **FR6** Show the price contribution of each feature to the predicted rent.
* **FR7** Show average rent by state, region and property type.

## Non-functional requirements

* **NFR1 Performance**: Estimate rent with low latency.
* **NFR2 Reliability**: Report invalid input, model or service failures clearly to the user.
* **NFR3 Transparency**: The input, the predicted rent and its main influencing factors shall be visible to the user.
* **NFR4 Quality**: The model shall reach the thresholds defined in KPIs on the test set.
* **NFR5 Privacy and compliance**: URLs, images and free-text descriptions shall not be exposed.
* **NFR6 Reproducibility**: Data, code and models shall be versioned.


## Analytical requirements
* **Objective**: Estimate the monthly rent of a property.
* **Explorative Data Analysis**: Identify relation between features
* **Feature Engineering**: Normalize/Encode features
* **ML Task**: Regression
* **Model Evaluations**: Use defined KPIs to evaluate the model
* **Explainability** Analyse the feature Importance after prediction

## KPIs
* **Mean Absolute Error (MAE)**: Considers all absolute errors equally, help us to find the average deviation from actual rental prices.
* **Mean Absolute Percentage Error** (MAPE): Measures prediction errors relative to actual rental prices in percentage terms, allowing us to evaluate and compare prediction performance across different rental price ranges.
* **Root Mean Squared Error (RMSE)**: Penalizes larger errors more heavily, help us to minimize the risk of large inaccurate rental price predictions.
* **Prediction Latency**: Measures the time required to generate the prediction output.

## Data requirements

- **DR1** Store the data remotely in a cloud storage and versioned for tracebility.
- **DR2** Features such as `price`, `sqfeet`, `beds`, `baths`, `type`, `state`, the location fields shall be present and valid for a row to be used in training.
- **DR3** The data shall be cleaned and preprocessed for training: duplicates, missing values, invalid or extreme values and categorical encoding.
- **DR4** Processed data shall be stored in a documented, tabular format with a defined schema.
- **DR5** Split the data into train, validation and test using a random seed so results can be reproduced.
- **DR6** All the features that identify people or carry descriptions, not relevant for the model shall not be used as model input.

## Operations requirements

* **OR1** The system runs in Docker.
- **OR2** Tests and builds run automatically on every push (CI/CD with GitHub Actions).
- **OR3** Experimental work (notebooks) and production code (`src/`) are kept separate.
- **OR4** A health-check endpoint shows whether the service is up and which model version it runs.
- **OR5** Data preparation and model training run as repeatable pipelines.
- **OR6** Every training run logs its parameters, metrics, dataset version and code version.
- **OR7** The service loads its model from a model registry.
- **OR8** Each prediction is logged with its input, output and model version.
- **OR9** The system raises an alert when the input data or the model quality changes beyond a defined threshold.
