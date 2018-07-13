### Background Information

G2core can be tricky to start using, it took me many hours of reading and googling before I got anywhere. I cannot stress enough how important it is that you understand everything listed on this [Github Wiki](https://github.com/synthetos/g2/wiki). You will want to know ALL of this if you ever plan on altering either the Craniobot Courier or the configuration of g2core that is on the Craniobot. I learned everything about building this machine came from this wiki, so be persistent if you run into problems.

Since I did all of my development on a Mac, windows users will have to look for other ways of compiling and building the binary files needed to upload to the Arduino if you need to change some of the Craniobot's settings (speed limits, additional axes, GPIO configuration, etc). Again, check out the linked wiki.

### Procedure for Mac:
1. If you don't have Xcode on your machine, get it and open it.

2. For the BSBRL, download and unzip the folder named "G2" provided in the "/PROJECTS/Open Source Autodriller/C2core for Craniobot" folder in the Google Drive. Otherwise, fork it from the G2core github. Find the file "g2core.xcodeproj". It should be located at:

        /g2/g2core

3. In the top menu bar of Xcode, go to Product > Scheme and, for the BSBRL, select "G2 Craniobot". Otherwise select another build, such as "G2 gShield".

4. Now click on Product > Build. If all goes well, you should see a "Build succeeded" popup. You should now have a binary file (.bin) called "g2core.bin" located at (for BSBRL):

        /g2/g2core/bin/Craniobot-CranioShield/g2core.bin

This is the file you will flash to the Arduino.
If you built a different scheme then the .bin will be located in nearby folder such as /g2/g2core/bin/gShield/g2core.bin
