Welcome to the QR-Go wiki!

Meeting Feb 6, 2022, at 6:45 pm

## Deliverables
1. [Product Backlog](https://github.com/CMPUT301W22T16/QR-Go/projects/2)
2. [User Interface Mockups and Storyboard Sequences](https://github.com/CMPUT301W22T16/QR-Go/wiki/UI-Design)
3. [Object-Oriented Analysis - CRC Cards](https://github.com/CMPUT301W22T16/QR-Go/blob/main/doc/diagrams/Initial%20CRC%20Cards.pdf)
4. [Tool use](https://github.com/CMPUT301W22T16/QR-Go/commits/main)


To do:

BackLog, reference in github. made by: Faris, Marco

UserInterface, figma type, made by: Weichen, Landyn

CRC, jamboard type, made by: Darius Matthew


**Questions for TA:**
1. How to uniquely identify each QR code? Hash? Geolocation? Need to prevent users from taking duplicate photos and need to connect multiple players to the same QR code
2. How user QR codes will work. I.e, generating and scanning others' codes to get their game status. What information will this give the user that is not already readily available on profile pages? Is it supposed to replace searching for profile (like how snapchat has snapcodes)
   - Representative of some value.
3. What is meant by "As a player, I do not want to log into my application using a username and password as my device can identify me." Are we not supposed to give users passwords?
- no password, but prob QR temp scan
4. Format of Geolocation?
   - Up to us, current built in apis may have some issues (very large and redundant)
   - Extract lat, lon into custom class.


