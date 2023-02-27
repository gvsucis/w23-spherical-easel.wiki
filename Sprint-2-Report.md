## Intended Progress
### Description
Each team member should: Describe the features/components you planned to complete by the end of this sprint

__Evan:__ Below is a list of Issues created in ZenHub for Sprint 2:
* [DONE] Settings.vue - Corner Cards
* [DONE] Settings.vue - Selection Panel
* [DONE] Settings.vue - favorite tools import/export
* [DONE] Settings.vue - Default Tool Injection
* [DONE] Settings.vue - Duplicate Tool Disablement
* [DONE] Settings.vue - Grayed Out Selected Source List Item
* [DONE] Settings.vue - Update Tool Naming
* [DONE] Settings.vue - Alphabetize Source List
* [DONE] Settings.vue - Move tool definitions to tooldictionary.ts
* [TESTING/REVIEW] Settings.vue - Finalize UI

As you can see, I was able to get nearly every issue done by the end of the sprint. This is great progress compared to the previous sprint. The only thing I'm still having some issues with is finalizing the UI. This is because of a number of scaling issues when displaying the selection cards, where the size of a device's screen changes the scale of the cards. I am still working on this issue and hopefully will have it completed by the end of the next sprint.

__Lucas:__ For this sprint, I worked on alphabetizing the source list, assisting in graying out selected items, and helped finish corner card creation. I feel like I assisted quite a lot and was able to find a way to alphabetize source lists in a very concise way for our data structure. 

__Steven:__ By the end of this sprint, I hope to be able to sort the main list of buttons in the settings section of the Spherical Easel website. I also will need to help move the tool definitions to the tooldictionary.ts file. 


## Progress Reflection
### Description
Each team member should: Reflect on the team's progress to date. Where are things going well? What have we learned? What has been accomplished?

__Evan:__ We learned a lot about using ZenHub, and we all agree that creating good and descriptive issues is very beneficial to the project's progress. ZenHub makes tracking progress way easier than trying to do it by hand. We started meeting Tuesdays and Fridays, on top of our Monday meetings. Tuesday meetings are about assessing which issues we need to add to ZenHub, and Friday meetings are about our individual progress on those issues, and what we plan on doing over the weekend. We've also been having unofficial Sunday meetings so that we are all on the same page for our Monday meeting with the clients. This setup has worked very well, and we plan on continuing this format into the following sprints.

__Lucas:__ As Evan said, Zenhub was a big help for us. Setting up a consistent schedule to meet also assisted in making sure we stayed on task. Having a meeting the day after our weekly client meeting also really allows us to brainstorm ideas on what was discussed. I found that incredibly useful. We are incredibly close to finishing the favorites bar, but the project requirements are also inflating as we explore further into the code. A good portion of what comes next will be to ensure the longevity of our code.

__Steven:__ Personally, I believe I did a little better than the last sprint mainly because I understood what needed to be done. I was able to get the main list alphabetized but ultimately went with Evan's approach as it was more cleaner and was more intuitive. I learned that some code in the HTML blocks are sometimes VueJS code which can be used in other places. It makes programming much more easier and understandable in web development. As for the team as a whole, I think we need to work on attacking objectives and issues more early than last time. We were able to get a good start, but in reality, we had to kind of rush towards the end. 


## Problems Encountered
### Description
Each team member should: Comment on any significant problems with technical progress or group management. Have there been any substantial changes made to effort estimation and why?

__Evan:__ As far as objective progress goes, the project is coming along smoothly. Our meetings are usually very productive, and the goals we have set out for everyone are very direct and clear in what they are. In regards to effort estimation, we've found it to be very hard in assessing the effort required for individual issues. Some issues seem very simple, but in practice, require much more time to complete. Whereas some issues seem very complicated but end up taking virtually no time to complete. However, I do believe that we are getting better at effort estimation as time goes on. One issue, in particular, seemed like a simple implementation, but after a number of meetings, this issue has turned into a complete refactorization of a pre-existing feature. This issue will actually be the primary focus of our next sprint.

__Lucas:__ As Evan mentioned, our project of what should have been an easy implementation has been becoming more and more complex as time goes on. Unfortunately, that is just the nature of modernizing a feature in legacy code. I feel as I work more with this code-base, I am becoming far more comfortable with what is going on, this has led me to be willing to take on more tasks because I feel confident that I can complete them.

__Steven:__ I struggled immensely with the way the main list and the displayed name of the buttons were setup. There was a dictionary which had the correct names of the tools in the main list but calling the variable directly resulted in the wrong name being returned. I had to find a way to retrieve the actual button description and did find a way to do so, but Evan's approach was a little more smarter. He found by using a piece of code in the HTML block in Settings.vue that it called the correct button name. I originally didn't think that using that piece of code was possible but he found a way to utilize it in a way that worked in the TS part of the file. 


## Projected Progress
### Description
Each team member should: describe any changes to the backlog for the next sprint? Once the team velocity is established (consult your velocity chart on ZenHub) this information should be used in planning sprint backlogs. Any major deviations from average velocity should be justified in the report.

__Evan:__ There were a few issues we pushed into the backlog of the next sprint that were initially assigned to this sprint. One of those issues was the aforementioned one regarding the refactorization of a pre-existing feature. The scope of this issue grew larger and larger following each meeting, and eventually, we had to push it to the following sprint. In regards to the velocity chart on ZenHub, we are all still learning how to use ZenHub and how to label specific issues. The velocity for this sprint shows 26/52 story points completed, however, this doesn't accurately represent our progress to date as the 52 is all story points including ones not planned for the sprint. This means that our actual completion rate is 26/34, which is much closer to what we would like to see.

__Lucas:__ The biggest thing pushed farther into the backlog was our plan to work on the file hierarchy. We are also needing to add new goals to our backlog that weren't initially anticipated as we had not seen what is within the code. Some of the major changes required will help the program run more smoothly for a long time to come.

__Steven:__ I believe we got most of the critical stuff done, but need to look at some of the more minor issues. Me and Evan talked about how the cards in the settings menu are not shrinking properly so we need to address that for next sprint. We also as a team, need to decide how we are going to work on getting the buttons setup in the Easel page so the settings options and the buttons can work properly.


## Update of Burndown Chart
<img width="1073" alt="Screen Shot 2023-02-27 at 11 40 42 AM" src="https://user-images.githubusercontent.com/43017805/221624955-b8b5a119-aa45-4c5e-ac46-95d5037287bc.png">

As you can see, our progress during this sprint is drastically different when compared to the progress of the previous sprint. This is due to both more precise direction, and a better understanding of how to use ZenHub's tools. As mentioned earlier, the actual number of story points assigned to the sprint was 34 but ZenHub includes story points for issues not in the sprint. 

In regard to the issues planned for Sprint 3, we have not had that meeting yet. Our issues meetings are usually on Tuesdays where we all sit down and plan out our goals for the next sprint/week. Our ZenHub should be updated by Wednesday with an accurate representation of what we are planning to accomplish in the next sprint.

## Teamwork Reflections
As you have seen, we have managed to stay on track with our goals for this sprint. However, the team could definitely work on time management and evenly spread out the weekly workload evenly throughout the week. As you can see in the Burndown chart, most issues end up being completed towards the end of weekends and early into the following week. We believe that this is our biggest weakness right now and that a more evenly dispersed workload would help prevent coding fatigue and unnecessary stress.

## Conclusion
### Description
Brief overview of the status of the group and project overall
We have made great progress on the dynamic favorites menu implementation. However, we are finding the project requirements are growing in scope as we work to integrate further with the existing code base; something faced all too often when working with a preexisting product. Overall though, we as a group seem to have hit our stride. We are starting to understand our capabilities and are working around our strengths quite well. 