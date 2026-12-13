# Data Science Targets

Here we translate the business objectives into concrete ML goals.

## Problem definition

- **Type:** supervised regression
- **Target:** `price` monthly rent 
- **Input features (planned):** `sqfeet`, `beds`, `baths`, `type`, `state`, `region`, `lat`, `long`, `cats_allowed`, `dogs_allowed`, `smoking_allowed`, `wheelchair_access`, `electric_vehicle_charge`, `comes_furnished`, `laundry_options`, `parking_options`
- **Excluded:** `id`, `url`, `region_url`, `image_url`, `description` (identifiers, links or free text; see [03_data_model_regulations.md](03_data_model_regulations.md))

## Metrics

We use more than one metric, because each shows a different side of the error. All the metrics are defined in **KPI** section of [02_requirements.md](02_requirements.md)

## From business objective to DS target

| Business objective | DS target |
|-|-|
|BO1 Accurate estimates | Regression model meeting the metric targets above |
|BO2 Spot mispriced listings | Use the prediction interval to label under-, fair- or over-priced |
| BO3 Explain the estimate | Feature importance|
| BO4 Maintainable system | Reproducible training pipeline, model registry, drift monitoring |

## Candidate techniques

- **Models to compare:** linear regression, random forest, XGBoost/LightGBM 
- **Validation:** fixed train, validation, test split plus cross-validation, with all results logged in MLflow
