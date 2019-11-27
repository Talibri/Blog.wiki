# Progressive set of thoughts for building systems that balance

## General Formula and Approach:
I will typically work with two types of cost curves, linear and exponential. The main reasons for that are simplicity and compute. For the former reason I tend to prefer linear cost curves and then adjustments to the benefit curve as make sense.

Within both sets of equations you typically want to have 3 functions:
1. Level Cost: Cost per level
2. Sum Cost: The cost for every single level up to a given level
3. Differential Cost: The cost between levels 10 and 20 for example.

The third element is where the compute bit comes in since instead of having the player click 1000 times you can simply offer a sliding selection for them to choose between +1 and +max improvement.
### Linear Functions
```py
#Define Linear Summation Equations
#Linear Summations are where you have Lvl 1 = 1, Lvl 2 = 2, etc.
def sequenceLinearCost(a,b,x):
    return a*x+b
def sequenceLinearSum(a,b,x):
    return ((x)/2)*(a*(x+1)+2*b)
def sequenceLinearDifference(a,b,x,r):
    #x=currentlvl,r=resources,a&b constants
    #Example: Given you have upgraded to lvl 5, how many more upgrades can you buy with 500 gold and the cost curve a*x+b
    xs = sequenceLinearSum(a,b,x);
    qa = a/2
    qb = (2*b+a)/2
    qc = -(xs + r)
    return (-1-qb+(qa**2-4*qa*qc)**0.5)/(2*qa)
```
### Exponential Functions
```py
#Exponential Equations
def ExponentialCost(a,b,x):
    a*(b**x)
def ExponentialSum(a,b,x):
    return a/(1-b)*(1-b**x)
def ExponentialDifference(a,b,x,r):
  return math.log(b**x-(r*(1-b)/a))/math.log(b)
```

### Flat Functions
```py
# Flat Costs - every level costs the same
# If you have flat cost the bonus will generally be sublinear
def FlatCost(a,x):
    return a
def FlatSum(a,x):
    return a*x
def FlatDifference(a,x,r):
    return a+r/x
```

## Progression Rates
Now that we have our equations let's define the progression rates. For the purposes of Talibri those are driven by how many actions a player has per day. "Levels" in most Talibri tasks are defined by your level of Mastery. Thus, we relate progression as roughly 1:1 with Mastery.

For Talibri the cost per level is linear, `Cost = Mastery_Level * Constant1 + Constant2`

```py
# Constants - Let's define the growth rates for the core time based mechanic, mastery
actionsPerDay = 12.0*60.0*24.0
masteryBase    = actionsPerDay/8.0 #24/8.0 = 3 hours for first mastery gain
masteryGrowth = actionsPerDay/60.0 #Each additional level costs 1/60th of a day more, ~24 minutes
```
We then define a couple time spaces to look at progression against...
```py
# Linspaces allow us to create models
timespace1000  = np.linspace(1,1000,1000) #1 to 1000 over a 1000 span, models 3 years
timespace365   = np.linspace(1,365,365) #1 to 365 over a 365 span, models a year
```

And then we build models that look at the progression of actions based on date...
```py
# Mastery Progression set up as linear for consistent progression
# Cost per level
masteryCostPerLevel = sequenceLinearCost(masteryGrowth,masteryBase,timespace1000)
# Total cost up to a specific level
masterySum = sequenceLinearSum(masteryGrowth,masteryBase,timespace1000)
# Sum days required to achieve each mastery level
sumDays    = masterySum/(actionsPerDay)
# Total actions based on days played
actionsToDate = actionsPerDay*timespace1000
```

Note that in Talibri it's roughly assumed that players can max out their actions as of day 1. That may not be true for the purposes of your game. If actions change over the course of the lifetime of the player you could use another set of models to model progression - 2 variants below:
```py
# Note that if your game does not assume a constant number of actions you
# should adjust this accordingly. Example below
maxPossibleActions = actionsPerDay
#Linear Increase - we go from 0.1% to 100% of max actions over the 1000 days
actualActionsToDate1 = actionsPerDay*timespace1000/np.max(timespace1000)

#Start with a percentage of actions, get the rest over the 1000 days
startingActions = 0.1
# Split equation apart based on starting and ending actions per day
actualActionsToDate2 = startingActions*actionsPerDay+(1-startingActions)*np.log10(timespace1000/100+1)*actionsPerDay
#Cover the end of life where they exceed actions per day Possible
actualActionsToDate2[actualActionsToDate2 > actionsPerDay] = actionsPerDay
print(actualActionsToDate2)
```

## Mapping against user behavior
Users will either fully optimize or partially optimize. Some may harvest logs all day, others may mix and match. We want to model those variations.

```py
# We want to now map this based on expected user behavior.
# How does the user progress if they spend 100% of their time on this versus 50% versus 25%
actionsToDate = actionsPerDay*timespace1000
def masteryToDate(percent):
    #Note that we start this at 0 days which gives us the progression over time.
    #So starting at day 0, by day 100 players can reach 100 mastery etc.
    return np.floor(sequenceLinearDifference(masteryGrowth,masteryBase, 0,actionsToDate*percent))

#How do players progress based on putting 100%, 50%, 25%, 0% into an activity...
masteryToDate100 = masteryToDate(100.0)
masteryToDate50  = masteryToDate(50.0)
masteryToDate25  = masteryToDate(25.0)
masteryToDate0  = masteryToDate(0.0)
```

Then we have to apply that against the various ways that players grow. A simple model would be:

```py
PlayerDPS = masteryToDate100 * Constant1
```

In Talibri it's a bit more complex. Players progress the fastest when focusing on a specific activity, but they also progress when they complete similar tasks.

At a high level you can think of the structure as...

* Gathering
  * Mining
    * Copper Mining
  * Forestry
* Crafting
  * Smithing
    * Copper Smithing
  * Woodworking
* Combat

So Level 1 is the "Profession", Level 2 is the "Skill", and Level 3 is the "Mastery". The thought process is that if you are highly skilled in one type of task you will be better at similar tasks. 
* Example: A player amazing at cutting down Oak trees will have some skill in cutting down Pine trees
* Example: A player who gathers all day will have some affinity for other types of gathering
* Example: A player who works with Pine wood all day will have affinity for it regardless of the task being worked on

We can start to model that by relating the amount of damage driven by each element of that.
```py
#Expected Damage
#Damage Ratios - how much each impacts the scope of damage with mastery
def MasteryDamage(skill,profession,type,related): #1-100
    generalMultiplier      = 10.0 #Base Damage
    masteryMultiplier      = 6.0/100 #Pine, takes into account conversion to %
    skillMultiplier        = 4.0/100 #Forestry, takes into account conversion to %
    professionMultiplier   = 2.0/100 #Gathering, takes into account conversion to %
    relatedMultiplier      = 1.0/100 #Woodworking Pine, takes into account conversion to %
    return generalMultiplier*(skill*skillMultiplier + profession*professionMultiplier + type*typeMultiplier + related*relatedMultiplier)
```
And then we can apply that across 4 of our User Archetypes:
* 1 Action: Does 1 thing (Chops Pine) all day every day
* 2 Actions: Chops Pine 50%, Chops Oak 50%
* 2 Actions: Chops Pine 50%, Mines Copper 50%
* 2 Actions: Chops Pine 50%, Turns it into Pine Furniture 50% 

```py
#Calculates Damage based on Allocation. Inputs are arrays of equal length
#Formula
mastery_1action     = MasteryDamage(masteryToDate100,masteryToDate100,masteryToDate100,masteryToDate0)
mastery_1profession     = MasteryDamage(masteryToDate50,masteryToDate100,masteryToDate100,masteryToDate0)
mastery_2actions     = MasteryDamage(masteryToDate50,masteryToDate50,masteryToDate50,masteryToDate0)
mastery_1material    = MasteryDamage(masteryToDate50,masteryToDate50,masteryToDate50,masteryToDate50)
```
Now let's see what that looks like...

[Graph of the Damage Over Time](https://i.imgur.com/C4GZGvH.png)

The goal of Talibri is to push players to do a few things well, and to reward players for doing similar things over time (while supporting the play style). To that end, the "1 skill, same tree" concept of chopping Pine all day is the best, but it's not 200% as good as doing a variety.

Note that I am trying to keep the curves close out of the box for a reason. In addition to the actual DPS cost of doing multiple activities there are also financial costs to the player:
- Additional sets of equipment
- Additional sinks to invest in
- Additional potions to buy

With the above list, even if the curves are close out of the box there are additional challenges with trying to be accomplished in multiple areas.

## Part II - Unreleased: Applying the above to develop difficulty curves for the gathered objects