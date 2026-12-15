# SmartAlex for Claude

Set up and run your SmartAlex AI phone receptionist from Claude.

SmartAlex gives a business a voice agent that answers its phone, with each call transcribed and
logged in a built-in CRM. This connector lets you build and edit that agent, choose what it knows,
manage phone numbers, call transfers, contacts, deals and your team, and read your calls
and analytics, all by asking Claude.

**This connector places no calls.** It cannot start, schedule or repeat calls, send bulk messages,
or reach any web address you give it.

- Server: `https://mcp.getsmartalex.com/claude` (sign in with your SmartAlex account)
- Docs: https://docs.getsmartalex.com/mcp/overview
- Privacy: https://getsmartalex.com/legal/privacy
- Support: support@getsmartalex.com

## Examples

- "Make me an AI receptionist for our dental practice in Cape Town."
- "Change the agent's greeting and make it ask for an email address."
- "Who called us today, and who needs a call back?"
- "Invite Sarah to the workspace as an admin."
- "Transfer billing questions to our accounts team."

## AI and recording: what callers are told

**Recording.** Call recording is on by default, and a workspace can turn it off. The business using
SmartAlex must make sure callers are told before they are recorded, as the law where it operates
requires. SmartAlex can say it for them: when an owner or admin turns on Settings → Workspace →
General → Say the call is recorded, the agent tells callers the call is recorded. That setting is
off until the workspace turns it on.

SmartAlex's public
[Telephony Notice](https://getsmartalex.com/legal/telephony), section 4.2, says: "Where a call is
recorded, the End User is informed at or before the start of the call as required by applicable
law." A call that is not recorded may still be transcribed, and the same notice rules apply.

To turn recording off, use Settings → Workspace → General → Call recording in the web app.

**AI.** This connector places no calls. The agents you set up with it answer your business's phone.

- The agent always says it is an AI when asked.
- Each workspace chooses whether calls also open by saying the caller is speaking to an AI. An
  owner or admin turns that on in the web app: Settings → Workspace → General → Say it's an AI.

## Tools that send, publish, delete, pay or change access

Every tool marked **Preview first** shows you what it will do and waits for your yes before it
acts; the server refuses it without that yes. Roles still apply: a viewer can look but not change
anything, and team and webhook changes are for owners and admins.

| Tool | What it does | Preview first |
|---|---|---|
| `smartalex_update_agent`, `smartalex_update_agent_prompt_section`, `smartalex_revert_prompt_section` | Changes what a live agent says and does | No |
| `smartalex_create_agent` | Creates a new voice agent | No |
| `smartalex_assign_phone_number` | Connects one of your numbers to an agent, so it answers that number | No |
| `smartalex_release_phone_number` | Gives up a phone number for good | Yes |
| `smartalex_set_transfer_destination`, `smartalex_turn_on_agent_transfers` | Lets the agent put callers through to a person's phone | Yes |
| `smartalex_set_agent_transfers`, `smartalex_remove_transfer_destination` | Changes or removes call transfers | Removing: yes |
| `smartalex_invite_team_member` | Emails an invitation to join the workspace | Yes |
| `smartalex_change_member_role` | Changes what a team member can do | No |
| `smartalex_remove_team_member`, `smartalex_revoke_invitation` | Removes someone's access, or cancels an invitation | Removing: yes |
| `smartalex_switch_workspace` | Moves this chat to another workspace you belong to | No |
| `smartalex_update_workspace_notifications` | Pauses or resumes all email for the workspace | Yes |
| `smartalex_connect_integration`, `smartalex_disconnect_integration` | Gives a one-time sign-in link to connect a named service from SmartAlex's list (such as Google Calendar), or disconnects one | Disconnecting: yes |
| `smartalex_block_caller`, `smartalex_unblock_caller`, `smartalex_cancel_callback` | Blocks a number from calling the agent, or cancels a callback a caller asked for | No |
| `smartalex_delete_agent`, `smartalex_delete_contact`, `smartalex_delete_deal`, `smartalex_delete_knowledge_item`, `smartalex_delete_http_tool`, `smartalex_delete_webhook` | Deletes for good | Yes |
| `smartalex_add_knowledge_text`, `smartalex_link_knowledge_to_agent`, `smartalex_unlink_knowledge_from_agent`, `smartalex_detach_http_tool_from_agent` | Changes what an agent knows and which tools it uses | No |
| `smartalex_update_business_hours`, `smartalex_update_notification_settings` | Changes business hours or your own notification settings | No |
| `smartalex_create_contact`, `smartalex_update_contact`, `smartalex_import_contacts`, `smartalex_create_deal`, `smartalex_update_deal` | Adds or changes CRM records | No |

Nothing in this connector takes a card payment, buys a number or changes a plan; those happen in
the web app.

## Not included

These parts of SmartAlex are left out of this connector and stay in the web app:

- Placing calls, and any calls or messages in bulk, on a schedule, or started with nobody present.
- API tools, custom connectors and webhooks that reach an address you type in.
- Automations, and scheduled report emails.
- Importing a website into the agent's knowledge, or setting an agent up from one. Add knowledge as
  text here instead.
- The inbox, and sending messages to customers.
- Meeting recordings.

## Data

The connector reads and changes only the workspace you sign in to, with your own role. Call
recordings and transcripts are the business's own records; Claude can read call summaries and
transcripts so you can follow up on them.
