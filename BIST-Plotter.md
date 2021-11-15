# TX and RX Channels
## Purpose
SIS 4 and 5 provide BIST options for TX Channels and RX Channels tests that can be used as a proxy for hardware health, such as identifying and tracking channels with high impedance (open circuit) or low impedance (short circuit).
These tests can be particularly helpful in troubleshooting the source of impedance anomalies (e.g., high or low values moving with a card that is relocated in the TRU or remaining associated with a particular module / cable).

## Collecting TX and RX Channels BISTs
These tests can be run individually or with the 'Run All BISTs' option.
When collecting files intended for the BIST Plotter, make sure to Clear any previous BISTs prior to running the tests and then Save the results to text files with a logical naming scheme, such as YYYYMMDD_BIST_Vessel_EM999_TestType.txt.
SIS 5 uses a default naming scheme that may be sufficient.

## SIS 5
The BIST menu is accessed through the Installation Parameters (wrench icon).

![Kongsberg SIS 5 BIST menu with wrench icon](https://drive.google.com/file/d/1qcytwOrXzRhHUBOjap_fkbCYI0loTDWt/view?usp=sharing)