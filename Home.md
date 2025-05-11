# SmartMotion.nvim Overview

Welcome to the SmartMotion documentation! This plugin is built around the idea that motions should be smart, modular, and composable — allowing you to move through your codebase like a pro with a system you can fully customize.

Below is a high-level summary of what each document covers and how it fits into the ecosystem.

---

## 📦 Registering

Learn how to register your own motions and presets.

Covers:
- How motion definitions work
- How to register single or multiple motions
- infer behavior for supporting native-style operations (like dw, ciw)
- Metadata and mapping options

➡️ View [Registering](https://github.com/FluxxField/smart-motion.nvim/wiki/Registering)

---

## ⚙️ Presets

A guide to the built-in presets and how to use or customize them.

Covers:
- Available preset categories (words, lines, search, delete, yank, change)
- Enabling or excluding mappings
- Linking to the Presets Reference

➡️ View [Presets](https://github.com/FluxxField/smart-motion.nvim/wiki/Presets)

---

## 🧱 Collectors

Collectors define the search range for your motion targets.

Covers:
- What a collector is and does
- Built-in collector options like lines
- Future ideas (e.g., multi-buffer collection)

➡️ View [Collectors](https://github.com/FluxxField/smart-motion.nvim/wiki/Collectors)

---

## 🔎 Extractors

Extractors determine what kind of target you’re looking for.

Covers:
- Built-in extractors like words, chars, text_search
- Example use cases

➡️ View [Extractors](https://github.com/FluxxField/smart-motion.nvim/wiki/Extractors)

---

## Modifiers

Modifiers let you modify, or add to the metadata provided by the extractors. This gives you the ability to do all kinds of amazing things like:
- Calculate weights for targets.

➡️ View [Modifiers](https://github.com/FluxxField/smart-motion.nvim/wiki/Modifiers)

---

## 🧹 Filters

Filters narrow down the targets returned by extractors.

Covers:
- Pass-through vs conditional filters
- Built-ins like default and filter_visible_lines
- Future support for direction-based filtering (e.g., AFTER_CURSOR)

➡️ View [Filters](https://github.com/FluxxField/smart-motion.nvim/wiki/Filters)

---

## 🎨 Visualizers

Visualizers control how targets appear in the UI.

Covers:
- How hint labels are applied
- Smart dimming behavior
- Customization options

➡️ View [Visualizers](https://github.com/FluxxField/smart-motion.nvim/wiki/Visualizers)

---

## 🧠 Actions

Actions define what happens when a user selects a target.

Covers:
- Built-in actions: jump, yank, delete, change, restore
- Using merge() to combine actions
- Creating custom actions

➡️ View [Actions](https://github.com/FluxxField/smart-motion.nvim/wiki/Actions)

---

## ✨ Custom Motions

Step-by-step guide to building a custom motion from scratch.

Covers:
- Choosing a collector, extractor, visualizer, and action
- Optional filters and wrappers
- Registering it all together

➡️ View [Custom Motions](https://github.com/FluxxField/smart-motion.nvim/wiki/Custom Motions)

---

## 🚀 Advanced

Explore deeper features like flow state and motion chaining.

Covers:
- Flow state and how SmartMotion mimics native feel
- Multi-target actions
- History and chaining logic

➡️ View [Advanced](https://github.com/FluxxField/smart-motion.nvim/wiki/Advanced)

---

## ⚙️ Config

Describes the options available in setup({}).

Covers:
- Global config like keys, highlight, presets
- How to override highlight groups or provide custom colors

➡️ View [Config](https://github.com/FluxxField/smart-motion.nvim/wiki/Config)

---

## 🐞 Debugging

Tips for testing and debugging your custom motions.

Covers:
- Visualizer debugging
- Logging with core.log
- Inspecting motion state manually

➡️ View [Debugging](https://github.com/FluxxField/smart-motion.nvim/wiki/Debugging)

---

Happy motion building!