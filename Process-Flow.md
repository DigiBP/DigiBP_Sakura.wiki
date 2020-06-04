# Recruitment Assistant

You can find a demo video of our process, here [Sakura Demo Video](https://drive.google.com/drive/folders/1Ebxf5ByZlBqTvfQZZZwCPu6j0LsJkb_o?usp=sharing)

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Process%20Flow.png)

The process begins in Camunda when a user clicks the start process button...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Start%20Recruitment.png)

The user then carries out the user task by clicking the link and filling out the Google Form with their desired newly created role.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Task1-Create%20a%20role.png)
![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Google%20Form.png)

Which is connected to a Google Sheet...
https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Google%20Sheet%20-%20New%20Role.png

## In the meantime...
Conversational Chatbot provides a personalized experience for every single applicant. Employing a predefined list of questions, RecruitmentAssistant is collecting basic candidate information. They can screen candidates through questions about their experience, skills, and qualifications. Using RecruitmentAssistant allows recruiters to save time from routine work and repetitive tasks, giving them more time for proactive sourcing, and doing more value-added tasks. Chatbot responds immediately to queries, also answers multiple questions without any sign of impatience and fatigue. This gives an excellent user experience to candidates as their questions are answered quickly. The following image shows how the RecruitmentAssistant captures candidate information:

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Capture2.JPG)

## Integration of DialogFlow Chatbot with Google Sheet 

To capture basic information of the candidate from RecruitmentAssistant to the google sheet requires Integromat API. In the Integromat RecruitmentAssistant scenario custom webhook captures information from Dialogflow instance and then adds and updates the rows in the Google Sheet. The following image shows the Integromat scenario.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Capture11.JPG)

The following image shows the candidate's information captured from the Dialogflow RecruitmentAssistant in Google Sheet.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Capture3.JPG)

The sheet is available [here](https://docs.google.com/spreadsheets/d/12YLb08DBI6vxIgrXpuvbe7dlthDZMRZcWsU1oKU8EQM/edit?usp=sharing)

At this point, a score is devised based on how closely the skills of a candidate (which have been broken up from their commas)...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Scoring.png)

match those of the matching role created by the line manager or HR-assistant.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Matching.png)

Simultaneously this Integromat is triggered and moves candidates into 2 separate sheets, our first filtering.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Scen1%20-%20Filtering.png)

Candidates with scores of higher than 4 are automatically filtered out and receive an email notification that their application has been rejected. Everyone with a score of 4 or higher proceeds to the next stage and will make it at the very least to the first telephone interview stage.

When the next service task triggers, it starts an Integromat scenario that brings the next viable candidate through the system.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/2.Fetch%20Candidates%20for%20Interview.png)
The evidence of the candidate info being pulled can be seen in the show candidate user task...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Show%20Candidate%20User.png)

Users with a high-score such as the above candidate, skip past the telephone interview stage and are invited for an interview...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/High%20Scor.png)

The service task along the above path triggers the following Integromat scenario...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/6.%20Interview%20Invites.png)

Which triggers an email...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Invite.png)

## Unsuccessful
If the candidate is rejected at any point during the process, like during the in-person interview here:

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/user%20-%20failed%20interview.png)

They will receive a rejection email...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Rejection%20email.png)

which is carried out by an Integromat scenario...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Integro-rejection.png)

## The search continues
The process is reactivated by the line manager or HR rep, and the process begins again, and the service task grabs the next viable (and next highest-rated candidate). By appending each processed candidate with an X in the Google Sheet and then filtering out X's at the start of the Integromat scenario, we ensure that no candidate is fetched twice.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/next%20viable%20candidate.png)

This time the candidate (as (s)he has a score higher than 1) has to go through 2 rounds of interviews... 

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/telephone%20process.png)
![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/telephone%20acceptance.png)

This time the candidate has been accepted and makes it past the interview stages and is offered the chance to negotiate a contract, a user task for a member of HR.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/user%20-%20negotiate%20contract.png)

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/HR%20user%20-%20neogtiation.png)

The candidate has, of course, been receiving email updates with his progress...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/email%20collecting.png)

The candidate successfully negotiates a contract, which is entered as a user task and becomes a salary variable...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/salary.png)

In the final service task, an Intergomat scenario is called...

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/7.%20Generate%20contract.png)

Which generates a PDF, based on the declared name and salary. This PDF is then sent as an attachment for the candidate to sign and return.

![](https://github.com/DigiBP/DigiBP_Sakura/blob/master/Documentation/Wiki/Email%20and%20contract.png)

Success, Sakura has a new team member.
