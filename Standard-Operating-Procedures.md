The following are a list of guidelines for developing in this application.

### Best Practices

- Branch names should be in the following format: `DEV-<JIRA TICKET NUMBER>` or `DEV-1234` for example. No need to append anything else as this refers us quickly to the Jira ticket. 
- When creating a git commit locally, please use the format (`DEV-<JIRA TICKET NUMBER>: <MESSAGE>`) for your messages. This will help us keep track of each commit with a Jira ticket to quickly refer back if necessary. 

EXAMPLE:
```
git commit -m "DEV-1234: Updated button text to 'Place your order'"
```

#### Jira Tickets

- Once a Jira story has been assigned to you or you have self assigned a story, place the story into `In Progress`.
- After you have completed your dev work and put in a Pull Request in Github, place your story into `In Review`.
  - Please refer [below](#pull-requests) for more information about Pull Requests
- After your Pull Request has been approved, please tag the story in Jira with the current Fix Version. 
  - The current Fix Version should be searchable in the following format: `C3PO <Year>.<Month>.Next`
- You are now in the Testing phase, please look [below](#testing) for more information. 
- After testing is complete, stories move into `Ready To Release` and finally `Done` status after being deployed to Production.
  - Please refer [below](#release-instructions) to learn more about Releases.


#### Pull Requests

- When you feel that your code is complete create a Pull Request into the base branch (in most cases that will be `master`).
- The PR must include the Jira Ticket Number in the title and should contain the Jira Title Description.

EXAMPLE:
```
DEV-1234: The Purchase Button should be labeled 'Place your order'
```

- You may use one of the following labels for your PR:
  - **Deployment**: Used indicate a server deployment (`env/*` branches)
  - **DO NOT MERGE**: Used to notify your fellow devs you do not want this merged yet
  - **Draft**: Used to indicate your PR is still in active development but would like your fellow devs to take a look
  - **Epic**: Used to indicate that this is an epic (or feature) branch

- Your Pull Request will require at least one approver before being merged. You may ask your fellow devs in slack or add a reviewer in Github.
  - The slack channel `#mercury-prod-dev-notifications` will give a notification of the request. You may ping the `@mercury-ui-devs` group in the thread and ask for approval.
- Your Pull Request will also require that the Cloudflare Pages deployments be successful before merging. 
- Once all requirements of a PR are met, you may self merge your branch. 

#### Testing
Once all requirements of a PR are met, your are now in the Testing phase. Please make sure the following are completed:
  - Make sure your PR has been merged into `master`
  - Put in a PR into `env/development` and self merge (no approval necessary)
  - Put in a PR into `env/staging` and self merge (no approval necessary)
  - There are two different testing flows: Self Validation and QA Validation
    - Self Validation is for smaller items 
    - QA Validation is for larger items that warrant greater scrutiny. This also depends on quality staffing available to the project.
  - Move your Jira ticket into `In Testing`
  - Make sure that you have entered instructions into the `How To Test` section in the Jira ticket if this QA Validation. If a Self Validation ticket, please put in `N/A`.
  - Add in a Validation with screenshots or video in a ticket comment if this is Self Validation
  - Once the quality team approves the change or you have entered your Self Validation, the ticket may move into `Ready To Release`

### Release Instructions

Once you are ready to release a version of the application to Production, the following items must be done:

- A production release must be associated with a preexisting CC Card. Otherwise, you must create one.
  - There are two types of CC Cards (Pre-Approved and Needs Approval)
    - For Pre-Approved cards, create a new card from scratch and copy the items over appropriately. Do Not Clone Cards! An example card is shown [here](https://liquidweb.atlassian.net/browse/CC-11852). You must wait 24 hours after card creation before releasing.
    - Needs Approval cards are warranted for bigger changes. You either need to create a card and wait for the change board's Friday meeting or ask for approval in the `#out-of-band-change-requests` slack room.
- Make sure that all the Jira stories in the Fix Version are in `Ready To Release` and have been tested by our quality team or self validated. An example Fix Version is shown [here](https://liquidweb.atlassian.net/projects/DEV/versions/23497/tab/release-report-all-issues). Also, make sure that all stories that are slated for release have been tagged. The developer responsible for the ticket should be responsible to tag their story, but misses happen.
- Copy the Release Notes from the Fix Version over to the CC Card. An example is found [here](https://liquidweb.atlassian.net/projects/DEV/versions/23497/tab/release-report-all-issues), find the Release Notes button.
- Pull down the `master` branch and run the `npm version` command to bump the application's version in `package.json`. You may specify it as a `major`, `minor`, or `patch` release depending on the release itself. Directions for this command are [here](https://docs.npmjs.com/cli/v8/commands/npm-version).
- Push the version change to Github.
- Create a new release in Github [here](https://github.com/liquidweb/c3po/releases/new). Make sure the tag version corresponds to the version in the `package.json` file. Also, add a link to the CC Card in the description.
- Create a Pull Request from `master` into `env/production` and ask for approval.
- Announce the release in the `#mercury-prod-dev` slack room.
- If this is a more critical release and you feel that the entire company should be notified, announce the release to the `#critical-changes` slack room. 
- Once approved, merge the release PR.
- Make sure the application is successfully deployed. The appinfo page [here](https://www.liquidweb.com/cart/appinfo) will validate if the version has been bumped correctly.
- Do appropriate smoke testing.
- Mark all stories in the Fix Version as Done.
- Close out the Fix Version.
- Close out the CC Card.