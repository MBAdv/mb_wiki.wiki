# Overview
Multibeam assessment tools developed by the MAC include:

1. Swath coverage plotter
1. Swath accuracy plotter
1. [BIST Plotter](#bist-plotter)
1. File trimmer

~~[BIST Plotter](https://github.com/MBAdv/mb_wiki/wiki/BIST-Plotter)~~



These tools are intended to give users the same plotting and reporting tools used by the MAC for routine performance testing (e.g., sea acceptance trials and quality assurance testing).

The tools are available as standalone Python apps on the [multibeam_tools_distribution](https://github.com/MBAdv/multibeam_tools_distribution) repository. 

Currently, only Kongsberg data formats are supported.




# BIST Plotter
## TX and RX Channels
SIS 4 and 5 provide Built-In Self-Test (BIST) options for TX Channels and RX Channels data that can be used as a proxy for hardware health, such as identifying and tracking channels with high impedance (open circuit) or low impedance (short circuit).

These tests can be particularly helpful in troubleshooting the source of impedance anomalies (e.g., high or low values moving with a card that is relocated in the TRU or remaining associated with a particular module / cable).

### Collecting TX and RX Channels BISTs
These tests can be run individually or with the **Run All BISTs** option.
When collecting files intended for the BIST Plotter, make sure to **Clear** any previous BISTs prior to running the tests and then **Save** the results to text files with a logical naming scheme, such as _YYYYMMDD_BIST_Vessel_EM999_TestType.txt_.

SIS 5 uses a default naming scheme that may be sufficient.

#### SIS 5
The BIST menu is accessed through the Installation Parameters (wrench icon).

![SIS 5 BIST menu under Installation Parameters](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20menu%20SIS%205%20small.png)

SIS 5 also provides a Continuous Logging option that is generally not necessary for TX and RX Channels, except in severe troubleshooting.

#### SIS 4
The BIST menu is accessed through the Installation Parameters window.

![SIS 4 BIST menu under Installation Parameters](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20menu%20SIS%204%20small.png)

### SIS 4: TX Channels
When running BISTs from the menu in SIS 4, the RX Channels test logs individual channel data to the output file; however, the TX Channels information is not logged.

This procedure (**page to be created from MAC Google Doc**) describes how to log TX Channel data to a text file in SIS 4.

### Plotting TX and RX Channels BISTs

The [BIST Plotter](https://github.com/MBAdv/multibeam_tools_distribution) can be used to evaluate the TX and RX Channels data as well as a history of these files collected previously for a given system.

Hint: Most features in the MAC Assessment Tools include tooltips; just hover over a button, list, or checkbox to get more information!

1. Select Files
Under the Files tab, use the Add Files or Add Directory buttons to load BIST text files.  (The Add Directory option will include subdirectories if this option is checked.)

2. Select Test Type
    1. Under the Plot tab, select the test type:
        1. TX Channels
        1. RX Channels
        1. RX Noise

    2. Click Select BISTs to automatically review the test types available in all files and highlight those including the desired test type
        1. If no files include the selected test type, then no files will be highlighted and the Activity Log will note that no files are available for this selection

3. Update Parameters
Check the EM model and serial number; at present, the vessel and cruise ID are not used for TX and RX Channels plotting.

4. Plot and Save
    1. Choose the output saving location with Select Output Dir., if desired
    1. Plot Selected

### Examples
Example plots for a single test and history of tests (2014-19) for one system are shown below. These plots illustrate increasing numbers of element failures over time, despite consistent average impedance trends for the ‘good’ elements. (This TX array was replaced after 11 years in service.)

![TX Channels BIST plot with numerous failed elements](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20TX%20Channels%20example%20small.png)

![TX Channels BIST history plot (2014-19)](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20TX%20Channels%20history%20example%20small.png)

### SIS 4 TX Channels
