---
slug: 2026-12-05/the-future-of-the-draupnir-project
title: The future of The Draupnir Project
authors: [cat]
tags: [cat, t&s, draupnir]
---

In this post im laying out my plans for The Draupnir Project going forward as we execute the transition from Gnuxie as lead maintainer to Cat as interim lead maintainer of development and lead maintainer of documentation and devops and systems administration.

<!-- truncate -->

## Gnuxie is leaving the project

Its sad but its how things are Gnuxie has decided to step down from the project and i was given the responsibility if i accept to attempt to give the project a future. This blog post is dedicated to me talking about what i know to be in said future and what i definitively am leaving up to the community of stakeholders and the longhouse together with the maintainer team we have left.

### What will change when?

Gnuxie has effectively left the project already before this post was written for the purposes of writing code. She is going to be rapidly but controllably be stepping down completely from all other responsibilities. The responsibility that i expect she is going to stay around the longest for but i want to let her abandon is the docker namespace. I want to long term make sure that she can step away from the project and not carry that burden.

#### Docker Namespace changes

3.3.0 will officially announce that the [hub.docker.com/r/gnuxie/draupnir](https://hub.docker.com/r/gnuxie/draupnir) namespace is deprecated and will size being used at the latest 2028-01-01. And any improvements like publishing updated images for existing supported releases will not make it to Docker Hub during this period.

Releases will still continue being published in our GHCR namespace of [ghcr.io/the-draupnir-project/Draupnir](https://ghcr.io/the-draupnir-project/Draupnir)

#### Governance

With Gnuxie leaving the project that leaves us without a lead maintainer for code as while i have since the creation of the docs repo been lead of documentation and i have taken the informal role of lead of devops and systems administration under Gnuxies tenure this will have to solidify into being my formal areas of responsibility. I will also be interim lead maintainer for the codebase but i want to find a permanent solution to this.

From my perspective the lead role is not about being a dictator as the longhouse process and all the other governance vision and culture in the project is clear on that we are ultimately servants of the community. The Draupnir Project is not meant to be lead by one dictator creature its meant to be a community effort even if it has a visionary or set of visionaries helping said community realize what is possible.

### The Winterize Project

The Winterize Project is my working name for the project that we will be picking up due to Gnuxies departure of working on preparing the project for the winter that is coming. Without a surge in new contributor capacity from our existing base and new blood we simply dont have the resources to properly develop new features. We dont yet know if we have the resources to do proper maintenance so number one on our priority list is to buy time and that is what the Winterization project is dedicated to.

#### Node 26 Default

Why are we switching to NodeJS 26 as our default Node version if we are lacking maintaining capacity one may wonder then? This change has been toyed with in my head since summer and i have been talking about preparing for this since CI in a Box was only a dream. And well the box paid off it has helped us validate node 26 and them NixOS due to a regression in node 24 was forced to switch to node 26 to unbreak Draupnir against upstream default but at least thanks to the box i was able to say yes this has upstream testing.

Thanks to NixOS and Emma we had this change battle tested already and Ci in a box is reporting all green on this before the invite break happened but that is not the fault of node26 its a known bug we cant address currently.

The ultimate purpose of Node 26 being our default node version is to buy us more time as it buys us the whole lifecycle of node 26 of security fixes for anything that is a security flaw in node it self not our dependencies.

### Closing toughts

I dont know what the future holds for the project is a honest assessment to make but what i do know is that we have a large community of users and we have a chance at a future. And with developments like policy servers and with the work matrix.org T&S are cooking that i got to talk with them about during conference i can say exiting things are in my todo list but this development will ofc change things.

So to wrap up this blog post i want to on behalf of The Draupnir Project thank Gnuxie for her contributions and wish her well in future adventures.
