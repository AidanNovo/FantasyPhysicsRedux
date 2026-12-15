---
layout: post
title:  "Announcement: Diegetic Data Update"
date:   2026-12-3 10:00:00 -0500
categories:  update
---

Happy holidays! 

As we wrap up the year, we're happy to announce that on December 20th we'll be releasing a major update 
on the way to the 1.0 release! This update will focus on **improving the user interface**, adding **more depth** to existing 
cards, and, most importantly, adding the first iteration of our new **data analysis stage**!

#### **User Interface**

Aidan has been hard at work porting the game's graphical interface from CustomTkinter to Pygame, a change which lets us add
improved **sound**, **animations**, and **dynamic effects** to help the game pop. This total overhaul has also given us 
the opportunity to shake up the game's presentation, and we've chosen to take immersive, diegetic approach to the new interface.
Rather than a hovering text window, your points-to-beat value for each round appears as a note-to-self scrawled on a 
sticky note. Rather than simply floating in space, your cards appear on your desktop monitor. In the future, we hope to signal
unique round modifiers through memos from colleagues, add collectible coffee mugs for rare achievements, or incorporate 
tutorials as reference texts sitting on your shelf. The possibilities are endless, and we're excited to explore them.

#### **Enhancing Existing Cards**

To support our ambitious data analysis rework, we're also retooling the way we represent detectors in a way that adds 
strategic depth and educational value. Rather than simply granting some number of data points, detectors will have energy
ranges, throughput limitations, shielding values, and compatible particle types which determine how well they can turn your 
particle tokens into data tokens. And speaking of data tokens...

#### **Data Analysis**

The largest part of this update is the addition of a new gameplay stage--Data Analysis. Previously, detectors would
simply generate an abstract "data" resource which could be turned into points by other cards. Under the new system, detectors 
produce data tokens representing the actual signals measured in the experiment, and then it's up to you--in the new Data
Analysis stage--to refine that data into useful observations. Merge low-value secondary particle measurements into higher-value 
primary particles through a variety of reconstruction techniques! Match neutrinos into flavor triplet sets for bonus oscillation
analysis points! Separate signal from background with energy cuts and watch your efficiency soar!

This system will not be implemented in its final form in this update (as part of the game's beta, most systems are 
necessarily a work-in progress), but we're excited to start refining this new element, and hope to have many more 
improvements moving forwards.

#### **Other Updates**

A few smaller updates may come out along the way as we polish up rough edges, so stay tuned! And as always, thank you for 
being part of this project. Go do some physics!

_Note: The release date for this update was originally the 15th, but was moved to the 20th due to time constraints._
