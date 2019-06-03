# Mivisor: Software for medical microbiology data analytics

## Background

Data analytics in a microbiology laboratory has become essential due to the emergence of antimicrobial drug-resistant bacteria (AMR). Simple data analysis, such as antibiogram (a percentage of organism susceptible to an antimicrobial drug), has been widely used to guide a healthcare team in controlling AMR. However, most laboratories lack strategies, time, and skill to prepare and warehouse data for analytical purposes; therefore, data analytics is usually performed on an ad-hoc basis, which is prone to random error and time-consuming. In addition, it is not practical for microbiologists to regularly monitor and study epidemiological patterns hidden in the data in the laboratory information system because the data might need to be sliced and diced in various ways to uncover the patterns.

## About
Mivisor is a tool that helps microbiologists manage and preprocess data obtained from a microbiology laboratory information system (MLIS). Users can create a data preprocessing pipeline that is used to import new data to the database, which serves as a staging and a backup database. The data accumulated in the database can be selected and exported to generate a data mart suitable for data analytics. The data in the data mart can be analyzed by the built-in tools or spreadsheet software such as Microsoft Excel.