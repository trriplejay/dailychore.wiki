The idea is to mix a "todo" list with a partially random, partially intelligent, flashcard style selection.

This is not intended for daily or already scheduled chores, but instead for chores that are required less often and end up never getting done, at least in my household (vacuuming, dusting, washing windows, toilet, bathtub, etc).

For example: I run the dishwasher every day since we use enough dishes that it becomes necessary.  I would not add "run dishwasher" to my dailychore list.  Similarly, I do laundry about once per week.  I *have* to do this or I run out of clothes to wear, so I don't view this as the type of chore that needs to be monitored or incentivized via dailychore.  On the other hand, our kitchen countertops are not regularly cleaned, but really should be.  Their color obscures the dirt, but I know it's there and should be taken care of for sanitary reasons if no other.

However, when I think about all of the random chores throughout the house that need to be done, it becomes overwhelming, and my typical weekday only gives me a small amount of time to do any particular (non-daily) chore.  The result is that I get analysis paralysis and end up browsing reddit or youtube while my house remains dirty.

Daily Chore will have a few features that will help me with this.
- select the chore I should do, so that I don't have to
- know when to add completed chores back to the list so that they are done at certain intervals
- smartly randomize the list so that several days can be missed without ruining the overall schedule
- customizable frequencies and categories
- some form of gamification to encourage the completion of chores (points? household competition?)
- shared chores on a household basis.



some potential implementation details:

lets say to start that chores fit into 3 categories: weekly, monthly, yearly.  At the beginning of every week, my pool of weekly chores should be reset and mixed together with any incomplete monthly or yearly chores.  When I load the application and request a chore, I should be assigned the top chore from the list.  If I complete it, I get points (or something) and can request another chore.  A chore cannot be unassigned once assigned until it is complete (can't 'pass' on a chore if you don't like it).  Perhaps if the chore is not completed within its cycle, it will be unassigned and added back to the list.  Perhaps with some negative consequence for the person who did not complete it?

However, there will be times when a weekly chore, for example, just doesn't get done within the week.  Life gets busy, people go on vacation, etc.  The approach in this case will be to ++ the priority of the chore when the list is reset for the next week.  When resetting a chore, if the chore is not yet completed, then we just increase its priority.  Increased priority chores could be worth more points, but mainly it means they will appear more toward the top of the shuffled list.  Everything will start fresh with priority 0, and random chore selection will only be within a priority group.  So, if there are two unassigned chores that have priority 1 (no one was able to complete them last week) then the next person to request a chore will get one of those two chores at random.  No priority 0 chores will be assigned until all 1 are complete, etc.  In this way, no chore should remain forgotten and incomplete for very many cycles.

Will have to tweak how the different time periods interact... for example, if a month goes by without me completing the monthly chore, does it still just increase by 1? what if a weekly also is incomplete, should a priority 1 monthly be more important than a priority 1 weekly? you dont want monthly chores to be swarmed by incomplete weekly chores.  perhaps priority should increase by number of weeks that have passed? so monthly would jump from 0 to 4, for example? Thus jumping ahead of any missed chores for that week, but on par with a weekly chore that has been skipped for 4 weeks.