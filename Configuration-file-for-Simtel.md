Example of a configuration file needed for the production of divergent simulation with Simtel. The option `TELESCOPE == 0` is needed to specify an array pointing. Add then each telescope pointing separately.

```
#ifndef TELESCOPE
# define TELESCOPE 0
#endif

#if TELESCOPE == 0
  TELESCOPE_THETA=20.00
  TELESCOPE_PHI=180.00

echo
echo ************************************************
echo La Palma baseline layout for CTA-ULTRA6 (Prod-3) setup.
echo (With all MSTs assumed to be a MST-NectarCam.)
echo Divergent pointing simulation setup 
echo ************************************************
echo

% Global and default configuration for things missing in telescope-specific config.
# include <CTA-ULTRA6-LST.cfg>

#else

#	if TELESCOPE == 1
#	 include <CTA-ULTRA6-LST.cfg>
         TELESCOPE_THETA=20.12
         TELESCOPE_PHI=179.10

#       elif TELESCOPE == 2
#        include <CTA-ULTRA6-LST.cfg>
         TELESCOPE_THETA=20.29
         TELESCOPE_PHI=178.36

#       elif TELESCOPE == 3
#        include <CTA-ULTRA6-LST.cfg>
         TELESCOPE_THETA=19.86
         TELESCOPE_PHI=180.21

#       elif TELESCOPE == 4
#        include <CTA-ULTRA6-LST.cfg>
         TELESCOPE_THETA=19.50
         TELESCOPE_PHI=181.82

#	elif TELESCOPE == 5
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=21.31
         TELESCOPE_PHI=180.33
 
#	elif TELESCOPE == 6
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=20.95
         TELESCOPE_PHI=182.30
 
#	elif TELESCOPE == 7
#         include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=18.58
         TELESCOPE_PHI=182.54
 
#	elif TELESCOPE == 8
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=16.89
         TELESCOPE_PHI=181.21
 
#	elif TELESCOPE == 9
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=17.48
         TELESCOPE_PHI=178.21
 
#	elif TELESCOPE == 10
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=19.76
         TELESCOPE_PHI=178.10
 
#	elif TELESCOPE == 11
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=21.36
         TELESCOPE_PHI=178.35
 
#	elif TELESCOPE == 12
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=20.02
         TELESCOPE_PHI=184.05
 
#	elif TELESCOPE == 13
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=18.66
         TELESCOPE_PHI=176.24
 
#	elif TELESCOPE == 14
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=21.15
         TELESCOPE_PHI=176.43
 
#	elif TELESCOPE == 15
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=18.89
         TELESCOPE_PHI=180.26
 
#	elif TELESCOPE == 16
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=22.36
         TELESCOPE_PHI=184.15
 
#	elif TELESCOPE == 17
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=22.84
         TELESCOPE_PHI=181.75
 
#	elif TELESCOPE == 18
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=23.19
         TELESCOPE_PHI=179.37
 
#	elif TELESCOPE == 19
#        include <CTA-ULTRA6-MST-NectarCam.cfg>
         TELESCOPE_THETA=16.57
         TELESCOPE_PHI=176.69

#	else

	  echo "Error Invalid telescope number for CTA-ULTRA6 La Palma baseline configuration."

#	endif

#endif

trigger_telescopes = 2 % In contrast to production we apply loose stereo trigger immediately
% To be more strict we need a matching array trigger definition.
```