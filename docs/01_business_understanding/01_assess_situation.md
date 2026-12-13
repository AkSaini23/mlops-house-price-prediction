# Assess Situation

## 1. Background and Problem

In this project, we want to reduce the manual effort of renters and landlords by selecting the right price for a property. Currently, to find a suitable apartment, renters have to check price listings across multiple resources and compare them. It is also hard for landlords to set a competitive fixed price for their property. This process is slow, and the results depend heavily on who is doing it.

In this project, we will solve this problem by using a data-driven solution to estimate the monthly rent of a property.

## 2. Suitability

**Why does ML fit this problem?**

We already have structured information about properties and their characteristics, such as size, location, and amenities. As we know, ML models are good at learning patterns from data and predicting future outcomes based on the learned information. We assume that rent depends on many interacting factors that simple rules cannot capture. This makes ML-based solutions a good fit for this problem.

- **Problem Type:** Supervised regression problem. We want to predict the monthly rent of a property based on its characteristics.
- **Input:** Property characteristics.
- **Target:** Monthly rent.

## 3. Stakeholders

- **Landlords:** Set competitive rent without losing money.
- **Renters:** Know whether a listing is overpriced or underpriced.

## 4. Resources

- **Data:** [Kaggle USA Housing Listings Dataset](https://www.kaggle.com/datasets/austinreese/usa-housing-listings/data)

|Item|Content |
|-|-|
|Data| Kaggle USA Housing Listings|
|Source code repository |GitHub |
|Data versioning |DVC |
|Experiment tracking / model registry |MLflow |
|Serving | FastAPI (API) + Streamlit|
|Packaging / deployment | Docker|
|CI/CD | GitHub Actions|


## 5. Risks and contingencies


Major Risks that might delay the project are mostly related to data: 
* Data Contains many duplicate/Null values, which makes it difficult to train a model.
* We can't achive our target, if our data is not very informative.
