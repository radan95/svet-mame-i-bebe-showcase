# Svet mame i bebe

**A cycle, fertility and pregnancy app for women in the Western Balkans.**

The name means "The world of mom and baby".

**[Download on the App Store](https://apps.apple.com/rs/app/svet-mame-i-bebe/id6761769124)**

> The source code is private. This page explains why the product exists and how I approached it.

## The problem

Information about a cycle or pregnancy is often scattered across calendars, notes and separate apps. I wanted one place that speaks the user's own language and stays useful as her needs change.

## How it started: three sheets of paper

The app began with a pen and three sheets of paper, one for each phase: tracking the cycle, planning a pregnancy, and pregnancy itself.

1. **Paper first.** I gave each phase its own sheet and worked through them separately.
2. **Research.** I went online to learn what each phase should include.
3. **Structure.** I planned how the database should be organized and what it needs to hold.
4. **Design.** I made a plan for the design.
5. **Building.** Only then did development start.

```mermaid
flowchart LR
    A["Three sheets of paper"] --> B["Research"] --> C["Data structure"] --> D["Design plan"] --> E["Building the app"] --> F["App Store"]
```

## How I approached it

**One app for three stages of life.** Tracking a cycle, planning a pregnancy and being pregnant are different needs, but often the same person. The app changes with her, so she does not have to start again somewhere else.

**Local language from the start.** Serbian, Croatian, Bosnian, Montenegrin and Macedonian are separate versions, with content written for the region.

**AI as support, not as a doctor.** Ana, the AI companion, understands which stage the user is in. She gives general information and encouragement, and points to a doctor when a question calls for one.

**Let the basics stay free.** Tracking is available to everyone. The subscription covers extras such as more conversations with Ana and the full nutrition section.

**Treat privacy as a product requirement.** Health information is personal, so I consider privacy when planning every feature.

## What it does

- Tracks the cycle, symptoms and mood
- Estimates fertile days and upcoming periods
- Follows pregnancy week by week
- Offers Ana, an AI companion
- Includes local recipes, meal planning and a shopping list

## My part

I took the idea from paper to the App Store. I did the research, planned the structure and defined the user experience, the content and the limits of the AI companion, then led testing and release. AI coding agents wrote the code under my direction.

**Built with:** React Native, TypeScript and a large language model

**Status:** live on the App Store since May 2026. Latest version: 1.0.9 (November 2026).

The app is for tracking and general information. It is not a medical device or a method of contraception.
