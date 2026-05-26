# Power Platform Playwright Playbook

_An opinionated playbook for getting Playwright UI tests actually shipped on Power Platform projects - built on Microsoft's [Power Platform Playwright Toolkit (PPPT)](https://github.com/microsoft/power-platform-playwright-samples) and AI-assisted authoring._

## What this is

If you scanned a QR code at one of my talks, welcome. This repo is the companion playbook - what to do on **Monday morning** to get a UI test suite past the "we'll get to it" stage on a Power Platform or Dynamics 365 project.

This is **not** a framework or a fork of PPPT. The toolkit ships from Microsoft and is a really good starting point. This repo is the layer on top: the political moves to get tests prioritised, the technical playbook for sprint 1, and the edge cases I've had to figure out that aren't fully covered in the official docs.

## The political playbook - three sentences for sprint planning

Most D365 / PP projects don't fail at UI testing because the team don't know how. They fail because the test story never gets prioritised in sprint planning. But thanks to LLM agents and the Power Platform Playwright Toolkit, three of the reasons it kept losing those sprint planning fights are no longer true.

Here are three sentences to use at your next sprint planning, each one tied to a specific reason UI testing never got prioritised.

**When someone says _"this will take too long to set up":_**

> _We can have the first test running by end of day - Microsoft ships a starter kit with auth solved. The only setup we need is picking the flow._

**When someone says _"tests are too brittle, they'll break every release":_**

> _We're not maintaining custom locators anymore. Page objects come pre-built for the standard surfaces. When forms change, we update the test's expectations - not the plumbing._

**When someone says _"we'll spend more time writing tests than features":_**

> _With Copilot/Claude running in VS Code, writing a test takes about as long as describing the scenario in the ticket. We're not asking for a new skill - we're asking for one ticket._

Three sentences. One ticket. That's how you get to Monday afternoon with a test running.

## The technical playbook - sprint 1

Once the ticket is accepted, here's what the sprint looks like.

1. **Day 1 - Setup & get one test case running** Clone the [Power Platform Playwright samples repo](https://github.com/microsoft/power-platform-playwright-samples), configure for your TEST environment, and acquire storage state for your test user via an interactive login. See the official [Get Started guide](https://learn.microsoft.com/en-us/power-platform/developer/playwright-samples/get-started) for the exact commands.

2. **Day 2 - Write the seeding case first.** The first thing in your suite isn't a test. It's the script that creates the records your scenarios will need. **This is what makes the test suite own its own world.** Tests that assume data fail when data drifts; tests that create their own data don't. This is the architectural shift that PPPT finally makes affordable.

3. **Day 3-4 - One critical flow.** Pick _one_ business-critical flow. Not the easiest one - pick the one that bleeds when it breaks. Write the behavioural test against the seeded data. Use the [Playwright MCP server](https://learn.microsoft.com/en-us/power-platform/developer/playwright-samples/ai-mcp) for AI-assisted authoring (works with GitHub Copilot, Claude Code, and Cursor).

4. **Day 5 / End of sprint - wire to CI on PR.** One test, running on every pull request, visible to the team. A working sample pipeline is available in the official MS repo. When you push your clone it will actually try to run directly. Make sure to configure the necessary environment variables to make it succeed.

5. **Next sprint planning - demo at retro.** Use the three sentences above. Get ticket two.

The whole point of sprint 1 isn't to test everything - it's to ship **one test, on CI, by Friday**, with a story you can repeat next sprint. That's the only goal.

## What's in this repo (the two artifacts)

### MFA approach ['mfa-approach.md'](./mfa-approach.md)

PPPT handles authentication well - storage state acquisition, dual-domain support and all. But I experienced that MFA-login wasn't handled very well.
And I am not a fan of storing test user passwords in clear text, not even in local .env files.

This file contain my fixes to the toolkit, to make even easier to get up and running. Ask your favourite agent to implement the updates described in the file, and you will get a new version of the auth script to run manual MFA login in the browser and store the auth state.

If you run your tests in a pipeline and/or use Azure Keyvault for authentication, these fixes are not really needed.

### Minor domain name fix ['mda-auth-cookie-domain-fix.md'](./mda-auth-cookie-domain-fix.md)

The built-in validation feature that checks if you have a valid stored authentication state only handles URL:s like _.**crm**.dynamics.com
If you, like me, have your instance in another region your URL is something like _.**crmX**.dynamics.com. When running the first tests out of the box, you will get a false negative that your authentication state is missing, even though you have done everything right.

This file describe the necessary updates co fix the validation function. Like the first file, just ask your favourite agent to take a look at the file and implement the changes. Or read through it and do it manually, it's just a few lines of code.

## Where to go for the official stuff

- [Power Platform Playwright samples - overview](https://learn.microsoft.com/en-us/power-platform/developer/playwright-samples/overview) - start here
- [Official samples repo](https://github.com/microsoft/power-platform-playwright-samples) - clone, configure, run your first test
- [Playwright MCP server setup](https://learn.microsoft.com/en-us/power-platform/developer/playwright-samples/ai-mcp) - for AI-assisted authoring with Copilot, Claude, or Cursor
- [Playwright itself](https://playwright.dev/)

## A note from me

I'm a Power Platform / Dynamics 365 architect, not a testing specialist by trade. I'd been telling myself for years I'd "get into testing properly" - and never did. The combination of PPPT and the Playwright MCP integration finally changed the math enough that I started.

This repo is my notebook from that journey. I've just started building experience - and I'll keep adding to it as I work across more projects, hit more edge cases, and find patterns the toolkit doesn't fully cover. Tips. Tricks. Fixes. The honest stuff that doesn't make it into official docs.

If you find something useful, or find something I got wrong, open an issue - I'd rather know.

Star or watch the repo to get notified when something new lands.

---

**Fredrik Neiderud** - Power Platform / Dynamics 365 freelance solution architect, MCT, and independent advisor.
Find me on [LinkedIn](https://www.linkedin.com/in/fredrikneiderud/)
