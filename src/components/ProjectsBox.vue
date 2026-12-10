<template>
  <section ref="boxEl" class="box box--projects projects-box">
    <p v-if="!expanded" class="projects-box__stack">
      I build web apps with <b>Vue</b>, <b>TypeScript</b>, and <b>JavaScript</b> on the
      front end, and <b>.NET</b> or <b>Ruby on Rails</b> on the back end.
    </p>

    <!-- The same card elements are used in both layouts so the view transition
         can slide each one from the stack into the list and back. -->
    <div
      class="cards"
      :class="expanded ? 'cards--list' : 'cards--stack'"
      :style="{ '--n': visible.length }"
    >
      <div v-for="(p, i) in visible" :key="p.title" class="project-row" data-project-row>
        <a
          class="card"
          :style="{ viewTransitionName: `project-${i}` }"
          :href="p.demo"
          target="_blank"
          rel="noreferrer"
          :title="p.title"
        >
          <img :src="p.img" :alt="p.title" loading="lazy" />
        </a>

        <div v-if="expanded" class="project-details">
          <h3 class="box-label project-title">{{ p.title }}</h3>
          <p class="project-desc">{{ p.description }}</p>
          <!-- Bottom line: technologies on the left, links on the right. -->
          <div class="project-meta">
            <ul class="project-tags">
              <li v-for="t in p.tech" :key="t">{{ t }}</li>
            </ul>
            <div class="project-links">
              <a v-if="p.source" :href="p.source" target="_blank" rel="noreferrer">source↗</a>
              <a :href="p.demo" target="_blank" rel="noreferrer">demo↗</a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Collapsed: GitHub line bottom-left, "see more" bottom-right.
         Expanded: GitHub line under the list. -->
    <div class="projects-box__bottom">
      <p class="projects-box__more">
        you can find more of my projects on
        <a href="https://github.com/liza-uchaneva" target="_blank" rel="noreferrer">GitHub</a>
      </p>
      <button
        v-if="!expanded"
        ref="seeMoreBtn"
        class="see-more"
        type="button"
        aria-expanded="false"
        @click="expand"
      >
        see more →
      </button>
    </div>

    <ProjectControls v-if="expanded" ref="controls" @less="collapse" @last="goToLast" />
  </section>
</template>

<script setup>
import { ref, nextTick } from "vue";
import projects from "../data/projects.js";
import { withViewTransition, scrollBehavior } from "../utils/viewTransition";
import ProjectControls from "./ProjectControls.vue";

import { computed } from "vue";

// Collapsed: only the featured projects, as the overlapping stack.
// Expanded: every project (featured ones first, so their cards keep their
// view-transition names and slide; the rest fade in below them).
const featured = projects.filter((p) => p.featured);
const others = projects.filter((p) => !p.featured);
const visible = computed(() => (expanded.value ? [...featured, ...others] : featured));

const expanded = ref(false);
const boxEl = ref(null);
const seeMoreBtn = ref(null);
const controls = ref(null);

// afterUpdate runs inside the transition, so any scroll it does is part of the
// "new" snapshot and the cards animate straight to where the user will see them.
function setExpanded(next, afterUpdate) {
  return withViewTransition(async () => {
    expanded.value = next;
    await nextTick();
    afterUpdate?.();
  });
}

// The button that was clicked disappears in each direction, so move keyboard
// focus to its counterpart instead of letting it fall back to <body>.
function expand() {
  setExpanded(true, () => controls.value?.focusLess());
}

function collapse() {
  setExpanded(false, () => {
    seeMoreBtn.value?.focus({ preventScroll: true });
    // Land just above the box so its rounded top edge is visible.
    const top = boxEl.value.getBoundingClientRect().top + window.scrollY - 16;
    window.scrollTo({ top, behavior: "instant" });
  });
}

function goToLast() {
  const rows = boxEl.value?.querySelectorAll("[data-project-row]") ?? [];
  rows[rows.length - 1]?.scrollIntoView({ block: "center", behavior: scrollBehavior() });
}
</script>

<style lang="scss" scoped>
@use "../assets/css/mixins" as *;

.projects-box {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 2rem;
}

.projects-box__stack {
  view-transition-name: projects-stack-text; // slides with the layout instead of cross-fading
  max-width: 22rem;
  text-align: left;
  font-size: 0.95rem;
  line-height: 1.45;
}

.cards {
  container-type: inline-size;
  padding-block: 0.5rem;
}

.card {
  --w: min(30rem, calc(100cqi / 2.5));
  flex: 0 0 var(--w);
  width: var(--w);
  aspect-ratio: 2 / 1; // same short, wide shape in the stack and in the list
  position: relative;
  display: block;
  border-radius: calc(var(--w) * 0.16);
  overflow: hidden;
  box-shadow: -12px 10px 28px rgba(59, 43, 44, 0.35);
  transition: transform 0.25s ease;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  &:hover,
  &:focus-visible {
    transform: translateY(-8px);
  }
}

// Collapsed: overlapping cards, each covering half of the previous one.
// Rows use display: contents so the cards sit directly in the flex row.
// Card width is sized from the card count (--n) so the whole stack fits on
// one line: total width = w * (1 + (n - 1) * visible-part-of-each-card).
.cards--stack {
  display: flex;
  justify-content: center;

  .card {
    --w: min(30rem, calc(100cqi / (1 + (var(--n) - 1) * 0.5)));
  }

  .project-row {
    display: contents;
  }

  .project-row + .project-row .card {
    margin-left: calc(var(--w) * -0.5);
  }

  // Phones: overlap more so each card can be bigger (about a third of each
  // covered card stays visible).
  @include mq(md) {
    .card {
      --w: calc(100cqi / (1 + (var(--n) - 1) * 0.3));
    }

    .project-row + .project-row .card {
      margin-left: calc(var(--w) * -0.7);
    }
  }
}

// Expanded: one row per project, card on the left, details on the right.
.cards--list {
  padding-right: 8rem; // lane for the pinned "see less ↓" controls
  display: flex;
  flex-direction: column;
  gap: 3rem;

  .project-row {
    display: grid;
    grid-template-columns: auto 1fr;
    align-items: center;
    gap: clamp(1.5rem, 5cqi, 4rem);
  }

  .card {
    --w: min(30rem, calc(100cqi * 0.42));
  }

  @include mq(md) {
    padding-right: 0;

    .project-row {
      grid-template-columns: 1fr;
      justify-items: start;
      padding-left: 0;
      gap: 1.25rem;
    }

    .card {
      --w: 100cqi;
    }
  }
}

.project-details {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 1rem;
  width: 100%;
  max-width: 28rem;
  animation: details-in 0.45s ease 0.35s both;
}

@keyframes details-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: none; }
}

.project-tags {
  @include list-reset;
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  gap: 0.4rem;

  li {
    background: var(--white);
    color: var(--brown);
    border-radius: 999px;
    padding: 0.2rem 0.75rem;
    font-size: 0.8rem;
  }
}

.project-desc {
  text-align: left;
  line-height: 1.5;
}

.project-title {
  margin-bottom: -0.5rem; // sits close to its description
}

// Tags take the free space and wrap inside it; links stay on the right, on
// the same line as the last row of tags.
.project-meta {
  align-self: stretch;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 1.5rem;

  .project-tags {
    flex: 1;
  }

  // Phones: too narrow to share a line, so links get their own line under the tags.
  @include mq(md) {
    flex-direction: column;
    align-items: stretch;
    gap: 0.75rem;

    .project-links {
      align-self: flex-end;
    }
  }
}

.project-links {
  flex-shrink: 0;
  display: flex;
  gap: 0.75rem;

  a {
    font-weight: 700;
    text-decoration: underline;
  }
}

.projects-box__bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.see-more {
  margin-left: auto; // stays on the right even when it wraps below the GitHub line
  background: none;
  border: none;
  color: inherit;
  font: inherit;
  font-weight: 700;
  font-size: 0.9rem;
  cursor: pointer;
  transition: color 0.2s ease;
  &:hover { color: var(--gold); }
}

.projects-box__more {
  font-size: 0.9rem;

  a {
    font-size: inherit;
    text-decoration: underline;
  }
}

@media (prefers-reduced-motion: reduce) {
  .project-details { animation: none; }
}
</style>

<style>
/* View transition timing for the cards sliding between layouts (global: these
   pseudo-elements live on the document, not inside the component). */
::view-transition-group(*) {
  animation-duration: 0.6s;
  animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
</style>
