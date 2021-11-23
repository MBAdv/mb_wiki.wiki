
...DRAFT...

Geometric calibration (patch testing) is a process of identifying and correcting residual (small) biases in the swath data.  This is performed only after all known offsets have been confirmed with a full review of system geometry and sensor configurations.

Patch tests typically reveal small (< 1 deg) angular offsets to be applied in the echosounder software.  However, the process may reveal larger issues which must be addressed separately before a meaningful calibration can be completed.  Patch test results larger than 1 degree may indicate the need for a more accurate sensor offset survey.

# Approach
[Add external resources]

There are several approaches for patch testing.  The approach presented here is typically used by the MAC for deepwater systems with large TX and RX arrays.  This implies a few assumptions about the mapping system reference frame and sensor configuration:

1. The mapping system reference frame is aligned with the vessel axes, with a user-selected origin (e.g., granite block)
1. All sensor survey results meet manufacturer specifications for uncertainty
1. All sensor offsets are reported in the mapping system reference frame
1. All sensor offsets are configured in their respective software using a consistent reference frame:
    1. TX and RX array X, Y, Z, roll, pitch, heading
    1. Motion sensor X, Y, Z, roll, pitch, heading
    1. GNSS antenna X, Y, Z
1. Translation of sensor output is acceptable with careful review
    1. For instance, a Seapath Monitoring Point must match the navigation input location expected in SIS
    
Under these assumptions, the patch test results are interpreted as follows:
1. Results represent the residual misalignment between the echosounder arrays and attitude source
1. Results are attributed to the motion sensor (essentially as a 'last resort') because:
    1. TX and RX array installation angle biases cannot be resolved individually from the patch test data
    1. Arrays typically provide a longer survey baseline (and lower uncertainty) than motion sensor housings
1. However, results are applied in the multibeam software rather than the navigation software because:
    1. Results are determined from multibeam data
    1. Results do not apply to other systems
    1. This maintains consistent motion sensor configuration based on the survey report

Note there are cases in which the motion sensor offsets are known more confidently than the array offsets (e.g., retractable keel systems where raising/lowering is not repeatable to <0.01 deg).  In these cases, patch test results might be attributed to array misalignment in the mapping frame, summed with the nominal offset survey results, and applied in the multibeam software.


# Planning
Add topics on pre-patch test review, site selection, and settings.

# Data collection
Acquiring patch test lines

# Processing
Notes on processing in Qimera, SIS, Caris, etc.

# Application
Applying patch test values in SIS

# Documentation
How to document the process and results
