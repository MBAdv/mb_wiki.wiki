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
The Built-In Self-Test (BIST) plotter currently supports three types of testing:
1. [TX Channels](#tx-and-rx-channels)
1. [RX Channels](#tx-and-rx-channels)
1. [RX Noise Level](#rx-noise-level)

## Collecting BISTs
The BIST menu is accessed through the Installation Parameters.

SIS 4 | SIS 5
:-------------------------:|:-------------------------:
![](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20menu%20SIS%204%20small.png) | ![](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20menu%20SIS%205%20small.png)

Be aware of certain features / limitations for [SIS 4](#sis-4) and [SIS 5](#sis-5) and consult each test section for recommendations on acquisition.

1. BISTs can be run individually or with the **Run All BISTs** option.
    1. **Run All BISTs** after system startup and prior to survey
1. When collecting BISTs for plotting, make sure to **Clear** any previous BISTs beforehand.
1. **Save** the results to text files with a logical naming scheme, such as _YYYYMMDD_hhmm_BIST_Vessel_EM999_TestType.txt_.
    1.  Tests are usually saved by default in sisdata\common\bist


### SIS 4
SIS 4 does not support continuous logging; however, multiple BISTs (clicking the test button for each run) may be saved to a single text file.  For collecting repeat series of RX Noise and RX Spectrum BISTs in SIS 4, please contact the MAC for an AutoBIST script. 

SIS 4 does not log TX Channels in the BIST text output. (SIS 4 TX Channels collection)[#sis-4-tx-channels-logging) describes how to log SIS 4 TX Channel data to a text file for plotting.


### SIS 5
SIS 5 provides a Continuous Logging option that is particularly useful for [RX Noise](#rx-noise-level) testing; this option is not typically used for TX or RX Channels.  Note that extended continuous logging will progressively slow down the BIST repetition rate and should be ended before the system freezes. 

SIS 5 logs the last digits of the PU IP address (e.g., '60') as the 'serial number' in the file name.  The plotter will attempt to parse the PU serial number from other fields in the file.  If that fails, the serial number can be manually entered under System Information in the plotter app.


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


## TX and RX Channels
TX Channels and RX Channels data can be used as **proxies** for hardware health, such as identifying and tracking channels with high impedance (open circuit) or low impedance (short circuit).

These tests can be particularly helpful in troubleshooting the source of impedance anomalies (e.g., high or low values moving with a card that is relocated in the TRU or remaining associated with a particular module / cable).

### Collecting TX Channels
Note that TX Channels tests have been observed to fail in 'shallow' water (e.g., in port).  In this case, the test should be repeated in 'deep' water (e.g., >500 m).

Example TX Channels plots for a single test and history of tests (2014-19) for one system are shown below. These plots illustrate increasing numbers of element failures over time, despite consistent average impedance trends for the ‘good’ elements. (This TX array was replaced after 11 years in service.)

TX Channels BIST | TX Channels history
:-------------------------:|:-------------------------:
![](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20TX%20Channels%20example%20small.png) | ![](https://github.com/MBAdv/mb_wiki/blob/main/BIST%20TX%20Channels%20history%20example%20small.png)


## RX Noise Level
RX Noise Level BISTs can be used to track noise trends across a variety of parameters.

Typically, the [speed](#rx-noise-vs-speed) and [azimuth](#rx-noise-vs-azimuth) (relative to prevailing swell) are of primary interest to help mappers select lower-noise survey speeds and directions for a given vessel in a particular sea state.  [Other parameters](#rx-noise-vs-other-parameters) can be used for plotting, such as propeller RPM or pitch to identify cavitation noise perceived by the echosounder.

Routinely monitoring noise trends can help to identify sources, such as high amplitudes correlating with particular machinery or elements.

This is also especially helpful for establishing noise levels **before and after** shipyard periods to:

1. verify no damage to the echosounder
1. detect new sources of interference
1. track the flow-noise impacts of biofouling and hull cleaning

See RX Noise logging instructions for [SIS 4](#sis-4-rx-noise-logging) and [SIS 5](#sis-5-rx-noise-logging).

### RX Noise vs. speed
Plotting RX Noise levels versus speed can provide baseline (drifting, or dead in water) noise levels and the subsequent impacts of machinery and flow noise.

EM122 and EM712 speed-noise data below illustrate different susceptibilities of each system to machinery and flow noise.  In this case, the mapper might choose to cap survey speeds at 10 kt to avoid a 10+ dB increase in noise levels perceived by the EM122.

EM122 RX noise level vs. speed | EM710 RX noise level vs. speed
:-------------------------:|:-------------------------:
![](https://github.com/MBAdv/mb_wiki/blob/main/EM122%20RX%20noise%20vs%20speed%20example%20small.png)  |  ![](https://github.com/MBAdv/mb_wiki/blob/main/EM710%20RX%20noise%20vs%20speed%20example%20small.png)


### RX Noise vs. azimuth
Plotting RX Noise levels versus azimuth (relative to prevailing swell) can illustrate hull-specific trends related to swell impact and bubble sweep along the hull.  In these plots, azimuth is the heading of the ship relative to the prevailing swell; 0 = on the bow, 45 = swell on the port bow, 90 = swell on the port side, etc.).

For example, the EM124 azimuth-noise data below were collected on two different ships; the first shows higher noise levels heading into the swell (azimuths 0 and 315, with swell on the bow and starboard bow) and the second shows higher noise levels with swell on the stern (azimuth 180).

[ADD PLOTS]

### RX Noise vs. other parameters
How to collect and plot RX noise vs. other parameters

## SIS 4 RX Noise Logging
### Manual logging
Any number of BISTs can be run and logged sequentially to a single file.  Make sure to **Clear** all previous BISTs, then run each test and wait for it to complete before starting the next one.  When finished, click **Save** and include the test speed

### AutoBIST
The MAC can provide an ‘autoBIST’ Windows script file (originally created by Ashton Flinders) to run 10-20 RX Noise and 10-20 RX Spectrum tests and log the results to a BIST text file; these results can be reviewed in text form and plotted with the BIST Plotter app.  Please [contact the MAC](mailto:mac-help@unols.org) for these scripts.

There is one .wsf file for RX Noise and one .wsf file for RX Spectrum.  These scripts open a command window, telnet into the TRU, request the appropriate BISTS, and log the results to a text file created in the same folder as the .wsf file.  It is imperative that no other keys or buttons are clicked while the autoBIST Windows script files are running, as any interruption will interfere with the telnet session and make the text file unreadable for plotting by the MAC.  The command window can be closed only after ‘Connection to host is lost’ is displayed.

Before running the autoBIST scripts, first open each .wsf file in a text editor and update/ensure the correct IP address for the Kongsberg TRU in line ~29.  There should be a unique set of autoBIST_RXnoise.wsf and autoBIST_RXspectrum.wsf for each Kongsberg EM system on board; these should be maintained on different machines running SIS to reduce opportunity for confusion between echosounders when logging BIST text files.



After the scripts are updated/confirmed with the TRU IP address(es), follow the steps below for each test:

Secure transmission for all acoustic systems (EM, EK, SBP, ADCP, USBL, DVL, bridge sounder, etc.)

Bring the vessel up to steady-state operation under the conditions of interest for this test (e.g., speed, heading, and machinery lineup); wait for confirmation from the bridge that the vessel is steady

Run the autoBIST_EMXXX_RXnoise.wsf file by double-clicking (just once!)

DO NOT CLICK/PRESS ANY OTHER KEYS OR BUTTONS WHILE AUTOBIST IS RUNNING

The autoBIST script will conduct 10-20 BISTs and log the results to a text file in the same directory

Close the command window only after ‘Connection to host is lost’ is displayed

Repeat steps 3-6 with the autoBIST_EMXXX_RXspectrum.wsf file

Repeat steps 1-7 for next speed, heading, or machinery lineup of interest.


## SIS 5 RX Noise Logging


## SIS 4 TX Channels Logging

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
