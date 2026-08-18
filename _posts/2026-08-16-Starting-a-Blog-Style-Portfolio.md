---
layout: post
title: Starting a Blog Style Portfolio
date: 2026-08-16
tags:
  - Static-Site-Generation
---
## Motivation

I am a generalist. Sure, I have a Bachelor's in Software Engineering, but I don't prefer computer work. I prefer the satisfaction of physical builds. I also have lots of skills and hobbies that just do not fit on a concise resume, and as a result, I get the feeling that my resume is weak. Rather than bang my head against a resume that hasn't gotten me far, I figured I would try a different approach. This is that different approach: a blog style portfolio where I post about current and past projects in order to showcase my varied skills and interests.

## The Structure

As stated, each of these posts will focus on some project. The post will define the project, explain choices made during the project, showcase photos of the project, and explain the skills involved in the project.

## Surprise!
This blog is one such project! So, continuing forth, I will be explaining this blog, the technologies I use, my plans for it, etc.

## How Did I Self-Host a Blog?

This project uses these tools: Jekyll, Git, Obsidian (optional)

The first iteration of this site was spun up with a basic [Jekyll](https://jekyllrb.com) project in probably about 30 minutes time. After a quick review of the examples that were generated, I made a template in my [Obsidian](https://obsidian.md) vault, where this blog project exists, and I got busy typing. 

Once I have some content to post on the site, I can push it to GitHub and a GitHub Action will publish the changes. GitHub Pages has a built in Action for Jekyll, so it is easy to set up.

## Other Blog Content

While the bulk of this post was 30 minutes to see it on site, I spent quite a lot of time figuring out how to list posts by tag so that users can find certain types of projects they are interested in. Every post has tag metadata that I use to categorize each post. This particular post has the tag "Static-Site-Generation". To see this page, you can click [here]({% link posts-by-tag.html%}) or click on "Posts by Tag" at the top of the site.

There is also an [About Me]({% link about-me.md %}) page that just lists a bit of personal information about me, like hobbies.