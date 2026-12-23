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
| Body | The user's own words, copied exactly: same language, spelling and punctuation. Leave out only the request itself, such as "capture this idea:" |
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
| Repository not found | It does not exist, or this session has no access to it. Say the idea is not saved yet and ask whether to create a private repository. On a yes, run `gh repo create "$REPO" --private` (or the matching tool) and save the idea. |
| Repository is public | Save nothing there. Tell the user, and ask them to make it private or name another one. |
| Anything else | Say the idea is not saved, give the reason, and repeat the idea's full text so the user can copy it. |

An idea is saved only when GitHub returned an issue URL. Discuss, improve or build the idea only when the user asks for that.

## Look back

| The user wants | Command |
|---|---|
| Recent ideas | `gh issue list -R "$REPO" -l idea` |
| Ideas about something | `gh issue list -R "$REPO" -l idea -S "checkout"` |
| One idea in full | `gh issue view 12 -R "$REPO"` |
| To archive an idea | `gh issue close 12 -R "$REPO"` |

Set `REPO` as above first. Show a list as one line per idea: number, title, topics, date.
