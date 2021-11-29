# Overview
The sound speed environment fundamentally impacts the operation of a multibeam system.  This environment is always changing, and care must be taken to sufficiently capture its variability.   

Data quality depends directly on acquiring and applying correct sound speed information at the transducer (or the 'surface') and in the water column.  There are no replacements for in situ measurements.

# Transducer
Sound speed at the transducer face directly affects the beamforming and beamsteering capabilities of a multibeam echosounder.  Most, if not all, multibeam echosounders require transducer sound speed information to enable transmission or allow acquisition.  **_A fixed value should never be used during normal survey operations._**

This is typically measured directly (e.g., Reson SVP-70 probe) or calculated from temperature and salinity data (e.g., Seabird SBE45 thermosalinograph). 
 The sensor is typically mounted in one of two configurations:

1. near the transducer to provide near-real-time sound speed at the face, or
1. in a flow-through system with an intake near the transducer.

Where possible, in situ measurement near the transducer face is preferable for quickly and accurately capturing transients in the upper surface layers.  The flow-through approach may be necessary in some cases (e.g., icebreakers), at the risks of temperature changes between intake and measurement and the associated time lag, depending on layout of the intake system and speed of flow.

Increasing insulation and reducing residence times can improve the flow-through measurements.  Conversely, mixing in a large-volume sea chest (especially with any outflows nearby) may delay and alter the flow-through measurement to the point that it is no longer applicable for multibeam operations.

In all cases, the intake or sensor must be exposed to the same water flowing over the transducer.  This is generally not a concern with a well-mixed upper layer extending below the hull draft, but becomes important when transmitting and sampling at significantly different depths / hull locations across steep temperature and/or salinity gradients between upper surface layers.

## Tips
Recommend cleaning the probe before deployment--if the probe is not measuring sound velocity accurately, it can have a cascading effect. SIS will reject the probe if the values are out of range (1400-1700m/s). The RESON SVP 70, for example, flatlines at 1350 when the probe is covered in growth! Cleaning is, of course, dependent on logistics and diver availability if the probe is not otherwise accessible. 

[Add additional topics for transducer sound speed]

# Profile
A profile of the sound speed structure between the transducer and the seafloor is required to compensate for refraction effects ("raytracing") and correctly georeference each bottom detection.  It is often assumed that the profile represents a uniform local structure; however, the oceanographic conditions are always changing and it is not uncommon to observe variability across the swath (e.g., ref work by JHC).

Profiles are typically collected with XBTs, CTDs, and UCTDs.

## XBT
[XBT topics]

### Tips
Recommend conducting a simultaneous (or nearly-so!) cast with both XBT and other profiler (e.g. CTD) to compare data--to verify that the data from the XBT matches (gives you confidence) the other, more sophisticated sensor. 

## CTD
[CTD topics]

### Tips
CTDs are typically calibrated once per year. Be sure to keep track of the calibration information! 

## UCTD
[UCTD topics]

### Tips

# Management
[Sound Speed Manager](https://www.hydroffice.org/soundspeed/) is an open-source package used widely to manage sound speed information during acquisition, processing, and reporting. 

## Tips
This is a very useful tool to collate all profiles from all devices used onboard. Some vessels have only one method of profiling, while others may have several (e.g. XBT and CTD). Being able to bring data into one program helps streamlines the process of editing and transmitting casts to the multibeam. This program also enables you to use synthetic profiles when it is not possible to collect your own. 


