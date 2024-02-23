The Miniball detector angles and segment positions are constrained using the 22Ne(d,n)23Na reaction. Data is usually taken as a calibration before or after a campaign of experiments in which the orientation of the Miniball clusters remains the same. You should download this data and make sure you have a correct energy calibration and mapping of any segment swaps.


## Analysis process

### Sort the data
To sort the 22Ne data so that it can be analysed to determine the angles in the first instance, run the following command:
```
mb_sort -s <settings file> -c <calibration file> -r <reaction file> -i <list of 22Ne on CD2 runs> -anglefit -ebis
```

If you need to update the channel mapping, energy calibration or segment swaps, you should run the command again with the `-e` flag added. This will re-run the event-builder stage and produce a new set of energy spectra.

### Fit the Doppler-shifted peaks for all segments
By adding the `-anglefit` flag in the previous step, `mb_sort` will have automatically tried to fit all of the Doppler-shifted 440 keV peaks coming from the 23Na in each of the segments. The result of these fits is written to a PDF file (peak_fits.pdf) for visual inspection of the quality, and a text file (22Ne_fitted_energies.dat) that can be used to refine the fitting procedure.
It is sensible at this point to make a copy of the text file and edit or remove any data where the fit has failed, after inspection the results in the PDF file. 

![An example of the Doppler-shifted 440 keV peak, fitted by mb_sort](/doc/peak_fit_22Ne.png)

### Improve the angle determination
Now that you have refined your results from the peak fitting, you can re-run the angle determination using the peak energies in the text file. To do this, you can remove the raw data input to `mb_sort` and instead pass the peak energies using the `-angledata` flag, as shown below:
```
mb_sort -s <settings file> -r <reaction file> -anglefit -angledata <22Ne_fitted_energies_refined.dat>
```
One no longer needs to pass the calibration file or the `-ebis` flag, since the raw data is not resorted.

The results of the angle fit will be displayed in a PDF file (position_cal.pdf) for visual inspection. Here you can see a number of representations of the data; primarily, the calculated and experimental energies for all segments where data is provided and the corresponding residuals.

![Comparison between experimental and calculated Doppler-shifted energies for each segment](../blob/bugfixes/doc/angle_fit_energy.png)
![Residuals plot of experimental and calculated Doppler-shifted energies for each segment](../blob/bugfixes/doc/angle_fit_residuals.png)

One can also see representations of the segment positions in the theta-phi plane, as well as the x-y and x-z planes.

![A representation of all segment positions in the theta-phi plane as determined by the fit routine](../blob/bugfixes/doc/angle_fit_positions.png)


## Input file description

### Settings file
The settings file should usually be the same as used for all other data. It should include any mapping of the detectors which is unique to that beam time, and any segment swaps of the Miniball detectors. An example from July 2023 is shown below:

```
#--------------#
# FEBEX things #
#--------------#
NumberOfFebexSfps: 2			# total number of SFPs delivering data
#NumberOfFebexBoards: 16		# maximum number of boards per SFP
#NumberOfFebexChannels: 16		# number of channels per FEBEX board = 16


#-------------------#
# Sync pulsers, etc #
#-------------------#
#NumberOfPulsers: 2
Pulser_0.Sfp: 0
Pulser_0.Board: 12
Pulser_0.Channel: 8
Pulser_1.Sfp: 1
Pulser_1.Board: 9
Pulser_1.Channel: 15

#------------------------#
# ISOLDE Timestamps, etc #
#------------------------#
EBIS.Sfp: 0
EBIS.Board: 12
EBIS.Channel: 0
T1.Sfp: 0
T1.Board: 12
T1.Channel: 2
SC.Sfp: 0
SC.Board: 12
SC.Channel: 6
Rilis.Sfp: 0
Rilis.Board: 12
Rilis.Channel: 4


#---------------#
# Event builder #
#---------------#
#EventWindow: 3e3 # in ns. Default is 3 µs


#-------------------#
# Pile-up Rejection #
#-------------------#
#PileUpRejection: false



#-----------------------#
# Buffer full Rejection #
#-----------------------#
BufferFullRejection: true
BufferPartRejection: true

#-----------------#
# Miniball things #
#-----------------#
#NumberOfMiniballClusters: 8	# we usually have 8 clusters
#NumberOfMiniballCrystals: 3	# triple clusters have 3 crystals
#NumberOfMiniballSegments: 7	# this includes core as segment 0

# Channels that have been swapped due to ordering in capsule 

# Swapping MB10081: C1 <-> C2
Miniball_3_2_1.Channel: 11
Miniball_3_2_2.Channel: 10

# Swapping MB10081: C5 <-> C6
Miniball_3_2_5.Channel: 15
Miniball_3_2_6.Channel: 14

# Swapping MB10083: A2 <-> A3
Miniball_4_0_2.Channel: 3
Miniball_4_0_3.Channel: 2

# Swapping MB10083: A4 <-> A5
Miniball_4_0_4.Channel: 5
Miniball_4_0_5.Channel: 4

# Swapping MB10083: C4 <-> C5
Miniball_4_2_4.Channel: 5
Miniball_4_2_5.Channel: 4

# Swapping MB10084
Miniball_0_0_3.Channel: 6
Miniball_0_0_4.Channel: 5
Miniball_0_0_5.Channel: 3
Miniball_0_0_6.Channel: 4

# Swapping MB10090: permutations on A
Miniball_7_0_1.Channel: 14
Miniball_7_0_2.Channel: 15
Miniball_7_0_3.Channel: 13
Miniball_7_0_4.Channel: 12
Miniball_7_0_5.Channel: 10
Miniball_7_0_6.Channel: 11

# Swapping MB10090: permutations on B
Miniball_7_1_1.Channel: 5
Miniball_7_1_2.Channel: 6
Miniball_7_1_3.Channel: 4
Miniball_7_1_4.Channel: 3
Miniball_7_1_5.Channel: 1
Miniball_7_1_6.Channel: 2

# Swapping MB10090: permutations on C
Miniball_7_2_1.Channel: 14
Miniball_7_2_2.Channel: 15
Miniball_7_2_3.Channel: 13
Miniball_7_2_4.Channel: 12
Miniball_7_2_5.Channel: 10
Miniball_7_2_6.Channel: 11

```



### Reaction file
You should a use a complete reaction file with an initial guess of the Miniball positions, which are read from the frame. These are used as the starting parameters for the fitting. Example below

```
## Reaction definition
BeamA: 22			# mass number
BeamZ: 10			# atomic number
BeamE: 3500.		# the laboratory beam energy in keV per nucleon (note, not the usual MeV/u)
TargetA: 2		#
TargetZ: 1			#
EjectileA: 23		
EjectileZ: 11		
RecoilA: 1
RecoilZ: 0		
EjectileEx: 440.2	# excitation energy in keV after the reaction
RecoilEx: 0.		# excitation energy in keV after the reaction
DopplerMode: 1

# Target thickness and offsets
TargetThickness: 3.2 	# Target thickness in units of mg/cm^2
TargetOffset.X: 0.0	# Beam spot offset with respect to the vertical in mm (positive is up wrt beam direction)
TargetOffset.Y: 0.0	# Beam spot offset with respect to the horizontal in mm (positive is right wrt beam direction)
TargetOffset.Z: 0.0	# Beam spot offset with respect to the lateral in mm (positive is in beam direction) (doesn't affect CD or SPEDE distance)


# Miniball Detector geometry - from Nigel's elog:22478
MiniballCluster_0.R: 104.13
MiniballCluster_0.Theta: 137.20
MiniballCluster_0.Phi: 310.19
MiniballCluster_0.Alpha: 169.84
MiniballCluster_1.R: 104.94
MiniballCluster_1.Theta: 133.76
MiniballCluster_1.Phi: 233.98
MiniballCluster_1.Alpha: 348.65
MiniballCluster_2.R: 100.64
MiniballCluster_2.Theta: 35.73
MiniballCluster_2.Phi: 232.86
MiniballCluster_2.Alpha: 176.98
MiniballCluster_3.R: 102.37
MiniballCluster_3.Theta: 24.44
MiniballCluster_3.Phi: 314.47
MiniballCluster_3.Alpha: 310.64
MiniballCluster_4.R: 115.94
MiniballCluster_4.Theta: 34.22
MiniballCluster_4.Phi: 57.38
MiniballCluster_4.Alpha: 29.15
MiniballCluster_5.R: 118.20
MiniballCluster_5.Theta: 25.27
MiniballCluster_5.Phi: 135.20
MiniballCluster_5.Alpha: 323.47
MiniballCluster_6.R: 121.83
MiniballCluster_6.Theta: 134.13
MiniballCluster_6.Phi: 134.43
MiniballCluster_6.Alpha: 177.27
MiniballCluster_7.R: 118.14
MiniballCluster_7.Theta: 133.36
MiniballCluster_7.Phi: 60.30
MiniballCluster_7.Alpha: 49.24
```


### 22Ne energies file (`-angledata`)

This file contains a list of Doppler-shifted peak energies and errors for each segment, sorted by cluster number (0-7), crystal number (0-2) and segment number (1-6, because 0 is the core and not useful for this analysis). Below is an example result from July 2024, which shows that missing segments are simply not included in the file.

```
0	0	1	423.527	0.129472
0	0	2	424.806	0.118401
0	0	3	421.872	0.131735
0	0	4	420.87	0.138982
0	0	5	423.446	0.142171
0	0	6	421.564	0.133258
0	1	1	433.724	0.0939605
0	1	2	430.911	0.11199
0	1	3	434.775	0.0893559
0	1	4	433.113	0.100896
0	1	5	429.326	0.093186
0	1	6	430.456	0.111483
0	2	1	421.877	0.155981
0	2	2	404.785	0.423392
0	2	3	423.163	0.204345
0	2	4	425.832	0.185745
0	2	6	426.935	0.23472
1	0	1	422.113	0.157387
1	0	2	422.36	0.16077
1	0	3	424.154	0.188682
1	0	4	426.329	0.16062
1	0	5	424.466	0.185058
1	0	6	426.45	0.185104
1	1	1	423.282	0.135641
1	1	2	424.003	0.117442
1	1	3	421.376	0.169025
1	1	4	420.15	0.185962
1	1	6	421.455	0.150827
1	2	1	433.783	0.0793039
1	2	2	430.993	0.0919051
1	2	3	434.49	0.0765118
1	2	4	432.683	0.0902632
1	2	5	428.993	0.0792101
1	2	6	430.024	0.0940883
2	0	1	451.764	0.161756
2	0	2	454.816	0.203053
2	0	3	448.704	0.149757
2	0	4	447.895	0.151224
2	0	5	453.218	0.177975
2	0	6	450.501	0.137437
2	1	1	464.481	0.131116
2	1	2	462.452	0.248199
2	1	3	464.406	0.143519
2	1	4	463.069	0.214307
2	2	1	451.891	0.0975341
2	2	2	453.006	0.120247
2	2	3	453.183	0.11349
2	2	4	456.499	0.123455
2	2	5	456.487	0.128015
2	2	6	457.905	0.107547
3	0	1	451.362	0.0894245
3	0	2	452.423	0.102503
3	0	3	453.056	0.109693
3	0	4	456.07	0.124375
3	0	5	455.259	0.122584
3	0	6	457.166	0.109285
3	1	1	451.217	0.138814
3	1	2	453.693	0.121859
3	1	3	448.704	0.103281
3	1	4	448.595	0.102263
3	1	5	453.372	0.118708
3	1	6	450.927	0.130432
3	2	1	463.951	0.151728
3	2	2	462.322	0.130865
3	2	3	464.276	0.164491
3	2	4	462.774	0.148587
3	2	5	460.85	0.12324
3	2	6	461.101	0.123723
4	0	1	457.221	0.114893
4	0	2	458.222	0.112256
4	0	3	454.286	0.11789
4	0	5	456.288	0.130959
4	0	6	453.125	0.110125
4	1	1	462.079	0.105809
4	1	2	460.286	0.0946968
4	1	3	463.819	0.136592
4	1	4	463.8	0.129687
4	1	5	460.549	0.0880835
4	1	6	462.159	0.109998
4	2	1	448.924	0.0845963
4	2	2	450.89	0.0976321
4	2	3	448.956	0.0966182
4	2	4	450.891	0.11851
4	2	5	452.938	0.1045
4	2	6	453.239	0.117003
5	0	2	460.031	0.105953
5	0	3	458.849	0.121457
5	0	4	456.381	0.114633
5	0	5	457.82	0.117
5	0	6	456.223	0.108258
5	1	1	459.184	0.0918937
5	1	2	458.482	0.0899753
5	1	3	461.244	0.107067
5	1	4	462.748	0.112067
5	1	5	459.764	0.107002
5	2	1	448.96	0.113645
5	2	3	447.514	0.0876212
5	2	4	449.296	0.113845
5	2	5	452.741	0.105692
6	0	1	429.258	0.0909658
6	0	2	427.595	0.0872278
6	0	3	431.724	0.0833931
6	0	4	432.457	0.0719557
6	0	6	430.566	0.0989893
6	2	1	431.025	0.103123
6	2	2	429.062	0.111706
6	2	4	426.88	0.122828
6	2	5	426.607	0.119285
7	0	1	433.109	0.0970284
7	0	2	430.855	0.120211
7	0	3	433.998	0.105546
7	0	4	432.069	0.128366
7	0	5	428.681	0.105294
7	0	6	429.222	0.114114
7	1	1	422.706	0.166938
7	1	2	422.416	0.208731
7	1	3	424.419	0.191618
7	1	4	427.087	0.223047
7	1	5	424.681	0.230423
7	1	6	426.838	0.165259
```