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
   Dopo Infosystems Private Limited, Bangalore, India.

3. **Anil Hebri**  
   Senior Developer,  
   Philips, Bangalore, India.

4. **Mohammed Sulaiman I**  
   M.Tech Student, Department of Computer Science and Engineering,  
   B.M.S. College of Engineering, Bengaluru – 560019, Karnataka, India.

5. **Impana R**  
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

The LiBT-Exp dataset was collected through 28 lithium-ion battery discharge experiments conducted between 27 August and 16 October 2026. Three battery cells (BC_01, BC_02 and BC_03) were evaluated under nominal load resistances of 10.1 Ω and 15.6 Ω. Experimental records and associated photographs were organized by experiment identifier to support data provenance and traceability.


### Representative Experimental Dataset (Excel)

A representative experimental data acquisition file is
provided in Excel format to illustrate the structure,
sampling interval, recorded variables, and organization
of the measurements collected during battery discharge.

| Dataset | Description | Format |
|---|---|:---:|
| [Sample Experimental Dataset](Experiment_Data/Exp_1_Excel_DataLog_27_8_2026_10_30am.xlsx) | Representative battery discharge measurements | XLSX |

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

The representative Excel file was provided to facilitate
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
| <img src="Digital_Twin_Exp/DIgital_Twin_Live_Monitoring_Pic_1.jpeg" width="400" alt="Experimental setup"> | <img src="Digital_Twin_Exp/DIgital_Twin_Live_Monitoring_Pic_2.jpeg" width="400" alt="Battery analyzer"> |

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
| EXP_01 | BC_01 | 27-08-2026 | 10:35 AM | <a href="Experiment/EXP_01.jpeg"><img src="Experiment/EXP_01.jpeg" width="220" alt="EXP_01 experimental photograph"></a> |
| EXP_02 | BC_01 | 28-08-2026 | 01:04 PM | <a href="Experiment/EXP_02.jpeg"><img src="Experiment/EXP_02.jpeg" width="220" alt="EXP_02 experimental photograph"></a> |
| EXP_03 | BC_01 | 29-08-2026 | 10:51 AM | <a href="Experiment/EXP_03.jpeg"><img src="Experiment/EXP_03.jpeg" width="220" alt="EXP_03 experimental photograph"></a> |
| EXP_04 | BC_01 | 31-08-2026 | 10:55 AM | <a href="Experiment/EXP_04.jpeg"><img src="Experiment/EXP_04.jpeg" width="220" alt="EXP_04 experimental photograph"></a> |
| EXP_05 | BC_01 | 24-09-2026 | 10:47 AM | <a href="Experiment/EXP_05.jpeg"><img src="Experiment/EXP_05.jpeg" width="220" alt="EXP_05 experimental photograph"></a> |
| EXP_06 | BC_01 | 30-09-2026 | 10:45 AM | <a href="Experiment/EXP_06.jpeg"><img src="Experiment/EXP_06.jpeg" width="220" alt="EXP_06 experimental photograph"></a> |
| EXP_07 | BC_01 | 03-10-2026 | 12:20 PM | <a href="Experiment/EXP_07.jpeg"><img src="Experiment/EXP_07.jpeg" width="220" alt="EXP_07 experimental photograph"></a> |
| EXP_08 | BC_01 | 05-10-2026 | 09:48 AM | <a href="Experiment/EXP_08.jpeg"><img src="Experiment/EXP_08.jpeg" width="220" alt="EXP_08 experimental photograph"></a> |
| EXP_09 | BC_02 | 29-08-2026 | 02:45 PM | <a href="Experiment/EXP_09.jpeg"><img src="Experiment/EXP_09.jpeg" width="220" alt="EXP_09 experimental photograph"></a> |
| EXP_10 | BC_02 | 02-09-2026 | 10:10 AM | <a href="Experiment/EXP_10.jpeg"><img src="Experiment/EXP_10.jpeg" width="220" alt="EXP_10 experimental photograph"></a> |
| EXP_11 | BC_02 | 03-10-2026 | 02:53 PM | <a href="Experiment/EXP_11.jpeg"><img src="Experiment/EXP_11.jpeg" width="220" alt="EXP_11 experimental photograph"></a> |
| EXP_12 | BC_02 | 05-10-2026 | 01:40 PM | <a href="Experiment/EXP_12.jpeg"><img src="Experiment/EXP_12.jpeg" width="220" alt="EXP_12 experimental photograph"></a> |
| EXP_13 | BC_03 | 01-09-2026 | 10:00 AM | <a href="Experiment/EXP_13.jpeg"><img src="Experiment/EXP_13.jpeg" width="220" alt="EXP_13 experimental photograph"></a> |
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

### Representative experimental data acquisition sheets

Individual experimental sheets documented battery specifications, discharge conditions, instrumentation, manual voltage measurements and infrared thermal observations. Representative sheets for the two load conditions are presented below.

| Load resistance | Original measurement records |
|---|---|
| 10.1 Ω | [Complete PDF](MultiMeter_Data_Sheet_Manual/Battery_Discharge_Experiment_10_1_Ohm_Resistance.pdf) |
| 15.6 Ω | [Complete PDF](MultiMeter_Data_Sheet_Manual/Battery_Discharge_Experiment_15_6_Ohm_Resistance.pdf) |

### Data provenance and traceability

The experiment identifiers linked the laboratory records, raw acquisition files, experiment registry and processed dataset. The photographs and manual measurement sheets provided supplementary documentation of the acquisition procedure. The dataset partitions were defined by cell identifier as shown above.

### Repository structure

### Repository structure

```text
README.md

Experiment_Data/
    Battery_Discharge_Experiment_10_1_Ohm_Resistance.pdf
    Battery_Discharge_Experiment_15_6_Ohm_Resistance.pdf
    Exp_1_Excel_DataLog_27_8_2026_10_30am.xlsx

Digital_Twin_Exp/
    DIgital_Twin_Live_Monitoring_Pic_1.jpeg
    DIgital_Twin_Live_Monitoring_Pic_2.jpeg

Experiment/
    EXP_01.jpeg
    ...
    EXP_28.jpeg
```

