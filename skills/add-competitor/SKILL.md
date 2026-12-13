---
name: add-competitor
description: Use this skill when the user wants Rival Ads to start tracking a brand, for example "track Acme's ads", "add a competitor", "monitor their Facebook and Google ads", "start watching this advertiser" or "refresh this competitor". It finds the right advertiser on each channel, confirms the choice with the user, creates the monitors through the Rival Ads connector and checks the first sync.
---

# Add a competitor to Rival Ads

Creating a monitor uses one of the workspace's plan slots and starts collecting straight away, so find the exact advertiser first and confirm before creating anything.

## 1. Choose the workspace and project

1. Call `list_workspaces`. If there is more than one, ask which, and pass its id as `organizationId` on every later call. If there is none, the connected account owns no workspace: ask the user to connect as a workspace owner.
2. Call `list_monitors` and check the brand is not tracked already on the channel the user wants. If it is, say so instead of adding a duplicate.
3. Call `list_projects`. If there is more than one project, ask which one the competitor belongs to.

## 2. Find the advertiser on each channel

1. If the user gave a website, call `detect_brand` with it. It suggests the brand's Facebook Page, Instagram handle and Google domain.
2. Call `search_advertisers` with the brand name, a Facebook or Instagram link, or an advertiser id. Google, LinkedIn, Microsoft and Pinterest answer at once. Meta and TikTok return job ids: poll `get_advertiser_search` with them until each job is completed or failed.
3. For Meta, call `verify_meta_source` on the chosen Page before creating the monitor. A Page the Ad Library cannot read would collect nothing.
4. Show the user the candidates (name, channel, a link or id) and ask which to track. Never pick between two similarly named advertisers on your own.

Ask only about the channels the user wants. Two channels start in the Rival Ads dashboard rather than here:

- **Email:** the connector cannot create Email monitors. Tell the user to add the competitor's website in Rival Ads and tick Email, and Rival Ads subscribes to its newsletter itself.
- **LinkedIn:** creation needs the workspace's LinkedIn connection. If `create_monitor` refuses for that reason, ask the user to connect LinkedIn in Rival Ads first.

## 3. Create and sync

1. Call `create_monitor` once per confirmed channel, using the same name on every channel so the brand stays one competitor. Set `isOwnBrand` only when the user is adding their own brand.
2. If creation is refused because the plan is full, tell the user, and do not delete another monitor to make room unless they ask.
3. `create_monitor` queues the first sync itself. To refresh an existing monitor, call `request_monitor_sync`, then `get_monitor_sync` with the returned job id. A queued job is not fresh data: report the state the job actually reached.
4. Tell the user what was added and when to expect ads. The first read can take a few minutes, and creatives can take longer to appear.

## Changes that destroy history

- Replacing a monitor's source with `update_monitor` needs `clearHistory=true` on every channel except TikTok, which cannot change source at all. That deletes the stored ads, so explain it and get an explicit yes first.
- `delete_monitor` permanently deletes a monitor and its history. Confirm by name before calling it.

## What Rival Ads cannot do

Rival Ads reads public ad libraries and the emails it receives. It cannot run, pause or change anyone's campaigns or budgets, and it has no access to private spend or conversion data. Say so plainly if asked.
