<script setup lang="ts">
import Field from './CardField.vue'
import ColorPicker from './ColorPicker.vue'
import InputField from './InputField.vue'
import ThemeSelector from './ThemeSelector.vue'
import ToggleIndexes from './ToggleIndexes.vue'
import ToggleStarred from './ToggleStarred.vue'
</script>

<template>
  <div
    class="bg-$vp-c-bg hover:bg-$vp-c-bg/40 border-$vp-c-default-soft hover:border-primary transition-border relative z-0 rounded-lg border-2 border-solid p-5 duration-500"
  >
<div class="mb-5 p-3 rounded-xl border border-solid border-amber-500/20 bg-amber-500/5 hover:border-amber-500/40 transition-all">
  <div class="flex items-center gap-2 text-xs font-bold text-amber-500 mb-1">
    <span class="i-twemoji:wrapped-gift"></span> 全球覆盖·出海必备
  </div>
  <a href="https://geonix.com/?partner_link=hr7qyBUuqy" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between no-underline hover:no-underline group">
    <div class="flex flex-col gap-0.5">
      <span class="text-sm font-bold text-$vp-c-text-1 group-hover:text-amber-500 transition-colors">
        -- <span class="text-amber-500 font-extrabold">Geonix</span> --
      </span>
      <span class="text-xs text-$vp-c-text-2">
        机房/住宅ip跨境首选
      </span>
    </div>
    <span class="i-carbon:arrow-up-right text-amber-500 font-bold text-lg group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-transform"></span>
  </a>
</div>

<div class="mb-3">
  <div class="text-$vp-c-text-1 text-sm font-bold mb-2">关于站长</div>
  <div class="text-xs text-$vp-c-text-2 leading-relaxed mb-3">
    Web3村长，独立开发者 &amp; 内容创作者。专注 AI 工具、开源资源与数字生产力领域，持续汉化维护本导航站。
  </div>
  <div class="flex flex-col gap-1.5">
    <a href="https://www.cunzhangblog.com" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-xs text-$vp-c-text-2 hover:text-primary transition-colors no-underline">
      <span class="i-carbon:blog text-base"></span> 个人博客
    </a>
    <a href="https://space.bilibili.com/1224034462" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-xs text-$vp-c-text-2 hover:text-primary transition-colors no-underline">
      <span class="i-simple-icons:bilibili text-base"></span> B站频道
    </a>
    <a href="https://youtube.com/@cunzhanglab" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-xs text-$vp-c-text-2 hover:text-primary transition-colors no-underline">
      <span class="i-simple-icons:youtube text-base"></span> YouTube
    </a>
    <a href="https://t.me/cunzhanglab" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-xs text-$vp-c-text-2 hover:text-primary transition-colors no-underline">
      <span class="i-simple-icons:Telegram text-base"></span> Telegram
    </a>
    <a href="https://github.com/cunzhangcrypto" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-xs text-$vp-c-text-2 hover:text-primary transition-colors no-underline">
      <span class="i-simple-icons:github text-base"></span> GitHub
    </a>
  </div>
</div>
    <div class="align-center mb-4 mt-4 flex justify-between">
      <div class="text-$vp-c-text-1 lh-relaxed text-sm font-bold">Options</div>
    </div>
    <InputField id="toggle-starred" label="切换星标">
      <template #display>
        <ToggleStarred />
      </template>
    </InputField>
    <InputField id="toggle-indexes" label="切换索引">
      <template #display>
        <ToggleIndexes />
      </template>
    </InputField>

    <div class="mt-4">
      <ColorPicker />
    </div>

    <div class="mt-6 pt-6 border-t border-$vp-c-divider">
      <ThemeSelector />
    </div>
  </div>
</template>
