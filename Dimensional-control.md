# Overview
Data quality depends directly on correct configuration of linear and angular offsets between mapping sensors, typically determined through a dedicated survey of the vessel and sensors.  At a minimum, this survey includes locations and angles (meeting manufacturer uncertainty requirements) for the TX and RX arrays, motion sensor(s), and GNSS antennas in a uniform reference frame aligned with the vessel.

[Add dimensional control topics]

# Survey report recommendations
A single vessel survey report is commonly referenced for the entire service life of a multibeam mapping system.  Keeping this in mind, the costs of a high-quality survey and clear report are small compared to the costs of acquiring and processing reduced-quality data.

The MAC developed a set of [recommendations for mapping vessel survey reports](https://github.com/MBAdv/mb_wiki/blob/main/MAC%20Survey%20Report%20Recommendations%20v1p0.pdf) based on a wide array of experiences interpreting these documents.  A common trend is that even 'good' survey results (meeting the manufacturer's requirements) are often reported with ambiguous, inconsistent, or incorrect axis and sign conventions.  The mapping system reference frame and sensor reference points are sometimes not clearly identified.

All too often, mapping systems are configured using 'draft' reports lacking photos or diagrams of the measured locations, leading to errors in interpretation that ultimately degrade data quality.  This can be a common issue during sea acceptance trials, as well, when a survey and report are not finalized before the vessel heads out to sea.  Because many multibeam systems apply these offsets in real-time for beamforming and beemsteering, the data quality issues that arise from incorrect configuration of offsets cannot be fully addressed in post-processing.

This guide is intended to help the surveyor ensure that their final report can be easily and correctly interpreted by the vessel operator to reduce windows of opportunity for error in translation, as well as serve as a clear foundation for future vessel surveys in the years ahead.
