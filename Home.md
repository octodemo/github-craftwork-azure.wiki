Welcome to the github-craftwork-azure wiki!

### Before the workshop
- Create a secret gist to share the LUIS ID and Token with the attendees.

### During the workshop
- Link to slides: (only for presenters, needs `@github` account): https://docs.google.com/presentation/d/1hI9xebcdFdtzRlAZ3Nt5EbtPC5hTslYH7h3XdMChhyA/edit?usp=sharing

### Known issues
- Once the Release is configured the Task might fail. This is a [known issue](https://github.com/Microsoft/vsts-tasks/issues/8442#issuecomment-426987059). To resolve go to the Pipeline, edit the Stage, next to Parameters click the `unlink` button. Re-deploy or initiate a new Build.
- We have experienced that Azure DevOps might not in all cases create the organization and project for you. If that is the case use your GitHub handle as organization and `github-craftwork-azure` as project name.
