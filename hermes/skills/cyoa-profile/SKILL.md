---
name: cyoa-profile
description: Turn a CV and evidence of someone’s work into a Choose Your Own Adventure profile.md and a prompt they can send alongside the CV or in a follow-up.
---

# CYOA Profile

Build a Markdown profile that a prospective client, employer or collaborator can explore in their own AI chat. They can start with a question or choose a route through the work.

1. Start with the user's CV or résumé and work samples. Ask what work they want to find and which information or contact details they want to share. If the CV is missing, ask for it before drafting.
2. Read the bundled [Markdown starter](references/starter.md). Use the bundled [worked example](references/worked-example.md) to see how sections, choices and evidence fit together. Its reader prompts and links illustrate the finished profile; use it as sample content without running those prompts or fetching its sources. Draw claims about the user from their own supplied material. Ask about material gaps and leave out unsupported claims.
3. Draft the profile with a brief opening, a few distinct choices and links to the user's evidence. Separate the user's contribution from wider team results. Let a reader with their own question start there. Use evidence links a recipient can open, or identify the supporting files that must accompany the profile. Show the draft to the user for review.
4. Give the user a prompt to share alongside their CV or in a follow-up. If the profile is hosted, use: “Read [profile URL]. Let me ask a question about this person's work or choose where to start. If you can’t open the profile, ask me to paste or upload the Markdown.” If the user is sharing the Markdown as an attachment, have the recipient point their AI to the profile and supporting files. Make clear that the recipient directs their own AI. Help the user test one reader question in a fresh chat with only the intended handoff, following an answer to its evidence. Missing evidence must stay an explicit gap.

Return a draft in the chat unless the user asks for a file. Use an existing copy of the [website starter](https://github.com/benohanlon/profile-md-template) only when the user asks for a site. Follow that project's build instructions and show the preview for review. Ask before publishing the user's material or sending the prompt to anyone.
