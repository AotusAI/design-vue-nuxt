---
name: Vue and Nuxt design rules
description: Vue and Nuxt design edit rules. Use when editing Vue and Nuxt source from Design Mode or for design changes in that stack.
trigger: manual
---
# Vue and Nuxt: Design Mode edit rules

Vue single-file components with <script setup>. Change classes in <template> or rules in the component's <style> block (keep scoped as it is). Nuxt auto-imports components from components/; do not add imports for them.
