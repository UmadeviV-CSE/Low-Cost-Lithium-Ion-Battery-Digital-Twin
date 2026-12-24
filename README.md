# Low-Cost-Lithium-Ion-Battery-Digital-Twin

## Low-Cost Lithium-Ion Battery Digital Twin: Experimental Dataset and Test Platform

### LiBT-Exp Dataset

**Low-Cost Lithium-Ion Battery Digital Twin Experimental Dataset**

## Contributors

1. **Umadevi Venkatappa**  
   Professor, Department of Computer Science and Engineering,  
   B.M.S. College of Engineering,  
   Bull Temple Road, Bengaluru – 560019, Karnataka, India.

2. **Sudheer Ramaiah**  
   Technical Consultant,  
   Dopo Infosystems Pvt Ltd., #55, 1st floor, 1st block, 2nd cross, Bhavani Layout,  Banagirinagara, BSK 3rd Stage, Bengaluru - 560085

3. **Anil Hebri**  
   Senior Specialist, QualityAI, H2, Mountain Ash, Manyata Embassy Business Park, Outer Ring Road, Nagavara, Bengaluru, Karnataka 560045

4. **Mohammed Sulaiman I.**  
   M.Tech Student, Department of Computer Science and Engineering,  
   B.M.S. College of Engineering, Bengaluru – 560019, Karnataka, India.

5. **Impana R.**  
   M.Tech Student, Department of Computer Science and Engineering,  
   B.M.S. College of Engineering, Bengaluru – 560019, Karnataka, India.

---

## Dataset Information

- **Dataset Name:** LiBT-Exp
- **Domain:** Lithium-Ion Battery Digital Twin
- **Focus:** Experimental Dataset and Low-Cost Battery Testing Platform

## Experimental Battery Discharge Data

The following experimental datasets contain battery discharge measurements recorded under two different load resistance conditions using a Battery Analyzer.

| Sl. No. | Load Resistance | Experimental Data | Format |
|:---:|:---:|---|:---:|
| 1 | 10.1 Ω | [Battery Discharge Experiment – 10.1 Ω](Experiment_Data/Battery_Discharge_Experiment_10_1_Ohm_Resistance.pdf) | PDF |
| 2 | 15.6 Ω | [Battery Discharge Experiment – 15.6 Ω](Experiment_Data/Battery_Discharge_Experiment_15_6_Ohm_Resistance.pdf) | PDF |

### Dataset Description

- **10.1 Ω:** Battery discharge measurements under a 10.1-ohm load resistance.
- **15.6 Ω:** Battery discharge measurements under a 15.6-ohm load resistance.

Both experimental records are provided for comparative analysis of battery discharge characteristics under different load conditions.

## Experimental Data Collection and Documentation

The LiBT-Exp dataset was collected through 28 lithium-ion battery discharge experiments conducted between 27 August and 16 October 2026. Three battery cells (BC_01, BC_02 and BC_03) were evaluated under nominal load resistances of 10.1 Ω and 15.6 Ω. Experimental records and associated photographs were organized by experiment ID.


### Representative Experimental Dataset (PDF Preview)

A representative experimental data acquisition file is
provided as a PDF preview to illustrate the structure,
sampling interval, recorded variables, and organization
of the measurements collected during battery discharge.

| Dataset | Description | Format |
|---|---|:---:|
| [Sample Experimental Dataset](Experiment_Data/Exp_1_Excel_DataLog_27_8_2026_10_30am.pdf) | Representative battery discharge measurements | PDF |

The experimental dataset included the following measurement
categories:

| Measurement Category | Recorded Parameters | Unit |
|---|---|---|
| Temporal | Sample number, elapsed time | s, min |
| ADC measurements | Calibrated ADC voltage | mV, V |
| Electrical voltage | Battery voltage, load voltage, bus voltage | V |
| Electrical current | INA219 current, calculated current | A |
| Electrical power | INA219 power, calculated power | W |
| Shunt measurement | Shunt voltage | mV |
| Battery thermal measurements | Battery temperature | °C |
| Environmental measurements | Room temperature, relative humidity | °C, % |
| Manual electrical measurements | Multimeter battery and load voltage | V |
| Infrared thermal measurements | Maximum and average battery and load resistor surface temperatures | °C |

The continuously acquired measurements were recorded at
15-s intervals, whereas manual multimeter and infrared
thermal measurements were acquired intermittently.

The representative file was provided to facilitate
inspection of the experimental data structure and the
subsequent preprocessing, feature engineering, electrical
and thermal characterization, and predictive modelling
procedures.

This file represented an individual discharge experiment
rather than the complete LiBT-Exp dataset of 28 experiments.

### Experimental test platform

The physical test platform was used to record electrical and thermal measurements during discharge under two nominal resistive loads. Representative photographs of the setup, Digital Twin Live Monitoring live monitoring measurements are provided below.

| Experimental setup | Digital Twin Live Monitoring |
|---|---|
| <img src="Digital_Twin_Exp/Experimental_setup.png" width="400" alt="Experimental setup"> | <img src="Digital_Twin_Exp/DIgital_Twin_Live_Monitoring.jpeg" width="400" alt="Battery analyzer"> |

### Dataset overview

| Parameter | Description |
|---|---|
| Battery cells | 3 |
| Discharge experiments | 28 |
| Load resistances | 10.1 Ω and 15.6 Ω |
| Sampling interval | 15 s |
| Recorded observations | 15,185 |
| Variables and metadata columns | 28 |
| Collection period | 27 August–16 October 2026 |

### Cell-wise dataset partition

| Cell ID | Partition | 10.1 Ω | 15.6 Ω | Total experiments | Samples |
|---|---|---:|---:|---:|---:|
| BC_01 | Training | 8 | 8 | 16 | 8,460 |
| BC_02 | Validation | 4 | 4 | 8 | 4,445 |
| BC_03 | Testing | 2 | 2 | 4 | 2,280 |
| **Total** | | **14** | **14** | **28** | **15,185** |

The paper identifiers BC_01, BC_02 and BC_03 correspond to Battery_1, Battery_2 and Battery_3, respectively, in the original dataset metadata.

### Experiment-wise photographic evidence

The dates and times below were transcribed from the laboratory logbook. Image previews are reserved for the corresponding experiment photographs and will render after the files are uploaded.

#### 10.1 Ω load resistance

| Experiment ID | Cell ID | Date (DD-MM-YYYY) | Recorded time | Geotagged photograph |
|---|---|---|---|---|
| EXP_1 | BC_01 | 27-08-2026 | 10:35 AM | <a href="Experiment/EXP_1.jpeg"><img src="Experiment/EXP_1.jpeg" width="220" alt="EXP_1 experimental photograph"></a> |
| EXP_2 | BC_01 | 28-08-2026 | 01:04 PM | <a href="Experiment/EXP_2.jpeg"><img src="Experiment/EXP_2.jpeg" width="220" alt="EXP_2 experimental photograph"></a> |
| EXP_3 | BC_01 | 29-08-2026 | 10:51 AM | <a href="Experiment/EXP_3.jpeg"><img src="Experiment/EXP_3.jpeg" width="220" alt="EXP_3 experimental photograph"></a> |
| EXP_4 | BC_01 | 31-08-2026 | 10:55 AM | <a href="Experiment/EXP_4.jpeg"><img src="Experiment/EXP_4.jpeg" width="220" alt="EXP_4 experimental photograph"></a> |
| EXP_5 | BC_01 | 24-09-2026 | 10:47 AM | <a href="Experiment/EXP_5.jpeg"><img src="Experiment/EXP_5.jpeg" width="220" alt="EXP_5 experimental photograph"></a> |
| EXP_6 | BC_01 | 30-09-2026 | 10:45 AM | <a href="Experiment/EXP_6.jpeg"><img src="Experiment/EXP_6.jpeg" width="220" alt="EXP_6 experimental photograph"></a> |
| EXP_7 | BC_01 | 03-10-2026 | 12:20 PM | <a href="Experiment/EXP_7.jpeg"><img src="Experiment/EXP_7.jpeg" width="220" alt="EXP_7 experimental photograph"></a> |
| EXP_8 | BC_01 | 05-10-2026 | 09:48 AM | <a href="Experiment/EXP_8.jpeg"><img src="Experiment/EXP_8.jpeg" width="220" alt="EXP_8 experimental photograph"></a> |
| EXP_9 | BC_02 | 29-08-2026 | 02:45 PM | <a href="Experiment/EXP_9.jpeg"><img src="Experiment/EXP_9.jpeg" width="220" alt="EXP_9 experimental photograph"></a> |
| EXP_10 | BC_02 | 02-09-2026 | 10:10 AM | <a href="Experiment/EXP_10.jpeg"><img src="Experiment/EXP_10.jpeg" width="220" alt="EXP_10 experimental photograph"></a> |
| EXP_11 | BC_02 | 03-10-2026 | 02:53 PM | <a href="Experiment/EXP_11.jpeg"><img src="Experiment/EXP_11.jpeg" width="220" alt="EXP_11 experimental photograph"></a> |
| EXP_12 | BC_02 | 05-10-2026 | 01:40 PM | --- |
| EXP_13 | BC_03 | 01-09-2026 | 10:00 AM | --- |
| EXP_14 | BC_03 | 01-10-2026 | 01:20 PM | <a href="Experiment/EXP_14.jpeg"><img src="Experiment/EXP_14.jpeg" width="220" alt="EXP_14 experimental photograph"></a> |

#### 15.6 Ω load resistance

| Experiment ID | Cell ID | Date (DD-MM-YYYY) | Recorded time | Geotagged photograph |
|---|---|---|---|---|
| EXP_15 | BC_01 | 06-10-2026 | 10:00 AM | <a href="Experiment/EXP_15.jpeg"><img src="Experiment/EXP_15.jpeg" width="220" alt="EXP_15 experimental photograph"></a> |
| EXP_16 | BC_01 | 07-10-2026 | 09:52 AM | <a href="Experiment/EXP_16.jpeg"><img src="Experiment/EXP_16.jpeg" width="220" alt="EXP_16 experimental photograph"></a> |
| EXP_17 | BC_01 | 09-10-2026 | 12:55 PM | <a href="Experiment/EXP_17.jpeg"><img src="Experiment/EXP_17.jpeg" width="220" alt="EXP_17 experimental photograph"></a> |
| EXP_18 | BC_01 | 12-10-2026 | 10:10 AM | <a href="Experiment/EXP_18.jpeg"><img src="Experiment/EXP_18.jpeg" width="220" alt="EXP_18 experimental photograph"></a> |
| EXP_19 | BC_01 | 13-10-2026 | 01:50 PM | <a href="Experiment/EXP_19.jpeg"><img src="Experiment/EXP_19.jpeg" width="220" alt="EXP_19 experimental photograph"></a> |
| EXP_20 | BC_01 | 14-10-2026 | 09:15 AM | <a href="Experiment/EXP_20.jpeg"><img src="Experiment/EXP_20.jpeg" width="220" alt="EXP_20 experimental photograph"></a> |
| EXP_21 | BC_01 | 15-10-2026 | 12:33 PM | <a href="Experiment/EXP_21.jpeg"><img src="Experiment/EXP_21.jpeg" width="220" alt="EXP_21 experimental photograph"></a> |
| EXP_22 | BC_01 | 16-10-2026 | 09:53 AM | <a href="Experiment/EXP_22.jpeg"><img src="Experiment/EXP_22.jpeg" width="220" alt="EXP_22 experimental photograph"></a> |
| EXP_23 | BC_02 | 07-10-2026 | 02:35 PM | <a href="Experiment/EXP_23.jpeg"><img src="Experiment/EXP_23.jpeg" width="220" alt="EXP_23 experimental photograph"></a> |
| EXP_24 | BC_02 | 08-10-2026 | 09:56 AM | <a href="Experiment/EXP_24.jpeg"><img src="Experiment/EXP_24.jpeg" width="220" alt="EXP_24 experimental photograph"></a> |
| EXP_25 | BC_02 | 12-10-2026 | 01:25 PM | <a href="Experiment/EXP_25.jpeg"><img src="Experiment/EXP_25.jpeg" width="220" alt="EXP_25 experimental photograph"></a> |
| EXP_26 | BC_02 | 13-10-2026 | 10:35 AM | <a href="Experiment/EXP_26.jpeg"><img src="Experiment/EXP_26.jpeg" width="220" alt="EXP_26 experimental photograph"></a> |
| EXP_27 | BC_03 | 08-10-2026 | 01:20 PM | <a href="Experiment/EXP_27.jpeg"><img src="Experiment/EXP_27.jpeg" width="220" alt="EXP_27 experimental photograph"></a> |
| EXP_28 | BC_03 | 09-10-2026 | 09:45 AM | <a href="Experiment/EXP_28.jpeg"><img src="Experiment/EXP_28.jpeg" width="220" alt="EXP_28 experimental photograph"></a> |

## Live Digital Twin Monitoring and Experimental Validation

A separate live ESP32 acquisition session was recorded on 5 December 2026 using cell BC_03 under a 15.6 Ω load. The dashboard displays physical battery measurements alongside virtual battery forecasts for voltage and temperature. Random Forest (RF), deep learning (DL), and persistence forecasts are compared against measurements at their respective target times. Pending forecasts are not treated as validated predictions. The virtual battery display represents forecasts, not state of charge (SoC).

| Parameter | Recorded configuration |
|---|---|
| Acquisition mode | LIVE_ESP32 |
| Battery cell | BC_03 |
| Load resistance | 15.6 Ω |
| Nominal sampling interval | 15 s |
| Recorded telemetry samples | 398 |
| Last recorded elapsed time | 5,955 s |
| Forecast horizons | 15, 30, 60, 75 and 150 s |

This session is documented separately from the original 28-experiment LiBT-Exp dataset and its 15,185 observations.

### Live dashboard screenshots

#### Initial monitoring (sample 26)

Physical measurements and RF/DL forecasts at 375 s.

[![Initial monitoring (sample 26)](Digital_Twin_Exp/Live_Validation/early_dashboard.png)](Digital_Twin_Exp/Live_Validation/early_dashboard.png)

#### Early forecasting view

Measured trajectories and 60-s target forecasts, including pending markers.

[![Early forecasting view](Digital_Twin_Exp/Live_Validation/early_forecasts_60s.png)](Digital_Twin_Exp/Live_Validation/early_forecasts_60s.png)

#### Early validation summary

Intermediate matched and pending forecast counts and evaluation metrics.

[![Early validation summary](Digital_Twin_Exp/Live_Validation/early_validation_metrics.png)](Digital_Twin_Exp/Live_Validation/early_validation_metrics.png)

#### Later monitoring (sample 274)

Physical and virtual battery readings at 4,095 s.

[![Later monitoring (sample 274)](Digital_Twin_Exp/Live_Validation/later_dashboard.png)](Digital_Twin_Exp/Live_Validation/later_dashboard.png)

#### Later forecasting view

Measured trajectories and 15-s target forecasts.

[![Later forecasting view](Digital_Twin_Exp/Live_Validation/later_forecasts_15s.png)](Digital_Twin_Exp/Live_Validation/later_forecasts_15s.png)

#### Voltage residual analysis

Horizon-matched absolute voltage errors by model family.

[![Voltage residual analysis](Digital_Twin_Exp/Live_Validation/voltage_residuals.png)](Digital_Twin_Exp/Live_Validation/voltage_residuals.png)

#### Later validation summary

Intermediate validation metrics; the original screenshot is dimmed.

[![Later validation summary](Digital_Twin_Exp/Live_Validation/later_validation_metrics.png)](Digital_Twin_Exp/Live_Validation/later_validation_metrics.png)

### Live experimental workbook

[Download the live validation workbook (XLSX)](Digital_Twin_Exp/Live_Validation/LiBT_BC_03_15.6Ohm_2026-12-05_14-14-35.xlsx)

| Worksheet | Contents |
|---|---|
| Experiment_Metadata | Session configuration and timestamps |
| Data_Log | Recorded electrical, thermal and environmental measurements |
| ML_Predictions | Machine learning forecasts and model metadata |
| DL_Predictions | Deep learning forecasts and artifact metadata |
| Persistence_Baseline | Persistence forecasts |
| Actual_vs_Predicted | Target-time matching, validation status and residuals |
| Evaluation_Metrics | Recorded aggregate evaluation metrics |
| Synchronization_Log | Sample acceptance, eligibility and timing jitter |
| Data_Quality | Placeholder worksheet in this export |
| Raw_Telemetry | Raw recorded telemetry |

### Recorded aggregate evaluation metrics

The following values are transcribed from the workbook's `Evaluation_Metrics` worksheet. They are aggregate export values, not individual-horizon results.

| Family | Target | MAE | RMSE | R² | N |
|---|---|---:|---:|---:|---:|
| ML | Voltage (V) | 0.0083 | 0.0111 | 0.9642 | 1913 |
| DL | Voltage (V) | 0.0342 | 0.0403 | 0.4580 | 1903 |
| Persistence | Voltage (V) | 0.0045 | 0.0075 | 0.9843 | 1963 |
| ML | Temperature (°C) | 0.0400 | 0.0480 | 0.9484 | 1913 |
| DL | Temperature (°C) | 0.0827 | 0.0938 | 0.8043 | 1903 |
| Persistence | Temperature (°C) | 0.0194 | 0.0352 | 0.9720 | 1963 |

Persistence has the lowest reported aggregate MAE and RMSE for both targets. Matched counts differ between families; a strict comparative assessment requires identical target observations and horizon-specific evaluation. The screenshots show intermediate session states and should not be interpreted as final workbook metrics.

## Repository structure

```text
README.md

Experiment_Data/
    Battery_Discharge_Experiment_10_1_Ohm_Resistance.pdf
    Battery_Discharge_Experiment_15_6_Ohm_Resistance.pdf
    Exp_1_Excel_DataLog_27_8_2026_10_30am.pdf

Digital_Twin_Exp/
    Experimental_setup.png
    DIgital_Twin_Live_Monitoring_.jpeg
    Live_Validation/
        early_dashboard.png
        early_forecasts_60s.png
        early_validation_metrics.png
        later_dashboard.png
        later_forecasts_15s.png
        voltage_residuals.png
        later_validation_metrics.png
        LiBT_BC_03_15.6Ohm_2026-12-05_14-14-35.xlsx

Experiment/
    EXP_1.jpeg
    ...
    EXP_28.jpeg
```

