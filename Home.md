# Collaborative Work Tools
- [Github.com/HealthRex](https://Github.com/HealthRex)
  Get access here to the codebase, project and issue tracking tools, and shared Wiki
    - See the Dev Environment section for more details on setting up your local dev environment https://github.com/HealthRex/CDSS/wiki/Dev-Environment-Setup
- [HealthRex.Slack.com](https://HealthRex.Slack.com)
  Get onboard here to facilitate intragroup communication
    - group-meeting: Channel to subscribe to if you will be attending group meetings (time/place/subject announcements)
    - weekly-update: Channel for posting your weekly updates
- [Group Calendar](https://calendar.google.com/calendar/embed?src=stanford.healthrex%40gmail.com&ctz=America%2FLos_Angeles): 
  Publicly accessible to track group meetings, events, log when you will be out-of-town, etc. stanford.healthrex@gmail.com 
- Box (Stanford Medicine)
  Sharing mechanism for most clinical data files
- Google BigQuery
  Converging here for database hosting

# Administrative On-Boarding for New Hires
Checklist of items collated by prior post-doctoral fellows
- I-9 Verification (within 3 days of start date)
- Equipment – Laptop
- Obtain the Stanford University ID (to be collected on Campus)
- School of Medicine (SoM) Badge Access (access to this building)
You probably have given the form to bring to the badging office and you can walk-in or set up an appointment by contacting this email: [DLSecurityServicesAccessOffice@stanfordhealthcare.org](mailto:DLSecurityServicesAccessOffice@stanfordhealthcare.org)
Once you have the School of Medicine badge, bring this to admin (Chris) along with the access form (or to Garrett Joseph, who is the facilities coordinator)
- Register for [Benefits Orientation](https://postdocbenefits.stanford.edu/postdoc-benefits-orientation)
  For J-1 Scholars, complete the [Mandatory Confirmation of Arrival at Stanford](https://bechtel.stanford.edu/arrive-campus/new-scholars-arriving-campus/mandatory-confirmation-arrival-stanford)
- Apply/request for a Social Security number here: https://www.ssa.gov/number-card
- Complete your initial IDP: Your [initial Individual Development Plan (IDP)](https://postdocs.stanford.edu/current-postdocs/navigating-your-individual-development-plan-idp/your-individual-development-plan) meeting helps you set expectations with your faculty sponsor (mentor)
- Sign-up for direct deposit (pay) in[ Axess](https://axess.sahr.stanford.edu/)

# Expectations
- For regular team members contributing 10+ hours per week into our shared goals. If you're putting in <10 hours per week, question whether it's worth the overhead to keep track.
- Regular check-in (generally every 1-2 weeks) with Jonathan or a supervising senior team member. Even if my meeting calendar looks full, you can request and I'll make extra time if you need support. This is much better than not asking for help, and then flailing afterwards.

- If you're unclear what the expectations are, work together to clarify. If we have different ideas of what the expectations are, or if you know what they are and decide not to follow through with them, expect disaster.
- If you're running into roadblocks or challenges in work, that is normal and will be glad if you communicate about them so we can figure out how to resolve them. If you let time pass without meaningful progress or communication on planned work (i.e., flake out), that is what people get fired for. 

- Weekly (or at least monthly) updates to Slack on your personal Goals, Accomplishments, Objectives, Issues, and Miscellania
  - Goals: Months to years. Often helpful to frame these as a paper or conference submission, with a due date to aim for.
  - Accomplishments: What did you get done in the past week?
  - Objectives: What do you plan to get done in the next week? Even better to schedule milestones for the next 10 weeks.
  - Issues: What challenges are you facing that you may want some support for?

- Regular attendance to group meetings -> Be prepared to present / facilitate ~once per quarter. Send a reminder message to the Slack channel about it 1-2 days prior. Usually review what you've been working on and want feedback on, but can also be discussing a technique or paper / conference / topic you think the group will be interested in. Don't just show us something, *teach* us something. Interactive workshop, even better. Highly recommend you NOT plan to talk for more than half the allotted time, as much of the value comes from engaged discussion, not on monotone lectures.

In a post-pandemic world, we have Zoom/hybrid option, but I highly encourage in-person attendance and presence on group meeting (and Computational Medicine Thursday colloquia) days to engage with others for mutual learning without requiring an appointment. Given that other settings would expect you to be in a seat 40+ hours a week, it's more than reasonable to expect people to make an effort to be present for a couple hours per week. I'm not enforcing in-person attendance at this point, but realize that while purely remote connection feels convenient, you're much less likely to mutually benefit from mentorship, collaboration, networking, sponsorship, and general life satisfaction if the only way people can interact with you is through a Zoom appointment. Much of this will be unintentional. If people never see you in person, they may just forget that you exist. Respectively, they will not think to suggest, recommend, or otherwise connect you to opportunities as they arise. I'm willing to grease the wheels by sponsoring lunches for a couple days per week for those who attend in person (look for DoorDash cart order on #group-meeting Slack channel).

- If you want course credit, you can signup under BIOMEDIN 299. Remind me if you did this at the beginning of the quarter. Simpler to sign up for Credit/No Credit. If you sign up for a letter grade, then we'll need to work out grading criteria (e.g., A if you produce something ready to submit as a (conference) paper).

- Code Source Control: Pretty much any code you write for a project should be committed and pushed to GitHub. Just create a project folder under the scripts sub-folder or similar under our private working repo https://github.com/HealthRex/CDSS-private. This ensures others are able to find and mutually collaborate, while reproducing each others work without losing it if / when people graduate. This further protects you from losing your work when hard drives die, laptops crash, etc.
When ready, can migrate/copy any private developments into this public repo. (Avoiding direct work in public repo at this point, as too much risk of accidental uploads of private data.)

- Unit testing framework: For any non-trivial code / application development, I expect respective unit tests to validate the function and programming interface for your code. Before doing any initial development or committing new changes to central source control repository, run the full suite of unit tests to verify everything still works as expected and you didn't accidentally break something else.

- AI Code Support: At this point (2026), it would be strange to do any coding or development WITHOUT something like Claude Code to streamline, automate, and architect much of it. Should be able to produce your unit test suites as well. If you're doing active work with our group, I will sponsor a subscription for you to use (needs to be through a @stanford.edu email account). 

- Project Files: beware NOT to upload any files (including Notebooks) that inadvertently include real patient data, as this is a publicly viewable repository. For project data and document files, usually create a shared Google Drive or Microsoft Folder or similar (or patient research data can be securely stored in a shared Stanford Box folder). Makes it easier for people to collaborate again, without losing track of it if one person is unavailable. This also protects you from data loss. I design my files and life around the assumption my computer hard drive could crash at any moment (which it has happened multiple times through learned experience). If my hard drive crashes or laptop stolen, it is now just an inconvenience, as I'll just get another laptop and get all my files back in place.

- Most data files will be shared through a common database infrastructure or Stanford Medicine's Box system that is considered safe for PHI (Protected Health Information). Make sure you do not release this data beyond our own encrypted hardware. If you do not already have access, you may need to "opt-in" [here](http://med.stanford.edu/box/opt-in.html) to access to Stanford Medicine's Box system.
Complete the respective Data Usage and Training Agreements as needed first
https://github.com/HealthRex/CDSS/wiki/Data-usage-training-and-agreements

- Time Off: High quality scientific work requires intensive and sustained effort. Yet I also subscribe to the principle that (creative) work such as scientific thinking, writing, and coding are not effective if you push overtime for more than two weeks. Respectively, okay to take all normal University breaks between "school in session" times off (e.g., Spring Break, Winter Break). I'll still usually be working, so you can reach out and connect if it helps you, but not obligated to any of our usual 1-on-1 meetings and we'll defer group meetings. Decompress and recharge as needed, though these are often some of the best times to catch up and make progress on work that require focus time without the distraction of meetings, seminars, and classes.

Outside of University break times, if you want to take some time off / vacation / travel, etc. All should be doable within reason.
As long as your work is getting done and you are making good progress on your projects (crudely measured as peer-reviewed publications), that is what will matter to your career. If you take a long weekend, it's unlikely I will know or care. If you're out of town and offline for a week or more, you should likely let me know a month+ in advance. It should be fine, but we just need to plan project work around such gaps. If you're planning to be out of town for some weeks to visit family, but will still be working remotely, this could be fine and maybe even encouraged to stay connected with your families. If you're planning to be out of town and offline (not responding or doing remote work) for more than 2 weeks, you probably shouldn't be. 

Let me and the admin team know what dates you will be out in writing, so we can keep track of when you're out-of-office on our shared calendar and Slack weekly updates. Facilitates planning when trying to make work meetings happen.


- [Gari Clifford's lab site](http://gdclifford.info/ethics) has a detailed and thoughtful perspective on academic (computational) work. E.g., What to expect for authorship, letters of reference, code sharing, etc. Most of it shouldn't be an issue, yet each point was written because it came up with someone before. 
- [Another nice lab manual](https://docs.google.com/document/d/1phmA17c_hkAfLZN1yMXtFlCYlEqXEc8izEQsfoqgdTY/edit?usp=drivesdk). More for a biology lab, so discussion on reagents don't apply, but general principles on roles and expectations are good.