# Harsh's portfolio

<!--
HOW TO UPDATE THE SITE
For a hosted site, save this file and republish. For the standalone version,
drop this file onto the open portfolio in a desktop browser and click Save updated HTML.
Use Feature on ONE project to change the shortcut on the opening screen.
Keep this label short so it fits comfortably on a phone.
The order here is the order on the page. Each line starting with ## and a space
starts a new project. Use a unique name so the project has its own link.
Copy the template below to the end of this file, outside the comment.
Empty links stay hidden. Use full https URLs for profiles.
Cover choices: waveform, chart, layers, api, browser, speed.
You can also use your own image by putting it in assets/ and setting
Cover to assets/your-image.jpg. Omit Cover to reuse a built-in cover.
The example is optional. Omit both Example headings and their content to skip it.
Paragraphs, simple bullet lists, **bold** and `inline code` are supported.

## Project name
- Category: Area of work
- Cover: layers
- Tools: Tool, Another tool

One or two sentences for the project card.

### The challenge
What was difficult for the people using this?

### What I built
Describe your contribution.

### The outcome
What changed for the team?

### Example input | Before
An illustrative input.

### Example output | After
What the tool would return.
-->

- Name: Harsh Saini
- Role: AI & Automation Engineer
- Email: harshs0203@gmail.com
- GitHub:
- LinkedIn:

## Refund Audit Automation
- Category: Applied AI
- Feature: A week of audits in one day
- Cover: waveform
- Tools: Claude Sonnet, Claude Opus, Speech-to-text

I cut the time to audit two weeks of refund calls from about a week to a day.

### The challenge
Auditors had to piece together refund requests from issue comments and call records. Even after finding the right call, they had to listen for who requested a refund, how the customer felt, and whether the conversation needed escalation.

### What I built
I connected the request history to the call records. The workflow finds the relevant comments, extracts the call IDs, and transcribes each conversation.

Claude Sonnet checks the intent of both speakers to confirm the call is about a refund. A second pass with Claude Opus turns the transcript into a structured review, including speaker roles, tone, frustration, and mentions of legal action.

### The outcome
The tool is live. Auditors can open a queue of calls, check the findings against the call and case IDs, and make the final judgment. A batch that used to take about a week now takes a day.

### Example input | Call excerpt
**Customer** · This is the third time I’ve called. Can you please refund the charge?

**Agent** · I can see your previous request. Let me check its status.

### Example output | Audit notes
- **Refund request** · Yes, initiated by the customer
- **Tone** · Customer sounds frustrated about repeat contact
- **Legal escalation** · None mentioned
- **Follow-up** · Check whether the agent confirmed a resolution

## Sprint Quality Dashboard
- Category: Engineering analytics
- Cover: chart
- Tools: Azure, GPT-5, Sprint analytics

A sprint review that shows developers and QA engineers how their work compares with the previous sprint.

### The challenge
A raw count of resolved bugs misses an important detail. Closing two out of two assigned bugs tells a different story from closing two out of eight. QA work also needs a different set of measures from development work.

### What I built
I brought current and previous sprint data together from Azure and built a dashboard with separate views for developers and QA engineers. I integrated GPT-5 to help review the sprint data.

- **Development** · Completed stories, tasks, work items, and the proportion of assigned bugs resolved.
- **QA** · Stories reviewed, test cases written, and the quality of those cases.

### The outcome
Teams can see the work behind a grade and compare it with the previous sprint. The dashboard keeps the size of the assignment visible alongside the result.

### Example input | Sprint data
- **Previous sprint** · 2 bugs resolved out of 8 assigned
- **Current sprint** · 2 bugs resolved out of 2 assigned

### Example output | Comparison
The number of fixes stayed at two. The share of assigned bugs resolved rose from **25% to 100%**. The current sprint earns an A for bug resolution.

## Q Elevate
- Category: AI for QA
- Cover: layers
- Tools: Azure DevOps, GPT, KQL, Application Insights

A QA workspace that turns user stories into test cases and plain-language questions into KQL queries.

### The challenge
Writing test cases meant copying requirements out of Azure DevOps. Investigating a failure often meant finding someone who could write a query for Application Insights.

### What I built
I built a chat workflow that accepts a story ID and retrieves its description and acceptance criteria through authenticated Azure DevOps access. It drafts test cases in the team’s format for a QA engineer to review.

A second module uses GPT to translate questions into Kusto Query Language (KQL). The workspace also brings API and browser automation within reach of the same team.

### The outcome
QA engineers can start from a story number or a question in their own words. They get a concrete test plan or a query they can check and adapt.

### Example input | QA question
Which API requests failed most often in the last hour? Show me the top five.

### Example output | Generated KQL
`requests`
`| where timestamp > ago(1h)`
`| where success == false`
`| summarize failures = count() by name`
`| top 5 by failures desc`

## API Automation Runner
- Category: API testing
- Cover: api
- Tools: Git APIs, API automation, HTML reports

A one-page runner that lets QA engineers run shared API tests without a paid Postman seat.

### The challenge
The team had reusable API tests, but access to paid tooling varied. A tester needed a simple way to find the right suite, run it, and share the result.

### What I built
I wrote API tests across several product areas and connected the shared Git repository to a one-page interface through Git APIs. A tester selects a suite and the backend runs it on demand.

### The outcome
The runner generates an HTML report that testers can review and email to teammates. The shared repository gives the team one place to maintain its automation.

### Example input | Selected suite
**Order API** · Check order creation, lookup, and cancellation.

### Example output | Test report
- **Passed** · Create an order
- **Passed** · Retrieve the order by ID
- **Failed** · Cancel the order. The API returned 500 instead of the expected 200.

## UI Automation Runner
- Category: Browser testing
- Cover: browser
- Tools: Playwright, UI automation, HTML reports

On-demand Playwright checks for customer journeys, with a report that pinpoints the step that failed.

### The challenge
Scheduled monitoring covered the routine checks. Before a release, QA engineers also needed a quick way to run just the customer journeys affected by a change.

### What I built
I wrote Playwright scripts for common journeys and built a page where testers enter an email address and select scenarios. The backend runs the scripts and generates a report with the result for each journey.

### The outcome
QA can trace a failure to a specific step, such as a selector change, a navigation problem, a button click, or an unexpected dialog. That gives developers a useful starting point for debugging.

### Example input | Journey
**Update a profile** · Sign in, open settings, change the display name, and save.

### Example output | Run report
- **Passed** · Sign in and open settings
- **Passed** · Update the display name
- **Failed** · The save confirmation dialog didn’t appear

## .NET Migration Load Testing
- Category: Performance testing
- Cover: speed
- Tools: .NET 9, .NET 10, Load testing

My load test surfaced a major issue before a .NET 10 release, giving the team time to investigate.

### The challenge
A team moving a service from .NET 9 to .NET 10 needed to know how it behaved under load before the release went ahead.

### What I did
I ran a load test as part of the migration checks. It exposed a significant issue in the release candidate and gave the team evidence to reconsider the rollout.

### The outcome
The team postponed the release by about a week to address the finding. Catching the issue in testing meant they could investigate before shipping the upgrade.
