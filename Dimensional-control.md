# Overview
Data quality depends directly on correct configuration of linear and angular offsets between mapping sensors, typically determined through a dedicated survey of the vessel and sensors.  At a minimum, this survey includes locations and angles (meeting manufacturer uncertainty requirements) for the TX and RX arrays, motion sensor(s), and GNSS antennas in a uniform reference frame aligned with the vessel.

Many multibeam systems apply these offsets in real-time for beamforming and beemsteering; likewise, other calibration (e.g., 'patch test') results depend directly on these numbers.  Consequently, the data quality issues that arise from incorrect configuration of offsets cannot be fully addressed in post-processing.  

[Add dimensional control topics]

# Survey reports
A single vessel survey report is commonly referenced for the entire service life of a multibeam mapping system.  Keeping this in mind, the costs of a high-quality survey and clear report are small compared to the costs of acquiring and processing reduced-quality data.

The MAC developed a set of [recommendations for mapping vessel survey reports](https://github.com/MBAdv/mb_wiki/blob/main/MAC%20Survey%20Report%20Recommendations%20v1p0.pdf) based on a wide array of experiences interpreting these documents.  This guide is intended to help the surveyor ensure that their final report can be easily and correctly interpreted by the vessel operator to reduce windows of opportunity for error in translation, as well as serve as a clear foundation for future vessel surveys in the years ahead.

The recommendations address a few common pitfalls:

1. even 'good' survey results (meeting the manufacturer's requirements) are reported with ambiguous, inconsistent, or incorrect axis and sign conventions;
1. the mapping system reference frame and sensor reference points are not clearly identified;
1. the report lacks photos or diagrams of the measured locations, leading to errors in interpretation; 
1. mapping systems are sometimes configured using 'draft' reports before errors are discovered (e.g., when a final report is not available before sea acceptance trials).

The MAC welcomes other user experiences and recommendations related to mapping system survey reports.

