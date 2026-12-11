# Chapter 024: State Management — Context, Reducers, and Libraries

## Goals

Choose where state belongs, share data between screens when needed, model multi-step updates with a reducer, and evaluate whether an external state library is justified.

## 1. Start with the smallest owner

Not all state is global. A text field's draft can stay in its form component. A selected tab may belong to navigation. A shopping cart shared across screens may need a higher-level owner.

Use this progression:

1. Keep state local to the component that uses it.
2. If siblings need the same state, move it to their nearest common parent.
3. If many distant components need the same value, consider Context or a store.
4. Persist data separately when it must survive app restarts; a state library alone does not provide persistence.

## 2. Lift state to a common parent

When two sibling components need the same value, let their parent own it and pass data and callbacks down.

```tsx
function SearchScreen() {
  const [query, setQuery] = useState('');

  return (
    <View>
      <SearchField value={query} onChangeText={setQuery} />
      <SearchSummary query={query} />
    </View>
  );
}
```

Both children stay in sync because they read the same parent state.

## 3. Share cross-cutting values with Context

Context makes a value available to a subtree without passing it through every intermediate component. It is useful for values such as a theme, current locale, or authenticated user summary.

```tsx
type ThemeMode = 'light' | 'dark';
const ThemeContext = createContext<ThemeMode | undefined>(undefined);

function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [mode, setMode] = useState<ThemeMode>('light');
  return (
    <ThemeContext.Provider value={mode}>
      {children}
    </ThemeContext.Provider>
  );
}

function useThemeMode() {
  const value = useContext(ThemeContext);
  if (value === undefined) throw new Error('useThemeMode needs ThemeProvider');
  return value;
}
```

Place the provider around only the part of the tree that needs the value. Context is not automatically a database, router, or persistence layer.

## 4. Use a reducer for related transitions

`useReducer` groups state transitions into named actions. It is helpful when several related values change together or when updates have clear rules.

```tsx
type CartItem = { id: string; name: string; quantity: number };
type CartAction =
  | { type: 'add'; item: Omit<CartItem, 'quantity'> }
  | { type: 'remove'; id: string }
  | { type: 'clear' };

function cartReducer(state: CartItem[], action: CartAction): CartItem[] {
  switch (action.type) {
    case 'add': {
      const existing = state.find(item => item.id === action.item.id);
      if (existing) {
        return state.map(item =>
          item.id === action.item.id ? { ...item, quantity: item.quantity + 1 } : item
        );
      }
      return [...state, { ...action.item, quantity: 1 }];
    }
    case 'remove':
      return state.filter(item => item.id !== action.id);
    case 'clear':
      return [];
    default: {
      const exhaustive: never = action;
      return exhaustive;
    }
  }
}

const [cart, dispatch] = useReducer(cartReducer, []);
dispatch({ type: 'add', item: { id: 'p1', name: 'Notebook' } });
```

Reducers should be pure: for the same state and action, return the same next state without making network calls or mutating the old state. Perform side effects outside the reducer.

## 5. Combine Context and a reducer

For a small shared domain such as a cart, Context can expose reducer state and dispatch to several screens. Keep the provider focused so unrelated changes do not force a large part of the app to render unnecessarily.

```tsx
type CartContextValue = { items: CartItem[]; dispatch: React.Dispatch<CartAction> };
const CartContext = createContext<CartContextValue | undefined>(undefined);

function CartProvider({ children }: { children: React.ReactNode }) {
  const [items, dispatch] = useReducer(cartReducer, []);
  const value = useMemo(() => ({ items, dispatch }), [items]);

  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
}
```

This example omits persistence and performance tuning. `useMemo` may avoid recreating the provider value when `items` has not changed; measure before adding memoization everywhere.

## 6. When to add a state library

Consider an external state library when the app has real needs such as complex shared workflows, selective subscriptions, debugging tools, or a team convention. Compare current maintenance, React Native support, TypeScript support, persistence integrations, and how the library handles async data.

Different kinds of data may need different tools:

- **Local UI state:** `useState` or `useReducer`.
- **Shared client state:** Context or a state library.
- **Server state:** A data-fetching/cache library or a carefully designed service layer.
- **Persistent data:** Storage or a database, with migration and security choices.

Do not install a global store to hold one screen's open/closed flag. Avoid making two sources of truth for the same data.

## 7. Keep reducers testable

A reducer is a plain function and can be tested without rendering a mobile screen.

```ts
const afterAdd = cartReducer([], {
  type: 'add', item: { id: 'p1', name: 'Notebook' },
});

// afterAdd[0] should have quantity 1.
```

Test each action and verify the previous state was not mutated.

## Exercises

1. Where should a single screen's search input state live?
2. What is Context useful for?
3. Should a reducer perform a network request?
4. Is a state library the same thing as persistent storage?
5. What can happen when two unrelated screens keep separate copies of the same cart data?

### Exercise answers

1. In the search screen or the smallest owner that needs it.
2. Sharing a value with a subtree without passing it through every intermediate component.
3. No. Reducers should be pure; perform side effects in event handlers, effects, or a data layer.
4. No. A state library manages in-memory state; persistence requires a storage or database mechanism.
5. The copies can diverge, so one screen shows stale totals or items that another screen removed.

## Challenge: cart reducer

Add a `setQuantity` action to `cartReducer`. It should update one matching item immutably, remove the item if the quantity is zero or lower, and leave all other items unchanged.

### Challenge answer

```tsx
type CartAction =
  | { type: 'add'; item: Omit<CartItem, 'quantity'> }
  | { type: 'remove'; id: string }
  | { type: 'setQuantity'; id: string; quantity: number }
  | { type: 'clear' };

function cartReducer(state: CartItem[], action: CartAction): CartItem[] {
  switch (action.type) {
    case 'add': {
      const existing = state.find(item => item.id === action.item.id);
      return existing
        ? state.map(item => item.id === action.item.id
          ? { ...item, quantity: item.quantity + 1 }
          : item)
        : [...state, { ...action.item, quantity: 1 }];
    }
    case 'remove':
      return state.filter(item => item.id !== action.id);
    case 'setQuantity':
      if (action.quantity <= 0) {
        return state.filter(item => item.id !== action.id);
      }
      return state.map(item =>
        item.id === action.id ? { ...item, quantity: action.quantity } : item
      );
    case 'clear':
      return [];
    default: {
      const exhaustive: never = action;
      return exhaustive;
    }
  }
}
```

The reducer returns a new array and a new object for the changed item. The `never` check makes TypeScript report an error if a future action is added without a reducer case.

## Key takeaway

Place state at the smallest level that needs it. Lift shared state, use Context for subtree-wide values, and use reducers for explicit related transitions. Choose extra libraries only when they solve a real problem, and treat server state and persistence as separate concerns.

## References

- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [React: useContext](https://react.dev/reference/react/useContext)
- [React: useReducer](https://react.dev/reference/react/useReducer)
- [React Native: State Management](https://reactnative.dev/docs/state-management)
