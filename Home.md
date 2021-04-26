# TSB Stats Extractor Wiki

### Current Updates 4/26/2021
Finalizing the quarterback stats page complete with unit tests for each category. Currently there are 2 test case quarterbacks I am utilizing. The QB for Pittsburgh and the QB for Buffalo.  Each has some attributes that present some edge cases.  Pittsburgh's QB exceeds 256 attempts in a season and triggers the attempts modifier, but also has 0 rushing yards or attempts for the season, making me handle divide by 0 cases for formula averages early.
