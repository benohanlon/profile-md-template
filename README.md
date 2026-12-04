# Create your own CYOA profile.md

Share a `profile.md` alongside your CV or in a follow-up. Send a short prompt that points to your profile. People paste it into their own AI, ask their own questions and get straight to the work that matters to them. They can also explore it as a Choose Your Own Adventure.

**[Create your own profile.md](#make-your-own)** · [Try Ben’s worked example](https://benohanlon.md/)

## Use with Hermes

Use the [CYOA Profile skill](hermes/README.md) to draft your profile in Hermes and prepare the prompt you’ll share.

## Make your own

Bring your CV or résumé and a few examples of work you want to share. Use the starter to assemble your profile, with [Ben’s Markdown source](https://benohanlon.md/benohanlon.md) as a worked example.

The starter has bracketed placeholders for your introduction, work preferences, cases, method and writing. Standalone italic paragraphs guide your AI.

**Rebuild prompt**

```text
I’m your pilot. Start with my CV or résumé. If I haven’t shared it yet, ask me for it before drafting. Read the starter profile.md in my copy, or https://raw.githubusercontent.com/benohanlon/profile-md-template/main/profile.md . Follow its standalone italic instructions. Read https://benohanlon.md/benohanlon.md as a worked example of structure, not as facts about me. If you can’t open the Markdown, ask me to paste or upload it.

Build my CYOA profile.md from my résumé and any links, notes or answers I provide. Fill the placeholders with my material. Use Ben’s profile only for structure. Ask me what work I want, where I’m a good fit and which introductions I welcome. Use my supported cases, methods, writing, projects and approved contact routes. Ask a focused question about any material gap and leave out unsupported claims. Write my opening scene and choices, and connect each to evidence about me.

Return the Markdown and a short sharing prompt for review. Separate my contribution from team results. Use evidence links a recipient can open, or identify the supporting attachments. Help me test a real reader question in a new chat with only the material I intend to send. Make clear that the reader directs their own AI and can question the claims or change route.

If I ask for a website, read AGENTS.md in the GitHub starter, generate both pages and the agent quickstart, and show me the preview. Confirm what I want to make public before publishing.
```

### Draft and share the Markdown

1. Give your AI the rebuild prompt, your CV and one piece of work you can back up. Paste or attach the starter if it cannot read the link.
2. Review the draft. Correct facts, answer important questions and choose what you want to share. Leave unsupported claims out.
3. Start a new chat with only the profile, supporting files or accessible links, and the sharing prompt you intend to send. Ask a real question and follow the answer to the evidence.
4. Share the reviewed file or link alongside your CV or in a follow-up. Sending `profile.md` alone does not send locally linked work samples. A website, GitHub account and custom domain are optional for this route.

For an attachment, a reader can use:

> Read the attached profile.md and supporting work. Answer my question directly, or give me a few places to start. Show me the evidence and tell me what you can’t verify. I’ll choose where we go.

For a hosted profile, replace “the attached profile.md” with its URL. If the reader’s AI cannot open it, paste or upload the Markdown and supporting material.

### Optional: publish a website

1. Click **Use this template** on GitHub and create a repository.
2. Open your copy with an AI that can edit its files. Give it your reviewed profile and ask it to follow `AGENTS.md` to build the website.
3. Preview both generated pages and the agent guide. Follow a real question to its evidence and check the copied URLs. To generate the pages yourself, run `node scripts/build.cjs`, then `node scripts/build.cjs --check`.
4. Choose what you want to make public. Before publishing, state in your README which terms apply to the biography, writing and artwork you add. Keep the starter’s MIT notice and the bundled parser’s own notice. When you’re ready to publish, commit your changes and enable GitHub Pages from the root of your default branch. Your Markdown will be available at `profile.md` on your site. A custom domain is optional. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

## Join in

Ben O’Hanlon demoed CYOA Profile at [AI Builders LCR](https://www.aibuilderslcr.co.uk/), the Liverpool City Region community for people building with AI. Thanks to Alex Keyter ([@a-keyter](https://github.com/a-keyter)) from Generative Minds for helping bring the community together.

To test it, ask a question you would actually ask a prospective collaborator. Tell us what you asked, whether you reached something useful and where you got stuck. [Give feedback](https://hiddenjobs.ai/profile-md/#feedback)

- [Show what you built](https://github.com/benohanlon/profile-md-template/discussions). Share a link and tell us where you got stuck.
- [Contribute to the starter](CONTRIBUTING.md). Report a problem, suggest an improvement or submit a fix.

Built from [benohanlon.md](https://benohanlon.md/). The starter is MIT-licensed. The bundled Markdown parser carries [its own licence notice](scripts/vendor/marked.LICENSE.md).
