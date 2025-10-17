# Meeting Notes

We did the meeting in-person and everybody was there.

## Postpone use of cloud functions

During the meeting we decided to postpone the usage of cloud functions to send an invitation email to a user, because this would we too much work for M1. Instead we decided to modify slightly the invitation flow. Now the person that invites the a friend generates a one-time token from the app, copies it, and sends it to his friend. The user receiving the token can input it in the app when logging in and is automatically added to that project.
Once the token is entered by a user in the app, it is marked as used and associated to this user and is stored as a hash in the database.

## New issues assigned to people

Several members of the team asked for more issues, so we decided to create :
* an issue to improve code coverage of the project
* an issue to add more documentations for the project
* an issue to add CI notification of the CI on discord

## Next steps

We identify during the meeting that we first needed the PR [#106](https://github.com/Eureka-ch/eurekapp/pull/106) to be merged in order to start working for S2 and also that we needed to add missing Figma designs to the Figma (issue [#116](https://github.com/Eureka-ch/eurekapp/issues/116)). So we agreed that this two tasks should be completed for the evening. We also agreed that the issue [#91](https://github.com/Eureka-ch/eurekapp/issues/91) should be completed for Wednesday in order to have time to do issue [#91](https://github.com/Eureka-ch/eurekapp/issues/91) before Friday.

## Link to standup minutes
https://docs.google.com/spreadsheets/d/1Yi_miqg6QXhK3pu8wqR0syjBZ_LTa0FmUHB5Pm6-45Y/edit?gid=176655811#gid=176655811