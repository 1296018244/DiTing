# Remember Selected LLM Model Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 让问答、AI 笔记、AI 总结共用同一份前端模型选择记忆，用户手动选过一次后无需反复重新选择。

**Architecture:** 新增一个前端纯工具模块，统一处理“读取本地首选模型 / 校验模型是否仍存在 / 回退到 active model / 写回本地存储”的逻辑。三个 UI 组件继续保留各自下拉框和请求参数，只把默认值和 onChange 接到这套共享工具上。

**Tech Stack:** React 18、TypeScript、Vite、localStorage、Node `--experimental-strip-types` 测试

---

### Task 1: 为首选模型解析逻辑补纯函数测试并实现工具模块

**Files:**
- Create: `frontend/tests/preferredLLMModel.test.ts`
- Create: `frontend/src/utils/preferredLLMModel.ts`

- [ ] **Step 1: 写失败测试，覆盖读取/写入/回退规则**

```ts
import test from 'node:test'
import assert from 'node:assert/strict'

import {
  PREFERRED_LLM_MODEL_STORAGE_KEY,
  loadPreferredLLMModelId,
  resolvePreferredLLMModelId,
  savePreferredLLMModelId,
} from '../src/utils/preferredLLMModel.ts'

function createStorage(initial: Record<string, string> = {}) {
  const store = new Map(Object.entries(initial))
  return {
    getItem(key: string) {
      return store.has(key) ? store.get(key)! : null
    },
    setItem(key: string, value: string) {
      store.set(key, value)
    },
    removeItem(key: string) {
      store.delete(key)
    },
  }
}

test('loadPreferredLLMModelId returns empty when nothing stored', () => {
  const storage = createStorage()
  assert.equal(loadPreferredLLMModelId(storage), '')
})

test('savePreferredLLMModelId persists numeric model id', () => {
  const storage = createStorage()
  savePreferredLLMModelId(storage, 42)
  assert.equal(storage.getItem(PREFERRED_LLM_MODEL_STORAGE_KEY), '42')
})

test('savePreferredLLMModelId clears storage when model id is empty', () => {
  const storage = createStorage({ [PREFERRED_LLM_MODEL_STORAGE_KEY]: '42' })
  savePreferredLLMModelId(storage, '')
  assert.equal(storage.getItem(PREFERRED_LLM_MODEL_STORAGE_KEY), null)
})

test('resolvePreferredLLMModelId keeps stored model when still available', () => {
  const providers = [
    { id: 1, name: 'A', base_url: '', api_key: '', models: [{ id: 7, provider_id: 1, model_name: 'm1', is_active: false }] },
    { id: 2, name: 'B', base_url: '', api_key: '', models: [{ id: 8, provider_id: 2, model_name: 'm2', is_active: true }] },
  ]

  assert.deepEqual(resolvePreferredLLMModelId(providers, 7), {
    selectedModelId: 7,
    shouldClearStoredPreference: false,
  })
})

test('resolvePreferredLLMModelId falls back to active model when stored model is gone', () => {
  const providers = [
    { id: 1, name: 'A', base_url: '', api_key: '', models: [{ id: 8, provider_id: 1, model_name: 'm2', is_active: true }] },
  ]

  assert.deepEqual(resolvePreferredLLMModelId(providers, 7), {
    selectedModelId: 8,
    shouldClearStoredPreference: true,
  })
})

test('resolvePreferredLLMModelId returns empty when no model is stored or active', () => {
  const providers = [
    { id: 1, name: 'A', base_url: '', api_key: '', models: [{ id: 8, provider_id: 1, model_name: 'm2', is_active: false }] },
  ]

  assert.deepEqual(resolvePreferredLLMModelId(providers, ''), {
    selectedModelId: '',
    shouldClearStoredPreference: false,
  })
})
```

- [ ] **Step 2: 运行测试，确认先失败**

Run:

```bash
node --experimental-strip-types --test frontend/tests/preferredLLMModel.test.ts
```

Expected: FAIL，报错 `Cannot find module '../src/utils/preferredLLMModel.ts'` 或导出不存在，证明测试确实在防守新功能。

- [ ] **Step 3: 最小实现工具模块**

```ts
import type { LLMProvider } from '../api/types'

export const PREFERRED_LLM_MODEL_STORAGE_KEY = 'diting_preferred_llm_model_id'

export type PreferredLLMModelId = number | ''

interface StorageLike {
  getItem(key: string): string | null
  setItem(key: string, value: string): void
  removeItem(key: string): void
}

interface PreferredLLMModelResolution {
  selectedModelId: PreferredLLMModelId
  shouldClearStoredPreference: boolean
}

export function loadPreferredLLMModelId(storage: Pick<StorageLike, 'getItem'>): PreferredLLMModelId {
  const raw = storage.getItem(PREFERRED_LLM_MODEL_STORAGE_KEY)
  if (!raw) return ''
  const parsed = Number(raw)
  return Number.isInteger(parsed) && parsed > 0 ? parsed : ''
}

export function savePreferredLLMModelId(
  storage: Pick<StorageLike, 'setItem' | 'removeItem'>,
  modelId: PreferredLLMModelId,
): void {
  if (modelId === '') {
    storage.removeItem(PREFERRED_LLM_MODEL_STORAGE_KEY)
    return
  }
  storage.setItem(PREFERRED_LLM_MODEL_STORAGE_KEY, String(modelId))
}

export function resolvePreferredLLMModelId(
  providers: LLMProvider[],
  storedModelId: PreferredLLMModelId,
): PreferredLLMModelResolution {
  const allModels = providers.flatMap(provider => provider.models ?? [])

  if (storedModelId !== '' && allModels.some(model => model.id === storedModelId)) {
    return { selectedModelId: storedModelId, shouldClearStoredPreference: false }
  }

  const activeModel = allModels.find(model => model.is_active)
  return {
    selectedModelId: activeModel?.id ?? '',
    shouldClearStoredPreference: storedModelId !== '',
  }
}
```

- [ ] **Step 4: 再跑测试，确认转绿**

Run:

```bash
node --experimental-strip-types --test frontend/tests/preferredLLMModel.test.ts
```

Expected: PASS，6 个用例全部通过。

- [ ] **Step 5: Commit**

```bash
git add frontend/tests/preferredLLMModel.test.ts frontend/src/utils/preferredLLMModel.ts
git commit -m "test: cover preferred llm model helpers"
```

### Task 2: 接入问答、AI 笔记、AI 总结的模型选择

**Files:**
- Modify: `frontend/src/components/QAPanel.tsx`
- Modify: `frontend/src/components/NoteView.tsx`
- Modify: `frontend/src/components/AISummaryModal.tsx`
- Use: `frontend/src/utils/preferredLLMModel.ts`

- [ ] **Step 1: 在三个组件里先接入失败状态验证点**

```ts
// 统一把 selectedModelId 状态改成 number | ''
const [selectedModelId, setSelectedModelId] = useState<number | ''>('')

useEffect(() => {
  const storedModelId = loadPreferredLLMModelId(localStorage)
  const resolution = resolvePreferredLLMModelId(providers, storedModelId)
  if (resolution.shouldClearStoredPreference) {
    savePreferredLLMModelId(localStorage, '')
  }
  setSelectedModelId(prev => prev === resolution.selectedModelId ? prev : resolution.selectedModelId)
}, [providers])
```

如果此时直接构建，预期会有类型错误或未导入错误，说明组件还未完整接线。

- [ ] **Step 2: 完成问答组件接线**

```ts
const handleModelChange = (value: string) => {
  const nextModelId: number | '' = value ? Number(value) : ''
  setSelectedModelId(nextModelId)
  savePreferredLLMModelId(localStorage, nextModelId)
}

const { task_id } = await askQuestion(convId, question, selectedModelId || undefined)

<select
  value={selectedModelId}
  onChange={e => handleModelChange(e.target.value)}
>
  <option value="">
    {activeModel ? `${activeModel.model_name} (${t('common.default', '默认')})` : t('detail.qa.selectModel', '选择模型')}
  </option>
  {allModels.map(m => (
    <option key={m.id} value={m.id}>{m.model_name} ({m.providerName})</option>
  ))}
</select>
```

- [ ] **Step 3: 完成 AI 笔记与 AI 总结接线**

```ts
const handleModelChange = (value: string) => {
  const nextModelId: number | '' = value ? Number(value) : ''
  setSelectedModelId(nextModelId)
  savePreferredLLMModelId(localStorage, nextModelId)
}

<select
  value={selectedModelId}
  onChange={e => handleModelChange(e.target.value)}
>
  <option value="">{t('detail.aiNotes.defaultModel')}</option>
  {providers.map(p => (
    <optgroup key={p.id} label={p.name}>
      {p.models?.map(m => (
        <option key={m.id} value={m.id}>{m.model_name}</option>
      ))}
    </optgroup>
  ))}
</select>
```

`AISummaryModal.tsx` 同样复用这套 `handleModelChange()` 和 `useEffect()` 初始化逻辑。

- [ ] **Step 4: 运行针对性验证与前端构建**

Run:

```bash
node --experimental-strip-types --test frontend/tests/preferredLLMModel.test.ts
npm --prefix frontend run build
```

Expected:
- Node 测试 PASS
- Vite 构建 exit code 0

- [ ] **Step 5: Commit**

```bash
git add frontend/src/components/QAPanel.tsx frontend/src/components/NoteView.tsx frontend/src/components/AISummaryModal.tsx frontend/src/utils/preferredLLMModel.ts frontend/tests/preferredLLMModel.test.ts
git commit -m "feat: remember selected llm model"
```
