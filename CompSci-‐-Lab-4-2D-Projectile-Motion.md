In this lab we modeled projectile motion with the inclusion of air resistance, which acts in opposition to the movement of the projectile. We then used this to explore the ways that air resistance affects the path of a projectile with properties of mass and radius for differing values of theta. We can visually observe these effects though our subplots.

### Brief Warm-Up
This is a function that calculates a course grade while also taking into account different weights for different inputs such as homework or quizzes. It uses a loop to assign the appropriate weights to each item in the list, then it adds them together for a total and divides by the length of the list. This is useful for data analysis, for instance if you ever need to perform various different calculations on a number of data sets.
'''ruby
def course_grade(hw,quiz,mid,final_proj,exam):
  weightedgrades=[]

  for i in hw:
    i*weights[0]
    weightedgrades.append(i)

  for i in quiz:
    i*weights[1]
    weightedgrades.append(i)
  for i in mid:
    i*weights[2]
    weightedgrades.append(i)
  for i in final_proj:
    i*weights[3]
    weightedgrades.append(i)
  for i in exam:
    i*weights[4]
    weightedgrades.append(i)

  hwlen=len(hw)
  quizlen=len(quiz)
  midlen=len(mid)
  final_projlen=len(final_proj)
  examlen=len(exam)

  totallen=hwlen+quizlen+midlen+final_projlen+examlen
  overall=sum(weightedgrades)/totallen
  return overall
'''

### Projectile Motion Set-Up
### Calculating Air Resistance Value
### Finding Acceleration in x & y 
### The Calculate Function
### Altering Range With Theta
### Summary Questions