# WSIE Basic Flow Diagram

[[/images/project-architecture/core-flow-diagram.png|Core Flow Diagram]]

Users will follow this main flow to receive desired restaurant information.
The basic paths an user can take are **Process of Elimination**, **User Preference**, **Both**, and **Surprise Me**.

## Why These Options?
Although there are many different ways to decide on a restaurant, the following options were selected as they appear the most optimal in narrowing down a decision.

### Process of Elimination
Many users may not know what they want; however, they will definitely know what they don't want.
This way, users can narrow down their decision without actually making a true decision. 

### User Preference
Some users may know what they want, thus, the ability to decide on certain cuisines (from a static list) will be given. In the next iteration, the list may be customizable by the user, but at this time the list is limited to a couple cuisines. This option can be used in conjunction with **Process of Elimination** to further narrow the decision.

### Surprise Me
Some users may be feeling adventurous or just want someone else to make the decision for them. Thus a 'random' option was added to appease to said users.