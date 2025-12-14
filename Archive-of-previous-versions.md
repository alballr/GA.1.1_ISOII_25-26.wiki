On this page, you will find all the discarded drafts of the project. It is intended to serve as an informative record of the changes we made and the decisions that had to be revised or corrected along the way.

> [!IMPORTANT] 
> Older versions are listed in the table of contents and are not visible upon entering the wiki to avoid confusing team members. You must click the dropdown menu to view them. 
***

# Iteration 0 v1.0.0 -> v2.0.0
After a laboratory session, we realized that we had been approaching the project from an incorrect perspective. In particular, we had not considered the possibility of dividing the system into client and server components, which also impacts the project's branching strategy.

We also had to reconsider the mapping of functional requirements to use cases, deciding that each functional requirement should now be mapped to two use cases — one for the client and one for the server — instead of the initial 1 FR → 1 UC mapping we had previously formulated.
In addition at first we included all the Use Cases and we did not organize properly the iterations (and the use cases implemented in each iteration)

**Original draft:** [Iteration 0 version 1](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Iteration-0-v.1.0.0)

# Branch architecture v.1.0.0 -> v2.0.0
We realized we didn't have to make branches regarding the working groups. We decided to make client and server branches and from there we will make branches for each component. We also decided to change the nomenclature of the namings.

**Original draft:** [Branch architecture v.1.0.0](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Branch-Architecture-v.1.0.0)

# Iteration 0 v2.0.0 -> v3.0.0 [13/11/25]
On 13/11 in class we realized several problems with previous planning:
-First we didnt understood before the concept of component and how it matched with the iterations and the use cases, therefore we applied 1UC -> 1 component -> 1 iteration
We now realize that was wrong so we decided to group similar use cases in components. For each component we decided to create a maven module for each of the parent projects (client and server). In addition, this time we added a table with the different versions of the components after each iteration that affects them.

Another problem is that for simplification we estimated the iterations similarly so they all fitted into one week's work. We now realize this isn't the correct approach for our development methodology UDP, that as well didn't match the cost estimation we did for the project so we decided to change that in order to fit better the UDP methodology. 

**Original draft:** [Iteration 0 version 2](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Iteration-0-v.2.0.0)

# Maven Structure and more about Iteration 0 v3.0.0 [17/11/25]

After trying to merge the work done on the branches during this iterations with the client and server this friday, we realized that our previous knowledge of maven was wrong and we had a lot  of conflicts in our pull requests. Because of that we had to pause our workflow and Lucia, as the maven expert expend extra work hours (that will be remunerated as such) with the assistance of the leader Alba reviewing Maven and deciding with approach to follow for solving our conflicts. With that we reached the following conclusions:

First, as we were trying to fit in the schedules established we rushed the team and they were confused about how and where should they create the maven modules, therefore the included the code in the src of the parent projects. That way when asking for a pull request all the code appeared on the same  directories and conflicts appeared.

Our way to solve that was to reorganize the code and create the modules on the client and server branches as well as preparing a good explanation for the team for Tuesday's meeting.

 Also, to reutilize the components between the clients but making sure the different roles are respected, we decided to only include in the maven modules of each component the persistence and domain of its functionalities. The interfaces will be in new modules, each with the UI for each type of client. These modules will use the functional modules.

A new Use Case that we didn't take into account first was added, that is the "login" UC, necessary for managing the different types of users and their permission. This was added to the elaboration phase and will be implemented by Irem and Lucia's team. This new use case will be added to the [iteration 0 v3.0.0](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Iteration-0-v.3.0.0) as we haven't finished the new version yet.

We as well took into account the professor's tip on how to work with the vpp files. For that we will work on individual vpps every iteration (a copy of the previous iteration of the same component vpp file) After the iteration, when we do the pull request, the content of this vpp will be added to the global vpp with the information of all the components.

# New iteration 0 modification [26/11/2025]
When formalising and redefining the hour imputation excel table we realized that the leader of the group hours wasn't being included, but her work coordinating  the work of the other team members and managing the project is also important and should be added to the cost of the project. Therefore that was added to [iteration 0 v3.0.0](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Iteration-0-v.3.0.0) as part of the total cost. The time and cost regarding reunions was also added.

# Version control addition [3-12-25]
During the revision of the project we noticed some fails in our project management and decided to add a new page [version control](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Version-control) to fix them. First we had an incorrect approach in our way to visualize the component versions in our project so we had to create a new table in which we established in which version of each component each functional requirement was implemented. Still, most of our project currently keeps that vision of focusing on the iterations (like in the vpps names or diagrams names) we understand that that was not the best approach but due to the limited time we had we decided to keep working using it.

In addition our vision on versioning was also wrong, we said that we were using semantic versioning before but that is incorrect. We now understand what its semantic versioning and how our approach is different from it. As it would be difficult to change everything now we decided with the professor that the best solution was to keep our versioning system and explain it in this new page so it stays written why and how we change the version of each component along the progress of the project.

Not related to this topic, we also realized we weren't tracking correctly the commits before as we weren't including them in the comments of the issues of each iteration. It would be very time-consuming to do so now so we decided to just start doing that from now on instead of changing the past.