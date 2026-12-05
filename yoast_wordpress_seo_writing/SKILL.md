---
name: yoast_wordpress_seo_writing
description: Write and revise WordPress posts that reach Yoast green without keyword stuffing for a series the user wants published directly.
---

# Yoast SEO WordPress Writing

## Plan each post around one focus keyword

- Choose one focus keyword for the post and keep it in the title, the slug, the meta description and the planned headings before drafting.

- Check the site for an existing post on the same topic and change the angle or the keyword when a near duplicate already exists.

- Mark every price, shelf life, ingredient, delivery term and other shop fact that is not verified as a fact to check with the shop, and leave it out of the draft until it is verified.

## Draft for a green score

- Use the full focus keyword sparingly in the body, in the introduction, in one heading and in the conclusion, and use partial wording or variants in the other headings.

- Keep only one heading containing the full focus keyword so the share of headings containing the keyword stays low.

- Read the Yoast panel after drafting and revise density, heading wording and missing checks one at a time, then read the panel again before publishing.

- Keep the structure the site already uses, with a table of contents, question style headings, a FAQ section and a call to action, unless the user asks for a different structure.

## Check images links and claims

- Inspect each image visually before setting it and discard any image that shows a brand logo, a watermark or product packaging with a visible logo, even when that image was already clicked in the media grid.

- Write keyword alt text for the chosen image and check whether the same media file is already used on an older post, because setting its alt text also changes the alt text shown on the older post.

- Verify each outbound link from the site itself, such as a link in the footer of a published post, and add a verified outbound link to the call to action when the Yoast panel reports one missing.

- State no specific price, shelf life or ingredient that was not verified, and use a general instruction to ask the shop for the current detail instead.

## Publish and verify the result

- Publish through `browser.browse` with the exact approved text, slug, category and image, and read the live post back after publication.

- Record the live URL and the Yoast SEO and readability results for the post, and report both results as green, yellow or red rather than reporting publication alone.

- Fix a yellow post by reducing full keyword occurrences, by changing headings that repeat the full keyword and by adding a missing verified outbound link, while keeping the title, slug, meta description, images and category unchanged unless the user asks for a change.

- Report any older post whose displayed image alt text changed because a media file was reused, and name the shared file and the older post affected.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Draft a batch of posts first and publish them one at a time so a density or link problem found in the first post can be corrected in the rest of the batch.

- Ask the shop for one verified fact sheet covering prices, shelf life and ingredients before drafting a series, so fewer posts need a general ask the shop wording.

- Reuse a proven article structure for a new topic only when the new topic fits that structure, and change the headings and examples to fit the new topic rather than copying them unchanged.
