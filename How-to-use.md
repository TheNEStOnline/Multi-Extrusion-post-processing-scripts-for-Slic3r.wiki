## important:

Warning if you are using z lift then do not set it at the same as layer hight or first layer hight.

In order to get the scripts working properly, I suggest creating print and printer settings in Slic3r exclusively for use with those scripts, and modifying these settings as described below.

## Variables:

The script will read the variables from Slic3r in the end of the G-Code file.
```
; extrusionWidthMultiplier = 1
```
Multiply the extrusion width of the wipe tower by this muhch.
```
; toolChangeRetractionLength = 120,120
```
The amount of retraction when changing tool one number for each tool separate by comma.
```
; useAutoPlacement = 1
```
Place tower based on size of print on bead.
```
; wipeTowerX = 20
; wipeTowerY = 20
```
Position of tower, ignored if auto placement is used.

```
; wipeTowerSize = 30
```
Size of tower. Brim size will be taken form Slic3e

```
; wipeTowerInfillNoChange = 10
```
The amount of infill of layers without colour/tool change 

```
; useYSplitChange = 1
```
Retraction sequence suggested by Teilchen but modified a bit.
 - Retract some filament really slow to cool without the blob in the end of the filament.
 - Extrude a little bit of filament fast to try to break off the string.
 - Retract the rest of the filament to get free form the Y-splitter.
 - Extrude the new filament slower to have more force available when entering the print head.

```
; ySplitFirstRetractionSpeed = 2
; ySplitFirstRetract = 11
```
First retraction amount in sequence.

```
; ySplitUnretract = 7
```
Then extrude this amount at normal speed to try to break string.

```
; ySplitSlowRetractionSpeed = 150
; ySplitSlowRetract = 0
```
Slow retraction if needed, if not set length to 0

```
; ySplitLarstRetractionSpeed = 150
```
Speed of the last retraction step.
The last retract step will use toolChangeRetractionLength to detriment how much more to retract.

```
; ySplitUnRetractAfterToolChangeSpeed = 40
```
Speed of insertion. I found if  it's done a bit slow there will be more force available to overcome small edges in the head or fittings.   