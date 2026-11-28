---
title: Documentazione Generale
description: Create stunning, fast and SEO-optimized documentation sites with Nuxt UI.
---

::u-page-hero{class="dark:bg-gradient-to-b from-neutral-900 to-neutral-950"}
---
orientation: horizontal
---
#top
:hero-background

#title
Documentazione [Generale]{.text-primary}.

#links
  :::u-button
  ---
  to: /getting-started
  size: xl
  trailing-icon: i-lucide-arrow-right
  ---
  Inizia
  :::

#default
  :::prose-pre
  ---
  code: |
    export default defineNuxtConfig({
      modules: [
        '@nuxt/ui',
        '@nuxt/content',
        'nuxt-og-image',
        'nuxt-llms'
      ],

      css: ['~/assets/css/main.css']
    })
  filename: Example
  ---

  ```ts [nuxt.config.ts]
  export default defineNuxtConfig({
    modules: [
      '@nuxt/ui',
      '@nuxt/content',
      'nuxt-og-image',
      'nuxt-llms'
    ],

    css: ['~/assets/css/main.css']
  })
  ```
  :::
::

::u-page-section{class="dark:bg-neutral-950"}
#title
Documentazione per non dimenticare

#features
  :::u-page-feature
  ---
  icon: i-lucide-palette
  ---
  #title
  Linguaggi di programmazione

  #description
  .NET, Python, Javascript, Typescript, Golang, Bash.
  :::

  :::u-page-feature
  ---
  icon: i-lucide-type
  ---
  #title
  TotalAgility

  #description
  Creazione progetti, mantenimento infrastruttura, e etc...
  :::

  :::u-page-feature
  ---
  icon: i-lucide-layers
  ---
  #title
  Workflow progettazione

  #description
  schemi per realizzare processi in base al cliente.
  :::

  :::u-page-feature
  ---
  icon: i-lucide-search
  ---
  #title
  Workflow con Github


  #description
  Descrizione per deploy servizi e app web per Cloud Run.
  :::

  :::u-page-feature
  ---
  icon: i-lucide-navigation
  ---
  #title
  Tools 

  #description
  descrizione per wget, nuget, choco, curl, e etc...
  :::

  :::u-page-feature
  ---
  icon: i-simple-icons-docker
  ---
  #title
  Conteinerizzazione app

  #description
  Dockerfile, docker-compose.yaml
  :::
::
