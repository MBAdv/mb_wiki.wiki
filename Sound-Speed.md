# Overview
The sound speed environment fundamentally impacts the operation of a multibeam system.

The sound speed environment is always changing, and care must be taken to sufficiently capture this variability.  Swath artifacts can frequently be tracked back (at least in part, and often in whole) to inadequate sound speed information at the transducer, in the water column, or both.

# Transducer
Sound speed at the transducer face directly affects the beamforming and beamsteering capabilities of every multibeam echosounder.

Most, if not all, multibeam echosounders require transducer (or 'surface') sound speed information.  This is typically measured directly (e.g., Reson SVP-70 probe) or calculated from temperature and salinity data (e.g., Seabird SBE45 thermosalinograph).

The sensor can be mounted near the transducer to provide near-real-time sound speed at the face or in a flow-through system with an inlet near the transducer.  The flow-through approach may be necessary in some cases (e.g., icebreakers), at the risks of temperature changes between intake and measurement and the associated time lag, depending on layout of the intake system and speed of flow.  Where possible, direct measurement near the transducer face is preferable to capture transients in the upper surface layers.
 
[Add topics for transducer sound speed]

# Profile
A profile of the sound speed structure between the transducer and the seafloor is required to compensate for refraction effects ("raytracing") and correctly georeference each bottom detection.  It is often assumed that the profile represents a uniform local structure; however, the oceanographic conditions are always changing and it is not uncommon to observe variability across the swath (e.g., ref work by JHC).

Profiles are typically collected with XBTs, CTDs, and UCTDs.

## XBT
[XBT topics]

## CTD
[CTD topics]

## UCTD
[UCTD topics]

# Management
[Sound Speed Manager](https://www.hydroffice.org/soundspeed/) is an open-source package used widely to manage sound speed information during acquisition, processing, and reporting.


