# Prognozowanie cen akcji spółek GPW

Projekt porównuje wybrane metody prognozowania krótkoterminowych cen zamknięcia akcji czterech spółek notowanych na Giełdzie Papierów Wartościowych w Warszawie:

- CD Projekt — `CDR.WA`
- Mabion — `MAB.WA`
- Orange Polska — `OPL.WA`
- PKO Bank Polski — `PKO.WA`

Analiza została przeprowadzona osobno dla każdej spółki w dedykowanym notebooku Jupyter.

## Cel projektu

Celem projektu jest porównanie skuteczności klasycznych modeli szeregów czasowych, modeli uczenia maszynowego oraz sieci neuronowych w prognozowaniu cen akcji.

W każdym notebooku przeprowadzono:

- pobranie danych giełdowych;
- analizę opisową szeregu;
- ocenę stacjonarności;
- podział danych na zbiory treningowy, walidacyjny i testowy;
- estymację oraz strojenie modeli;
- prognozowanie cen;
- porównanie prognoz z wartościami rzeczywistymi;
- ocenę jakości modeli za pomocą miar błędu.

## Struktura repozytorium

```text
.
├── CDPR Modelowanie.ipynb
├── Mabion Modelowanie.ipynb
├── Orange Modelowanie.ipynb
├── PKO Modelowanie.ipynb
└── README.md
```

## Dane

Dane są pobierane bezpośrednio z Yahoo Finance przy użyciu biblioteki `yfinance`.

Zakres danych:

```text
2021-01-01 – 2025-07-30
```

Analizowaną zmienną jest dzienna cena zamknięcia (`Close`).

Dane są dzielone chronologicznie w proporcji:

- 90% — zbiór treningowy;
- 5% — zbiór walidacyjny;
- 5% — zbiór testowy.

Taki podział został zastosowany ze względu na krótkoterminowy charakter prognozowania oraz konieczność zachowania kolejności czasowej obserwacji.

## Zastosowane modele

W projekcie porównano cztery podejścia:

### ARIMA

Klasyczny model szeregów czasowych. Dobór parametrów oparto między innymi na:

- wykresach ACF i PACF;
- testach stacjonarności;
- diagnostyce reszt;
- porównaniu wariantów modelu.

### LSTM

Rekurencyjna sieć neuronowa przeznaczona do modelowania zależności sekwencyjnych. Dane są przekształcane do postaci nadzorowanego problemu uczenia, a parametry modelu są dobierane z wykorzystaniem walidacji.

### XGBoost

Model gradient boosting wykorzystujący cechy opóźnione i statystyki kroczące, między innymi:

- opóźnienia cen;
- średnie kroczące;
- cechy utworzone na podstawie wcześniejszych obserwacji.

### SVR

Model Support Vector Regression. W notebookach testowane są różne ustawienia parametrów, a najlepszy wariant wybierany jest na podstawie wyników walidacyjnych.

## Testy stacjonarności

Przed estymacją modeli ARIMA analizowana jest stacjonarność poziomów cen oraz ich pierwszych różnic.

Wykorzystano:

- Augmented Dickey-Fuller;
- KPSS;
- Phillips-Perron.

## Miary oceny

Modele są oceniane z użyciem następujących miar:

- MAE — Mean Absolute Error;
- MSE — Mean Squared Error;
- RMSE — Root Mean Squared Error;
- MAPE — Mean Absolute Percentage Error;
- AMAPE — skorygowana wersja MAPE.

Wyniki są obliczane osobno dla zbioru walidacyjnego i testowego, zależnie od modelu.

## Wymagania

```text
numpy
pandas
matplotlib
yfinance
statsmodels
arch
scikit-learn
scikeras
tensorflow
xgboost
```
