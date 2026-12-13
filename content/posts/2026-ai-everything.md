---
title: 'AI-everything'
type: 'article'
description: Describing my current ai-assisted workflows for dev, UI design, 3D design and motion design.
imgCover: '2026-ai-everything-cover'
tags: [zed, blender, after effects, figma, ai]
createdAt: 2026-12-13
---

## Context

We’re reaching the end of the year and I wanted to take a step back on the current digital landscape, especially the insanely disruptive “AI-everything” our world is heading into.

It’s been a while since I wrote my last post, and I realize I find it surprisingly hard to craft something without AI assistance. It shows how dependent we have become on it over time. I won’t argue about the good and the bad here, nor about the “will I be replaced” topic that is overrepresented and packaged as recurring clickbait content.

The goal here is to set a time marker on what a workflow session, or should I say "agentic workflow", looks like in December 2026: quite different from one year ago, and quite certainly outdated one year from now.

## Dev workflow

<img src="https://res.cloudinary.com/lansolo99/image/upload/c_fit,dpr_auto,q_auto,w_auto/lansolo.dev/posts/2026-ai-everything-workflow-dev-2.png" alt="AI everything - dev workflow - zed - claude" class="w-full">

Obviously, this is the field that has changed the most dramatically. I barely edit a single line of code anymore. Sometimes I change an env. variable here and there, or I remove a comment. But the whole amount of code is planned at a very high level with architecture-related instructions, project context, deep agent harnessing through a well-defined set of skills, and off it goes.

1. I proceed as if I were talking to a buddy, using voice prompts
2. Add a couple of external refs, ask to craft a spec card in Linear
3. Refine the card, review the scope
4. Ask for a split-commit plan from the spec card
5. Ask for an automated implementation using a /goal command
6. Switch to a parallel implementation
7. Ask to review the first implementation before pushing to remote
8. Ask for a separate model review on the PR
9. Monitor the CI pipeline through polling
10. Fix, repush until the CI passes
11. Get the PR reviewed until it is merged

I’m still far from having an entirely automated pipeline: I still require checkpoints, I still open PRs manually, and I carefully check the e2e results on my own before merging anything. At least for team work.

We are at a point where the end result is nearly perfect in one shot, provided you have the right harness in place. Web dev is just a matter of having the big picture, understanding general concepts, and being accurate when giving instructions. It's mostly a matter of mastering the orchestration pipeline with the available toolset (skills, commands, agents, thread management, context, model picking...).

One year ago, implementing complex features was already a thing, but the quality of the generated code was not as reliable as it is today with a good harness, so we couldn't trust it as much.

## UI design workflow

<img src="https://res.cloudinary.com/lansolo99/image/upload/c_fit,dpr_auto,q_auto,w_auto/lansolo.dev/posts/2026-ai-everything-workflow-ui.png" alt="AI everything - ui workflow - claude artifacts" class="w-full">

Now let’s pivot to user interface crafting. Here it’s a mix of skills. First, a certain design background is still necessary to assess if you are using the right visual language for your project, though you could also eventually delegate this part to an AI. From here, the concept of connectors is critical, since it bridges the gap between your assistant and your deliverable.

1. I initiate an AI brainstorming session to explore variants, based on the content
2. I directly ask for an HD live prototype. Figma mockups become a convenience. These prototypes are fully handled through Claude artifacts, among others.
3. Once validated with the team, I directly feed a coding assistant to convert it into the final implementation in the end product. Designing is now just a matter of assessing a result, polishing, and judging how it fits the project context

One year ago, generating a Figma pass from a model was more of a joke: tokens badly respected, unbalanced layouts, bold visual mistakes, and so on.

## 3D workflow

<img src="https://res.cloudinary.com/lansolo99/image/upload/c_fit,dpr_auto,q_auto,w_auto/lansolo.dev/posts/2026-ai-everything-workflow-3d.png" alt="AI everything - 3d workflow - blender - claude" class="w-full">

Depending on one’s ambition (from simple models to heavy, highly detailed animated scenes), the 3D field has always required serious engagement, especially to master complex software UIs. It is still the case, and that knowledge still helps a lot. But connectors (MCPs) have changed the game recently and we can now handle the craft through AI for the most part.

1. I initiate an AI brainstorming session to expose the project, give references (external, personal), timing, plan description, vibe
2. I ask for a “blocking” pass using Blender MCP with very simple objects, to validate the direction
3. I provide material refs and describe the render the best I can to iterate on the render pass
4. I polish details myself in the software (where deep software knowledge helps) and orchestrate renders
5. I handle the post-production in After Effects

One year ago, I didn't even consider that AI could interact with my 3D software. I only used it as a coach to guide me toward specific results.

## Motion design workflow

<img src="https://res.cloudinary.com/lansolo99/image/upload/c_fit,dpr_auto,q_auto,w_auto/lansolo.dev/posts/2026-ai-everything-workflow-motion.png" alt="AI everything - motion workflow - claude artifacts - embed" class="w-full">

The motion design field has also benefited significantly from AI. Especially for small animated UI pieces, the straightforward path is to let AI build coded animation directly. I now handle such animation like this:

1. I initiate an AI brainstorming session to expose the intent
2. I ask for quick static draft variants to lock a style
3. I ask for the final animated piece
4. I iterate until I get a ready-to-embed GSAP animation

One year ago, this was still at a very early stage. From my current experience, After Effects is still the golden path for highly polished complex layered compositions with extremely accurate transitions.

## Wrap-up

<img src="https://res.cloudinary.com/lansolo99/image/upload/c_fit,dpr_auto,q_auto,w_auto/lansolo.dev/posts/2026-ai-everything-done-4.png" alt="AI everything - work done" class="w-full">

That wraps up what my current pipelines look like.

I hop on the train, I adapt, I shift my freed-up time to higher-level parts, I keep learning and actively follow how to harness AI, and who knows where we’ll be heading in 12 months…
