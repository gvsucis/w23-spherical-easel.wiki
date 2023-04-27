## Abstract
The web application, Spherical Easel, models spherical geometry principles in a manner similar to platforms such as Desmos and GeoGebra, which focus on Euclidean geometry. Our task involved enhancing the functionality of the existing shortcut tools, a set of easily accessible tools within the application, which the previous CAPSTONE group had worked on. Our team worked on transforming the previous static implementation into a dynamic version that enables users to update their preferred tools via the Settings menu. To achieve this, our team implemented changes to the Settings page, using a template to generate child components containing a menu system that displayed the position of each tool. We also created a new field within the Firebase collection to store this information. Afterward, the application was updated to retrieve the stored information from Firebase, decode it, and convert it into a usable format that is then displayed on the screen for the user. In addition to implementing changes to the settings page, we were also responsible for refactoring the previous system which introduced tool shortcuts in the main view window. This required reworking a significant amount of pre-existing code to ensure compatibility with all possible tools the application allows users to access.


## Introduction
The Spherical Easel web app is a personal project of Dr. Dickinson and Dr. Dulimarta's, and has been a senior project for many students during their time at Grand Valley over the last six years. Its interface is akin to other web-based graphing applications like Geogebra and Desmos. While the general premise and interface are similar, the actual function is quite different. The web app allows users to experiment with spherical geometry as opposed to the Euclidian geometry offered by the aforementioned apps.

![Screenshot 2023-04-10 at 12-05-42 Spherical Easel](https://user-images.githubusercontent.com/43017805/234722485-db181b27-99fe-4d69-906c-ca784469015a.png)

_Figure 1: Spherical Easel Web App_

One of the main features that the previous CAPSTONE group had worked on was the implementation of shortcut tools. These tools would appear in the corners of the main editing window of the application, as seen in Figure 1. Our group's main task for the semester was to add to this functionality. We were tasked with allowing users to select which tools would be in the corners. If a user is logged in, then the application would pull from their settings to display the tools, and if the user was not logged in, then the application would pull from the previous list. By default, the previous implementation only allows for a small set of tools to be in the corners. This set of tools was statically defined in the code, and adding any other tool to the list would require a significant amount of overhead. 

Along with changing this previous implementation to allow any tool to be selected, we also worked on reformating the way tools were organized in the application. As things stood, all tools were organized by group, so adding a new tool would require it to be defined within a specific group.  This system was redesigned so that all tools have a group parameter and are now stored in a one-dimensional dictionary, which allows for easier searching when finding specific tools users have set as their favorites.

## Interfacing with Firebase
As none of the group members had any experience with web development going into the project, none of us had used Firebase. Firebase is a cloud-based platform provided by Google that offers various backend services, like database storage, authentication, and hosting, to help developers create and manage web and mobile apps. After receiving a short demonstration and explanation of how Firebase works and interfaces with the app from Dr. Dickinson and Dr. Dulimarta, we knew that we would start the favorite tools feature’s implementation by learning how to save user settings to Firebase, and how to pull those settings from firebase. 

This meant that we would need some way to uniquely identify each tool and to structure those tools in Firebase in such a way that their corner location would be preserved. To do this we would save the selection as a string, and parse the string into a 2D array when pulling from Firebase. Each tool has a unique actionModeValue parameter; this value would be used to represent the user's selection in the string. Each value in the string is separated by a ‘, ’ comma and a space, and each corner is separated by a ‘\n’ newline character. While there are many ways to tackle this task, this was the most apparent way of going about things given each of our previous experiences. As seen in Figure 2, the favoriteTools field was added to each document in the users collection, and the user’s selection can be seen within the field. 

<img width="1265" alt="Screen Shot 2023-04-26 at 6 51 24 PM" src="https://user-images.githubusercontent.com/43017805/234721931-c8464c6a-e774-4cb4-b6a8-da6329b115bb.png">

_Figure 2: Firestore Database Structure_

It’s important to note that none of the default tools are stored in the outgoing favoriteTools string. This is to prevent any issues with duplicate tools being shown in the settings and easel windows. Instead, the list of default tools and the user’s favorite tools are combined into a larger displayedFavoriteTools list which is the actual list being shown to the user in both the settings and easel windows. This means that any manipulation to the corners that the user can see is instead being done directly to the userFavoriteTools list, which is then the list that is converted into a string and saved to the Firestore database.

Loading this selection from Firebase involves splitting the string back into a 2D array of strings, and then pulling all tools that have a matching actionModeValue from the allToolsList master list into a userFavoriteTools list. This list is then again pulled into the displayedFavoriteTools list along with the defaultTools list which contains all the default tools that should be in the corners.

## User Selection in Settings
To allow a user to create a selection of tools, we were tasked with adding a menu system that would allow users to declare their preferred tools. Through an iterative process, we created a menu, seen in Figure 3, that consists of five cards representing the variety of tools and where they could be placed.

<img width="1265" alt="Settings Menu Structure" src="https://user-images.githubusercontent.com/27104316/234747122-ce198c8e-fb0d-4db8-aca4-a60da3d14c52.png">

_Figure 3: Settings Menu System Structure_

The four cards on the right side of the screen were hard-coded to the settings.vue file in our first iteration. This was converted over to a component system to help with ease of reading and to compartmentalize the project structure.

These four cards list sections of a two-dimensional array of favorite tools objects. The cards themselves have two main functionalities. The first of those is the ability to add new items to the list. To add an item to the list, the user must first select a tool from the main tool list and then click the “+” button on the corresponding card. Once done, that tool is copied into the selected list and is then disabled in the main tool list, making it so multiple copies of the same tool can’t be added. The “+” will become disabled if the user already has the maximum number of tools, defined by the sponsors as six tools per corner. The second ability is to remove tools, activated by clicking the “-” button. This functionality works similarly to the add tools in data manipulation. Of note, the “-” button becomes disabled if the user has no preferred tools to remove.

We were also tasked with creating a list of default tools to appear in a given corner. This is defined in the settings file. Any tools defined there will appear as grayed-out options within the menu system, as seen in Figure 4. These are left as disabled as to prevent moving them.


<img width="890" alt="Individual Card Structure" src="https://user-images.githubusercontent.com/27104316/234746889-cac40170-03b8-4a0b-aa77-47119ab2dbb0.png">

_Figure 4: Individual Card Structure_

## Refactoring Shortcut Tools
As mentioned prior, the core ideas behind the feature we were responsible for implementing had already been implemented by the previous CAPSTONE team. However, the previous system had been implemented statically. This meant that all tool behavior had been statically defined in the code for a set of specific tools, and wasn’t referencing any of the previous declarations of tools. For example, the point tool was one of the statically defined tools. Whenever the point tool was used it was not referencing where the tool had originally been defined (in toolgroups.ts). Instead, it was referenced in Easel.vue where a static definition of the tool had been created. 

<img width="980" alt="tooldictionary_example" src="https://user-images.githubusercontent.com/43017805/234729684-bbd866da-eecd-4547-874e-ea6221b07d33.png">

_Figure 5: The declaration of the Point tool in toolgroups.ts_

Before continuing, it’s important to give a little overview of how exactly tools in the web app work. All tools in the app are defined in the tooldictionary.ts file (previously they were stored in toolgroups.ts) where each key is the tool’s action mode and the value is a javascript object of type ToolButtoon which contains all the tool’s parameters. Each tool has an ActionMode parameter (actionModeValue) that is used to set the system’s currently active tool. This is done by calling a setActionMode function with the tool’s actionModeValue passed into the function. 

Since the tools shortcut feature had to store tools that didn’t have an ActionMode (undo, redo, and reset), the feature had to work with both the ActionMode system and with this second system which would directly manipulate the current easel as the undo, redo, and reset actions were not defined as tools and therefore did not have associated ActionMode values. This second system would instead call functions that were defined in Easel.vue and would directly change the state of the board.

With all this in consideration, the new favorite tools feature would have to be able to dynamically build a list of tools from the user’s selection in the setting page. This meant that the three tools that did not have definitions in the toolgroups.ts file would need to be defined there. This would allow us to reference these three tools in the settings page. It also meant that the tools that did have definitions in the toolgroups.ts file would have to reference those definitions instead of the static ones defined in Easel.vue. 

After consulting Dr. Dickinson and Dr. Dulimarta, we determined that the best course of action would be to refactor this pre-existing system so that it would work with the new feature instead of rebuilding a new system from the ground up. 

We started by altering the ToolButton type to allow for some of the required variables from the ShortcutIcon (the previous vue component & type used for displaying shortcut tools) as optional parameters. We then converted the three tools that were not defined in toolgroups.ts into ToolButton types and saved them in toolgroups.ts. The functions that defined the tool functionality in Easel.vue were then moved into toolgroups.ts as _clickfunc_’s. 

We then altered the ShortcutIcon vue component so that it would change the system’s ActionMode if the button didn’t have a clickfunc. References to these tools in toolgroups.ts were then put in place of the static definitions in Easel.vue, and the system was then able to function with any tool that had been defined in toolgroups.ts. There were also a number of other small bugs/fixes that were worked on during development, like adding English definitions for the three tools in the localization file and making sure that the code referencing each tool’s icon in ShortcutIcon.vue was properly calling the correct icon.

## Displaying Tools
The process of displaying the user’s favorite tools is relatively similar between the settings page and the main editing window. Both Easel.vue and Settings.vue have four main lists: userFavoriteTools, defaultToolNames, displayedFavoriteTools, and allToolsList. 

When the page first loads, we build an allToolsList of FavoriteTool type that contains all tools in the toolDictionary. In Easel, we do this so that we can store references to these tools in the displayedFavoriteTools list and update tools in allToolsList whenever the state of a tool changes (e.x: One tool becomes available to use only after you have used another tool) so that those changes appear in the displayedFavoriteTools list. In Settings, we do this because it makes it easier to just pull already existing FavoriteTool objects into userFavoriteTools and defaultTools.

When we pull the user’s favorite tools from the Firestore database, we store the string in a favoriteTools string variable. When this variable is updated, we rebuild the userFavoriteTools list by parsing the string into a 2D array and saving all matching tools in allToolsList to their corresponding index in userFavoriteTools. We then rebuild displayedFavoriteTools to include the default tools from defaultToolNames (in a similar way to how we create userFavoriteTools) as well as the tools in userFavoriteTools.

While creating references to allToolsList inside displayedFavoriteTools is desirable in Easel.vue, it is not in settings since allToolsList is used as the master list that users can select tools from and save to displayedToolsList. Tools in settings have a disabled property that prevents users from moving them from one list to another, and thus this would create an issue where users would not be able to move a tool from the master list into a corner because it is already in that corner, but we still want to be able to take that tool out of the corner. 

## Repository Organization and Management

Our GitHub repository was created as a fork of the original repository that holds the code for Spherical Easel. After a forked repo was created, we broke out tasks into their own branch, depending on where it was involved. Examples included back-end development work placed in Favorites-Backend branch and restructuring and redesigning the menu system within Settings-Refactor. As components were completed, they were then merged into our testing branch. This was used to ensure no merge conflicts or testing issues arose before adding it to the main branch. Once everything was clear, we merged testing into our main branch. After that point, we then created a pull request to rebase the original repo with our changes. 



## Domain Research

Given that none of the three of us have experience with web development, there were a lot of new technologies that we had to take the time to learn. These technologies included the languages used, the libraries required, the framework that's been implemented, and learning the established codebase.

#### Typescript
Typescript, while heavily based on Javascript, implements class and object structures, unlike JS. Luckily, some of the experience with Object-Oriented development throughout our time at GVSU allowed us to quickly and effectively pick up the language.

#### Vue.js
Similar to React, Vue.js is a library of front-end features that allow the user to quickly and effectively implement complex functionality without having to build it from the ground up. None of us having experience with web development made this topic a bit more difficult to understand as none of us were really aware of what the web app development process entailed.


#### Vuetify
Vuetify is a framework that encapsulates Vue.js, meaning that one must understand Vue to have a chance of understanding Vuetify. The framework also builds upon the already verbose standard toolset of Vue, allowing for even more control over the front-end design than other platforms natively support.

#### The Codebase
This project as a whole has been worked on by several different capstone groups over the better part of a decade. To be able to effectively develop in an already established environment, it is important to understand what the code relating to your changes does. This is akin to a group working on a paper where one member may get away with writing their portion without really looking at the rest of the paper, but it becomes less cohesive with the rest of the work.


## Areas of Technical Growth

#### Evan
I believe that I learned a significant about web development, group management, and communication. Going into the project, I had absolutely no experience with web development in any way whatsoever. I signed up for the project because I enjoyed math, had Dr. Dickinson for some classes in the past, and was interested in learning more about web development. While the tasks we worked on didn’t have much to do with mathematics, I did get to work with Dr. Dickinson on some problems and learned a tremendous amount about web development. It was also interesting working on an already existing code base. It took a long time to start to understand how and why things were set up the way they were since it was hard to distinguish between if something was written a specific way out of preference or out of necessity because of how web-based development works. This dilemma is a keystone in software development; Not understanding how something works, and then figuring out how it does work is what software developers are paid to do, so I’m glad I was able to get some hands-on real-world experience before graduating. I also learned a significant amount about group management and communication. If a group has no direction, then nothing will get done. I worked on communicating deadlines and organizing multiple weekly meetings, along with sending many reminders and managing individual's tasks in ZenHub. I would also lead meetings within the group and would cover what work had been completed with Dr. Dickinson and Dr. Dulimarta during our weekly Monday morning meetings.


#### Lucas
My competency with web development and asynchronous programming definitely improved thanks to the work completed. I went into this project with absolutely no experience with web development, but now feel proficient enough to build my own web apps outside of this project. Although it was also difficult at times, this project really helped with my teamwork capabilities. Given that I also knew that the work I did here would be viewed by future developers, this really honed my skill of making long-lasting code along with sharpening my ability to question if the code I implemented will be useful down the line.


#### Steven
Going into this project, I had no clue about how to work with web development or the languages for it. From learning about JavaScript, and all the other languages that come with web development, I believe this alone has made me a better programmer. Also, working with a project that had already been created and running while adding features to it has also widened my knowledge in terms of collaborative skills and planning. My knowledge and competency in graphical user interface development had also been improved substantially. I had never worked with a library to improve the functionality of a website before so being able to use Vuetify and VueJS in a project has made my growth as a programmer much better.



## Software Engineering Code of Ethics and Professional Practice
Principle 1: PUBLIC

_1.01 Accept Full Responsibility for their own work._

We recognized the contributions of each team member for every sprint, mainly by tracking their commits on GitHub.

Principle 3: PRODUCT

_3.02 Ensure proper and achievable goals and objectives for any project on which they work or propose._

Using ZenHub our team was able to assign objectives and goals as a team at the beginning of every sprint. We also met together as a team twice a week and once a week with the client to ensure the goals and objectives we assigned to each other were achievable and manageable. 

_3.08 Ensure that specifications for software on which they work have been well documented, satisfy the users' requirements and have the appropriate approvals._

During our time working together on this project, we were able to coordinate directly with the client and be able to satisfy certain requirements with their approval. All work for the project had been documented and logged with ZenHub and was shown beforehand with the client to ensure a safe and satisfactory running application.

Principle 7: COLLEAGUES

_7.04 Review the work of others in an objective, candid, and properly-documented way._

All of the work we carried out in dealing with functionality and refactoring was reviewed by all team members. Five peer evaluations were also completed for each team member reviewing the progress and or completion of the work we individually had done

Principle 8: SELF

_8.06 Improve their knowledge of this Code, its interpretation, and its application to their work._

All members of the group took the time to interact and evaluate the code of the project before having the chance to work directly with it. Our first week was dedicated to understanding the code in a broader sense in terms of how it worked and why it functioned the way it did. All of the team members learned the languages and types of libraries to understand the project in a wider viewing angle.




## Teamwork Reflection
#### Evan
I experimented a lot throughout the semester to try and find what worked with our group. We started the semester out by having a weekly meeting with Dr. Dickinson and Dr. Dulimarta every Monday morning and then having another meeting on Tuesday night where we would regroup and go over what we needed to accomplish for the week. I quickly learned that we would need more meetings throughout the week to make sure we could check in with everyone and see how we were doing. After a few weeks, we started having meetings Friday night and Sunday night so that we could check in before the weekend and then regroup before our Monday meetings. We also started out by individually assigning people tasks, but I felt that we were more productive when having multiple people assigned to a single task. This meant that we also started doing paired programming throughout the week for a hand full of tasks. This worked very well in some cases. Overall, our group struggled significantly with getting tasks done. I was required to take over a large portion of the tasks so that we could get things done and as on time as possible. In hindsight, I believe that I could have been a little more heavy-handed with my approach to making sure work was getting done, instead of taking on all the work so that it gets done. It is even more clear to me now that all group members have strengths and weaknesses, and it’s important to be able to see what those are so that we can play to them.

#### Lucas
As a group, things never felt as though they were ever truly even for me. There were times when I would struggle with something and would receive no help when I reached out. I'm also at fault for not providing that help when someone asked for it. I, unfortunately, feel like this led to a lot of resentment between us. Personally, and I notated this in my capstone intro survey, I know that I struggle with not being in a rigid system especially if I am working on something I am not really passionate about. I feel as though that negatively impacted our teamwork as I couldn't effectively communicate what I needed to be successful nor could I find a driving force to complete the work at times. Toward the end of the semester, however, it felt as though we started to finally understand how to work with one another and made some really great strides in progress.

#### Steven
I have concluded after completing tasks for this project that working with web development is not for me. It is a hard subject to learn in terms of coding and how things work. I felt at times that my teammates were a little more knowledgeable than I was in terms of technical knowledge and overall concepts about the project and at times I felt left in those discussions with the project owners. I also think that because I struggled with simple errors and bugs with the programming that my teammates had sometimes thought I could not complete the tasks or was just stalling when I genuinely had no idea how to do something. Because of that some team members had to complete more than they anticipated which has made me very uneasy since it was clearly my fault they are having to do more. Time management was also a big issue for me because of workload in other classes. Because it is my last year of school, I struggled immensely with wanting to just be done with school and move on with life. Issues also arose during the project which I felt impacted my performance. Classwork and project work were conflicting a lot which caused me to miss some meetings and get things completed. 


## Conclusion
In conclusion, our team has made progress in enhancing the Spherical Easel web application by adding new functionality and improving existing features, thereby making it a more powerful and versatile tool for users to explore spherical geometry.
One of our key achievements was transforming the previous static implementation of shortcut tools into a dynamic version, allowing users to update their preferred tools via the Settings menu. To accomplish this, we made critical modifications to the Settings page by creating a menu system that facilitated tool selection and allowed users to customize their experience. This dynamic system was designed to cater to different users' preferences and enable seamless interaction with various tools within the application.

In order to store user preferences, we created a new field within the Firebase collection to store information about the user's selected tools and implemented a system to retrieve, decode, and convert this data into a usable format displayed on the screen for the user. By leveraging Firebase's capabilities, we ensured that user preferences were consistently saved and retrieved, providing a personalized experience for each user.
Moreover, we refactored the pre-existing system for introducing tool shortcuts in the main view window. This required reorganizing the tool storage by redesigning the way tools were organized in the application, transitioning from a group-based organization to a one-dimensional dictionary with a group parameter. This new approach facilitated easier searching for specific tools that users set as their favorites. We also modified how the tools were displayed in both the Easel and Settings views, ensuring compatibility with all possible tools in the application and creating a seamless user experience.

Throughout the project, our team members successfully learned and adapted to new technologies and development practices, such as interfacing with Firebase for backend services and effectively organizing our GitHub repository for efficient collaboration. We followed a structured approach to project management, dividing tasks into branches to ensure compatibility and avoid conflicts.
Our contributions to the Spherical Easel web application have made it more user-friendly, customizable, and versatile, enhancing its value as a tool for spherical geometry education and exploration. As a result, users can now tailor their experience to their specific needs and preferences, making the application more accessible and engaging.

Looking forward, our work on the Spherical Easel web application has continued the process of laying the foundation for future enhancements and expansion. By embracing an iterative development process and continuously refining features based on user feedback, the application can continue to evolve and grow, further solidifying its position as a valuable tool in education.

