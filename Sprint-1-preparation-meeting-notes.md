# Meeting Summary

This meeting focused on the progress of the app, and the planning of the first sprint**.

---

## Key Points – Authentication
- **Authentication Problem:** How to ensure the user is indeed an EPFL student without relying on a non-EPFL Google account.  
  - Proposed solution: use Google Sign-In restricted to EPFL emails.  
- **Intra ID vs Microsoft Sign-In:** Clarification needed, as they are not identical. Action: check quickly with EPFL technical services.  
- **Offline mode:** Integration of Google ML Kit.  

---

## Task Distribution
- Charles will create sprint tickets and user stories.  
- **Workstreams for this week:**  
  - Frontend → Charles, Paolo, Ilias 
  - Backend → Noa, Paolo  
  - API support → Ismaël  
  - Database → Jiri, Alessandro

---

## Development Procedures
- Code review process established with simple guidelines:  
  - Read the code, leave feedback, and ensure at least **one review per developer per week**.  
- Authentication needs to be abstracted for easy injection and testing.  
- Automated tests planned, but initially not mandatory to allow fast progress.  
- Git workflow discussions: keep branches up to date, prefer rebase, enforce clean merges.  
- Standup meeting on Mondays & Thursdays. 

---

## Issues & Solutions
- **CI test failures** likely due to misconfigured keys in Gradle/KTS files.  
- **SonarCloud integration issues:** project access, configuration, and key validation needed.  
- Commit history cleanup required → proposal to use **force push before merge**.  
- Limitation on number of users with access to Sonar reports noted.  

---

## Role Organization
- **Scrum Master & Product Owner** roles to rotate every two weeks:  
  - **Scrum Master:** Charles-Andréa.  
  - **Product Owner:** Ismail.  
---

## Action Items / TODO
- [ ] Write and add code review guidelines to the wiki.  
- [ ] Distribute tasks fairly on GitHub with clear assignments (Scrum Master) 
- [ ] Clarify authentication methods (Intra ID, Microsoft Sign-In) with EPFL services.  
- [ ] Fix CI failures and verify Gradle build key configurations.  
- [ ] Resolve SonarCloud integration issues.  
- [ ] Schedule and hold regular stand-up meetings (Mon & Thu).  
- [ ] Finalize and unify screen designs in Figma.  
- [ ] Clean commit history with force push before merging to main.  
- [ ] Create user story tickets in the Scrum backlog.  
- [ ] Design and validate the database (consider vector DB integration).  
- [ ] Define a clear Git workflow process (branching, rebase, merge).  
