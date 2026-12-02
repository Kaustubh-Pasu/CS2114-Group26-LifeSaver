	
**What changed from the spec, and why?**
---

Nothing much changed from the spec, but there were minor changes of data structures types from the design to actual code (i.e. Singly linked queue -> Double Ended Queue) 
We weren't able to meet the MVP using the singly linked queue, and those features needed to be double ended queue, which we missed when planning the spec.


**What does “separation of concerns” mean to you after this project?**
---
Separation of tasks and responsibilities means each person can split workloads accordingly with their abilities and interests. But it also means communication and teamwork becomes more crucial. 
This may vary and have different meanings on how you split the work. In my previous projects, we divided workload by phases: design, completing methods, testing, bug fixes. And after one person finishes the previous part, the next person takes over to the next phase. In this case, it was more important to communicate when handing over your work to the next person and discussing what you did at your phase, and what the next person should work onto that. 
However, for this project, we split the work per file. Each person is responsible for one or two files, and the test classes for their assigned classes. In this case, communication focuses more on integrating each files and assuring they all fit and work as one package. Pros of this method was that each person can work simultaneously and don't need to wait till the person ahead of me to finish their phase. 
However, cons would be when more than one person is fixing their file and someone else pushes their file on the repository, person working with the previous version have to write the code all over according to the new version of the other files. You would have to communicate with your teammates that you are working on a file to prevent these accidents. 
Whatever attribution style your team chooses, it is important to communicate with your teammates for the separation should be limited to concerns and workload, not the whole project. 

**Where did keeping the model and view apart pay off?**
---
For our project, separating the model and the view provides a potential for the view to be modified with better visibility, or choose to show or hide information, while the information is still held at the model. 
Especially our project handles sensitive information of patients, and right now it is intended to be used by managing waiting recipients and matching them with donors. In the future, we can hide certain information and develop the application to be used by different users who should not have access to sensitive information but use it for research purposes, for example. 

**What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?**
---
It was designed more towards the actual use for organ recipient managing purposes by adding features that would be actually helpful in real situations. We added two major features: one was estimating a wait time for the certain organ, and the other was implementing RH blood type. Having a second chance to develop a prototype gave us more flexibility to think about the real users and the features they would need. If we started all over, I would have added a way to import a database with the recipient data filled, since there are 100,000 recipients waiting for a donor organ each year in America. 

**Where did MVC feel like overhead, and how did you handle it?**
---
One of our goals was to implement a feature that displayed average waiting time for the donor. We imported java.time.Duration to use real time. However, since it uses real time, testing time that goes over 5 minutes were tricky. We solved this by implementing a class FakeTime and test longer times like days instantly. 

**How did your approach to using GenAI shift across all three projects? (Draw on your GenAI notes from each deliverable.)**
---
At first I used genAI to fix bugs, getting help for how to implement features intended. Later, I used them for more smaller purposes, such as finding string method uses, importing API needed, etc. Those helped me save more time compared to searching on google and finding for solutions from various sources that pop up through searching. 
