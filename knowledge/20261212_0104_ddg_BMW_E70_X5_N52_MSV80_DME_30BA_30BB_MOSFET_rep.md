Search Topic: BMW E70 X5 N52 MSV80 DME 30BA 30BB MOSFET repair and ISN read bench pinout

# BMW E70 X5 N52 MSV80 DME 30BA 30BB MOSFET Repair and ISN Read Bench Pinout

## Gasoline DMEs

### ECU
- MS41: M52 / S52 · E36, E39
- MS42: M52TU · E46, E39
- MS43: M54 · E46, E39, E53, E83, E85
- MS45: E46, E60, E83, E85
- BMS43: M43 · E36
- BMS46: M43 · E46
- M5.2 (88-pin): 4- and 8-cylinder, K-Line (14 V)
- M5.2.1 (multi-plug): 4- and 8-cylinder, K-Line
- ME7.2: M62 V8 · 540i, X5, 7 Series, K-Line
- ME9.2: N42, N45, N62, N73, K-Line
- MEV9.2 / MV946 / MVS946: ME9.2 family, D-CAN
- MSV70: N52 · 1, 3, 5 Series, Z4, X1, X3, K-Line & D-CAN
- MSV80 / MSV80.1: N51, N52N · E90, E60, E87, E89, D-CAN
- MSD80 / MSD81: N54, N53, D-CAN
- MSD80.2 / MSD81.2: N43 · E90, E60, E87, E89, D-CAN
- MSD85 (E-Series): N63, S63 · E70, E71, D-CAN
- MEVD17.2 / 17.2.4 / 17.2.6 / 17.2.9: N55, N20 · E-Series, D-CAN

### Bench Pinouts
- Gasoline DMEs: [link to BTT's Pinouts for BMW page](https://www.bimmertuningtools.com/pinouts/)
- Diesel ECUs: [link to BTT's Pinouts for BMW page](https://www.bimmertuningtools.com/pinouts/)
- Transmission TCUs: [link to BTT's Pinouts for BMW page](https://www.bimmertuningtools.com/pinouts/)

## Diesel ECUs

### ECU
- EDC15M / DDE3: Diesel · E46, E39, K-Line
- DDE4 / EDC15C4: M57 diesel · E46, E38, E39, K-Line
- EDC16 (C1, C31, C35, CP35): Diesel · E46 to E90, MINI, K-Line & D-CAN
- EDC17CP02 / EDC17C06: Diesel · E-Series, D-CAN
- EDC17CP09: Diesel · E-Series, D-CAN

### Bench Pinouts
- Diesel ECUs: [link to BTT's Pinouts for BMW page](https://www.bimmertuningtools.com/pinouts/)

## Transmission TCUs

### ECU
- Not specified in the source

### Bench Pinouts
- Transmission TCUs: [link to BTT's Pinouts for BMW page](https://www.bimmertuningtools.com/pinouts/)

## 30BA/30BB Repair

### Description
- 30BA/30BB are non-deletable misfire codes related to internal failures in the MSD80.
- They can be caused by damaged IGBTs (ISL9V5036S3ST) driving the ignition coils or damaged MOSFETs/IGBTs in the low-side injector switches.
- If a transistor is damaged, the affected bank of injectors will be switched off, resulting in misfires.
- Repairing the damaged transistor and installing snubbers to protect the IGBTs and ignition coils can resolve the issue.

### Source
- [30BA/30BB Repair of MSD80 - Bimmerprofs](https://bimmerprofs.com/30ba30bb-repair-msd80/)
