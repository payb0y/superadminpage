<template>
  <section class="gap-details iz-card iz-card--flat" :aria-label="t('Planning gap details')">
    <header class="gap-details__header">
      <div class="gap-details__heading">
        <span class="iz-badge" :class="gap.type === 'internal' ? 'iz-badge--accent' : 'iz-badge--danger'">
          {{ gap.type === 'internal' ? t('Initiation cards') : t('Between projects') }}
        </span>
        <p class="gap-details__range">{{ gap.startDate }} – {{ gap.endDate }} · <strong>{{ gap.duration }}</strong></p>
      </div>
      <button type="button" class="iz-btn iz-btn--ghost iz-btn--sm" :aria-label="t('Close gap details')" @click="$emit('close')">
        {{ t('Close') }}
      </button>
    </header>
    <p v-if="gap.teamName" class="gap-details__team">{{ t('Team: {team}', { team: gap.teamName }) }}</p>
    <div class="gap-details__anchors">
      <div v-for="(anchor, index) in [gap.before, gap.after]" :key="index" class="gap-details__anchor">
        <small class="iz-label gap-details__label">{{ index === 0 ? t('Before') : t('After') }}</small>
        <button
          v-if="gap.type === 'between' && anchor"
          type="button"
          class="iz-btn iz-btn--plain iz-btn--sm gap-details__action"
          @click="openProject(anchor)"
        >
          {{ t('{project} → Project timeline', { project: anchor.name }) }}
        </button>
        <span v-else-if="anchor" class="gap-details__value">{{ anchor.title }}</span>
      </div>
    </div>
    <button
      v-if="gap.type === 'internal' && gap.projectIds && gap.projectIds.length"
      type="button"
      class="iz-btn iz-btn--plain iz-btn--sm gap-details__action"
      @click="openProject({ id: gap.projectIds[0], name: gap.name })"
    >
      {{ t('Open project timeline →') }}
    </button>
  </section>
</template>

<script>
import { t } from "../lib/l10n.mjs";

export default {
  name: "PlanningGapDetails",
  props: {
    gap: { type: Object, required: true },
  },
  methods: {
    t: t,
    openProject: function (project) {
      this.$emit("open-project", {
        ...project,
        planningGap: { hasGap: true, display: this.gap.duration },
      });
    },
  },
};
</script>

<style scoped>
.gap-details {
  display: grid;
  gap: 10px;
  padding: 12px 14px;
  background: var(--iz-surface-subtle);
}

.gap-details__header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.gap-details__heading {
  display: grid;
  gap: 4px;
  justify-items: start;
}

.gap-details__range {
  margin: 0;
  font-size: var(--iz-fs-sm);
  color: var(--iz-text-secondary);
}

.gap-details__range strong {
  color: var(--iz-text);
}

.gap-details__team {
  margin: 0;
  font-size: var(--iz-fs-sm);
  color: var(--iz-text-secondary);
}

.gap-details__anchors {
  display: flex;
  flex-wrap: wrap;
  gap: 12px 20px;
}

.gap-details__anchor {
  display: grid;
  gap: 2px;
  justify-items: start;
}

.gap-details__label {
  margin-bottom: 0;
}

.gap-details__value {
  font-size: var(--iz-fs-sm);
  font-weight: 600;
  color: var(--iz-text);
}

button.gap-details__action {
  padding-left: 0;
  padding-right: 4px;
  color: var(--iz-accent);
  justify-self: start;
}
</style>
