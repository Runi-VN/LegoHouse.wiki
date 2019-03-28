# Peer review and reflections

## Peer review
A peer review done by [Malte](https://raw.githubusercontent.com/MalteMagnussen/) can be found [here](https://github.com/Runi-VN/LegoHouse/blob/master/_extra/Peer_Review_By_Malte.md). 

The purpose of this wiki page is to keep track of some of the changes made after project turn in.  
These changes are both made by own incentive, but also based on the above peer review.

## Changes
Changes made after the first release includes, but are not limited to:
### Program:
- Deletion of "main" class used for testing.
- Reinstation of DBConnectorTest
- Renaming of test packages.
- Moved 'entities' from logic to data.
- Overall refactoring, cleaning up.
- Moved the logout button to a static location; bottom right corner. (To try something other than the usual top-right corner)
- Added method overloading to CreateOrder in OrderFacade.
- Fixed a **major error** where I accidentally called my mappers directly from the .jsp pages instead of taking advantage of request attributes(!).
- Updated Javadoc.

### Other:
- Created this wiki!
- Taken use of the Github releases system. I plan to make a 1.0, 1.5 and 2.0.
- Fixed PlantUML Navigational Diagram to be more concise.
- Simplified the projects ReadMe.md as discussed, moved less important points to wiki.
- Put Javadoc [online](https://runi-vn.github.io/LegoHouse)!

## Reflections:
During the peer review the concept of 
`*having the user change page and/or performing actions as little as possible*`
came up:  

A thing that Malte brought up was the concept of using the whitespace available; something I haven't considered much until now. To this he added that it could have been nice to utilize the whitespace on the employee page for orderdetails; *the details do not actually need their own seperate page*.

This is not something I plan to take advantage of and refactor this project with in mind.

## Up next:
- Build advanced algorithm and take account for minimum and maximum heights properly.
- Exception handling for the above