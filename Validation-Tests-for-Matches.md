**Settings: Weighting of all values other than interests set to zero**

## Test 1: 
Determine that matches occur based on number of interests in common

_Case 1:_  
2 Mentors : 2 Mentees  
Mentor 1 to Mentee 1 had 3 interests in common  
Mentor 1 to Mentee 2 had 2 interests in common  

_Result:  Matched Mentor 1 to Mentee 1_

_Case 2:_  
2 Mentors : 2 Mentees  
Mentor 1 to Mentee 1 had 2 interests in common  
Mentor 1 to Mentee 2 had 3 interests in common  

_Result:  Matched Mentor 1 to Mentee 2_

**Summary: Observed that mentor to mentee match will occur based on number of interests in common**

## Test 2:
Determine that matches occur based on number of interests in common, after "perfect" match candidate has been removed

_Case 1:_  
2 Mentors : 3 Mentees  
Mentor 1 to Mentee 1 had 4 interests in common  
Mentor 1 to Mentee 2 had 4 interests in common  

Mentor 2 to Mentee 2 had 3 interests in common  
Mentor 2 to Mentee 3 had 2 interests in common  

_Result:  Matched Mentor 1 to Mentee 2, matched mentor 2 to mentee 2_
