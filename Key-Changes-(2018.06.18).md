# Netlogo Code Description


### Extensions
```
extensions [table csv]
globals [ repeat-again tick-in-simulation districtpop districtadminCode %riskpop ]
```
I use two extensions: table and csv. Table has an advantage of grouping lists by names. For example, I can assign a sub-district, Sinsa, with its group of population of under 15, 15-64, and over 65 as 16, 143, and 20 respectively. After the sub-district is named on the list, we can just type Sinsa to get the results. CSV was recently developed in Netlogo, from a popular demand of users using .csv files. CSV can import strings and numbers by rows and columns with the function `item x`: pretty easy!



### Agents and Attributes
```
;Generate agent's attributes of 22 sub-district Names in Gangnam
breed[people person]

;Assign attributes
patches-own [gangnam dong land road locationName gangnam_sp gangnam_su gangnam_au gangnam_wi current_pollution]
people-own  [health age edu districtName district-code
             homeName homePatch destinationName destinationPatch]
```



```
;2.Click Setup;
to setup
  clear-all
  reset-ticks
  setup-gis
  set-dictionaries
  set-people
  set-destination
end



;3.Click Go Once;
to go
tick-advance 0.5
if (ticks = 1800 or all? people [health < 30])[stop]

calc-pm10
landprice-change
move-people
inhalation
ask people [
    adaptive-cap
    sensitivity
    road-effect
]
gu-plot
dong-plot
age-plot
edu-plot
update-plots
set %riskpop (count people with [color = red] / count people) * 100
if (ticks = 1800 or all? people [health < 30])[stop]

end
```


```
* SKIP: GIS IMPORT  *
```



```
;;;;;;;;;;;;;;;;;;;;;;;;;;
to set-dictionaries
  let csv-age csv:from-file "data/census2010_age.csv"
  set districtpop table:make
  set districtadminCode table:make

  foreach csv-age [ eachsubdistrict ->
  if item 1 eachsubdistrict = "gangnam"
    [let twogroups list (item 3 eachsubdistrict) (item 4 eachsubdistrict)
     let threeAgegroups lput item 5 eachsubdistrict twogroups
     table:put districtpop item 2 eachsubdistrict threeAgegroups
     table:put districtadminCode item 2 eachsubdistrict item 0 eachsubdistrict
    ]
  ]

end

;;;;;;;;;;;;;;;;;;;;;;;;;;
to set-people
  foreach table:keys districtpop [ dist ->
    let ageGroupID 0
    foreach table:get districtpop dist [ number ->
      create-people number [
        setupAgeGroup agegroupID
        set districtName dist
        set district-code table:get districtadminCode dist
        set shape "person"
        set heading random 360
        set homeName dist
        set homePatch one-of patches with [dong = [district-code] of myself ]
        move-to homePatch
        set destinationName "unidentified"
        set destinationPatch "unidentified"
        set health 300
      ]
      set ageGroupID AgeGroupID + 1
      ]
  ]


end

;;;;;;;;;;;;;;;;;;;;;;;;;;
to setupAgeGroup [ID]
  if ID = 0 [set size 1 set age 10 + random 5  set edu 2 + random 2 set color orange]
  if ID = 1 [set size 1 set age 15 + random 50 set edu 5 - random 2 set color turquoise]
  if ID = 2 [set size 1 set age 65 + random 30 set edu 2 + random 4 set color brown]
end

;;;;;;;;;;;;;;;;;;;;;;;;;;
to set-destination
  let gncsv csv:from-file "data/Gangnam_odmatrix.csv"
  let rawheader item 0 gncsv
  let destinationNames remove-item 0 rawheader
  let gnMat remove-item 0 gncsv

  let loopnum 1
  let gnMatrix table:make
  foreach gnMat [ origin-chart ->
    let numberMat remove-item 0 origin-chart
    let fraction map [ i -> i / 100 ] numberMat
    table:put gnMatrix item 0 origin-chart fraction
                 ]
  set loopnum loopnum + 1

  foreach table:keys gnMatrix [ originName ->
    let matrix-loop 0
    let Num count people with [homeName = originName]; and (age >= 15 and age < 65)]
    let totalUsed 0
    let number 0
    foreach table:get gnMatrix originName
       [ percent ->
          let newDestination item matrix-loop destinationNames
          ifelse (newDestination != "others") [set number round(percent * Num) set totalUsed totalUsed + number][set number Num - totalUsed]
          ask n-of (number) (people with [homeName = originName and destinationName = "unidentified"]) [
          set destinationName newDestination
          set destinationPatch one-of patches with [locationName = newDestination ]
       ]
    set matrix-loop matrix-loop + 1
  ]
  type totalused type " " type Num type " " print originName
]

;; Send agents selected as "others" to the NE corner
 ask people [ if destinationName = "others"
             [ set destinationPatch patch max-pxcor max-pycor]
             ]

 output-print "People without destinations"
 let wordloop 0
 foreach destinationNames [ dn ->
    output-print word (word(word (word dn ": ") count people with
    [homename = dn and destinationpatch = "unidentified"] ) " out of " ) count people with
    [homename = dn]
       ]
 set wordloop wordloop + 1

 output-print "\nWill kill them for now"
 ask people with [destinationpatch = "unidentified"][die]
end

;;;;;;;;;;;;;;;;;;
to move-people
  ifelse ticks != round ticks [move-out][come-home]
end

to move-out
  ask people [
    if patch-here != destinationPatch [ move-to destinationPatch fd 1]
      ]
end

to come-home
  ask people [
    if patch-here != homePatch [move-to homePatch fd 1]
  ]
end


;;;;;;;;;;;;;;;;;;;;;;;;;;
to adaptive-cap
  if (health < AC) and ([land] of patch-here  < 920459)  [set health health + 0.01]
  if (health < AC) and ([land] of patch-here >= 920459)   and ([land] of patch-here < 1550940) [set health health + 0.01]
  if (health < AC) and ([land] of patch-here >= 1550940)  and ([land] of patch-here < 2091133) [set health health + 0.02]
  if (health < AC) and ([land] of patch-here >= 2091133)  and ([land] of patch-here < 2637070) [set health health + 0.04]
  if (health < AC) and ([land] of patch-here >= 2637070)  and ([land] of patch-here < 3273274) [set health health + 0.05]
  if (health < AC) and ([land] of patch-here >= 3273274)  and ([land] of patch-here < 4140183) [set health health + 0.05]
  if (health < AC) and ([land] of patch-here >= 4140183)  and ([land] of patch-here < 5443608) [set health health + 0.06]
  if (health < AC) and ([land] of patch-here >= 5443608)  and ([land] of patch-here < 8361806) [set health health + 0.07]
  if (health < AC) and ([land] of patch-here >= 8361806)  and ([land] of patch-here < 11545447) [set health health + 0.12]
  if (health < AC) and ([land] of patch-here >= 11545447) and ([land] of patch-here < 20261596) [set health health + 0.15]

end
;;;;;;;;;;;;;;;;;;;;;;;;;;
to inhalation
  ask people [if ( current_pollution  >= 80)
              [set health (health -  random-float 0.1)]]
end
;;;;;;;;;;;;;;;;;;;;;;;;;;
to sensitivity
  ifelse (current_pollution >= 80) and
  (health < 100) and (age >= 65 + random 30) or (age < 15 or edu < 1 + random 3) [set health (health - (0.1 + random-float 0.2))]
                                                                                        [set health (health - 0.1)]
  if (health < 70 and health >= 50) [set color violet + 2]
  if (health < 50) [set color red]
end

;;;;;;;;;;;;;;;;;;;;;;;;;;
to road-effect
  if([road] of patch-here = true)[set health health - 0.01]
end

;;;;;;;;;;;;;;;;;;;;;;;;;;
to calc-pm10
  ask patches with [gangnam = true]
   [if (ticks mod 360 <  90  and ticks != round ticks)[set gangnam_sp (random-float (spr_angle / 90) + gangnam_sp) set current_pollution gangnam_sp]
    if (ticks mod 360 >= 90  and ticks mod 360 < 180 and ticks != round ticks)[set gangnam_su (random-float (sum_angle / 90) + gangnam_su)set current_pollution gangnam_su]
    if (ticks mod 360 >= 180 and ticks mod 360 < 270 and ticks != round ticks)[set gangnam_au (random-float (aut_angle / 90) + gangnam_au)set current_pollution gangnam_au]
    if (ticks mod 360 >= 270 and ticks mod 360 < 360 and ticks != round ticks)[set gangnam_wi (random-float (win_angle / 90) + gangnam_wi)set current_pollution gangnam_wi]
   ]
;; I set (ticks != round ticks) to change PM10 per day

;    ask patches with [gangnam = true]
;      [ifelse (ticks mod 360 <  90)[set gangnam_sp (random-float (spr_angle / 90) + gangnam_sp)]
;      [ifelse (ticks mod 360 >= 90 and ticks mod 360 < 180)[set gangnam_su (random-float (sum_angle / 90) + gangnam_su)]
;      [ifelse (ticks mod 360 >= 180 and ticks mod 360 < 270)[set gangnam_au (random-float (aut_angle / 90) + gangnam_au)]
;      [set gangnam_wi (random-float (win_angle / 90) + gangnam_wi)]]]]


end



;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
to landprice-change
  ask patches with [land >= 0][set land (random-float .1 + land)]
end

```
