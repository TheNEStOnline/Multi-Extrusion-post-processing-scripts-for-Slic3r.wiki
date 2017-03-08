### Perl:
You need to install [Perl](https://www.perl.org/) if you do not have it already.

### Script location:
Copy the scripts to a directory of your choice, note that directory.

### In the print settings:
Add the full path to the script as noted above in the _Print Settings -> Output options -> Post-processing scripts_ field
I suggest only using one post-processing Script at a time.

### In the printer settings:
1. Tick "Use relative E distances" in Printer Settings -> General
3. The "Tool change G-code" you can leave this one empty if you have no special code.
2. In Printer Settings -> Custom G-Code, add the following to the very end of your "End G-code" right after you own custom G-Code:
```
; end g-code
; WIPE TOWER PARAMS
; Not Implemented:
; forceToolChanges = false
;
; Implemented:
; extrusionWidthMultiplier = 1
; toolChangeRetractionLength = 150,150
; useAutoPlacement = 1
; wipeTowerX = 20
; wipeTowerY = 20
; wipeTowerSize = 30
; wipeTowerInfillNoChange = 10
; useYSplitChange = 1
; ySplitFirstRetractionSpeed = 2
; ySplitFirstRetract = 11
; ySplitUnretract = 7
; ySplitSlowRetractionSpeed = 150
; ySplitSlowRetract = 0
; ySplitLarstRetractionSpeed = 150
; ySplitUnRetractAfterToolChangeSpeed = 40
```