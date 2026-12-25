---
title: "Skill package requirements"
description: "A skill must be a .zip file of at most 50 MB that contains a SKILL.md with name and description in its frontmatter."
id: package
sidebar_label: "Skill package requirements"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Skill package requirements

A skill must be a .zip file of at most 50 MB that contains a SKILL.md with name and description in its frontmatter.

> Deprecated.

**Requirement level:** Required

- Only `.zip` files are accepted ("Only .zip files are allowed"), up to 50 MB.
- The zip file must be readable ("Invalid zip file: cannot be parsed").
- It must contain a `SKILL.md` file ("Invalid skill zip: missing SKILL.md file").
- The frontmatter of `SKILL.md` must have `name` and `description`.
- Duplicate skill name: the system asks 'Skill "…" already exists. Do you want to override it?'.

## Used in these guides

- [Upload a skill](../../guides/skill/upload.md) — Upload a skill package (.zip with SKILL.md) to Studio. Skills cannot be attached to agents or workflows yet.
