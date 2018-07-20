# Test Matrix

In the test file, we used the `table` extension to test an origin-destination matrix example. Each patch `patches-own` has an attiribute `locationName` which is either "ne" "nw" "se" or "sw". Each turtle `turtles-own` has two attributes `homeName homePatch` to assign its origin value, and `destinationName destinationPatch` for its destination value.

<br>

``` { Java }
extensions  [table]
patches-own [locationName]
turtles-own [homeName homePatch destinationName destinationPatch]

to setup
  ca
  let districtNames ["ne" "nw" "se" "sw"]

  ask patches [
    if pxcor >= 0 and pycor >= 0 [set pcolor black + 0 set locationName item 0 districtNames ]
    if pxcor <  0 and pycor >= 0 [set pcolor black + 1 set locationName item 1 districtNames ]
    if pxcor <  0 and pycor <  0 [set pcolor black + 2 set locationName item 2 districtNames ]
    if pxcor >= 0 and pycor <  0 [set pcolor black + 3 set locationName item 3 districtNames ]
  ]

  let transitionMat table:make
  table:put transitionMat   item 0 districtNames   [0.5 0.3 0.1 0.1]
  table:put transitionMat   item 1 districtNames   [0.3 0.5 0.1 0.1]
  table:put transitionMat   item 2 districtNames   [0.1 0.2 0.5 0.2]
  table:put transitionMat   item 3 districtNames   [0.1 0.1 0.3 0.5]

  foreach districtNames [ districtName ->
    ask n-of 100 patches with [locationName = districtName] [
      sprout 1 [
        set shape "person student"
        set heading random 360
        set homeName [locationName] of patch-here
        set homePatch patch-here
        ;this is needed later to give turtles new destination systematically
        set destinationName homeName
        let locality [locationName] of patch-here
        ;need a local variable to get around mixing turtle/patch context in the following line
        set destinationPatch one-of patches with [locationName = locality ]
        ;added colour to distinguish their origin
        if homeName = "nw" [set color yellow + 2]
        if homeName = "ne" [set color red + 2]
        if homeName = "sw" [set color green + 2]
        if homeName = "se" [set color blue  + 2]
      ]
    ]
  ]
  foreach table:keys transitionMat [ districtName ->
    let loopnum 0
    let Num count turtles with [homeName = districtName ]
    foreach table:get transitionMat districtName
       [ fraction ->
            let newDestination item loopnum districtNames
            ask n-of (fraction * Num) (turtles with [homeName = districtName and destinationName = districtName]) [
            set destinationName newDestination
            set destinationPatch one-of patches with [locationName = newDestination ]
          ]
          set loopnum loopnum + 1
       ]
   ]

  ;test to see if results as expected. If all is OK then we shoudl just see "success"
  ;this means code above can be changed and then test easily re-run to see if anything is broken
  if not ( (count turtles with [ homeName = "ne" and destinationName = "ne" ]) = 50 ) [show "error 1!!" stop]
  if not ( (count turtles with [ homeName = "ne" and destinationName = "nw" ]) = 30 ) [show "error 2!!" stop]
  if not ( (count turtles with [ homeName = "ne" and destinationName = "se" ]) = 10 ) [show "error 3!!" stop]
  if not ( (count turtles with [ homeName = "ne" and destinationName = "sw" ]) = 10 ) [show "error 4!!" stop]

  if not ( (count turtles with [ homeName = "nw" and destinationName = "ne" ]) = 30 ) [show "error 5!!" stop]
  if not ( (count turtles with [ homeName = "nw" and destinationName = "nw" ]) = 50 ) [show "error 6!!" stop]
  if not ( (count turtles with [ homeName = "nw" and destinationName = "se" ]) = 10 ) [show "error 7!!" stop]
  if not ( (count turtles with [ homeName = "nw" and destinationName = "sw" ]) = 10 ) [show "error 8!!" stop]

  if not ( (count turtles with [ homeName = "se" and destinationName = "ne" ]) = 10 ) [show "error 9!!" stop]
  if not ( (count turtles with [ homeName = "se" and destinationName = "nw" ]) = 20 ) [show "error 10!!" stop]
  if not ( (count turtles with [ homeName = "se" and destinationName = "se" ]) = 50 ) [show "error 11!!" stop]
  if not ( (count turtles with [ homeName = "se" and destinationName = "sw" ]) = 20 ) [show "error 12!!" stop]

  if not ( (count turtles with [ homeName = "sw" and destinationName = "ne" ]) = 10 ) [show "error 13!!" stop]
  if not ( (count turtles with [ homeName = "sw" and destinationName = "nw" ]) = 10 ) [show "error 14!!" stop]
  if not ( (count turtles with [ homeName = "sw" and destinationName = "se" ]) = 30 ) [show "error 15!!" stop]
  if not ( (count turtles with [ homeName = "sw" and destinationName = "sw" ]) = 50 ) [show "error 16!!" stop]

  show "success"
  reset-ticks
end

;;;;;;;;;;;;;;;;;
;;;;;;GO;;;;;;;;;
;;;;;;;;;;;;;;;;;

to go
ifelse(ticks mod 24 <= 12)[move-out][come-home]
tick
end

to move-out
  ask turtles
    [ ifelse destinationName != homeName
      [face min-one-of patches with [locationName = [destinationName] of myself][distance myself]
       rt 50 lt 50 fd 1]
      [move-to min-one-of patches with [locationName = [destinationName] of myself][distance myself]
        set heading random 360 fd 1]
  ]
end

to come-home
  ask turtles
    [ if any? patches with [[homeName] of myself = locationName]
      [ set heading towards one-of patches with [[homeName] of myself = locationName]
        fd 1
      ]
  ]
end
```
