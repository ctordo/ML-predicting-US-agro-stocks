# Prediciting agro-industry stock prices with ML

This project was conducted as part of our participiation in the EPFL course Machine Learning in Finance (FIN-407). It investigates machine learning tehcniques to build predictions prices for american stocks within the agro-industrial sector. 

The agro-industry being influenced by a wide range of internal and external factors, we focus on three categories of predictive variables:
- **Meteorological data**, which reflect environmental conditions that directly affect agricultural output;
- **Sentiment analysis derived from industry-related news**, capturing the market's perception and expectations;
- **Firm-level characteristics turned into tradable long–short portfolios**, representing cross-sectional financial signals that capture a range of economic themes such as value, momentum, profitability, and investment behavior.

By integrating these three dimensions, we aim to build predictive models that are not only data-rich but also context-aware.

Our analysis and results are gathered in the report (`report.pdf`).

### Disclaimer
Only partial data of our work has been uploaded in this repo. Full execution of the code and complete reproduction of our results is not guaranteed yet.

## Project Structure

```
FIN-407-Project/
│
├── FIN-407_Report.pdf
├── BackTesting
│   └── strategies (1).py
├── Model
│   ├── All Features
│   │   ├── Results
│   │   │   ├── predictions.csv
│   │   │   └── training_losses.csv
│   │   └── Weights & Parameters
│   │       ├── best_hyperparameters.json
│   │       ├── training_dataset.pth
│   │       └── weights_model.pth
│   ├── Loss_graphs.py
│   ├── Restricted Features
│   │   ├── Results
│   │   │   ├── predictions.csv
│   │   │   └── training_losses.csv
│   │   └── Weights & Parameters
│   │       ├── best_hyperparameters.json
│   │       ├── training_dataset.pth
│   │       └── weights_model.pth
│   ├── TFT.py
│   ├── create_dataloader.py
│   ├── hyperpar_opt.py
│   ├── main.py
│   └── predict_returns.py
├── README.md
└── data
    ├── Data Files
    │   ├── final_data_non-normalized.csv
    │   ├── final_data_reduced_non-normalized.csv
    │   ├── raw data weather
    │   │   ├── illinois_weather_data.csv
    │   │   ├── indiana_weather_data.csv
    │   │   ├── iowa_weather_data.csv
    │   │   ├── kansas_weather_data.csv
    │   │   ├── minnesota_weather_data.csv
    │   │   ├── nebraska_weather_data.csv
    │   │   └── sodakota_weather_data.csv
    │   ├── risk-free.csv
    │   ├── sentiment_data.csv
    │   └── weather_data_00_24.csv
    ├── Data Processing
    │   ├── JKP_factors.ipynb
    │   ├── News Dataset.ipynb
    │   ├── dailyWorker.py
    │   ├── extract_weather.ipynb
    │   ├── extraction.py
    │   ├── firms_characteristics.ipynb
    │   ├── firms_characteristics_data_download.py
    │   ├── reg_features.ipynb
    │   └── target_returns_and_final_data.ipynb
    └── Sentiment Analysis
        └── Sentiment_analysis.ipynb
```
## Notes

The model was trained twice (once using all available features, and once using only the most important features identified through regression analysis). However, the training code is provided only once, as the only differences between the two runs were the input data file name and the list of time-varying columns.

## Authors

Busson Candice,
Dard Timothé,
de Rocquigny Marine,
Soriano Christopher,
Tordo Cyprien.

EPFL - Machine Learning in Finance, 2025
