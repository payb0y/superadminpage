<template>
  <section class="iz-card planning-attention">
    <header class="planning-attention__header">
      <div class="planning-attention__title-wrap">
        <span class="planning-attention__icon" :class="headerToneClass" aria-hidden="true">
          <svg v-if="hasAttention" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10.3 3.5 2.4 18a2 2 0 0 0 1.8 3h15.6a2 2 0 0 0 1.8-3L13.7 3.5a2 2 0 0 0-3.4 0z" />
            <path d="M12 9v4M12 17h.01" />
          </svg>
          <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12" />
          </svg>
        </span>
        <h4 class="iz-panel__title planning-attention__title">{{ t('Planning attention') }}</h4>
      </div>
      <button type="button" class="planning-attention__link" @click="$emit('view-all')">
        <span>{{ t('All projects') }}</span>
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <polyline points="9 18 15 12 9 6" />
        </svg>
      </button>
    </header>

    <div class="planning-attention__tabs" role="tablist" :aria-label="t('Planning attention tabs')">
      <button
        type="button"
        role="tab"
        class="planning-attention__tab"
        :class="{ 'planning-attention__tab--active': activeTab === 'gaps' }"
        :aria-selected="String(activeTab === 'gaps')"
        @click="selectTab('gaps')"
      >
        <span class="planning-attention__tab-label">{{ t('Gaps') }}</span>
        <span
          class="planning-attention__count"
          :class="gaps.length ? 'planning-attention__count--danger' : 'planning-attention__count--muted'"
        >{{ gaps.length }}</span>
      </button>
      <button
        type="button"
        role="tab"
        class="planning-attention__tab"
        :class="{ 'planning-attention__tab--active': activeTab === 'issues' }"
        :aria-selected="String(activeTab === 'issues')"
        @click="selectTab('issues')"
      >
        <span class="planning-attention__tab-label">{{ t('Schedule issues') }}</span>
        <span
          class="planning-attention__count"
          :class="issues.length ? 'planning-attention__count--warning' : 'planning-attention__count--muted'"
        >{{ issues.length }}</span>
      </button>
    </div>

    <div v-if="loading" class="planning-attention__state iz-empty">{{ t('Loading capacity...') }}</div>
    <div v-else-if="error" class="planning-attention__state iz-error">
      <span>{{ error }}</span>
      <button type="button" class="iz-btn iz-btn--sm" @click="$emit('retry')">{{ t('Retry') }}</button>
    </div>

    <div v-else-if="activeTab === 'gaps'" class="planning-attention__panel" role="tabpanel">
      <div v-if="!gaps.length" class="planning-attention__empty iz-empty">
        <span class="planning-attention__empty-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12" />
          </svg>
        </span>
        <strong class="planning-attention__empty-title">{{ t('No open planning gaps') }}</strong>
        <p class="planning-attention__empty-sub">{{ t('All scheduled projects line up within this period.') }}</p>
      </div>
      <div v-else class="planning-attention__list">
        <button
          v-for="gap in gaps"
          :key="gap.id"
          type="button"
          class="planning-attention__item planning-attention__item--danger"
          :class="{ 'planning-attention__item--selected': selectedGap && selectedGap.id === gap.id }"
          :title="t('View gap details')"
          :aria-label="t('View gap details: {name}', { name: gap.name })"
          :aria-expanded="String(Boolean(selectedGap && selectedGap.id === gap.id))"
          @click="toggleGap(gap)"
        >
          <span class="planning-attention__item-body">
            <span class="planning-attention__item-top">
              <strong class="planning-attention__item-name">{{ gap.name }}</strong>
              <span class="planning-attention__item-meta">
                <strong class="planning-attention__duration">{{ gap.duration }}</strong>
                <span class="iz-badge" :class="gap.type === 'internal' ? 'iz-badge--accent' : 'iz-badge--danger'">
                  {{ gap.type === 'internal' ? t('Initiation cards') : t('Between projects') }}
                </span>
              </span>
            </span>
            <span class="planning-attention__item-note">{{ gap.note }}</span>
            <span v-if="gap.type === 'between' && gap.startDate && gap.endDate" class="planning-attention__item-sub">
              {{ formatDate(gap.startDate) }} – {{ formatDate(gap.endDate) }}
            </span>
          </span>
          <svg class="planning-attention__arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="9 18 15 12 9 6" />
          </svg>
        </button>
      </div>
      <PlanningGapDetails
        v-if="selectedGap"
        class="planning-attention__details"
        :gap="selectedGap"
        @close="selectedGap = null"
        @open-project="$emit('open-project', $event)"
      />
    </div>

    <div v-else class="planning-attention__panel" role="tabpanel">
      <div v-if="!issues.length" class="planning-attention__empty iz-empty">
        <span class="planning-attention__empty-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12" />
          </svg>
        </span>
        <strong class="planning-attention__empty-title">{{ t('No schedule issues') }}</strong>
        <p class="planning-attention__empty-sub">{{ t('All active projects have valid dates and durations.') }}</p>
      </div>
      <template v-else>
        <div class="planning-attention__list">
          <button
            v-for="issue in issues"
            :key="issue.id"
            type="button"
            class="planning-attention__item planning-attention__item--warning"
            :disabled="!issue.projectId"
            :aria-label="t('Open project timeline: {name}', { name: issue.projectName })"
            @click="openIssueProject(issue)"
          >
            <span class="planning-attention__item-body">
              <span class="planning-attention__item-top">
                <strong class="planning-attention__item-name">{{ issue.projectName }}</strong>
                <span class="iz-badge" :class="issueCategory(issue).badgeClass">{{ issueCategory(issue).label }}</span>
              </span>
              <span class="planning-attention__item-note">{{ issue.note }}</span>
            </span>
            <svg v-if="issue.projectId" class="planning-attention__arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <polyline points="9 18 15 12 9 6" />
            </svg>
          </button>
        </div>
        <p class="planning-attention__hint">{{ t('Click a project to open its timeline') }}</p>
      </template>
    </div>
  </section>
</template>

<script>
import PlanningGapDetails from "./PlanningGapDetails.vue";
import { t, locale } from "../lib/l10n.mjs";

export default {
  name: "PlanningAttentionCard",
  components: {
    PlanningGapDetails,
  },
  props: {
    gaps: { type: Array, default: function () { return []; } },
    issues: { type: Array, default: function () { return []; } },
    loading: { type: Boolean, default: false },
    error: { type: String, default: null },
  },
  data: function () {
    return {
      activeTab: "gaps",
      userPinnedTab: false,
      selectedGap: null,
    };
  },
  computed: {
    hasAttention: function () {
      return this.gaps.length > 0 || this.issues.length > 0;
    },
    headerToneClass: function () {
      if (this.gaps.length > 0) return "planning-attention__icon--danger";
      if (this.issues.length > 0) return "planning-attention__icon--warning";
      return "planning-attention__icon--success";
    },
  },
  watch: {
    loading: function (isLoading, wasLoading) {
      if (wasLoading && !isLoading) {
        this.userPinnedTab = false;
        this.selectedGap = null;
        this.syncDefaultTab();
      }
    },
    gaps: {
      immediate: true,
      handler: function (list) {
        if (this.selectedGap && !(list || []).some(function (g) { return g.id === this.selectedGap.id; }, this)) {
          this.selectedGap = null;
        }
        if (!this.userPinnedTab) {
          this.syncDefaultTab();
        }
      },
    },
    issues: {
      immediate: true,
      handler: function () {
        if (!this.userPinnedTab) {
          this.syncDefaultTab();
        }
      },
    },
  },
  methods: {
    t: t,
    syncDefaultTab: function () {
      if (this.gaps.length === 0 && this.issues.length > 0) {
        this.activeTab = "issues";
      } else {
        this.activeTab = "gaps";
      }
    },
    selectTab: function (tab) {
      this.activeTab = tab;
      this.userPinnedTab = true;
      if (tab !== "gaps") {
        this.selectedGap = null;
      }
    },
    toggleGap: function (gap) {
      this.selectedGap = this.selectedGap && this.selectedGap.id === gap.id ? null : gap;
    },
    openIssueProject: function (issue) {
      if (!issue || !issue.projectId) return;
      this.$emit("open-project", {
        id: Number(issue.projectId),
        name: issue.projectName || "",
      });
    },
    issueCategory: function (issue) {
      var id = String((issue && issue.id) || "");
      if (id.indexOf("execution:") === 0) {
        return { label: t("Execution"), badgeClass: "iz-badge--warning" };
      }
      if (id.indexOf("handover:") === 0) {
        return { label: t("Handover"), badgeClass: "iz-badge--warning" };
      }
      if (id.indexOf("card:") === 0) {
        return { label: t("Deck card"), badgeClass: "iz-badge--accent" };
      }
      if (id.indexOf("project:") === 0) {
        return { label: t("Deck board"), badgeClass: "iz-badge--muted" };
      }
      return { label: t("Schedule"), badgeClass: "iz-badge--muted" };
    },
    formatDate: function (value) {
      if (!value) return "";
      var parts = String(value).split("-").map(Number);
      if (parts.length !== 3 || parts.some(Number.isNaN)) return String(value);
      return new Date(Date.UTC(parts[0], parts[1] - 1, parts[2])).toLocaleDateString(locale(), {
        day: "numeric",
        month: "short",
        timeZone: "UTC",
      });
    },
  },
};
</script>

<style scoped>
.planning-attention {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 0;
}

.planning-attention__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--iz-gap-tight);
}

.planning-attention__title-wrap {
  display: flex;
  align-items: center;
  gap: var(--iz-gap-tight);
  min-width: 0;
}

.planning-attention__icon {
  width: 30px;
  height: 30px;
  flex: 0 0 30px;
  border-radius: var(--iz-radius);
  display: grid;
  place-items: center;
}

.planning-attention__icon svg {
  width: 16px;
  height: 16px;
}

.planning-attention__icon--danger {
  background: var(--iz-danger-bg);
  color: var(--iz-danger-text);
}

.planning-attention__icon--warning {
  background: var(--iz-warning-bg);
  color: var(--iz-warning-text);
}

.planning-attention__icon--success {
  background: var(--iz-success-bg);
  color: var(--iz-success-text);
}

.planning-attention__title {
  margin: 0;
  min-width: 0;
}

button.planning-attention__link {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  min-height: 0;
  margin: 0;
  padding: 4px 6px;
  border: 0;
  border-radius: var(--iz-radius-sm);
  background: transparent;
  color: var(--iz-accent);
  font-family: inherit;
  font-size: var(--iz-fs-sm);
  font-weight: 600;
  white-space: nowrap;
  flex-shrink: 0;
  cursor: pointer;
  transition: background var(--iz-transition), color var(--iz-transition);
}

button.planning-attention__link:hover {
  background: var(--iz-accent-bg);
  color: var(--iz-accent-bg-text);
}

button.planning-attention__link:focus:not(:hover) {
  background: transparent;
}

button.planning-attention__link:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--iz-accent);
}

button.planning-attention__link svg {
  width: 14px;
  height: 14px;
}

.planning-attention__tabs {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 3px;
  padding: 3px;
  border-radius: var(--iz-radius);
  background: var(--iz-surface-inset);
}

button.planning-attention__tab {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  min-height: 0;
  min-width: 0;
  margin: 0;
  padding: 7px 10px;
  border: 0;
  border-radius: var(--iz-radius-sm);
  background: transparent;
  color: var(--iz-text-secondary);
  font-family: inherit;
  font-size: var(--iz-fs-sm);
  font-weight: 600;
  cursor: pointer;
  transition: background var(--iz-transition), color var(--iz-transition), box-shadow var(--iz-transition);
}

button.planning-attention__tab:hover {
  color: var(--iz-text);
}

button.planning-attention__tab:focus:not(:hover) {
  background: transparent;
}

button.planning-attention__tab--active,
button.planning-attention__tab--active:focus:not(:hover) {
  background: var(--iz-surface);
  color: var(--iz-text);
  box-shadow: var(--iz-shadow);
}

button.planning-attention__tab:focus-visible {
  outline: none;
  box-shadow: inset 0 0 0 2px var(--iz-accent);
}

.planning-attention__tab-label {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.planning-attention__count {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 20px;
  padding: 1px 6px;
  border-radius: var(--iz-radius-pill);
  font-size: var(--iz-fs-xs);
  font-weight: 700;
  line-height: 1.4;
  font-variant-numeric: tabular-nums;
  flex-shrink: 0;
}

.planning-attention__count--muted {
  background: var(--iz-border);
  color: var(--iz-text-secondary);
}

.planning-attention__count--warning {
  background: var(--iz-warning-bg);
  color: var(--iz-warning-text);
}

.planning-attention__count--danger {
  background: var(--iz-danger-bg);
  color: var(--iz-danger-text);
}

.planning-attention__state {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--iz-gap-tight);
  min-height: 150px;
}

.planning-attention__panel {
  display: flex;
  flex-direction: column;
  gap: var(--iz-gap-tight);
  flex: 1 1 auto;
  min-height: 0;
}

.planning-attention__empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 24px 16px;
  flex: 1 1 auto;
  min-height: 150px;
}

.planning-attention__empty-icon {
  width: 34px;
  height: 34px;
  border-radius: var(--iz-radius-pill);
  background: var(--iz-success-bg);
  color: var(--iz-success-text);
  display: grid;
  place-items: center;
  margin-bottom: 4px;
}

.planning-attention__empty-icon svg {
  width: 16px;
  height: 16px;
}

.planning-attention__empty-title {
  color: var(--iz-text);
  font-size: var(--iz-fs-md);
  font-weight: 600;
}

.planning-attention__empty-sub {
  margin: 0;
  color: var(--iz-text-secondary);
  font-size: var(--iz-fs-sm);
  line-height: 1.4;
}

.planning-attention__list {
  display: grid;
  gap: 8px;
  max-height: 280px;
  overflow-y: auto;
  padding-right: 2px;
}

button.planning-attention__item {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: center;
  gap: var(--iz-gap-tight);
  width: 100%;
  min-height: 0;
  margin: 0;
  padding: 11px 12px;
  border: 1px solid var(--iz-border);
  border-left-width: 3px;
  border-radius: var(--iz-radius);
  background: var(--iz-surface);
  color: var(--iz-text);
  font-family: inherit;
  text-align: left;
  cursor: pointer;
  transition: background var(--iz-transition), border-color var(--iz-transition), box-shadow var(--iz-transition);
}

button.planning-attention__item--warning {
  border-left-color: var(--iz-warning-text);
}

button.planning-attention__item--danger {
  border-left-color: var(--iz-danger-text);
}

button.planning-attention__item:focus:not(:hover) {
  background: var(--iz-surface);
}

button.planning-attention__item:hover:not(:disabled) {
  background: var(--iz-surface-subtle);
  border-color: var(--iz-border-strong);
  box-shadow: var(--iz-shadow);
}

button.planning-attention__item--warning:hover:not(:disabled) {
  border-left-color: var(--iz-warning-text);
}

button.planning-attention__item--danger:hover:not(:disabled) {
  border-left-color: var(--iz-danger-text);
}

button.planning-attention__item--selected,
button.planning-attention__item--selected:focus:not(:hover) {
  background: var(--iz-surface-subtle);
  border-color: var(--iz-accent);
  border-left-color: var(--iz-accent);
}

button.planning-attention__item:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--iz-accent);
}

button.planning-attention__item:disabled {
  cursor: default;
}

.planning-attention__item-body {
  display: grid;
  gap: 4px;
  min-width: 0;
}

.planning-attention__item-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}

.planning-attention__item-name {
  color: var(--iz-text);
  font-size: var(--iz-fs-md);
  font-weight: 700;
  min-width: 0;
  overflow-wrap: anywhere;
}

.planning-attention__item-meta {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.planning-attention__duration {
  color: var(--iz-text);
  font-size: var(--iz-fs-sm);
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}

.planning-attention__item-note {
  color: var(--iz-text-secondary);
  font-size: var(--iz-fs-sm);
  line-height: 1.45;
  overflow-wrap: anywhere;
}

.planning-attention__item-sub {
  color: var(--iz-text-muted);
  font-size: var(--iz-fs-xs);
}

.planning-attention__arrow {
  width: 16px;
  height: 16px;
  flex: 0 0 16px;
  color: var(--iz-text-muted);
  transition: transform var(--iz-transition), color var(--iz-transition);
}

button.planning-attention__item:hover:not(:disabled) .planning-attention__arrow {
  color: var(--iz-accent);
  transform: translateX(2px);
}

.planning-attention__details {
  margin-top: 2px;
}

.planning-attention__hint {
  margin: auto 0 0;
  padding: 7px 10px;
  border-radius: var(--iz-radius-sm);
  background: var(--iz-surface-subtle);
  color: var(--iz-text-secondary);
  font-size: var(--iz-fs-xs);
  text-align: center;
}

@media (prefers-reduced-motion: reduce) {
  .planning-attention__arrow {
    transition: none;
  }
}
</style>
