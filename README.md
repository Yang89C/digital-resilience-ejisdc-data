# Replication Data for "Bending the Curve: Configurational Pathways to Digital Resilience in 80 Developing Economies"

This repository contains the dataset used in the paper submitted to *The Electronic Journal of Information Systems in Developing Countries* (EJISDC).

## Study Information

- **Paper title**: Bending the Curve: Configurational Pathways to Digital Resilience in 80 Developing Economies
- **Authors**: Jingjing Zhang, Yang Chen
- **Methodology**: Fuzzy-set Qualitative Comparative Analysis (fsQCA) and Necessary Condition Analysis (NCA)
- **Geographic scope**: 80 developing economies
- **Time period**: Cross-sectional data based on the most recently available observations

## Dataset Files

| File | Format | Description |
|------|--------|-------------|
| `Digital_Resilience_fsQCA_Dataset.csv` | CSV | Main analytical dataset with calibration values and outcome condition |
| `Digital_Resilience_fsQCA_Dataset.xlsx` | Excel | Same dataset in Excel format |

## Variables

| Variable | Description | Source |
|----------|-------------|--------|
| `ISO3` | Three-letter country code | World Bank |
| `Country` | Country name | World Bank |
| `Income_Group` | World Bank income group classification | World Bank |
| `Region` | Geographic region | World Bank |
| `GDP_pc_PPP` | GDP per capita, PPP (current international $) | World Bank WDI |
| `GDP_log` | Natural logarithm of GDP per capita PPP | Computed |
| `Population` | Total population | World Bank WDI |
| `NRI_Total` | Network Readiness Index total score | WEF Network Readiness Index |
| `NRI_Predicted` | Predicted NRI score from GDP-NRI OLS regression | Computed |
| `NRI_Residual` | Residual from GDP-NRI regression (operationalization of digital resilience) | Computed |
| `DIGI_NRI_Technology` | NRI Technology sub-pillar (digital infrastructure) | WEF NRI |
| `HUMAN_NRI_People` | NRI People sub-pillar (human capital) | WEF NRI |
| `ICT_GOV_NRI_Governance` | NRI Governance sub-pillar (ICT governance) | WEF NRI |
| `INNO_NRI_Impact` | NRI Impact sub-pillar (innovation) | WEF NRI |
| `GOV_WGI_Effectiveness` | Government effectiveness | World Bank WGI |
| `REG_WGI_Regulatory_Quality` | Regulatory quality | World Bank WGI |
| `LAW_WGI_Rule_of_Law` | Rule of law | World Bank WGI |
| `CORR_WGI_Control_Corruption` | Control of corruption | World Bank WGI |
| `NRI_Performance` | Over/Under performance classification based on residual | Computed |

## Data Sources

All data are derived from publicly available sources:

1. **World Bank World Development Indicators (WDI)**
   - URL: https://databank.worldbank.org/source/world-development-indicators
   - Used for: GDP per capita PPP, population, income group, region

2. **World Economic Forum (WEF) Network Readiness Index (NRI)**
   - URL: https://networkreadinessindex.org/
   - Used for: NRI total score and sub-pillars (Technology, People, Governance, Impact)

3. **World Bank Worldwide Governance Indicators (WGI)**
   - URL: https://info.worldbank.org/governance/wgi/
   - Used for: Government effectiveness, regulatory quality, rule of law, control of corruption

## Usage Notes

- The dataset includes only countries classified as developing economies (low income, lower-middle income, and upper-middle income) by the World Bank.
- `NRI_Residual` represents the operationalization of "digital resilience" as the extent to which a country exceeds its GDP-predicted network readiness.
- All variables are at the country level and suitable for cross-national configurational analysis.

## License

The data in this repository are made available under the CC0 1.0 Universal (Public Domain Dedication) license. The original data sources retain their respective terms of use.

## Contact

For questions about the data, please contact the corresponding author:

- Yang Chen
- School of Geography and Tourism, Zhengzhou Normal University
- Email: yang_c@zznu.edu.cn
