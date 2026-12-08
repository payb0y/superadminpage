<template>
  <section
    v-if="items.length"
    class="iz-row--card iz-row--expandable issues-drawer"
    :class="{ 'iz-row--expanded': open }"
  >
    <button
      type="button"
      class="iz-row__header issues-drawer__header"
      :aria-expanded="String(open)"
      @click="open = !open"
    >
      <span class="issues-drawer__icon" :class="iconToneClass" aria-hidden="true">
        <svg v-if="tone === 'warning' || tone === 'danger'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M10.3 3.5 2.4 18a2 2 0 0 0 1.8 3h15.6a2 2 0 0 0 1.8-3L13.7 3.5a2 2 0 0 0-3.4 0z" />
          <path d="M12 9v4M12 17h.01" />
        </svg>
        <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="4" width="18" height="17" rx="2" />
          <path d="M8 2v4M16 2v4M3 9h18" />
        </svg>
      </span>
      <span class="issues-drawer__title">{{ title }}</span>
      <span class="iz-row__actions">
        <span class="iz-pill" :class="pillToneClass">{{ items.length }}</span>
        <svg
          class="iz-row__chevron"
          :class="{ 'iz-row__chevron--open': open }"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2.2"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <polyline points="6 9 12 15 18 9" />
        </svg>
      </span>
    </button>

    <div v-show="open" class="iz-row__detail issues-drawer__body">
      <div class="issues-drawer__list">
        <template v-for="item in items">
          <button
            v-if="item.projectId"
            :key="item.id"
            type="button"
            class="issues-drawer__item issues-drawer__item--clickable"
            :class="itemToneClass"
            :aria-label="t('Open project timeline: {name}', { name: item.name })"
            @click="$emit('select-project', { id: Number(item.projectId), name: item.name })"
          >
            <span class="issues-drawer__item-body">
              <span class="issues-drawer__item-top">
                <strong class="issues-drawer__item-name">{{ item.name }}</strong>
                <span v-if="item.badge" class="iz-badge" :class="item.badgeClass || 'iz-badge--muted'">{{ item.badge }}</span>
              </span>
              <span v-if="item.note" class="issues-drawer__item-note">{{ item.note }}</span>
            </span>
            <svg class="issues-drawer__arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <polyline points="9 18 15 12 9 6" />
            </svg>
          </button>
          <div
            v-else
            :key="item.id"
            class="issues-drawer__item"
            :class="itemToneClass"
          >
            <span class="issues-drawer__item-body">
              <span class="issues-drawer__item-top">
                <strong class="issues-drawer__item-name">{{ item.name }}</strong>
                <span v-if="item.badge" class="iz-badge" :class="item.badgeClass || 'iz-badge--muted'">{{ item.badge }}</span>
              </span>
              <span v-if="item.note" class="issues-drawer__item-note">{{ item.note }}</span>
            </span>
          </div>
        </template>
      </div>
    </div>
  </section>
</template>

<script>
import { t } from "../lib/l10n.mjs";

const PILL_TONES = {
  warning: "iz-pill--warning",
  danger: "iz-pill--danger",
  neutral: "iz-pill--muted",
};

const ICON_TONES = {
  warning: "issues-drawer__icon--warning",
  danger: "issues-drawer__icon--danger",
  neutral: "issues-drawer__icon--neutral",
};

const ITEM_TONES = {
  warning: "issues-drawer__item--warning",
  danger: "issues-drawer__item--danger",
  neutral: "issues-drawer__item--neutral",
};

export default {
  name: "PortfolioIssuesDrawer",
  props: {
    title: { type: String, required: true },
    items: { type: Array, default: function () { return []; } },
    tone: { type: String, default: "warning" },
    initialOpen: { type: Boolean, default: false },
  },
  data: function () {
    return {
      open: this.initialOpen,
    };
  },
  computed: {
    pillToneClass: function () {
      return PILL_TONES[this.tone] || "iz-pill--muted";
    },
    iconToneClass: function () {
      return ICON_TONES[this.tone] || "issues-drawer__icon--neutral";
    },
    itemToneClass: function () {
      return ITEM_TONES[this.tone] || "issues-drawer__item--neutral";
    },
  },
  methods: {
    t: t,
  },
};
</script>

<style scoped>
.issues-drawer {
  overflow: hidden;
}

button.issues-drawer__header {
  width: 100%;
  min-height: 0;
  margin: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  color: var(--iz-text);
  font-family: inherit;
  text-align: left;
}

button.issues-drawer__header:focus:not(:hover) {
  background: transparent;
}

.issues-drawer__icon {
  width: 26px;
  height: 26px;
  flex: 0 0 26px;
  border-radius: var(--iz-radius-sm);
  display: grid;
  place-items: center;
}

.issues-drawer__icon svg {
  width: 15px;
  height: 15px;
}

.issues-drawer__icon--warning {
  background: var(--iz-warning-bg);
  color: var(--iz-warning-text);
}

.issues-drawer__icon--danger {
  background: var(--iz-danger-bg);
  color: var(--iz-danger-text);
}

.issues-drawer__icon--neutral {
  background: var(--iz-surface-inset);
  color: var(--iz-text-secondary);
}

.issues-drawer__title {
  font-size: var(--iz-fs-md);
  font-weight: 700;
  color: var(--iz-text);
  min-width: 0;
}

.issues-drawer__body {
  padding: 12px var(--iz-pad-card);
}

.issues-drawer__list {
  display: grid;
  gap: 8px;
}

.issues-drawer__item,
button.issues-drawer__item {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: center;
  gap: var(--iz-gap-tight);
  width: 100%;
  min-height: 0;
  margin: 0;
  padding: 10px 12px;
  border: 1px solid var(--iz-border);
  border-left-width: 3px;
  border-radius: var(--iz-radius);
  background: var(--iz-surface);
  color: var(--iz-text);
  font-family: inherit;
  text-align: left;
}

.issues-drawer__item--warning {
  border-left-color: var(--iz-warning-text);
}

.issues-drawer__item--danger {
  border-left-color: var(--iz-danger-text);
}

.issues-drawer__item--neutral {
  border-left-color: var(--iz-accent);
}

button.issues-drawer__item--clickable {
  cursor: pointer;
  transition: background var(--iz-transition), border-color var(--iz-transition), box-shadow var(--iz-transition);
}

button.issues-drawer__item--clickable:focus:not(:hover) {
  background: var(--iz-surface);
}

button.issues-drawer__item--clickable:hover {
  background: var(--iz-surface-subtle);
  border-color: var(--iz-border-strong);
  box-shadow: var(--iz-shadow);
}

button.issues-drawer__item--warning.issues-drawer__item--clickable:hover {
  border-left-color: var(--iz-warning-text);
}

button.issues-drawer__item--danger.issues-drawer__item--clickable:hover {
  border-left-color: var(--iz-danger-text);
}

button.issues-drawer__item--neutral.issues-drawer__item--clickable:hover {
  border-left-color: var(--iz-accent);
}

button.issues-drawer__item--clickable:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--iz-accent);
}

.issues-drawer__item-body {
  display: grid;
  gap: 3px;
  min-width: 0;
}

.issues-drawer__item-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}

.issues-drawer__item-name {
  font-size: var(--iz-fs-md);
  font-weight: 700;
  color: var(--iz-text);
}

.issues-drawer__item-note {
  font-size: var(--iz-fs-sm);
  color: var(--iz-text-secondary);
  line-height: 1.45;
}

.issues-drawer__arrow {
  width: 16px;
  height: 16px;
  color: var(--iz-text-muted);
  transition: transform var(--iz-transition), color var(--iz-transition);
}

button.issues-drawer__item--clickable:hover .issues-drawer__arrow {
  color: var(--iz-accent);
  transform: translateX(2px);
}
</style>
