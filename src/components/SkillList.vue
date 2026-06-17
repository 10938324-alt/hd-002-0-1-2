<script setup>
import { ref } from 'vue';
import { statusOptions } from '../data/options';
import { getAverageRating, getReputationScore, getStatusLabel } from '../utils/skillMetrics';

defineProps({
  skills: {
    type: Array,
    required: true,
  },
  selectedId: {
    type: String,
    default: '',
  },
});

defineEmits(['select-skill']);

const expandedContactIds = ref(new Set());

function toggleContact(skillId, event) {
  event.stopPropagation();
  if (expandedContactIds.value.has(skillId)) {
    expandedContactIds.value.delete(skillId);
  } else {
    expandedContactIds.value.add(skillId);
  }
}
</script>

<template>
  <section class="panel skill-list-panel">
    <div class="section-heading">
      <p class="eyebrow">浏览技能</p>
      <h2>交换列表</h2>
    </div>

    <div v-if="!skills.length" class="empty-state">当前筛选下没有技能，调整类别或区域后再试。</div>

    <div
      v-for="skill in skills"
      :key="skill.id"
      class="skill-card-wrapper"
    >
      <div
        class="skill-card"
        :class="{ active: skill.id === selectedId }"
        @click="$emit('select-skill', skill.id)"
      >
        <span class="card-topline">
          <span class="pill">{{ skill.category }}</span>
          <span class="status-chip" :class="skill.status">{{ getStatusLabel(skill.status, statusOptions) }}</span>
        </span>
        <strong>{{ skill.title }}</strong>
        <span class="muted">{{ skill.ownerName }} · {{ skill.area }}</span>
        <span class="card-meta">
          <span>信誉 {{ getReputationScore(skill) }}</span>
          <span>完成 {{ skill.completedCount }} 次</span>
          <span>评分 {{ getAverageRating(skill.reviews) || '暂无' }}</span>
        </span>
        <button
          class="contact-toggle-btn"
          type="button"
          @click="toggleContact(skill.id, $event)"
        >
          {{ expandedContactIds.has(skill.id) ? '收起联系方式' : '展开联系方式' }}
        </button>
      </div>
      <div
        v-if="expandedContactIds.has(skill.id)"
        class="contact-expand-panel"
      >
        <span class="contact-label">联系方式</span>
        <span class="contact-value">{{ skill.contact }}</span>
      </div>
    </div>
  </section>
</template>
