# Zustand TypeScript Store Patterns

## 1. Typed Store + Atomic Selectors (`useShallow`)

```ts
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';
import { useShallow } from 'zustand/react/shallow';

interface FilterState {
  query: string;
  selectedTags: string[];
  setQuery: (query: string) => void;
  toggleTag: (tag: string) => void;
  reset: () => void;
}

const initialState = { query: '', selectedTags: [] as string[] };

export const useFilterStore = create<FilterState>()(
  devtools(
    (set) => ({
      ...initialState,
      setQuery: (query) => set({ query }, false, 'filter/setQuery'),
      toggleTag: (tag) =>
        set(
          (state) => ({
            selectedTags: state.selectedTags.includes(tag)
              ? state.selectedTags.filter((t) => t !== tag)
              : [...state.selectedTags, tag],
          }),
          false,
          'filter/toggleTag',
        ),
      reset: () => set(initialState, false, 'filter/reset'),
    }),
    { name: 'FilterStore' },
  ),
);

// Atomic subscription (re-renders only when query changes)
export const useFilterQuery = () => useFilterStore((s) => s.query);

// Multi-field subscription with useShallow
export const useFilterActions = () =>
  useFilterStore(
    useShallow((s) => ({
      setQuery: s.setQuery,
      toggleTag: s.toggleTag,
      reset: s.reset,
    })),
  );
```

## 2. Slices Pattern

```ts
import type { StateCreator } from 'zustand';

export interface AuthSlice {
  sessionExpired: boolean;
  markSessionExpired: () => void;
}

export const createAuthSlice: StateCreator<
  AuthSlice & UiSlice,
  [],
  [],
  AuthSlice
> = (set) => ({
  sessionExpired: false,
  markSessionExpired: () => set({ sessionExpired: true }),
});
```

## 3. Persist + SSR Hydration Safety

- Wrap `persist` with `partialize` so ephemeral UI flags (`isLoading`, modal booleans) are never written to `localStorage`.
- Version persisted state (`version: 1`, `migrate: ...`) whenever schema changes.
- In unit tests (`vitest`/`jest`), reset state in `beforeEach` via `useFilterStore.setState(initialState, true)` or `useFilterStore.getState().reset()`.
