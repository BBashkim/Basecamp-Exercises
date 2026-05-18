---
name: saas-redesign
description: Redesign Vue 3 app UI to a modern SaaS-style interface with a dark vertical sidebar replacing the horizontal top nav bar
---

# SaaS UI Redesign Skill

Redesign the inventory management app's layout from a horizontal top nav to a modern SaaS-style vertical sidebar. **All file edits must be delegated to the vue-expert agent.**

## What This Skill Does

Converts the layout from:
```
[Top Nav Bar 70px — logo + links + profile]
[Filter Bar — sticky below nav]
[Main Content]
```

To:
```
[Dark Sidebar 240px] | [Filter Bar — sticky top]
  logo               | [Main Content / Router View]
  nav links (vert.)  |
  profile (bottom)   |
```

## Step 1: Delegate to vue-expert

Spawn the vue-expert agent with the following complete specification. Provide it all context — it has no memory of this conversation.

### Context to pass to vue-expert

- Working directory: `client/src/`
- Files to modify: `App.vue` and `components/FilterBar.vue`
- The app uses Vue 3 Composition API (Options API style with `setup()`), Vue Router, and global CSS in `App.vue`
- Current layout: `.app` is a column flex — `<header class="top-nav">` at top, then `<FilterBar />`, then `<main class="main-content"><router-view /></main>`
- Target: `.app` becomes a row flex — `<aside class="sidebar">` on the left, `<div class="content-area">` on the right containing FilterBar and main

---

### App.vue — Template Replacement

Replace the entire `<template>` block with:

```html
<template>
  <div class="app">
    <aside class="sidebar">
      <div class="sidebar-logo">
        <h1>{{ t('nav.companyName') }}</h1>
        <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
      </div>

      <nav class="sidebar-nav">
        <router-link to="/" :class="{ active: $route.path === '/' }">
          {{ t('nav.overview') }}
        </router-link>
        <router-link to="/inventory" :class="{ active: $route.path === '/inventory' }">
          {{ t('nav.inventory') }}
        </router-link>
        <router-link to="/orders" :class="{ active: $route.path === '/orders' }">
          {{ t('nav.orders') }}
        </router-link>
        <router-link to="/spending" :class="{ active: $route.path === '/spending' }">
          {{ t('nav.finance') }}
        </router-link>
        <router-link to="/demand" :class="{ active: $route.path === '/demand' }">
          {{ t('nav.demandForecast') }}
        </router-link>
        <router-link to="/reports" :class="{ active: $route.path === '/reports' }">
          Reports
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div class="content-area">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>
```

The `<script>` block does not change.

---

### App.vue — Global CSS Replacement

In the `<style>` block (global, no `scoped`):

1. **Change** `.app` from `flex-direction: column` to `flex-direction: row`
2. **Remove** these rule blocks entirely: `.top-nav`, `.nav-container`, `.nav-container > .nav-tabs`, `.nav-container > .language-switcher`, `.logo`, `.logo h1`, `.subtitle`, `.nav-tabs`, `.nav-tabs a`, `.nav-tabs a:hover`, `.nav-tabs a.active`, `.nav-tabs a.active::after`
3. **Add** the following new rules after the `.app` rule:

```css
.sidebar {
  width: 240px;
  min-width: 240px;
  height: 100vh;
  position: sticky;
  top: 0;
  background: #0f172a;
  border-right: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  z-index: 100;
}

.sidebar-logo {
  padding: 1.5rem 1.25rem 1.25rem;
  border-bottom: 1px solid #1e293b;
}

.sidebar-logo h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #f8fafc;
  letter-spacing: -0.025em;
  margin-bottom: 0.2rem;
}

.sidebar-subtitle {
  font-size: 0.75rem;
  color: #475569;
  font-weight: 400;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  padding: 0.75rem 0.75rem;
  gap: 0.25rem;
  flex: 1;
}

.sidebar-nav a {
  display: block;
  padding: 0.5rem 0.75rem;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: 6px;
  border-left: 3px solid transparent;
  transition: all 0.15s ease;
}

.sidebar-nav a:hover {
  color: #e2e8f0;
  background: rgba(255, 255, 255, 0.05);
}

.sidebar-nav a.active {
  color: #f8fafc;
  background: rgba(37, 99, 235, 0.15);
  border-left-color: #2563eb;
}

.sidebar-footer {
  padding: 1rem 0.75rem;
  border-top: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.content-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  overflow-y: auto;
  height: 100vh;
}
```

4. **Update** `.main-content` — remove `max-width: 1600px` and `margin: 0 auto` (the sidebar already constrains the layout width). Keep `padding: 1.5rem 2rem` and `flex: 1`.

---

### FilterBar.vue — CSS Change

In the `<style scoped>` block, update `.filters-bar`:

```css
/* Change: */
top: 70px;
/* To: */
top: 0;
```

Also update `.filters-container` — remove `max-width: 1600px` and `margin: 0 auto` since the content area handles width now.

---

## Step 2: Verify with Playwright

After vue-expert completes, verify at `http://localhost:3000`:

1. Take a screenshot — confirm dark sidebar is visible on the left, no top nav bar
2. Click each nav link — confirm routing works and active state highlights correctly
3. Change a filter dropdown — confirm data updates in the view
4. Navigate to `/inventory` — confirm layout is consistent across pages

## Step 3: Report

Report: sidebar color, which files were changed, and any deviations from the spec.
