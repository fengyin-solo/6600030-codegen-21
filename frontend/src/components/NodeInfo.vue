<script setup lang="ts">
import { computed } from 'vue';
import { useFEAStore } from '../store/fea';

const store = useFEAStore();

const data = computed(() => store.selectedNodeData);

const connectedElements = computed(() => {
  if (!data.value) return [];
  const nodeId = data.value.id;
  return store.model.elements.filter(
    (el) => el.nodeIds[0] === nodeId || el.nodeIds[1] === nodeId
  );
});
</script>

<template>
  <div class="bg-slate-800 rounded-lg p-4">
    <h3 class="text-sm font-bold text-slate-200 border-b border-slate-700 pb-2 mb-3">
      节点结果
    </h3>

    <div v-if="!data" class="text-xs text-slate-500 text-center py-6">
      点击一个节点查看详情
    </div>

    <div v-else class="space-y-3 text-xs">
      <!-- Node header -->
      <div class="flex items-center gap-2">
        <div class="w-4 h-4 rounded-full bg-purple-500" />
        <span class="text-slate-200 font-medium">节点 #{{ data.id }}</span>
      </div>

      <!-- Coordinates -->
      <div class="grid grid-cols-2 gap-2">
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">X 坐标</div>
          <div class="text-sm font-mono text-slate-200">
            {{ data.x.toFixed(4) }} m
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">Y 坐标</div>
          <div class="text-sm font-mono text-slate-200">
            {{ data.y.toFixed(4) }} m
          </div>
        </div>
      </div>

      <!-- Constraint status -->
      <div>
        <div class="text-slate-400 mb-1">约束状态</div>
        <div
          class="rounded p-2 flex items-center gap-2"
          :class="data.fixed ? 'bg-orange-950/50 border border-orange-800/50' : 'bg-slate-900'"
        >
          <div
            class="w-3 h-3 rounded"
            :class="data.fixed ? 'bg-orange-500' : 'bg-slate-600'"
          />
          <span
            class="font-medium"
            :class="data.fixed ? 'text-orange-400' : 'text-slate-400'"
          >
            {{ data.fixed ? '固定约束 (全自由度锁定)' : '自由节点 (无约束)' }}
          </span>
        </div>
      </div>

      <!-- Displacement -->
      <div class="border-t border-slate-700 pt-3">
        <div class="text-slate-300 font-medium mb-2 flex items-center gap-2">
          <span class="w-1.5 h-1.5 rounded-full bg-amber-400" />
          位移信息
          <span v-if="!store.result" class="text-[10px] text-slate-500 ml-auto">(需先求解)</span>
        </div>
        <div class="grid grid-cols-3 gap-2">
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">ΔX</div>
            <div class="text-sm font-bold text-amber-400">
              {{ (data.displacementX * 1000).toFixed(4) }}
              <span class="text-[10px] text-slate-500">mm</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">ΔY</div>
            <div class="text-sm font-bold text-amber-400">
              {{ (data.displacementY * 1000).toFixed(4) }}
              <span class="text-[10px] text-slate-500">mm</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">合位移</div>
            <div class="text-sm font-bold text-yellow-400">
              {{ (data.displacementMag * 1000).toFixed(4) }}
              <span class="text-[10px] text-slate-500">mm</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Applied loads -->
      <div class="border-t border-slate-700 pt-3">
        <div class="text-slate-300 font-medium mb-2 flex items-center gap-2">
          <span class="w-1.5 h-1.5 rounded-full bg-red-500" />
          外加载荷
        </div>
        <div v-if="!data.load" class="bg-slate-900 rounded p-2 text-slate-500 text-center">
          无外加载荷
        </div>
        <div v-else class="grid grid-cols-3 gap-2">
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Fx</div>
            <div class="text-sm font-bold text-red-400">
              {{ (data.load.fx / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Fy</div>
            <div class="text-sm font-bold text-red-400">
              {{ (data.load.fy / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">合力</div>
            <div class="text-sm font-bold text-rose-400">
              {{ (data.load.mag / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Reaction forces (for fixed nodes) -->
      <div v-if="data.fixed" class="border-t border-slate-700 pt-3">
        <div class="text-slate-300 font-medium mb-2 flex items-center gap-2">
          <span class="w-1.5 h-1.5 rounded-full bg-teal-400" />
          支座反力
          <span v-if="!store.result" class="text-[10px] text-slate-500 ml-auto">(需先求解)</span>
        </div>
        <div v-if="!data.reaction" class="bg-slate-900 rounded p-2 text-slate-500 text-center">
          {{ store.result ? '无反力数据' : '请先运行求解' }}
        </div>
        <div v-else class="grid grid-cols-3 gap-2">
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Rx</div>
            <div class="text-sm font-bold text-teal-400">
              {{ (data.reaction.fx / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Ry</div>
            <div class="text-sm font-bold text-teal-400">
              {{ (data.reaction.fy / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">合反力</div>
            <div class="text-sm font-bold text-cyan-400">
              {{ (data.reaction.mag / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Connected elements -->
      <div class="border-t border-slate-700 pt-3">
        <div class="text-slate-400 mb-2">
          连接单元 ({{ connectedElements.length }})
        </div>
        <div class="flex flex-wrap gap-1">
          <button
            v-for="el in connectedElements"
            :key="el.id"
            class="px-2 py-0.5 text-[10px] rounded font-mono transition-colors hover:ring-1 hover:ring-purple-500"
            :style="{
              backgroundColor: store.elementColors.get(el.id) || '#334155',
              color: '#0f172a',
            }"
            @click="store.selectElement(el.id); store.selectNode(null)"
          >
            #{{ el.id }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
