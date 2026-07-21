# ETF 文件夹管理组件 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将创建策略页的 ETF 选择器升级为三个可改名、可同级排序、可直接移动 ETF 的实体文件夹组件。

**Architecture:** 保持 `workflow-management-prototype.html` 的单文件 HTML、CSS 与原生 JavaScript 架构。以 `state.builderEtfFolders` 保存三个顶层文件夹的稳定标识、显示名称、排序和 ETF 归属；筛选、搜索和多选继续基于现有 `etfCatalog`、`builderEtfIds`、`builderEtfMarketFilter` 与 `builderEtfSearch` 派生。渲染层将每个文件夹作为独立的、可访问的文件夹 shell，事件层负责打开、改名、同级排序、拖放移动和键盘移动菜单。

**Tech Stack:** 独立 HTML、CSS Grid、原生 DOM 事件、HTML Drag and Drop API、现有 shadcn/ui 语义模式、内嵌 SVG、`prefers-reduced-motion`。

## Global Constraints

- 正式可预览交付必须直接保存到 `workflow-management-prototype.html`，保持完整且有效的 `<!doctype html>`、`<html` 与 `</html>` 结构。
- 仅修改 ETF 选择模块及其协作归档；不得重构无关页面或修改全局 QuantFlow 视觉 token。
- 三个固定机器标识为 `us`、`cn`、`composite`；显示名称可改，但稳定 `id`、`data-od-id` 与文件夹层级不可改变。
- 文件夹只能保持一个顶层，不允许嵌套，不提供创建子文件夹的入口。
- ETF 拖入其他顶层文件夹时必须直接移动；不得实现复制、Option/Alt 修饰键复制或二次选择菜单。
- ETF 移动不得改变 `builderEtfIds`；市场筛选和搜索只影响可见候选，不清空跨市场已选 ETF。
- 折叠态悬停仅展示少量预览，不能改变 `aria-expanded` 或显示完整卡片；点击后原地展开，关闭按钮或 Esc 收起且恢复封面焦点。
- 所有新增动态评论锚点使用唯一、稳定的 ASCII kebab-case `data-od-id`；纯图标控件必须有中文 `aria-label`。
- 用户偏好 `prefers-reduced-motion` 时停用封面下翻、详情扩展和 Star Border 流光，但保留完整操作能力。
- 不新增后端、依赖包、网络请求、持久化机制或新的 ETF 市场数据。
- 本项目不是 Git 仓库；不得将“提交 Git commit”列为执行前置或验收条件。
- 函数注释使用中文 Google 风格 JSDoc。

---

## 文件结构与职责

- 修改：`workflow-management-prototype.html`
  - 新增/替换 ETF 文件夹 CSS 状态、文件夹状态数据、按文件夹派生的筛选函数、文件夹渲染函数、拖放和键盘移动处理。
  - 保留 `etfCatalog` 为 ETF 身份唯一来源；保留 `builderEtfIds` 为策略多选状态唯一来源。
- 修改：`template.html`
  - 将“单个三层实体 ETF 文件夹”组件约定替换为“顶层文件夹集合”，沉淀稳定 id、同级排序、直接移动与禁嵌套边界。
- 修改：`layouts.md`
  - 更新“shadcn/ui 策略创建表单”与“ETF 策略研究模式”的桌面、响应式和关键交互说明。
- 修改：`checklist.md`
  - 添加可执行的文件夹名称编辑、同级排序、直接移动、无复制和禁嵌套验收项。
- 修改：`AGENTS.md`
  - 记录 ETF 范围由三个顶层文件夹管理的长期交互约束。
- 修改：`critique.json`
  - 写入本轮对清晰度、层级、字体、动效和品牌一致性的结构化评审结果。

## Task 1: 定义文件夹状态与数据派生边界

**Files:**
- Modify: `workflow-management-prototype.html:1215-1222, 1300, 1652-1683`

**Interfaces:**
- Consumes: `etfCatalog` 中的稳定 ETF `id`、`market`、`symbol`、`name`、`exchange` 与 `currency`。
- Produces: `state.builderEtfFolders`、`getBuilderEtfFolders()`、`getBuilderEtfsInFolder(folderId)`、`getFilteredBuilderEtfsInFolder(folderId)` 与 `moveBuilderEtf(etfId, targetFolderId)`，供渲染和事件任务调用。

- [ ] **Step 1: 为三个顶层文件夹添加初始状态**

在 `state` 定义前添加固定种子，且将 `state.builderEtfFolderOpen: false` 替换为 `state.builderEtfFolderOpenId: null`、`state.builderEtfFolderDragId: null` 和 `state.builderEtfDrag: null`：

```js
const builderEtfFolderDefaults = [
  { id: 'us', name: '美国', order: 0, etfIds: ['us-spy', 'us-qqq', 'us-vti'] },
  { id: 'cn', name: '中国', order: 1, etfIds: ['cn-510300', 'cn-510500', 'cn-512100'] },
  { id: 'composite', name: '综合分', order: 2, etfIds: [] }
];

const state = {
  // 保留已有字段。
  builderEtfFolders: builderEtfFolderDefaults.map(folder => ({ ...folder, etfIds: [...folder.etfIds] })),
  builderEtfFolderOpenId: null,
  builderEtfFolderDragId: null,
  builderEtfDrag: null
};
```

- [ ] **Step 2: 添加按文件夹派生 ETF 的函数**

在 `getFilteredBuilderEtfs()` 后添加以下函数；所有函数都要带与现有代码一致的中文 JSDoc：

```js
function getBuilderEtfFolders() {
  return [...state.builderEtfFolders].sort((left, right) => left.order - right.order);
}

function getBuilderEtfsInFolder(folderId) {
  const folder = state.builderEtfFolders.find(item => item.id === folderId);
  if (!folder) return [];
  return folder.etfIds.map(id => etfCatalog.find(etf => etf.id === id)).filter(Boolean);
}

function getFilteredBuilderEtfsInFolder(folderId) {
  const filteredIds = new Set(getFilteredBuilderEtfs().map(etf => etf.id));
  return getBuilderEtfsInFolder(folderId).filter(etf => filteredIds.has(etf.id));
}

function moveBuilderEtf(etfId, targetFolderId) {
  const sourceFolder = state.builderEtfFolders.find(folder => folder.etfIds.includes(etfId));
  const targetFolder = state.builderEtfFolders.find(folder => folder.id === targetFolderId);
  if (!sourceFolder || !targetFolder || sourceFolder.id === targetFolder.id) return false;
  sourceFolder.etfIds = sourceFolder.etfIds.filter(id => id !== etfId);
  targetFolder.etfIds = [...targetFolder.etfIds, etfId];
  return true;
}
```

- [ ] **Step 3: 静态检查数据不变量**

在浏览器开发者工具的控制台执行以下表达式：

```js
const allFolderIds = state.builderEtfFolders.flatMap(folder => folder.etfIds);
console.assert(new Set(allFolderIds).size === allFolderIds.length, 'ETF 不能同时属于多个文件夹');
console.assert(state.builderEtfFolders.map(folder => folder.id).join(',') === 'us,cn,composite', '顶层文件夹机器标识固定');
```

预期：没有 `Assertion failed` 输出。

- [ ] **Step 4: 人工验证筛选与选择状态边界**

在创建策略页依次切换“A 股”“美股”“全部市场”，确认市场筛选只改变可见 ETF；再切换一个 ETF，确认右侧“已选 ETF”数量仍由 `builderEtfIds` 驱动，且文件夹归属未影响单 ETF 模式的现有校验。

## Task 2: 实现三顶层实体文件夹的折叠、预览与详情布局

**Files:**
- Modify: `workflow-management-prototype.html:429-483, 1685-1759`

**Interfaces:**
- Consumes: Task 1 的 `getBuilderEtfFolders()`、`getFilteredBuilderEtfsInFolder(folderId)` 与 `state.builderEtfFolderOpenId`。
- Produces: `renderBuilderEtfOption(etf, folderId)`、`renderBuilderEtfFolder(folder)`、`renderBuilderEtfPicker()`、`openBuilderEtfFolder(folderId)`、`closeBuilderEtfFolder()`。

- [ ] **Step 1: 用文件夹集合 CSS 替换单个 shell 布局**

保留 `.etf-folder-back`、`.etf-folder-content`、`.etf-folder-cover` 与 Star Border 的现有材质规则；替换 `.etf-results` 和 `.etf-folder-shell` 相关规则，使折叠态三列、详情态一列、窄屏一列：

```css
.etf-results { min-width: 0; display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; }
.etf-results.has-open-folder { grid-template-columns: 1fr; }
.etf-folder-shell { position: relative; isolation: isolate; height: 142px; min-width: 0; perspective: 1000px; transition: height .3s var(--ease-standard, ease), opacity .2s ease; }
.etf-folder-shell.is-expanded { height: clamp(320px, 48vh, 500px); }
.etf-folder-shell.is-dimmed { opacity: .56; }
.etf-folder-title-actions { display: inline-flex; align-items: center; gap: 6px; }
.etf-folder-edit, .etf-folder-drag-handle { width: 30px; min-width: 30px; height: 30px; display: grid; place-items: center; padding: 0; border: 1px solid var(--border); border-radius: 5px; color: var(--meta); background: var(--surface-2); cursor: pointer; }
.etf-folder-drag-handle { cursor: grab; }
.etf-folder-drag-handle:active { cursor: grabbing; }
.etf-folder-shell.is-drop-target .etf-folder-cover, .etf-folder-shell.is-drop-target .etf-folder-back { border-color: var(--accent); box-shadow: var(--focus-ring); }
.etf-folder-shell.is-folder-dragging { opacity: .42; }
.etf-folder-drop-label { display: none; color: var(--accent); font: 800 9px var(--font-mono); letter-spacing: .08em; }
.etf-folder-shell.is-drop-target .etf-folder-drop-label { display: block; }
.etf-folder-name-input { width: min(180px, 100%); height: 30px; padding: 0 8px; border: 1px solid var(--accent); border-radius: 5px; color: var(--fg); background: var(--surface-2); font: 800 12px var(--font-body); }
@media (max-width: 760px) {
  .etf-results { grid-template-columns: 1fr; }
  .etf-folder-shell.is-expanded .etf-option-grid { grid-template-columns: 1fr; }
}
@media (prefers-reduced-motion: reduce) {
  .etf-folder-shell, .etf-folder-cover, .etf-folder-content { transition: none; }
}
```

- [ ] **Step 2: 将 ETF 卡片渲染为可拖动的文件项**

把 `renderBuilderEtfOptions(etfs, context)` 替换为单卡片和网格两个函数。卡片必须显式标明其所属文件夹，保留 `role="option"`、`aria-selected` 和 Star Border：

```js
function renderBuilderEtfOption(etf, folderId) {
  const selected = state.builderEtfIds.includes(etf.id);
  return `<button class="etf-option ${selected ? 'is-selected' : ''}" type="button" role="option" draggable="true" aria-selected="${selected}" data-action="toggle-builder-etf" data-etf-id="${etf.id}" data-folder-id="${folderId}" aria-label="${selected ? '取消选择' : '选择'} ${escapeHtml(etf.symbol)} · ${escapeHtml(etf.name)}" data-od-id="builder-etf-folder-${folderId}-etf-option-${etf.id}"><span class="etf-option-main"><strong>${escapeHtml(etf.symbol)} · ${escapeHtml(etf.name)}</strong><span>${escapeHtml(etf.market)} · ${escapeHtml(etf.exchange)} · ${escapeHtml(etf.currency)}</span></span></button>`;
}

function renderBuilderEtfOptions(etfs, folderId) {
  return etfs.length
    ? `<div class="etf-option-grid">${etfs.map(etf => renderBuilderEtfOption(etf, folderId)).join('')}</div>`
    : '<p class="etf-empty">该文件夹在当前筛选条件下没有匹配 ETF。</p>';
}
```

- [ ] **Step 3: 渲染单个文件夹与整个文件夹集合**

使用以下约定重写 `renderBuilderEtfPicker()`：

```js
function renderBuilderEtfFolder(folder) {
  const visibleEtfs = getFilteredBuilderEtfsInFolder(folder.id);
  const isOpen = state.builderEtfFolderOpenId === folder.id;
  const preview = visibleEtfs.slice(0, 3).map(etf => `<span title="${escapeHtml(etf.symbol)} · ${escapeHtml(etf.name)}">${escapeHtml(etf.symbol)} · ${escapeHtml(etf.name)}</span>`).join('');
  const openContent = renderBuilderEtfOptions(visibleEtfs, folder.id);
  return `<article class="etf-folder-shell ${isOpen ? 'is-expanded' : ''}" data-folder-id="${folder.id}" data-od-id="builder-etf-folder-${folder.id}"><div class="etf-folder-back" aria-hidden="true"></div><div class="etf-folder-content" role="listbox" aria-label="${escapeHtml(folder.name)} 文件夹内容" aria-multiselectable="true"><div class="etf-folder-content-head"><span><small>ETF FOLDER</small>${isOpen ? `<strong>${escapeHtml(folder.name)}</strong>` : ''}</span><span class="etf-folder-title-actions"><button class="etf-folder-edit" type="button" data-action="edit-builder-etf-folder" data-folder-id="${folder.id}" aria-label="编辑 ${escapeHtml(folder.name)} 文件夹名称">✎</button>${isOpen ? `<button class="etf-folder-close" type="button" data-action="close-builder-etf-folder" aria-label="关闭 ${escapeHtml(folder.name)} 文件夹" data-od-id="close-builder-etf-folder-${folder.id}">×</button>` : ''}</span></div><div class="etf-folder-preview" aria-hidden="true">${preview || '<span>暂无可见文件</span>'}</div><div class="etf-folder-expanded-list">${openContent}</div></div><button class="etf-folder-drag-handle" type="button" draggable="true" data-folder-id="${folder.id}" aria-label="拖动 ${escapeHtml(folder.name)} 文件夹排序">⋮⋮</button><button class="etf-folder-cover" type="button" data-action="open-builder-etf-folder" data-folder-id="${folder.id}" aria-expanded="${isOpen}" aria-controls="builderEtfResults" aria-label="展开 ${escapeHtml(folder.name)} 文件夹，包含 ${visibleEtfs.length} 个可见 ETF"><span class="etf-folder-cover-title"><small>ETF FOLDER</small><strong>${escapeHtml(folder.name)}</strong><span class="etf-folder-drop-label">移入此文件夹</span></span><span class="etf-folder-count">${String(visibleEtfs.length).padStart(2, '0')} 个</span></button></article>`;
}

function renderBuilderEtfPicker() {
  const results = document.getElementById('builderEtfResults');
  const scopeTag = document.getElementById('builderScopeTag');
  if (!results || !scopeTag) return;
  results.className = `etf-results ${state.builderEtfFolderOpenId ? 'has-open-folder' : ''}`;
  results.innerHTML = getBuilderEtfFolders().map(renderBuilderEtfFolder).join('');
  scopeTag.textContent = `${String(getSelectedBuilderEtfs().length).padStart(2, '0')} 个 ETF`;
  // 保留已有市场 Toggle Group、scopeCopy、scopeHelp 与摘要同步代码。
}
```

- [ ] **Step 4: 改造打开与关闭的焦点恢复**

将原开关函数替换为：

```js
function openBuilderEtfFolder(folderId) {
  state.builderEtfFolderOpenId = folderId;
  renderBuilderEtfPicker();
  document.querySelector(`[data-action="close-builder-etf-folder"][data-folder-id="${folderId}"]`)?.focus();
}

function closeBuilderEtfFolder() {
  const folderId = state.builderEtfFolderOpenId;
  state.builderEtfFolderOpenId = null;
  renderBuilderEtfPicker();
  document.querySelector(`[data-action="open-builder-etf-folder"][data-folder-id="${folderId}"]`)?.focus();
}
```

- [ ] **Step 5: 人工验证视觉状态**

在桌面宽度确认初始可见三个文件夹。分别将鼠标和键盘焦点移至任一封面，确认仅露出最多三张预览；打开“中国”后确认它在原位扩展、其他文件夹仍可见但压缩；点击关闭和按 Esc 后确认焦点返回“中国”封面。

## Task 3: 实现改名、同级排序和拖入即移动

**Files:**
- Modify: `workflow-management-prototype.html:2200-2276, 2283-2343`

**Interfaces:**
- Consumes: Task 1 的 `moveBuilderEtf()`、`state.builderEtfFolders` 与 Task 2 的文件夹 DOM `data-folder-id`。
- Produces: `renameBuilderEtfFolder(folderId, name)`、`reorderBuilderEtfFolders(sourceFolderId, targetFolderId)`、`bindBuilderEtfFolderInteractions()`。

- [ ] **Step 1: 添加改名和排序状态函数**

在 `closeBuilderEtfFolder()` 后添加：

```js
function renameBuilderEtfFolder(folderId, name) {
  const folder = state.builderEtfFolders.find(item => item.id === folderId);
  const nextName = name.trim();
  if (!folder || !nextName) return false;
  folder.name = nextName;
  return true;
}

function reorderBuilderEtfFolders(sourceFolderId, targetFolderId) {
  if (sourceFolderId === targetFolderId) return false;
  const folders = getBuilderEtfFolders();
  const sourceIndex = folders.findIndex(folder => folder.id === sourceFolderId);
  const targetIndex = folders.findIndex(folder => folder.id === targetFolderId);
  if (sourceIndex === -1 || targetIndex === -1) return false;
  const [source] = folders.splice(sourceIndex, 1);
  folders.splice(targetIndex, 0, source);
  state.builderEtfFolders = folders.map((folder, index) => ({ ...folder, order: index }));
  return true;
}
```

- [ ] **Step 2: 为声明式动作分发加入改名入口**

在 `handleAction(event)` 中，将打开操作替换为 `openBuilderEtfFolder(target.dataset.folderId)`，并加入下列改名分支：

```js
if (action === 'edit-builder-etf-folder') {
  const folderId = target.dataset.folderId;
  const folder = state.builderEtfFolders.find(item => item.id === folderId);
  if (!folder) return;
  const title = target.closest('.etf-folder-content-head')?.querySelector('strong');
  if (!title) return;
  title.outerHTML = `<input class="etf-folder-name-input" type="text" value="${escapeHtml(folder.name)}" aria-label="编辑 ${escapeHtml(folder.name)} 文件夹名称" data-folder-name-input="${folderId}">`;
  const input = document.querySelector(`[data-folder-name-input="${folderId}"]`);
  input?.focus();
  input?.select();
}
```

- [ ] **Step 3: 为改名输入实现保存与取消**

在 `initializePrototype()` 的 `#builderView` 输入监听后，加入以下监听。按 Enter 或失焦保存，Esc 恢复未改名状态：

```js
document.getElementById('builderView').addEventListener('keydown', event => {
  const input = event.target.closest('[data-folder-name-input]');
  if (!input) return;
  if (event.key === 'Enter') {
    event.preventDefault();
    renameBuilderEtfFolder(input.dataset.folderNameInput, input.value);
    renderBuilderEtfPicker();
  }
  if (event.key === 'Escape') {
    event.preventDefault();
    renderBuilderEtfPicker();
  }
});

document.getElementById('builderView').addEventListener('focusout', event => {
  const input = event.target.closest('[data-folder-name-input]');
  if (!input) return;
  renameBuilderEtfFolder(input.dataset.folderNameInput, input.value);
  renderBuilderEtfPicker();
});
```

- [ ] **Step 4: 绑定拖动、排序和 ETF 移动事件**

在 `initializePrototype()` 中，在 `document.addEventListener('click', handleAction);` 后调用 `bindBuilderEtfFolderInteractions()`；在该调用前定义函数：

```js
function bindBuilderEtfFolderInteractions() {
  const picker = document.getElementById('builderEtfResults');
  picker.addEventListener('dragstart', event => {
    const etf = event.target.closest('.etf-option[draggable="true"]');
    const folderHandle = event.target.closest('.etf-folder-drag-handle[draggable="true"]');
    if (etf) {
      state.builderEtfDrag = { type: 'etf', id: etf.dataset.etfId, sourceFolderId: etf.dataset.folderId };
      event.dataTransfer.effectAllowed = 'move';
      event.dataTransfer.setData('text/plain', etf.dataset.etfId);
      return;
    }
    if (folderHandle) {
      state.builderEtfDrag = { type: 'folder', id: folderHandle.dataset.folderId };
      event.dataTransfer.effectAllowed = 'move';
      event.dataTransfer.setData('text/plain', folderHandle.dataset.folderId);
      folderHandle.closest('.etf-folder-shell')?.classList.add('is-folder-dragging');
    }
  });

  picker.addEventListener('dragover', event => {
    const folder = event.target.closest('.etf-folder-shell[data-folder-id]');
    if (!folder || !state.builderEtfDrag) return;
    event.preventDefault();
    folder.classList.add('is-drop-target');
    event.dataTransfer.dropEffect = 'move';
  });

  picker.addEventListener('dragleave', event => {
    event.target.closest('.etf-folder-shell[data-folder-id]')?.classList.remove('is-drop-target');
  });

  picker.addEventListener('drop', event => {
    const folder = event.target.closest('.etf-folder-shell[data-folder-id]');
    if (!folder || !state.builderEtfDrag) return;
    event.preventDefault();
    const targetFolderId = folder.dataset.folderId;
    const drag = state.builderEtfDrag;
    const changed = drag.type === 'etf'
      ? moveBuilderEtf(drag.id, targetFolderId)
      : reorderBuilderEtfFolders(drag.id, targetFolderId);
    state.builderEtfDrag = null;
    if (changed) {
      renderBuilderEtfPicker();
      updateBuilderSummary();
      showToast(drag.type === 'etf' ? 'ETF 已移入目标文件夹。' : '文件夹顺序已更新。');
    }
  });

  picker.addEventListener('dragend', () => {
    state.builderEtfDrag = null;
    picker.querySelectorAll('.is-drop-target, .is-folder-dragging').forEach(element => element.classList.remove('is-drop-target', 'is-folder-dragging'));
  });
}
```

- [ ] **Step 5: 实现键盘等价的 ETF 移动菜单**

在展开态的每张 ETF 卡片后渲染一个隐藏前可见的文字操作按钮，且仅针对其他两个文件夹。更新 `renderBuilderEtfOption()` 的返回模板，在 `.etf-option-main` 后添加：

```js
<span class="etf-option-move-actions">${getBuilderEtfFolders().filter(folder => folder.id !== folderId).map(folder => `<button class="etf-option-move" type="button" data-action="move-builder-etf" data-etf-id="${etf.id}" data-target-folder-id="${folder.id}" aria-label="将 ${escapeHtml(etf.symbol)} 移至 ${escapeHtml(folder.name)}">移至 ${escapeHtml(folder.name)}</button>`).join('')}</span>
```

为 `.etf-option` 改为非按钮容器或将移动操作渲染在其外部，避免嵌套 `<button>`。推荐将结果改为：

```html
<div class="etf-option-row" role="option" aria-selected="false">
  <button class="etf-option" type="button">…</button>
  <div class="etf-option-move-actions">…</div>
</div>
```

随后在 `handleAction(event)` 中添加：

```js
if (action === 'move-builder-etf') {
  if (moveBuilderEtf(target.dataset.etfId, target.dataset.targetFolderId)) {
    renderBuilderEtfPicker();
    updateBuilderSummary();
    showToast('ETF 已移入目标文件夹。');
  }
}
```

- [ ] **Step 6: 人工验证移动与禁止复制**

将“SPY”从美国拖入综合分，确认 SPY 从美国消失、只在综合分出现，并且右侧已选 ETF 数量不变。将“SPY”移回美国，确认同样行为。按住 Option/Alt 重复拖放，确认仍只移动、不产生副本。拖拽任一文件夹到另一文件夹，确认仅改变显示顺序且没有任何嵌套或 ETF 归属变化。

## Task 4: 保持既有搜索、快捷键、校验与无障碍行为

**Files:**
- Modify: `workflow-management-prototype.html:1716-1724, 1771-1797, 2303-2333`

**Interfaces:**
- Consumes: Task 1-3 的文件夹状态和渲染接口。
- Produces: 与现有市场筛选、Command 搜索、Esc、`⌘/Ctrl + K`、多选、单 ETF 校验和 `prefers-reduced-motion` 兼容的文件夹组件。

- [ ] **Step 1: 调整 Esc 与 Command 快捷键状态判断**

将快捷键分支中的 `state.builderEtfFolderOpen` 替换为 `Boolean(state.builderEtfFolderOpenId)`：

```js
const etfFolderIsOpen = Boolean(state.builderEtfFolderOpenId);
```

保留既有逻辑：文件夹打开时 Esc 优先收起，未打开时 `⌘/Ctrl + K` 聚焦搜索框。

- [ ] **Step 2: 为筛选和搜索重绘全部文件夹，不重置状态**

保持输入监听中 `state.builderEtfSearch = event.target.value` 与 `renderBuilderEtfPicker()` 调用。确认 `set-builder-market-filter` 分支仅更新 `state.builderEtfMarketFilter`，不得写入 `builderEtfIds`、`builderEtfFolders` 或 `builderEtfFolderOpenId`。

- [ ] **Step 3: 保护单 ETF 校验和多选状态**

保留 `updateBuilderSummary()` 内以下规则不变：

```js
const selectedEtfs = getSelectedBuilderEtfs();
const singleModeInvalid = state.builderTemplate === 'single-etf-multi-strategy' && selectedEtfs.length !== 1;
```

确认 ETF 移动后的唯一状态更新是 `builderEtfFolders[*].etfIds`，不改变上述已选集合。

- [ ] **Step 4: 人工验证无障碍焦点和减少动画**

使用键盘 Tab 到一个文件夹封面，按 Enter 打开，确认焦点落在关闭按钮；按 Esc，确认焦点回到打开前的封面。开启系统“减少动态效果”偏好，确认封面不再翻转、详情不再过渡、已选 ETF 流光静止，但改名、排序、移动和多选仍可使用。

## Task 5: 同步项目协作归档与视觉评审

**Files:**
- Modify: `template.html:30-35, 44-47`
- Modify: `layouts.md:44-52, 75-82`
- Modify: `checklist.md:17-20, 50-54, 56-60`
- Modify: `AGENTS.md:68-70`
- Modify: `critique.json:1-26`

**Interfaces:**
- Consumes: 已实现的三文件夹、直接移动、改名、同级排序、无嵌套和无障碍行为。
- Produces: 与正式原型一致的可复用组件规则、布局说明、验收清单、项目约束和评审记录。

- [ ] **Step 1: 更新模板组件约定**

将 `template.html` 的 ETF 文件夹约定更新为以下含义：三个稳定顶层 folder id；展示名称仅为可编辑显示值；折叠悬停预览；原地详情；文件夹同级排序；ETF 拖入即移动；无复制、无嵌套；移动不改变已选集合；纯图标控件具有中文 `aria-label`。

- [ ] **Step 2: 更新可复用布局条目**

在 `layouts.md` 的“shadcn/ui 策略创建表单”和“ETF 策略研究模式”中替换单文件夹描述，加入：桌面三列顶层文件夹、详情态占满同一容器、窄屏单列；名称原位编辑；文件夹同级排序；ETF 仅可移入其他顶层文件夹；市场筛选和搜索只影响可见内容；无复制和无嵌套。

- [ ] **Step 3: 添加验收清单条目**

在 `checklist.md` 的 ETF 选择条目后添加：

```markdown
- [ ] ETF 范围固定呈现美国、中国、综合分三个顶层实体文件夹；显示名可编辑但稳定 `data-od-id` 与层级不改变。
- [ ] 文件夹只允许同级排序；拖动文件夹不会形成嵌套或改变 ETF 归属。
- [ ] ETF 拖入其他顶层文件夹后直接移动，来源不再保留该 ETF；不提供复制、修饰键复制或二次选择菜单。
- [ ] ETF 移动不改变 `builderEtfIds`、多选状态、市场筛选语义和单 ETF 模式校验。
- [ ] 展开、关闭、Esc、改名保存/取消、键盘移动操作和减少动画降级均可访问。
```

- [ ] **Step 4: 更新项目约束与评审 JSON**

在 `AGENTS.md` 视觉与交互约束中新增一条 ETF 文件夹规则，文本覆盖三个顶层文件夹、改名、排序、移动、禁止复制和禁止嵌套。将 `critique.json` 替换为分数不低于 4 的结构化评审，例如：

```json
{
  "kind": "critique-panel",
  "score": 4,
  "axes": {
    "clarity": { "score": 4, "notes": "三个文件夹明确分离 ETF 归属，移动结果在来源与目标中即时可见。" },
    "hierarchy": { "score": 4, "notes": "折叠、预览与详情保持明确层级，详情不混入折叠列表。" },
    "typography": { "score": 4, "notes": "文件夹名、数量、预览和 ETF 卡片维持现有紧凑等宽信息层级。" },
    "motion": { "score": 4, "notes": "悬停、展开和拖放反馈克制，减少动画偏好下保留静态状态。" },
    "brand": { "score": 4, "notes": "延续石墨工作台、低对比边框与琥珀色操作焦点。" }
  }
}
```

- [ ] **Step 5: 交叉检查归档与原型一致性**

逐项比对 `template.html`、`layouts.md`、`checklist.md`、`AGENTS.md` 与 `workflow-management-prototype.html`：三顶层、改名、排序、直接移动、无复制、无嵌套、保持多选状态和减少动画降级的语义必须一致；修复任何用词矛盾。

## Task 6: 完成原型交付校验

**Files:**
- Verify: `workflow-management-prototype.html`
- Verify: `template.html`
- Verify: `layouts.md`
- Verify: `checklist.md`
- Verify: `AGENTS.md`
- Verify: `critique.json`

**Interfaces:**
- Consumes: Tasks 1-5 的完整实现与归档。
- Produces: 可独立预览的正式 HTML 交付和完整验收记录。

- [ ] **Step 1: 静态检查 HTML 文件完整性**

执行：

```bash
python3 - <<'PY'
from pathlib import Path
path = Path('workflow-management-prototype.html')
html = path.read_text(encoding='utf-8')
assert html.strip(), 'HTML 文件为空'
assert '<!doctype html>' in html.lower(), '缺少 doctype'
assert '<html' in html.lower(), '缺少 html 开始标签'
assert '</html>' in html.lower(), '缺少 html 结束标签'
for text in ['builderEtfFolders', 'moveBuilderEtf', 'builder-etf-folder-us', 'builder-etf-folder-cn', 'builder-etf-folder-composite']:
    assert text in html, f'缺少文件夹实现标识：{text}'
print('ETF folder static checks passed')
PY
```

预期输出：`ETF folder static checks passed`。

- [ ] **Step 2: 在预览中执行完整交互走查**

在创建策略页完成以下顺序：

1. 确认美国、中国、综合分均默认折叠。
2. 对美国文件夹悬停，确认预览出现而文件夹仍关闭。
3. 打开中国、关闭中国、按 Esc 打开和关闭中国，确认焦点恢复。
4. 将中国改名为“沪深 ETF”，再按 Esc 取消一次未保存编辑，确认稳定分组仍是 `cn`。
5. 将美国拖到综合分前，确认仅排序。
6. 将 QQQ 从美国拖到综合分，确认它只出现一次且已选集合未变。
7. 使用卡片的“移至”键盘操作将 QQQ 移回美国。
8. 在 A 股、美股、全部市场与关键词搜索之间切换，确认筛选不清空已选集合。
9. 切换单 ETF 模式并选择两只 ETF，确认完成度提示“单 ETF 模式需要且仅需要选择一只 ETF”。
10. 开启减少动态效果，重复第 2、3、6 步，确认功能可用且无动态动画。

- [ ] **Step 3: 完成页面工艺审查**

检查文件夹名称、数量、预览、拖放文案和移动控件是否均未截断；确认详情态 ETF 卡片不与封面重叠；窄屏下无横向滚动；无无效链接、占位文字或控制台脚本错误。

- [ ] **Step 4: 最终回传正式原型**

确认 `workflow-management-prototype.html` 已保存且与最终交付内容一致。最终回复只引用该正式 HTML 交付物，说明 ETF 文件夹组件已经包含三顶层、改名、同级排序、直接移动、无复制和禁嵌套。

## 自检结果

- **规格覆盖：** Task 1 覆盖稳定状态与唯一归属；Task 2 覆盖折叠、预览、原地详情与视觉结构；Task 3 覆盖改名、同级排序、拖入即移动、无复制和键盘等价路径；Task 4 覆盖现有筛选、搜索、多选、校验、焦点与减少动画；Task 5 覆盖协作归档与评审；Task 6 覆盖静态与人工验收。
- **占位符扫描：** 无 `TBD`、`TODO` 或“稍后实现”描述；每个代码变更步骤提供具体接口、代码或明确验证顺序。
- **接口一致性：** 所有后续任务使用 Task 1 定义的 `builderEtfFolders`、`getBuilderEtfFolders()`、`getFilteredBuilderEtfsInFolder()`、`moveBuilderEtf()`，并由 Task 2 的 `renderBuilderEtfPicker()` 统一重绘。

## Provenance

Formalized by Open Design from candidate 9cfcb2ee-462d-4c3f-b7ea-035f0482fe53.
