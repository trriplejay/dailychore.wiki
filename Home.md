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

some inspiration from this comes from how applications such as "anki" will intelligently select what flashcard to show you next, based on how well the user knows the answer.  Some answers that are very well known appear less often.  Of course this system only works if you use it regularly. dailychore will be similar, in that if you go 2-3 weeks without using it, it might take some time to get the priorities re-calibrated once you start completing chores again.


we could *maybe* allow a user to give feedback on a chore, similar to anki, but more in the style of "How was this chore?" with options "great", "annoying", "i hated it", instead of just a plain old "complete" button.  This could allow the app to do more intelligent assignment over time. If i like vacuuming but hate mopping, but my wife likes mopping, then we could be more likely to receive chores that we like, thus further encouraging us to complete them.  however... we'd have to ensure that certain hated chores can't just be completely avoided.  Priority would still be top contributed to what gets picked. Plus, if i like all the easy chores, I could game the system by completing them all fast at the beginning of the week, and leaving all the crappy chores for the rest of the house to complete.  Is that really a bad thing though? There could be an incentive like points per chore goes up the more it is hated.



advanced feature: tags (labels). chores should be able to have some custom tags, and a user should be able to potentially white or black-list tags, or have default tags associated with them.  For example, Maybe I want my 8 year old to be able to get vacuuming assignment, but they shouldn't have to be stuck with changing the smoke detector batteries, or replacing the HVAC filter, etc.  I should be able to create a label of "8+" and blacklist "8+" chores from that account.  Or, create "kids chores" and whitelist it. You could go as far as creating a unique label for each child, as long as each chore also has the correct corresponding labels.  Whenever a user clicks "get chore" all of these things will be taken into account before making an assignment.


how to use in household where kids can't have their own accounts? I think maybe there should only be one account, which is the household, and within that account you can just blindly add members to the list.  These members can't "log in" uniquely.  They all exist in the same actual account.  They can still customize settings per-member, but the information will be shared.  perhaps a PIN can be used to allow changes to a member to be saved. and each member can set up their own pin, but account credentials can be used to bypass/change the pin? 