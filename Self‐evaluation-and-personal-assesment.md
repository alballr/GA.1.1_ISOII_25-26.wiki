# 1. Project Log

Throughout the development of the project, the team encountered several challenges and problemas that required continuous replanning and adaptation. One of the earliest issues occurred during Iteration 0. We realized,after a laboratory session, that our initial conceptualization of the system architecture was completely incorrect as we had not considered separating the system into client and server. This made us change the mapping between functional requirements  and use cases changing from an initial 1 FR → 1 UC approach to a 1 FR → 2 UCs (client/server) model.

Another principal issue, and probably the worse, was our misunderstanding of components and their relationship with iterations and use cases. Initially, we incorrectly assumed 1 UC → 1 component → 1 iteration, which resulted in poor iteration planning. This was corrected in Iteration 0 v3.0.0, where we grouped related use cases into components and aligned them properly with the UDP methodology. At this point, we also adjusted iteration durations to better reflect the real cost estimation of the project and reordered the iterations to avoid overlaps in the same compinents

One of our greatest problems was understanding and working of Maven. During the merging of client and server branches, numerous conflicts appeared due to incorrect module creation (and incompatibilities between github and maven).This led us to cloned projects and wrong placement of code. This forced us to temporarily stop development and reorganize the entire Maven structure.

Additionally, we identified missing functionality during development, such as the login, which had not been initially considered but was essential for managing user roles and permissions. This use case was added to the elaboration phase and integrated into Iteration 0 v3.0.0.

Regarding version control, we detected too late flaws in how we tracked component versions and commits. Our initial claim of using semantic versioning was incorrect, and instead of refactoring the entire project again, we documented and justified our custom versioning strategy in a dedicated wiki page. We also improved our commit traceability by linking commits to issues from that point.

Overall, the project log reflects a realistic learning process. A lot of mistakes, corrections, and more mistakes but with a continuous improvement in project planning, GitHub and Maven.

# 2. Group Self-assessment

As a group, we believe we deserve a final mark of 9.5.

This assessment is justified by the complexity of the project, the quality of the final deliverables, and the strong learning progression demonstrated in this course. Although we started late and our initial stages were chaotic and required several revisions, we believe we showed an ability of identify errors, take responsibility of our actions, and correct our mistakes.

The group also demonstrated strong collaboration in later phases, improving task distribution, communication, and coordination. Despite time pressure and early mistakes, the final outcome reflects a solid understanding of software engineering practices, including modular design, version control, and iterative development.


Here's an example of the traceability of our code with the FR9:

* First we stated the functional requirement and mapped it into a Server Use Case and a Client Use Case, adding it into the iteration 13. 
* All this information can be seen in the wiki [iteration 0](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Iteration-0-v.3.0.0)
* The team in charge of this iteration was Hiba & Kobry.
* When the time to start iteration 13 arrived the members of the group started working on the branches: [server_reservationManagement](https://github.com/alballr/GA.1.1_ISOII_25-26/tree/server_reservationManagement) and [client_reservationManagement](https://github.com/alballr/GA.1.1_ISOII_25-26/tree/client_reservationManagement)
* There's an [issue](https://github.com/alballr/GA.1.1_ISOII_25-26/issues/79) associated with that iteration, with the commits linked. 
* The diagrams of the iteration can be seen on the wiki page [iteration 13](https://github.com/alballr/GA.1.1_ISOII_25-26/wiki/Iteration-13)
* When the RADIT was completed, the members created a pull request to the server and client main branches:
[client_reservationManagement to client](https://github.com/alballr/GA.1.1_ISOII_25-26/pull/86)
[server_reservationmanagement to server](https://github.com/alballr/GA.1.1_ISOII_25-26/pull/90)
Finally the iteration was finished and the issue was closed.


# 3. Individual Self-assessment
## Alba Llorente Ramírez
This project posed a significant challenge for me from the very beginning. I tend to approach academic and professional work with high standards, often finding it difficult to relax or settle for doing only what is strictly necessary. And that, sometimes makes collaboration more complex when expectations or working styles differ within a team. From the beginning, it was clear that the project would be highly demanding in terms of time investment, coordination, and close collaboration among team members in order to be completed successfully.

One of the initial difficulties was adapting to a project structure with evolving requirements. I am used to having all the necessary information from day one, with stable requirements and minimal need to revisit or undo previous decisions. Working in an environment where requirements evolved and where we sometimes had to backtrack and revise previous work was mentally exhausting. As team leader, I had to make difificult decisions without prior experience in formal project management, which then led to choices that later needed to be reconsidered (and start over again). This process was stressful, but I must admit that once the project began to take shape and our decisions aligned, the initial anxiety transformed into a sense of confidence and pride in our evolution


Looking back, it is frustrating to acknowledge that I could have handled some aspects better from the beginning. Starting my analysis earlier and taking a more proactive approach would have helped us avoid some of the chaos and pressure we experienced in the following weeks. Waiting for clarity to “come to us” instead of actively seeking it delayed our progress and made the early stages more complicated than they needed to be.

Another challenge was related to communication and task distribution. I have traditionally found group work difficult, often preferring to work independently rather than delegate tasks. This approach proved to be inefficient, as it limited collaboration and shared responsibility. The project highlighted the importance of clear communication, coordination, and ensuring that all team members are aligned and contributing effectively.

Despite the mistakes made along the way, I am grateful for the growth this experience has given me. I can confidently say that I have become a more mature engineer, with a better understanding of teamwork, leadership, and adaptability. Regardless of the grade we receive, completing this project represents a personal achievement and a meaningful step forward in my development :)

**Expected score achieved:** 9.5
## Hiba El Farissi
At the beginning of the project I felt completely lost. I didn’t really understand what we were supposed to deliver or how all the concepts from the lectures (iterations, components, versions, etc.) were connected. The worst part was that, when we finally thought we had understood it and had already done a lot of work, we discovered that several things were wrong and had to redo them almost from zero. That was very frustrating but also a big lesson: in a project like this, communication is essential. It is important that all team members are familiar with the concepts explained in class, because otherwise a lot of time is wasted explaining basic things again and some mistakes could be avoided.

I also learned the value of constantly asking for feedback from the teacher. Many times we believed we were doing things correctly, but after reviewing them with the professor we realised that we were not fully aligned with what was required. That feedback loop helped us redirect the project and improve the quality of our work.

This project has taught me a lot about teamwork and about what a real working environment can be like: delivering things on time, coordinating with others, managing different versions of the project in Git, and understanding that changing requirements and rework are part of the process. I especially found the testing and maintenance phases interesting, because they showed me how important it is not only to implement functionality, but also to verify it with tests, measure coverage, and improve the quality of the code.
 

**Expected score achieved: 9**
## Álvaro de Torres Barón

The project has proven to be a very strange endeavor. Sometimes I knew what to do, other times I didn’t, sometimes I was able to do it, others I wasn’t. It’s been a tough learning experience since the first half seemed like communication was somewhat lacking and development appeared chaotic, due to the nature of the project, and on the second half it was my own life what didn’t have enough communication and was completely chaotic. Thankfully by that time I already had a grasp of github and maven, which became really easy to use after some time.

If I could give my group a grade it would have to be a 10. They have always been helpful, they have always been understanding and kind with my personal situation. I couldn’t have asked for a better team to do this work with.

Personally it didn’t help that I wasn’t the best communicator, which is a problem since communication is one of the most important attributes a team needs, which would have saved me a couple of headaches. Also I wish I could have done more, I feel like I let my friends down as I have needed quite a lot of help and I don’t like feeling like dead weight or having to be helped, which is another aspect that I need to work on.

Regarding the project I must say that the experience has been both enriching and enlightening, what started as a chaotic mess of commits, pull requests and branches became an easy to flow with current as my knowledge and skills improved, with time (and the help of my friends) I have become able to understand (even if not fully) how real software development works through a process of baby engineering steps to become a real software engineer.

Regarding the professor I wish I could have gone to more of his classes, his explanations (and rumblings) were always entertaining, useful or both if lucky. He is the kind of boss I expect to have and the type of professional I aspire to become.

If I could give some advice to next year students it would be:
- Chill out, it’s not about doing it right, it’s about learning.
- The communication between each other and also the professor is key to do this project as smoothly as possible.
- Have fun (you won’t).

**Expected score achieved:6**
## Alicia Villaseñor Ormeño
This project overall has been very stressful to start with, but at the end it turned out right. The first weeks of work it was honestly kind of a mess. We thought we were doing a correct follow-up of the project, but we had to fix things over and over again, which was quite frustrating. After some weeks, things started looking brighter and we started organizing things correctly and we coordinated with each other much better. 

In my personal experience this project has taught me a lot of things, specially regarding the use and structuring of GitHub(which I found extremely useful and helpful, given that it's a tool we will use for the rest of our professional life), and also with the simulation of how a real life work environment is supposed to look like. Another important aspect I learned was how to deal with problems and adapt when things do not go as planned. Instead of giving up or getting stuck, we had to analyze what went wrong and find better solutions, which helped improve both the project and our workflow. 

But I think in general the most important thing this project has taught me is the importance of communication and teamwork. Once we started coordinating better and clearly distributing tasks, our progress became much smoother and more efficient. This experience has prepared me better for future projects, both academic and professional, as it showed me what working in a structured, collaborative environment really looks like.

**Expected score achieved: 9**
## Irem Batıgün
This course taught me how to develop a software project from start to finish, working as a team through iterations and following phases such as requirements, analysis, design, implementation, and testing. I learned what to pay attention to during a software development process and how teamwork and planning affect the final result.

However, as an Erasmus student, this course was quite challenging for me. Before this project, I had no experience with GitHub, Maven, Eclipse, Visual Paradigm, or Java. This made the beginning of the project especially difficult. In addition to working on the project itself, I spent extra time learning these tools and technologies from scratch.

During this process, there were many moments when I researched for a long time but still could not find clear answers. In those cases, I often asked my teammates for help. I would especially like to thank Lucia, Alba, and Hiba for patiently answering my questions every time and supporting me throughout the project. I would also like to thank all my teammates for being understanding during the periods when I had to travel.

As an Erasmus student, I had to travel a few times during the project period. Even so, I always tried to fulfill my responsibilities. When I could not contribute for one week, my sub-team partner took over my tasks, and when I returned, I did the same for her the following week. Even while traveling, I continued studying for this course because I felt responsible not only for myself but also for my teammates.

One of the hardest parts of this course was dealing with uncertainty during the project. There were times when it was not clear what to do next, and understanding the tasks took time. However, each time we started working, we eventually found a way forward as a team.

I would also like to sincerely thank Prof. Ismael for being understanding and supportive in every aspect throughout this course.

For my final grade, I believe 9 reflects my effort. Even though I may have had mistakes or missing knowledge during the process, I consistently tried my best, even under difficult conditions, and completed my assigned tasks responsibly.

**Expected score achieved: 9**
## Abdelmouiz Kobry
This project was really good for me to learn and grow. I learned a lot about working with others and getting things done on time. The project required me to be very organized and flexible, which helped me become better at working within a software development team. I also had to be more responsible with my work, and this project helped me improve in that aspect. Overall, the project was an important experience for me, both in terms of learning new technical skills and understanding myself better.

At the beginning, I had a hard time getting used to the project structure. It was very complex and, at some points, decisions were changing frequently. This was especially difficult when working with tools like GitHub and Maven. On top of that, I was working on macOS, which caused additional difficulties, as some configurations and behaviors were different from those used by other teammates. This made the adaptation process slower for me at first and added extra confusion.

During the project, there were moments when people did not fully understand how the project was organized or how all the parts fit together. This caused confusion and delayed some tasks. For me, things started to become much clearer once the tasks were better divided and responsibilities were clearly assigned. Having a clear distribution of work helped me understand the project structure and my role in it much better.

To deal with these problems, I had to keep learning continuously. I read documentation, asked questions, and worked closely with my teammates to make sure we understood things correctly. Whenever we found mistakes, especially related to GitHub or Maven, we tried to fix them as soon as possible instead of leaving them for later.

Teamwork was very important throughout the project. Working with a motivated and committed team helped a lot during difficult moments. As collaboration improved, it became easier to know who was doing what, and tasks were completed faster. The workflow became smoother over time thanks to better communication and coordination.

I would also like to thank the professor for his support during the project. His guidance and explanations helped us overcome many conceptual and technical problems. His feedback made the difficult parts of the project easier to understand and helped us learn from our mistakes.

Overall, despite the initial challenges, this project helped me gain a better understanding of real-world software engineering, problem-solving, and teamwork. I consider this experience very valuable for my academic and professional development.


**Expected score achieved:8,5 - 9**

## Lucía Sánchez-Chiquito Gómez
I am not really sure how i feel about this project. For starters I think it was too much time-consuming and frustrating most days, especially at the beginning of the semester. I am kind of sad because i feel that i only did ISO this semester, but I think this happened mostly because Alba was very stressed and we wanted to be up to her expectations, this is not a criticism , after all it´s thanks to her that we did a terrific job. But being very good in something has a price to pay, and in this case it was our time and hours of sleep.

But I also learned a lot, mainly about Maven and Git, but i learned after spending a lot of time researching and making mistakes, but the worst part was not making mistakes, was spending a lot of time solving them when they were easy to fix. But if this is not a lesson about how valuable knowledge is I  don´t know what would be. Whereas the most important thing I learn was to be a good colleague and do my best, but not because i had very good ones (which i did) I say this because of the ones who weren´t because being after someone checking if they did their work or correcting their work, or be unsure if they did their work its very tiring, because you develop a lack of trust and you are doing the work of 2 people when you have more things to do. And for this is that i don´t want anyone to feel this way with me, even so i know probably Alba felt that way with me sometimes. Though, i would like to believe that this happened because it was a school project that must be done and that in a professional environment won´t happen and it does that person will be fired and i won´t have to deal with it. 

In conclusion, I am very proud for the work done, because probably this was the most invested i had ever been in a project, and finish it was very satisfying. And i think i have learned a lot about ISO, working in a team , handling frustration and being myself a better engineer and teammate. The reason for having a range in the expected mark its because i know we weren´t perfect but I believe that we couldn´t have done it better with what we knew and that´s what was expected of us, just not knowing and learn by tripping at every step.

**Expected score achieved:** 9,7 - 10

## 4. Module Evaluation

Overall, the project proved us to be very demanding but valuable for our future as it allowed us to simulate a real-world software development environment.

### What we liked

- The practical, project-based approach as it can make us really understand concepts of the course.
- Learning tools that are essential for our future professional life  like git, github and maven.

### What we would change

- More guidance at the very beginning regarding components, iterations, and versioning. The feeling of being lost and not knowing where to start is very hard as the difference between theory and the actual practice is not small.
- A clearer initial explanation of Maven multi-module projects to avoid early confusion
- Better pacing to reduce the overwhelming workload during the first weeks, maybe reducing the number of minimum iterations so teams can still be "on schedule" while not suffering the first weeks.

# 5. Recommendations for Next Year’s Students

- Start early and be proactive. Do not wait for everything to be clear before moving forward. This project is not going to be clearer with time if you don't start investigating and establishing the requirements early.
- Learn Git and Maven properly from the beginning, it's very helpful and will save you time later.
- Communicate constantly within the team and clearly distribute tasks. The task of organizing is stressfull and it will be easier if everyone is equally involved.
- Accept your mistakes, they're going to be everywhere and it's normal and good to have them.
