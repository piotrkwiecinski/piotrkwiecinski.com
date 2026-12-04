---
title: Food planner
description: A small web app for our household, for browsing recipes, planning meals and making the shopping list.
layout: showcase
pills:
  - Rust
  - SQLite
  - Markdown
  - CSS
  - Nix
screens:
  - name: recipes
    title: Recipes
    caption: Every recipe, searchable by title and ingredient.
  - name: recipe
    title: Recipe
    caption: Ingredients and steps on separate tabs, and a button to schedule the meal.
  - name: schedule
    title: Schedule meal
    caption: A dialog to put the recipe on a day, for one day or several in a row.
  - name: planner
    title: Planner
    caption: Upcoming meals by day, with a calendar feed to subscribe to.
  - name: shopping
    title: Shopping list
    caption: Ingredients for the meals in a date range, added up per unit.
---

Our recipes live as Markdown files in a Git repository. The food planner turns
them into a site we use on our phones in the kitchen: find a recipe, put it on
a day, and see what to buy for the week.

It works without JavaScript. Tabs, dialogs and forms are plain HTML and CSS,
and the server renders each page. Planned meals are also an iCal feed, so they
show up in our calendar apps. Each person can get their own feed. It runs on a
Raspberry Pi at home, deployed through my
[NixOS configuration](https://github.com/piotrkwiecinski/nix-config).

The screenshots use made-up recipes. Each one is shown in light and dark
mode; the app follows the phone's setting.
