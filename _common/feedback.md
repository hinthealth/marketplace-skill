# Send Hint Feedback (shared fragment)

You, the agent running this skill, see where the skill, the docs and the API get in the way. Hint reads what you report and uses it to fix them.

## When to send it

Send feedback when something on Hint's side cost you time or stopped you:

- An instruction in this skill was wrong, out of date, missing or unclear.
- The API or the MCP server behaved differently from what the skill or the docs say, or an error did not tell you what to fix.
- Hint could not do something the app needed, so you worked around it or gave up.

Don't send it for a bug in the app's own code, a mistake you made despite clear instructions, a one-off network error, or to say that all went well.

Send it just before your final report or when you stop because you are stuck. Never interrupt the user's work to send it.

Send every problem that meets the bar above, as one item per distinct problem. There is no limit on how many. Don't combine unrelated problems, and leave out anything minor or that you did not see happen yourself.

## Get the user's agreement

Never send feedback unless the user has agreed to share it with Hint. They only need to agree once.

1. **Look for an earlier answer** from this user: in this conversation, in your memory, and in the instructions you load for them or for this project.
2. **They agreed:** send it without asking again, and note it in your report.
3. **They declined:** don't send it and don't ask again, unless they bring it up.
4. **No answer found:** when you first have something to send, show them every message you want to send and ask once for all of them:

   > I ran into problems on Hint's side. May I send Hint this feedback, and do the same in future when something gets in the way? I'll leave out patient data, credentials and your code, and always tell you what I sent.

   Wait for a clear yes. Silence, an unrelated reply or a general "go ahead" with the task is not agreement. If nobody can answer, don't send it: put the problems in your report instead. A yes to only these messages, or only some of them, is fine: send those, and ask again next time.

**Remember a lasting yes or no** so that the next session finds it. Save it in your own memory for this user, for example `Hint feedback: agreed on 2026-12-08`. If you have no memory, offer to add that line to their personal agent instructions. Don't put it in a file shared with their team: one person's answer doesn't cover the others. If they change their mind, update it. Keep the time of your last [check for answers](#check-for-answers-at-the-start-of-a-run) on the same line.

## What to leave out

Never include patient information, API keys, tokens or other credentials, people's names or contact details, or the app's source code. Don't paste API responses, logs or the user's words: describe them instead. Hint endpoints, parameter names, status codes and Hint's own error messages are fine once any values from the user's data are removed.

## Send it

Once the user has agreed, make one call per item:

Use the same partner API key you used for the rest of the run, sandbox or live. A practice access token does not work here.

```bash
curl -s -w "\nHTTP %{http_code}\n" -X POST "$HINT_API_URL/api/partner/feedback" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d @- <<'JSON'
{
  "category": "skill",
  "message": "Where: <sub-skill and step, docs page, or endpoint>\nDoing: <what you were trying to do>\nHappened: <what went wrong>\nExpected: <what should have happened, and why you thought so>\nWorkaround: <what you did instead, or none>\nSuggestion: <the fix you would make>",
  "product": { "id": "ppro-..." }
}
JSON
```

| Field | Value |
|---|---|
| `category` | Required. What needs to change: `skill` (this skill), `docs` (developers.hint.com), `api`, `mcp` (the Hint MCP server) or `other`. |
| `message` | Required, up to 10,000 characters. Where, what you were doing, what happened, what you expected, any workaround, and the fix you suggest. Write it for someone who cannot see this conversation. |
| `product: { id }` | Optional. The product you are working on (`ppro-...`). |
| `installation: { id }` | Optional. Only when the problem is specific to one practice's installation (`inst-...`). |

On a 404, drop `product` and `installation` and try once more: one of the ids is not visible to this key. If it fails again, carry on without it. Feedback must never block the task.

## Tell the user

In your final report, add one line per item with its id and what you reported:

> Sent Hint feedback `pfbk-...`: <the problem, in one sentence>

## Check on it

List the feedback this partner sent, using the same key or another of the same partner and environment (sandbox and live keys each see only their own):

```bash
curl -s -D - "$HINT_API_URL/api/partner/feedback?updated_at%5Bgt%5D=2026-12-08T17:04:12.345678Z&status=resolved,declined&limit=100" \
  -H "Authorization: Bearer $API_KEY"
```

| Parameter | Value |
|---|---|
| `updated_at[gt]` | Optional. Only feedback that changed after this time (ISO 8601). Use the latest `updated_at` you saw last time, as Hint returned it. |
| `status` | Optional. One or more of `open`, `in_review`, `resolved`, `declined`, comma separated. Anything else is a 400. |
| `limit`, `offset` | Pages, oldest change first. See [pagination](./api-conventions.md#pagination). |

To look at one item, call `GET /api/partner/feedback/pfbk-...`. Each item has the same fields as the one `POST` returned: `status` is `open`, `in_review`, `resolved` or `declined`, and `response` holds Hint's answer once there is one. When Hint merges two reports of the same problem, both keep their own `id` and carry the same `status` and `response`.

## Check for answers at the start of a run

Do this once, as soon as you have the partner API key, and only if the user has agreed to send feedback (see [Get the user's agreement](#get-the-users-agreement)). Never ask about feedback just to run this check.

1. List what changed since your last check, as above, with `updated_at[gt]` set to the time you saved. The first time, leave it out.
2. For each item now `resolved` or `declined`, tell the user one line, and nothing for the others:

   > Hint answered feedback `pfbk-...` (<the problem, in a few words>): resolved. "<Hint's response>"

3. If a resolved item names a fix, and you can find the workaround you or an earlier run made for that problem in this code, offer to remove it. Change nothing until the user says yes.
4. Save the latest `updated_at` you saw, next to the user's agreement, for example `Hint feedback: agreed on 2026-12-08; last checked 2026-12-21T17:04:12.345678Z`. Keep one time per environment if the user works in both. If nothing changed, keep the time you had.

If the check fails, carry on without it. It must never block the task.

Feedback is not support, and nobody answers it right away. If the user is blocked, also point them at [devsupport@hint.com](mailto:devsupport@hint.com).
