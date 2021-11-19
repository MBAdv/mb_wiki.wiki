# Overview
Multibeam assessment tools developed by the MAC include:

1. Swath Coverage Plotter
1. Swath Accuracy Plotter
1. [BIST Plotter](#bist-plotter)
1. [File Trimmer](#file-trimmer)

These tools are intended to give users the same plotting and reporting tools used by the MAC for routine performance testing (e.g., sea acceptance trials and quality assurance testing).

The tools are available as standalone Python apps on the [multibeam_tools_distribution](https://github.com/MBAdv/multibeam_tools_distribution) repository. 

**Hint: Most features in the MAC Assessment Tools include tooltips; just hover over a button, list, or checkbox to get more information!**

Currently, only Kongsberg data formats are supported.


# BIST Plotter
The BIST plotter currently supports three types of testing:
1. [TX Channels](#tx-and-rx-channels)
1. [RX Channels](#tx-and-rx-channels)
1. [RX Noise Level](#rx-noise-level)

## TX and RX Channels
SIS 4 and 5 provide Built-In Self-Test (BIST) options for TX Channels and RX Channels data that can be used as a proxy for hardware health, such as identifying and tracking channels with high impedance (open circuit) or low impedance (short circuit).

These tests can be particularly helpful in troubleshooting the source of impedance anomalies (e.g., high or low values moving with a card that is relocated in the TRU or remaining associated with a particular module / cable).


### Collecting TX and RX Channels BISTs
The BIST menu is accessed through the Installation Parameters.

1. BISTs can be run individually or with the **Run All BISTs** option.
1. When collecting BISTs for plotting, make sure to **Clear** any previous BISTs beforehand.
1. **Save** the results to text files with a logical naming scheme, such as _YYYYMMDD_hhmm_BIST_Vessel_EM999_TestType.txt_.


#### SIS 5
SIS 5 also provides a Continuous Logging option that is generally not necessary for TX and RX Channels, except in severe troubleshooting.  (This option is particularly useful for [RX Noise](#rx-noise-level) logging.)

![SIS 5 BIST menu under Installation Parameters](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20menu%20SIS%205%20small.png)


#### SIS 4
Note that SIS 4 does not log TX Channels in the BIST text output.  (SIS 4 TX Channels collection)[#sis-4-tx-channels-logging) describes how to log SIS 4 TX Channel data to a text file for plotting.

![SIS 4 BIST menu under Installation Parameters](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20menu%20SIS%204%20small.png)


## Plotting BISTs

The [BIST Plotter](https://github.com/MBAdv/multibeam_tools_distribution) is used to plot individual TX and RX Channels BISTs as well as histories (e.g., from batches of BISTs stored in sisdata\common\bist or similar).

Hint: Most features in the MAC Assessment Tools include tooltips; just hover over a button, list, or checkbox to get more information!

1. Select Files
    1. Under the Files tab, use the **Add Files** or **Add Directory** buttons to load BIST text files
    1. The **Add Directory** option will include subdirectories if this option is checked
    1. The Activity Log will show which BIST types are detected in each file
    1. Non-BIST text files (e.g., PU Parameters) will be ignored

1. Select **Test Type**
    1. Under the **Plot** tab, select the test type:
        1. TX Channels
        1. RX Channels
        1. RX Noise Level
            1. See [RX Noise test parameters](#rx-noise-level) for plotting against speed, azimuth, or user-defined parameters

    1. Click **Select BISTs** to automatically review the test types available in all files and highlight those including the desired test type
        1. The Activity Log will 
        1. If none of the loaded files include the selected test type, then no files will be highlighted and the Activity Log will note that no files are available for this BIST type
        1. Test files can be manually selected or de-selected as needed

1. Update Parameters
    1. Check the EM model and serial number under **System Information** and update as needed
    1. Some BIST formats may not include this information, and will need to be manually entered
    1. Vessel name and cruise are not logged in BISTs and are not used for BIST plotting

1. Plot and Save
    1. Choose the output directory with **Select Output Dir.**, if desired
    1. Click **Plot Selected**

1. Please [contact us](mailto:mac-help@unols.org) with BISTs that do not parse or plot correctly

## RX Noise Level
RX Noise Level BISTs can be used to track noise trends across a variety of parameters.

Typically, the [speed](#rx-noise-vs-speed) and [azimuth](#rx-noise-vs-azimuth) (relative to prevailing swell) are of primary interest to help mappers select lower-noise survey speeds and directions for a given vessel in a particular sea state.  [Other parameters](#rx-noise-vs-other-parameters) can be used for plotting, such as propeller RPM or pitch to identify cavitation noise perceived by the echosounder.

Routinely monitoring noise trends can help to identify sources, such as high amplitudes correlating with particular machinery or elements.

This is also especially helpful for establishing noise levels **before and after** shipyard periods to:

1. verify no damage to the echosounder
1. detect new sources of interference
1. track the flow-noise impacts of biofouling and hull cleaning

### RX Noise vs. speed
How to collect and plot RX noise vs. speed data

### RX Noise vs. azimuth
How to collect and plot RX noise vs. azimuth data

### RX Noise vs. other parameters
How to collect and plot RX noise vs. other parameters


### Examples
#### TX and RX Channels
Example plots for a single test and history of tests (2014-19) for one system are shown below. These plots illustrate increasing numbers of element failures over time, despite consistent average impedance trends for the ‘good’ elements. (This TX array was replaced after 11 years in service.)

![TX Channels BIST plot with numerous failed elements](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20TX%20Channels%20example%20small.png)

![TX Channels BIST history plot (2014-19)](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20TX%20Channels%20history%20example%20small.png)


#### RX Noise
RX Noise Level examples

### SIS 4 TX Channels Logging

**_WARNING: This procedure involves a telnet session into the TRU and, given the potential consequences in that environment, should be performed only by experienced operators of Kongsberg systems.  The procedure below includes exporting the PU Parameters file ahead of the telnet session for restoration if necessary._**

The routine suite of BISTs run at the start of every survey (‘Run All BISTs’) includes the TX Channels test but does not record the results in the output file.  The steps outlined below will run the TX Channels test and record the results to a text file which can be examined with the [BIST Plotter](#bist-plotter) app.

High impedance or low voltage is an indicator of element failure, some of which may be due to manufacturing defects and some of which may result from cycling of the elements through normal use.

1. Ensure TRU is ON
1. Open SIS, scan for echosounders, and load the appropriate echosounder
1. Ensure pinging is stopped
1. Export PU Parameters file
    1. File 🡪 Export PU Parameters 🡪 Save to ...\sisdata\common\pu_param
    1. Use a consistent file naming strategy including the date or cruise name
1. Open the command prompt
    1. Start 🡪 type ‘cmd’ and hit ENTER 
1. Type ‘telnet –f TX_channels_BIST_[date in YYYYMMDD].txt [TRU IP address]’ and hit ENTER
    1. Typical TRU IP addresses:
        1. EM122 and EM302: 157.237.14.60
        1. EM710: 157.237.2.71
1. Type ‘bist’ and hit ENTER
    1. Note: disregard any interruptions of ‘P40 – update parameter’ and keep typing
    1. Next: keep track of which test has been requested/completed
1. Type ‘30’ (i.e., for TX channels slot 1-5) and hit ENTER
    1. Do not touch any other keys
    1. Wait for the BIST to finish
    1. Continue only after the BIST menu pops up
    1. **Repeat a. through c. during each of the remaining tests**
    1. **The number of TX Channels tests available in the BIST menu will depend on the number of TX modules**
    1. **Ensure that all tests are run in order**
1. Type ‘31’ and hit ENTER (i.e., slot 6-10)
1. Type ‘32’ and hit ENTER (i.e., slot 11-15)
1. Type ‘33’ and hit ENTER (i.e., slot 16-20)
1. Type ‘34’ and hit ENTER (i.e., slot 21-24)
1. If the BIST menu includes additional TX Channels tests (beyond test number ‘34’ or slot 24), then complete those tests in order, as above, before continuing
1. Type ‘-1’ and hit ENTER to quit
1. Close the command prompt or type ‘exit’ and hit ENTER
1. Move the output text file from C: to a suitable BIST directory (e.g., ...\sisdata\common\bist)





# File Trimmer

![MAC File Trimmer example](https://github.com/MBAdv/mb_wiki/blob/main/file_trimmer_example.PNG)

## Purpose
Reducing file sizes and increasing data transfer speeds can be critical for effective remote support and shoreside processing.  The File Trimmer identifies datagram types that are unnecessary for a chosen processing path (limited to Qimera or Caris at present) and writes a new file excluding these datagrams.

Depending on ping rate and datagram types being logged, users operating in deep water (several thousand m) have achieved nearly 90% reductions in file sizes by trimming and zipping files for transfer.

## Warnings
The File Trimmer has several precautions built in to prevent accidentally writing over the original raw data. These include preventing output to the source location and providing warnings when the original file name must be maintained.  *However, there are always ways to overwrite the original raw data.*

**It is ultimately up to the user to select output file naming schemes and locations that protect the original raw data.**

The user must anticipate whether the remote processing project on shore will ultimately reference the raw data after download from the ship in port.  If so, the project's source file names (typically) must match exactly, as only the file location and not the file name can be updated (e.g., 'Find New File Location' in Qimera).  The File Trimmer can preserve the original file names in order to support this approach, with certain other precautions in place, and assuming the user is protecting the raw data.

## .KMALL conversion
The File Trimmer currently supports .all (SIS 4) file format only.

SIS 5 users can convert .kmall files to .all with the conversion app provided by Kongsberg, and then run the converted .all files through the File Trimmer for a significant reduction.

Note that, at present, a processing project developed on shore with converted and trimmed *.all* files **cannot** be re-pointed toward the original *.kmall* files.
