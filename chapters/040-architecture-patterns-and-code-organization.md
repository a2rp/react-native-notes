# Chapter 040: Architecture Patterns and Code Organization

## Goals

By the end of this chapter, you will be able to:

- Organize an app by feature and responsibility.
- Decide where state and business rules belong.
- Keep UI, application logic, and data access understandable.
- Share code without turning every component into a generic framework.
- Grow a project incrementally and test important boundaries.

## 1. Architecture is about change

Software architecture is the set of decisions that make future changes easier or harder. A useful structure helps you find the screen, understand where data comes from, and change a rule without editing unrelated parts of the app.

There is no folder structure that is best for every React Native project. A tutorial app can start with a few folders. A multi-team product may need clear feature boundaries and shared design rules. Choose structure that matches the project's size and change patterns.

## 2. Start with a simple feature-based layout

Grouping screens and logic by feature keeps related files together:

```text
src/
  app/                 # app entry, providers, navigation setup
  features/
    expenses/
      screens/
      components/
      api/
      hooks/
      types.ts
    profile/
      screens/
      components/
      api/
  shared/
    components/        # reusable UI used across features
    hooks/
    utils/
  services/            # cross-feature integrations, if needed
```

This is one possible organization. Avoid making a `shared` folder the home for everything that does not fit elsewhere. If code belongs to one feature, keep it near that feature until a second feature genuinely needs it.

## 3. Separate responsibilities

A screen should connect UI to feature actions. It should not need to contain every network request, validation rule, and data transformation.

A lightweight boundary might look like this:

```text
Screen (renders UI and handles user actions)
       ↓
Feature hook or use case (coordinates the task)
       ↓
Repository/API function (loads and saves data)
       ↓
Server or local storage
```

For a small app, these may be a few functions in one feature folder. You do not need a large “clean architecture” framework to use clear responsibilities.

## 4. Example: expense feature boundaries

Define the data shape and an API function separately from the screen:

```ts
// features/expenses/types.ts
export type Expense = {
  id: string;
  title: string;
  amountInCents: number;
};
```

```ts
// features/expenses/api/expenses.ts
import type { Expense } from '../types';

export async function fetchExpenses(): Promise<Expense[]> {
  const response = await fetch('https://example.com/api/expenses');
  if (!response.ok) throw new Error('Unable to load expenses');
  // A production app should validate untrusted server data at this boundary.
  return response.json() as Promise<Expense[]>;
}
```

Then a hook can coordinate loading and error state:

```tsx
// features/expenses/hooks/useExpenses.ts
import { useEffect, useState } from 'react';
import { fetchExpenses } from '../api/expenses';
import type { Expense } from '../types';

type State =
  | { status: 'loading' }
  | { status: 'success'; expenses: Expense[] }
  | { status: 'error'; message: string };

export function useExpenses(): State {
  const [state, setState] = useState<State>({ status: 'loading' });

  useEffect(() => {
    let active = true;
    fetchExpenses().then(
      expenses => { if (active) setState({ status: 'success', expenses }); },
      () => { if (active) setState({ status: 'error', message: 'Please retry.' }); },
    );
    return () => { active = false; };
  }, []);

  return state;
}
```

The screen can render based on state without knowing request details:

```tsx
function ExpensesScreen() {
  const state = useExpenses();
  if (state.status === 'loading') return <LoadingView />;
  if (state.status === 'error') return <ErrorView message={state.message} />;
  return <ExpenseList expenses={state.expenses} />;
}
```

This example intentionally keeps the layers small. A production app may use a query/cache library, cancellation support, runtime response validation, or a repository abstraction. Add those when the app needs them, not because a diagram demands them.

## 5. Put state where it belongs

Ask who needs a state value and how long it should live:

- **Local component state:** a menu open/closed state used by one component.
- **Feature state:** a form draft or feature data shared across several screens.
- **App-wide state:** session, theme, or a cross-feature preference.
- **Server state:** data owned by a backend, often better managed with a data-fetching/cache solution than copied into several unrelated contexts.
- **Persistent state:** information that must remain after app restart; choose storage based on sensitivity and structure.

Do not move every state value into a global store. Global state makes unrelated features depend on each other and can cause broad updates. Keep state near its consumers until there is a concrete sharing need.

## 6. Keep dependencies pointed inward

The screen can depend on a feature hook, and the feature hook can call a data function. The low-level API function should not import a screen component. This keeps data work reusable and makes tests easier.

Prefer passing a function or service into a feature when it improves testing or supports multiple data sources. Avoid an elaborate dependency injection container for a small app. A function parameter is often enough:

```ts
type SaveExpense = (title: string, amountInCents: number) => Promise<void>;

async function submitExpense(
  saveExpense: SaveExpense,
  title: string,
  amountInCents: number,
) {
  if (!title.trim()) throw new Error('Title is required');
  if (amountInCents <= 0) throw new Error('Amount must be positive');
  await saveExpense(title.trim(), amountInCents);
}
```

Tests can pass a fake `saveExpense` function without making a real network call.

## 7. Build reusable components around real repetition

If three screens need the same accessible button style, a shared `PrimaryButton` can reduce drift. If two components happen to contain a `View`, that is not enough reason to create a generic abstraction.

A useful shared component has a clear name, limited props, and stable behavior. Keep feature-specific pieces inside the feature; promote them to shared only when reuse is genuine and the API remains understandable.

## 8. Folder structure does not replace conventions

Agree on practical conventions for:

- File naming and imports.
- Component and hook responsibilities.
- Error and loading states.
- API validation and types.
- Tests and fixture data.
- Platform-specific files and native modules.
- Accessibility props and design tokens.

The best convention is one that the team follows consistently and can explain to a new contributor.

## 9. Avoid common architecture traps

- **One giant screen:** split logic and UI by purpose when it becomes hard to change.
- **Premature layers:** do not create interfaces and classes that only forward one call without adding useful separation.
- **Global state for everything:** local state is simpler when only one screen needs it.
- **Duplicate server caches:** multiple sources of truth become hard to synchronize.
- **Over-generic components:** many boolean props can make a component impossible to understand.
- **Untyped data boundaries:** a TypeScript type does not validate JSON received at runtime.

## Exercises

1. Where should a menu's open/closed state live if one component uses it?
2. Why should an API module avoid importing a screen component?
3. When should feature code move into a shared folder?
4. What is the difference between server state and local UI state?

### Exercise answers

1. In that component, because no other part of the app needs it.
2. It creates a dependency in the wrong direction and makes the data layer harder to reuse or test.
3. When multiple features genuinely need the same behavior and a clear shared API can be defined.
4. Server state is owned by a backend and must be fetched/synchronized; local UI state describes a temporary interface condition such as whether a menu is open.

## Challenge: organize a growing profile feature

Your profile screen loads user data, lets the user edit fields, uploads an avatar, and has started to accumulate a large component. Propose a folder structure and describe where each responsibility belongs.

### Challenge answer: suggested design

```text
features/profile/
  screens/ProfileScreen.tsx
  components/ProfileForm.tsx
  components/AvatarPicker.tsx
  hooks/useProfile.ts
  hooks/useSaveProfile.ts
  api/profileApi.ts
  types.ts
  validation.ts
```

1. Keep screen composition and navigation concerns in `ProfileScreen`.
2. Put editable inputs and validation feedback in `ProfileForm`.
3. Put photo selection and preview interaction in `AvatarPicker`; use the established image-picker package for platform access.
4. Keep API calls and response validation in `profileApi`.
5. Keep shared profile types and field validation near the feature.
6. Put truly generic buttons or form controls in the shared design-system folder.
7. Test validation as pure logic, the form as a component, and avatar upload through a controlled integration/E2E test.

## Key takeaways

- Organize around features and clear responsibilities, not folder fashion.
- Keep UI, coordination logic, and data access understandable and testable.
- Put state near the components that need it and separate server state from temporary UI state.
- Reuse components when there is meaningful repeated behavior.
- Add architectural layers only when they solve a real change or testing problem.
- Validate external data even when TypeScript types exist.

## References

- [React Native: Core Components and APIs](https://reactnative.dev/docs/components-and-apis)
- [React: Thinking in React](https://react.dev/learn/thinking-in-react)
- [React Native: Testing overview](https://reactnative.dev/docs/testing-overview)
- [TypeScript in React Native](https://reactnative.dev/docs/typescript)
