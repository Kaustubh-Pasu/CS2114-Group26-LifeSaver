- What changed from the spec, and why?

One of the biggest changes on my end for the spec was what I actually built. I ended up writing the Recipient despite being planned differently. This was originally planned for Kaustubh to write, but it made more sense for us to split because I wrote stuff in the spec more related to Recipient while Kaustubh was better suited for WaitlistManager. 
For the later revisions, I ended up writing the stretch goal that estimates WaitTime.
We ended up moving the validation logic as well out of Recipient and into the waitlist manager. We changed Node to DLNode (but this was sort of a mistake within the scope and we realized that there was no way to make Node work the way we wanted while staying efficient). 


-What does “separation of concerns” mean to you after this project?
Each person does not own a file, rather each person owns a section of a problem. When I added the WaitTime feature, I wasn't just adding a small tracker to Recipient, I had to modify nearly every single file (which people were actively working on). That means managing GitHub push concerns and other issues and communicating to them the specific changes I made (and thinking about issues they might have before they ask). Separation of tasks, but strong communication so that everyone should be up to date on every feature (because they HAVE to be especially on features that require modifying nearly every file in the project). 


-Where did keeping the model and view apart pay off?
I think it made it easier for multiple people to work on the project at once. One person could complete the view without any working code in the Recipient or vice versa, one person could complete Recipient without a view. It helped us avoid some merge conflict issues since one big file (or even a few big files) weren't controlling everything (Although, merge conflicts are almost bound to happen but we minimized them significantly with a separate model and view). It also made testing significantly easier. 


-What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?
When I first implemented WaitTime, I didn't really have a super clear plan present in my scope. I heavily relied on GenAI for planning out where I would put everything and in turn I didn't communicate as well with my group about its implementation. I think it would've been better if I had clearer concrete goals and had been more clear on EXACTLY what needed to be changed rather than vaguely planning it out. The implementation itself wasn't bad but communication across teams were difficult. 


-Where did MVC feel like overhead, and how did you handle it?
After our intial early prototype build, it could feel incredibly tedious to add ANY feature that wasn't already implemented. The reason is, even a small additional feature needed to adjust several parts of the projects, like an updated menu option or another section on the manager that was checking the input case or some other difficulty in implementing it. Even small features that were needed felt difficult to add even if the features were inherently simply. 


- How did your approach to using GenAI shift across all three projects? (Draw on your GenAI notes from each deliverable.)

Early projects I was somewhat afraid to use GenAI because I have never been in a class that allows it so it was kind of unclear how much was an ethical and reasonable amount to use. I became more comfortable with using it in programming with the project and helping me plan stuff out. I tried to avoid having it just output a huge chunk of code and copy pasting since that would lead to me not really understanding the code and make even more communication issues with my team. I also found that GenAI can be useful for formatting and documentation. I personally haven't used it much for this, but I have seen my team members have some success in using it to format our spec doc (for example) or other documents before submitting so they look clean and easy to read. 
