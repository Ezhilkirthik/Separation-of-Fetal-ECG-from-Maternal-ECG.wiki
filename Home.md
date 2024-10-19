# Separation of Fetal ECG from Maternal ECG

## Project Overview

**This project focuses on the non-invasive separation of fetal heartbeats from maternal ECG signals using digital signal processing techniques.** Accurate separation of fetal ECG is vital for effective prenatal monitoring, helping to assess fetal health without the need for invasive methods.

### Objectives

- **Develop a reliable method for isolating fetal ECG from mixed maternal ECG data.**
- **Analyze fetal heartbeats for variations in heart rate and rhythm, indicating fetal well-being or distress.**
- **Provide a user-friendly interface for visualizing and interpreting the separated ECG signals.**
- **Generate comprehensive reports detailing the analysis results for healthcare professionals.**

## Key Features

- *Utilizes a non-invasive ECG dataset from PhysioNet, ensuring authenticity and reliability of data.*
- *Employs advanced signal processing techniques, such as wavelet transforms and adaptive filtering, for effective separation.*
- *Includes visualization tools for displaying separated signals and analyzing their characteristics.*
- *Offers comprehensive documentation to help users understand the methods used and how to utilize the code.*
- *Provides automated reporting features to summarize analysis results.*

## Background

Fetal monitoring is crucial in prenatal care, allowing healthcare professionals to assess the health of the fetus. Traditional monitoring methods can be invasive and not suitable for all patients. This project aims to provide a safer, non-invasive alternative using digital signal processing techniques.

### Why Fetal ECG Separation?

- **Safety**: Non-invasive methods reduce risks to both mother and fetus.
- **Real-time monitoring**: Continuous monitoring can lead to better outcomes.
- **Accessibility**: Simplifies the process, making it easier for healthcare providers.

## Installation

To set up this project locally, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/Separation-of-Fetal-ECG-from-Maternal-ECG.git
   ```
  
2. **Navigate to the project directory:**
   ```bash
   cd Separation-of-Fetal-ECG-from-Maternal-ECG
   ```

3. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

**To run the analysis, execute the following command:**
```bash
python main.py
```

### Input Data

- The input should be in the format of a maternal ECG dataset, ideally from PhysioNet. Ensure the data is pre-processed as required. 

### Output

- The program will generate:
  - **Separated fetal ECG signals.**
  - **Visual outputs for analysis**, including:
    - Time-domain plots of maternal and fetal ECG.
    - Frequency-domain analysis to identify signal characteristics.
  - **Comprehensive reports** summarizing the analysis results.

## License

**This project is licensed under the [GNU General Public License v3.0](https://github.com/Ezhilkirthik/Separation-of-Fetal-ECG-from-Maternal-ECG/blob/main/LICENSE.md). Please see the LICENSE file for more information.**

## Acknowledgments

- Thanks to **PhysioNet** for providing the dataset used in this project.

## Future Work

- **Enhancing the algorithms**: Continuous improvement of signal processing techniques to increase accuracy and efficiency.
- **Expanding the dataset**: Utilizing larger and more diverse datasets for better validation of methods.
- **Integration with healthcare systems**: Developing interfaces for seamless integration with existing healthcare monitoring systems.

## Contact

For questions or suggestions, please reach out to:

- **Email**: [ezhilkirthikm@gmail.com]
- **LinkedIn**: [Ezhilkirthik M Profile](https://www.linkedin.com/in/ezhilkirthikm/)

---

For more details and updates, check the **[Wiki](https://github.com/Ezhilkirthik/Separation-of-Fetal-ECG-from-Maternal-ECG/blob/main/README.md)**.
