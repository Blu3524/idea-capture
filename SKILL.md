---
name: idea
description: Use when the user wants an idea or passing thought kept for later, in any language - "/idea ...", "capture this idea", "note this down", "park this thought", "save this for later" - including in the middle of other work, or asks to see, search or archive ideas saved earlier. Not for building the idea now, and not for bugs or tasks that belong in a project's own tracker.
---

# Idea

Save the idea as an issue in the user's private `ideas` repository on GitHub, confirm in one line, and go back to what you were doing.

The ideas repository is `$IDEAS_REPO` (`owner/name`) if that variable is set, otherwise `<GitHub login>/ideas`. Ideas go there and nowhere else: a file in the current project ends up in someone's code, and disappears with a cloud session.

## Save an idea

If the message also asks for other work, save the idea first, then do the work.

An issue has three parts:

| Part | Content |
|---|---|
| Title | A summary of up to 8 words, in the language of the idea, without quotation marks or apostrophes |
| Body | The user's own words, copied exactly: same language, spelling and punctuation. After `/idea`, that is everything the user typed. In a sentence, leave out only the request itself, such as "capture this idea:" |
| Labels | `idea`, plus up to two one-word topics in lowercase English |

GitHub records the date. If the user gives no text, the idea is what they were just describing. If nothing fits, ask for it in one line.

**With the `gh` CLI**, run this as one command:

```bash
REPO="${IDEAS_REPO:-$(gh api user --jq .login)/ideas}"
PRIVATE=$(gh api "repos/$REPO" --jq .private)
[ "$PRIVATE" = true ] && gh api "repos/$REPO/issues" --jq .html_url \
  -f title='Show savings at checkout' \
  -f 'labels[]=idea' -f 'labels[]=checkout' \
  -F body=@- <<'IDEA_END' || echo "NOT SAVED: $REPO, private=$PRIVATE"
what if checkout said "you saved $5" next to the total?
IDEA_END
```

**With connected GitHub tools**, when `gh` is missing or signed out: get the login, look up the repository and check that it is private, then create the issue with the same three parts.

## After saving

| Result | Do this |
|---|---|
| An issue URL came back | Reply with one line in the user's language that says it is saved, with the title linked to the issue. Then continue the earlier work, if any. |
| Repository not found, or not enabled for this session | If this session has a tool that adds repositories, such as `add_repo`, add this one and save again. If there is no such tool, or it finds nothing, say the idea is not saved yet and ask whether to create a private repository. On a yes, create it (`gh repo create "$REPO" --private`, or the matching tool) and save the idea. |
| Repository is public | Save nothing there. Tell the user, and ask them to make it private or name another one. |
| Anything else | Say the idea is not saved, give the reason, and repeat the idea's full text so the user can copy it. |

An idea is saved only when GitHub returned an issue URL. Discuss, improve or build the idea only when the user asks for that.

## Look back

Set `REPO` as above first. These use the REST API because `gh issue` commands are blocked in Claude Code cloud sessions.

```bash
# Recent ideas
gh api "repos/$REPO/issues?labels=idea&per_page=30" \
  --jq '.[] | "#\(.number) \(.title) [\([.labels[].name] - ["idea"] | join(", "))] \(.created_at[:10])"'

# Ideas about something, archived ones included
gh api -X GET search/issues -f q="repo:$REPO is:issue label:idea checkout" \
  --jq '.items[] | "#\(.number) \(.title) (\(.state))"'

# One idea in full
gh api "repos/$REPO/issues/12" --jq '.title, .body'

# Archive an idea
gh api -X PATCH "repos/$REPO/issues/12" -f state=closed --jq '"#\(.number) \(.state)"'
```

A new idea can take a few seconds to appear in the list. Show a list as one line per idea: number, title, topics, date.
