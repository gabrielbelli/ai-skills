---
name: linear-views
description: Create, update and audit saved custom views in Linear through the GraphQL API — issue views, project views, sidebar favourites and view subscriptions — so filtered views appear in the user's sidebar without them building each one by hand in the UI. Use whenever someone wants Linear views created, edited, renamed, bulk-generated, copied between teams or workspaces, kept in version control, or asks for "a view for X", "filter my Linear", "set up my Linear views", "I don't want to click through filters", "make me a triage view", "views for each label", or complains that Linear's filter UI is tedious or that their views have drifted. Also use when auditing or deleting stale views, pinning views to the sidebar, grouping them into sidebar folders, or getting notified when an issue enters a view. Requires LINEAR_API_KEY.
---

# Linear views via the API

Linear's saved views are real objects. Create one through the API and it appears in the user's
sidebar under **Views** on its own — nothing to open, nothing to import. That is the whole point of
this skill: the user describes views in words, you create them, they look at them.

## What is and isn't documented

`customViewCreate` is **absent from Linear's narrative API docs**, which is why this looks riskier
than it is. It is fully present in the GraphQL schema, and the good news is that `filterData` is
**typed `IssueFilter`** — the same documented type the `issues` query takes, not an opaque JSON blob.

Two consequences, both in your favour:

- **The server validates your filter.** A malformed filter is a GraphQL type error, not a view that
  silently matches nothing.
- **`issues(filter:)` is a free dry-run.** Identical type, so anything the query accepts, the view
  accepts. Use it before every create (Step 2).

What *will* bite you is the **input field set**, which is not what you would guess. It is in the
table at Step 3 — introspected, not remembered. Trust that table over your instincts.

## Step 0: preflight

```bash
[ -n "$LINEAR_API_KEY" ] && echo "key present" || echo "MISSING"
```

Never print the key, not even partially, and never paste it into a command the user will see echoed.
Reference it as `$LINEAR_API_KEY` inside the request only.

If it is missing, stop and tell the user to create one at **Settings → Security & access → New API
key** and export it. Do not offer to work around it.

> Personal API keys go in the header **raw**: `Authorization: $LINEAR_API_KEY`. No `Bearer`. That
> prefix is for OAuth tokens only and is the single most common cause of a 400 here.

## Step 1: bootstrap — one query, all the IDs

Filters reference UUIDs. Fetching them one at a time is where sessions burn their budget. Get
everything, plus every existing view's real `filterData`, in a single round trip:

```bash
curl -sS https://api.linear.app/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: $LINEAR_API_KEY" \
  -d '{"query":"query{viewer{id name}teams(first:50){nodes{id key name}}users(first:100){nodes{id name displayName}}issueLabels(first:250){nodes{id name team{key}}}workflowStates(first:250){nodes{id name type team{key}}}projects(first:100){nodes{id name teams(first:5){nodes{key}}}}customViews(first:100){nodes{id name modelName filterData}}}"}' \
  | tee /tmp/linear-bootstrap.json | head -c 400
```

Write it to a file and read from the file. Do not re-query for a label ID you already have.

> **Labels and states are team-scoped, so names repeat.** A workspace with two teams routinely has
> two labels called `bug` with different IDs. `{"labels":{"some":{"name":{"eq":"bug"}}}}` matches
> **both**; filtering by `id` locks to one team. Neither is wrong — decide deliberately and tell the
> user which you used. This is why the query above selects `team{key}` on labels: without it you
> cannot see the duplication and will report a filter as narrower than it is.

**Existing `customViews` nodes are free ground truth** — filters this workspace already accepts, in
the exact shape it accepts them. Pattern-match against those first. An empty list is not a blocker
though: the type system plus the Step 2 dry-run is enough on its own.

## Step 2: dry-run the filter before creating the view

`filterData` takes the same shape as the `IssueFilter` argument on the `issues` query. That gives you
a free validator: run your candidate JSON through `issues(filter:)` first. GraphQL rejects a
malformed filter with a type error, and a well-formed but wrong filter returns a visibly wrong set.

```bash
curl -sS https://api.linear.app/graphql \
  -H "Content-Type: application/json" -H "Authorization: $LINEAR_API_KEY" \
  -d @- <<'JSON'
{"query":"query($f:IssueFilter){issues(filter:$f,first:10){nodes{identifier title}}}",
 "variables":{"f":{"assignee":{"isMe":{"eq":true}},"state":{"type":{"nin":["completed","canceled"]}}}}}
JSON
```

Three outcomes, three responses:

| Result | Meaning | Do |
|---|---|---|
| `errors` mentioning a field or type | Shape is wrong | Fix against Step 1's real views. Never create the view. |
| `nodes: []` | Valid but matches nothing | Say so. An empty view is usually a wrong filter, not an empty backlog. |
| Plausible issues | Good | Proceed to Step 3 |

Dry-run **every** filter, including ones copied from the table below. A snippet that worked in another
workspace can still reference a label this one doesn't have.

**Also dry-run one step wider than you intend to build.** If the view is "label X in project Y", run
"label X anywhere" as well. Either the counts match — in which case the project clause is free today
but will silently hide future work filed elsewhere — or they differ, and the user needs to know what
they are excluding *before* you create the view, not after they notice something missing.

> **Never report a count equal to your page size.** `first:250` returning 250 means the page filled,
> not that there are 250. Either raise the page size and re-run, or say "250+".

Note the `first:50` in the query above: it exists so an accidental match-everything filter does not
drag the whole backlog into context.

## Step 3: create the view

```bash
curl -sS https://api.linear.app/graphql \
  -H "Content-Type: application/json" -H "Authorization: $LINEAR_API_KEY" \
  -d @- <<'JSON'
{"query":"mutation($i:CustomViewCreateInput!){customViewCreate(input:$i){success customView{id name}}}",
 "variables":{"i":{
   "name":"My open work",
   "description":"Assigned to me, not done",
   "icon":"Inbox",
   "color":"#5E6AD2",
   "shared":false,
   "filterData":{"assignee":{"isMe":{"eq":true}},"state":{"type":{"nin":["completed","canceled"]}}}
 }}}
JSON
```

**`CustomViewCreateInput`, introspected 2026-09-05.** This is the whole field set — there is nothing
else:

| Field | Type | Notes |
|---|---|---|
| `name` | `String!` | The only required field. Shows in the sidebar. |
| `description` | `String` | |
| `icon`, `color` | `String` | `color` is a plain hex string and always safe. `icon` takes a Linear icon *name* — there is no enum to introspect, so an invented name is a create-time error. `Inbox` is verified; when unsure, omit it. |
| `teamId` | `String` | Omit for a workspace-level view across all teams |
| `projectId`, `initiativeId` | `String` | Scope the view to a project or initiative |
| `ownerId` | `String` | Defaults to the caller |
| `filterData` | `IssueFilter` | Issue views |
| `projectFilterData` | `ProjectFilter` | Project views |
| `initiativeFilterData` | `InitiativeFilter` | Initiative views (Enterprise) |
| `feedItemFilterData` | `FeedItemFilter` | Feed views |
| `shared` | `Boolean` | `false` keeps it personal |

> **`modelName` is read-only.** You can *select* it on a `CustomView` (the bootstrap query does), but
> it is not on the input — passing it is a hard error. A view's type is decided by *which filter
> field you set*: `filterData` makes it an issue view, `projectFilterData` a project view.
>
> **`CustomView` has no `url` field.** Selecting it in the mutation payload fails validation. Use
> `id name shared filterData`.

`CustomViewUpdateInput` is the same set minus `id`. If anything is rejected, introspect rather than
guess:

```bash
curl -sS https://api.linear.app/graphql -H "Content-Type: application/json" \
  -H "Authorization: $LINEAR_API_KEY" \
  -d '{"query":"query{__type(name:\"CustomViewCreateInput\"){inputFields{name type{name kind ofType{name}}}}}"}'
```

Update with `customViewUpdate(id:, input:)` — same input shape. Never delete and recreate a view to
change it; the user may have favourited it or subscribed to it, and both are lost with the ID.

## Step 4: report what exists now

Give the user the view names and what each one actually matched in the dry-run. "Created 6 views" is
not a result; "Triage (4 issues), Stale >30d (11), Unassigned urgent (0 — check this one)" is.

**A created view is not a delivered view.** It sits in the Views page until someone goes looking for
it. Finish the job: pin it with `favoriteCreate`, and put a set of them in a sidebar folder. Both are
in the next section, and neither needs the user to touch the UI.

## Project views, pinning and subscriptions

The three things people assume need the UI. None of them do.

### Project views

Set `projectFilterData` **instead of** `filterData` and the view becomes a project view — `modelName`
comes back as `Project` on its own. Dry-run against `projects(filter:)`, which takes the same
`ProjectFilter` type.

```bash
-d '{"query":"query($f:ProjectFilter){projects(filter:$f,first:50){nodes{name health state}}}",
     "variables":{"f":{"state":{"in":["started","planned"]}}}}'
```

Useful `ProjectFilter` fields — the full set is introspectable, these are the ones people ask for:

| Want | Filter |
|---|---|
| Active projects | `{"state":{"in":["started","planned"]}}` |
| At risk | `{"health":{"eq":"atRisk"}}` |
| Led by someone | `{"lead":{"displayName":{"eq":"gabriel"}}}` |
| Shipping this quarter | `{"targetDate":{"lt":"P90D"}}` |
| In an initiative | `{"initiatives":{"some":{"name":{"eq":"..."}}}}` |
| Has a project label | `{"labels":{"some":{"name":{"eq":"..."}}}}` |

> `health` is a plain `StringComparator` — the API accepts **any** string and returns nothing for a
> wrong one. `onTrack` / `atRisk` / `offTrack` are the Linear values, but a workspace that never sets
> health returns zero either way, so an empty result here is not evidence the filter is right.

`initiativeFilterData` (`InitiativeFilter`, Enterprise) and `feedItemFilterData` (`FeedItemFilter`)
work the same way.

### Pin a view to the sidebar

`favoriteCreate`. Do not tell the user to go and star it.

```bash
-d '{"query":"mutation($i:FavoriteCreateInput!){favoriteCreate(input:$i){success favorite{id}}}",
     "variables":{"i":{"customViewId":"<view id>"}}}'
```

**Sidebar folders take two calls, not one.** `customViewId` and `folderName` in the same input is an
`Argument Validation Error` — a favourite is either a folder or a thing, never both:

1. `favoriteCreate {"folderName":"Customers"}` → returns the folder's favourite `id`
2. `favoriteCreate {"customViewId":"…","parentId":"<that id>"}` for each view

That is the difference between handing someone six views and handing them a labelled drawer of six
views. Do the second one.

### Subscribe to a view

`notificationSubscriptionCreate` — notify when an issue enters the view, changes status, and so on.

```bash
-d '{"query":"mutation($i:NotificationSubscriptionCreateInput!){notificationSubscriptionCreate(input:$i){success notificationSubscription{id active}}}",
     "variables":{"i":{"customViewId":"<view id>","notificationSubscriptionTypes":["issueAddedToView"],"active":true}}}'
```

**Do not use the `NotificationSubscriptionType` enum you get from introspection.** It looks
authoritative (`customView`, `issue`, `project`…) and every value in it is rejected. The field wants
these instead, and the server will list them back at you in the validation error if you forget:

`issueCreated`, `issueStatusChanged`, `issueAddedToTriage`, `issueAddedToView`, `issueSlaHighRisk`,
`issueSlaBreached`, `teamUpdateCreated`, `projectUpdateCreated`, `projectNewComment`,
`projectMilestoneNewComment`, `projectDescriptionContentChange`,
`projectMilestoneDescriptionContentChange`, `customerNeedCreated`, `customerNeedMarkedAsImportant`,
`customerNeedResolved`, `initiativeNewComment`, `initiativeDescriptionContentChange`,
`initiativeUpdateCreated`, `initiativeUpdatePrompt`

`issueAddedToView` is the one people mean by "tell me when something lands in this view".

`NotificationSubscription` has no `notificationSubscriptionTypes` field to select back — select
`id active` and stop there.

> **Slack notifications on a view are out of reach.** `integrationSlackCustomViewNotifications` takes
> `code` and `redirectUri` — an OAuth round trip, not an API-key call. Say so and point the user at
> the view's `⋯` menu; do not burn turns trying to fake it.

## Filter snippets

All twelve verified against a live workspace on 2026-09-05 — every one is accepted by `IssueFilter`.
Still dry-run them: a filter can be well-formed and reference a label or team this workspace lacks.

| Want | `filterData` |
|---|---|
| Assigned to me | `{"assignee":{"isMe":{"eq":true}}}` |
| Unassigned | `{"assignee":{"null":true}}` |
| Not done or cancelled | `{"state":{"type":{"nin":["completed","canceled"]}}}` |
| In progress | `{"state":{"type":{"eq":"started"}}}` |
| Urgent or high priority | `{"priority":{"in":[1,2]}}` |
| Has a label | `{"labels":{"some":{"name":{"eq":"bug"}}}}` |
| In one team | `{"team":{"key":{"eq":"ENG"}}}` |
| In the active cycle | `{"cycle":{"isActive":{"eq":true}}}` |
| Untouched for 30 days | `{"updatedAt":{"lt":"-P30D"}}` |
| Created in the last week | `{"createdAt":{"gt":"-P7D"}}` |
| Several conditions, all | `{"and":[{...},{...}]}` |
| Several conditions, any | `{"or":[{...},{...}]}` |

Priority is `0` no priority, `1` urgent, `2` high, `3` medium, `4` low. `0` is not "lowest" — a
`lte` comparison will silently sweep in every unprioritised issue.

Date filters take ISO-8601 durations as well as timestamps. Negative is in the past: `-P30D` is
thirty days ago, `P7D` is seven days from now.

## Bulk and repeatability

Linear stores `filterData` **verbatim** — it does not normalise or rewrite what you send, so a view
read back is byte-identical to the definition that created it. Round-tripping is lossless, which is
what makes a file the reliable source of truth.

When the user wants the same view across many labels, teams or people, keep the definitions in one
JSON file they own and generate from it. That file, not the Linear workspace, becomes the source of
truth, and re-running is how they recover from someone deleting a view.

```json
[
  {"name":"Bugs — open",   "filterData":{"and":[{"labels":{"some":{"name":{"eq":"bug"}}}},{"state":{"type":{"nin":["completed","canceled"]}}}]}},
  {"name":"Stale — 30d+",  "filterData":{"and":[{"updatedAt":{"lt":"-P30D"}},{"state":{"type":{"nin":["completed","canceled"]}}}]}}
]
```

Before a bulk run, query `customViews` for existing names. Creating a view whose name already exists
silently produces a duplicate — Linear does not enforce unique names, and the user ends up with two
identical entries they cannot tell apart in the sidebar.

## Guardrails

Each of these exists because it is a real way to waste the user's time or damage their workspace.

- **Never invent a `filterData` shape.** Read it from an existing view, or dry-run it. An unverified
  filter that parses but matches nothing looks like working software.
- **Never echo the API key.** Not in a command, not in an error message, not to confirm it is set.
- **Do not create views the user did not ask for.** A sidebar full of speculative views is worse than
  an empty one, and they have to delete each by hand.
- **`shared: true` is a workspace-visible act.** Default to personal; ask before sharing.
- **Deleting views is destructive and not undoable.** Confirm each one by name, never bulk-delete on
  a pattern match.
- **Do not invent an `icon` name** to make a view look finished. Omitting it costs nothing; a wrong
  one fails the whole mutation.
- **Say which label semantics you used** — name or ID — whenever a duplicate name exists across
  teams. The user cannot see that choice in the sidebar, only in the behaviour months later.
