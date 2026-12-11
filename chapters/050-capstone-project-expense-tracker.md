# Chapter 050: Capstone Project — Expense Tracker

## Project brief

Build a small mobile app that lets a person record everyday expenses, browse them, filter by category, and see a total. The goal is to combine the core skills from this course: TypeScript, components, forms, navigation, persistence, accessibility, testing, release preparation, and monitoring.

This chapter is a guided blueprint with representative code. It is not a copy-and-paste complete app: adapt route names, styling, and library APIs to the Expo SDK installed in your project.

## Requirements

The first version should let a user:

- Add an expense with a title, amount, category, and date.
- See saved expenses after closing and reopening the app.
- Filter expenses by category and see the visible total.
- Delete an expense after confirming the action.
- Understand loading, empty, validation, and error states.
- Use the main controls with a screen reader and keyboard.

Keep the first version offline and local. Do not collect bank credentials, card numbers, or unnecessary personal data. A later cloud-sync feature would need authentication, server-side access control, conflict handling, and a privacy review.

## 1. Create a small project structure

For an Expo Router project, one possible structure is:

```text
app/
  _layout.tsx
  index.tsx                 # expense list
  add-expense.tsx            # create form
src/
  db/
    database.ts
  features/expenses/
    expenseTypes.ts
    expenseRepository.ts
    expenseValidation.ts
    ExpenseForm.tsx
    ExpenseRow.tsx
  utils/
    money.ts
```

Keep database queries and validation out of large screen components. This makes the code easier to understand and test.

## 2. Define the data model

Store money as an integer number of minor units (for example, cents) rather than a floating-point decimal. This avoids common decimal rounding problems.

```ts
export const CATEGORIES = ['Food', 'Transport', 'Home', 'Health', 'Other'] as const;
export type ExpenseCategory = (typeof CATEGORIES)[number];

export type Expense = {
  id: number;
  title: string;
  amountMinor: number;
  currency: string;
  category: ExpenseCategory;
  spentAt: string; // ISO date string, such as 2026-12-12
  createdAt: string;
};

export type NewExpense = Omit<Expense, 'id' | 'createdAt'>;
```

The app must be clear about the currency. This simple project uses one selected currency for all entries. A multi-currency app must not add different currencies together without conversion.

## 3. Create and migrate the local database

Install SQLite for the Expo SDK used by your project:

```bash
npx expo install expo-sqlite
```

Create a table when the database opens. SQLite parameters protect values from being interpreted as SQL:

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';
import { SQLiteProvider } from 'expo-sqlite';

async function initializeDatabase(db: import('expo-sqlite').SQLiteDatabase) {
  await db.execAsync(`
    PRAGMA journal_mode = WAL;
    CREATE TABLE IF NOT EXISTS expenses (
      id INTEGER PRIMARY KEY NOT NULL,
      title TEXT NOT NULL,
      amount_minor INTEGER NOT NULL CHECK (amount_minor > 0),
      currency TEXT NOT NULL,
      category TEXT NOT NULL,
      spent_at TEXT NOT NULL,
      created_at TEXT NOT NULL
    );
  `);
}

export default function RootLayout() {
  return (
    <SQLiteProvider databaseName="expenses.db" onInit={initializeDatabase}>
      <Stack />
    </SQLiteProvider>
  );
}
```

For a real app, version the schema and apply migrations when it changes. `CREATE TABLE IF NOT EXISTS` creates the initial table but does not migrate an older schema.

## 4. Validate form input

Text input arrives as a string. Parse it carefully and report friendly errors before writing to the database:

```ts
export type ExpenseDraft = {
  title: string;
  amount: string;
  category: ExpenseCategory;
  spentAt: string;
};

export function validateExpense(draft: ExpenseDraft) {
  const title = draft.title.trim();
  const amountNumber = Number(draft.amount);
  const amountMinor = Math.round(amountNumber * 100);

  if (title.length === 0) return { ok: false as const, message: 'Enter a title.' };
  if (title.length > 80) return { ok: false as const, message: 'Keep the title under 80 characters.' };
  if (!Number.isFinite(amountNumber) || amountNumber <= 0 || amountMinor <= 0) {
    return { ok: false as const, message: 'Enter an amount greater than zero.' };
  }
  if (!/^\d{4}-\d{2}-\d{2}$/.test(draft.spentAt)) {
    return { ok: false as const, message: 'Choose a valid date.' };
  }

  return {
    ok: true as const,
    value: { title, amountMinor, category: draft.category, spentAt: draft.spentAt },
  };
}
```

This simple date check checks the shape, not whether every calendar date is valid. In a production app, use a well-maintained date picker/parser and test leap days and invalid dates. Also decide how to handle rounding for the chosen currency; not all currencies use two decimal places.

## 5. Build a repository for database operations

Parameterize every user-provided value. Never concatenate a title or category into SQL text.

```ts
import type { SQLiteDatabase } from 'expo-sqlite';
import type { Expense, NewExpense } from './expenseTypes';

export async function addExpense(db: SQLiteDatabase, item: NewExpense) {
  const result = await db.runAsync(
    `INSERT INTO expenses (title, amount_minor, currency, category, spent_at, created_at)
     VALUES (?, ?, ?, ?, ?, ?)`,
    item.title,
    item.amountMinor,
    item.currency,
    item.category,
    item.spentAt,
    new Date().toISOString(),
  );
  return result.lastInsertRowId;
}

export async function listExpenses(db: SQLiteDatabase): Promise<Expense[]> {
  return db.getAllAsync<Expense>(
    `SELECT id, title, amount_minor AS amountMinor, currency, category,
            spent_at AS spentAt, created_at AS createdAt
     FROM expenses ORDER BY spent_at DESC, id DESC`,
  );
}

export async function removeExpense(db: SQLiteDatabase, id: number) {
  await db.runAsync('DELETE FROM expenses WHERE id = ?', id);
}
```

Check the `expo-sqlite` API types in your installed version; query methods and parameter overloads are documented by Expo. Keep queries parameterized even when the value seems harmless.

## 6. Format money in one place

```ts
export function formatMoney(amountMinor: number, currency: string, locale = 'en-US') {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
  }).format(amountMinor / 100);
}

formatMoney(1299, 'USD'); // $12.99 in en-US
```

Avoid formatting money with manual string concatenation such as `'$' + amount`. Locale-aware formatting handles separators and currency placement. Keep amount arithmetic in integer minor units, then convert only for display.

## 7. Build the add-expense screen

The screen needs controlled inputs, a category selector, a date picker, and a visible save state. The key flow is:

```tsx
async function onSave() {
  const result = validateExpense(draft);
  if (!result.ok) {
    setError(result.message);
    return;
  }

  setSaving(true);
  setError(null);
  try {
    await addExpense(db, {
      ...result.value,
      currency: selectedCurrency,
    });
    router.back();
  } catch {
    setError('The expense could not be saved. Please try again.');
  } finally {
    setSaving(false);
  }
}
```

Make each `TextInput` have a clear label, placeholder, and accessibility hint where useful. Disable the Save button while saving to prevent accidental duplicate taps. Keep the entered draft if saving fails.

## 8. Display, filter, and total expenses

The list screen can load rows using `useSQLiteContext`, keep a selected category filter, and render `FlatList`:

```tsx
const visibleExpenses = selectedCategory === 'All'
  ? expenses
  : expenses.filter((item) => item.category === selectedCategory);

const visibleTotalMinor = visibleExpenses.reduce(
  (sum, item) => sum + item.amountMinor,
  0,
);
```

Show an empty state such as “No expenses yet” with a clear Add button. After adding or deleting an entry, reload or update the list so the screen cannot display stale data. For a small capstone, refreshing when the route becomes active is acceptable; for a larger app, use a deliberate data cache or state strategy.

## 9. Confirm deletion and protect user expectations

Deleting is destructive. Ask for confirmation and offer Cancel as the safe default:

```tsx
Alert.alert('Delete expense?', 'This expense will be removed from this device.', [
  { text: 'Cancel', style: 'cancel' },
  {
    text: 'Delete',
    style: 'destructive',
    onPress: async () => {
      await removeExpense(db, expense.id);
      await reloadExpenses();
    },
  },
]);
```

Catch database errors and show a useful message. If the operation fails, do not remove the row from the visible list as though it succeeded.

## 10. Accessibility and UI states

For each screen, check:

- Every input has a persistent label; placeholder text alone is not a label.
- Buttons describe the action, such as “Save expense” or “Delete Lunch.”
- Category chips expose their selected state to assistive technology.
- Text has adequate contrast and can grow with system font settings.
- Errors are announced and visually associated with the relevant field.
- Loading, empty, success, and failure states are understandable.
- Controls are large enough and usable without color as the only signal.

Test with VoiceOver or TalkBack. Also try long titles, a very large amount, no expenses, slow storage, and a save failure.

## 11. Test the important rules

Start with pure functions because they are quick to test:

```ts
describe('validateExpense', () => {
  it('rejects a zero amount', () => {
    const result = validateExpense({
      title: 'Bus', amount: '0', category: 'Transport', spentAt: '2026-12-12',
    });
    expect(result.ok).toBe(false);
  });

  it('converts a valid decimal amount to minor units', () => {
    const result = validateExpense({
      title: 'Bus', amount: '2.75', category: 'Transport', spentAt: '2026-12-12',
    });
    expect(result).toMatchObject({ ok: true, value: { amountMinor: 275 } });
  });
});
```

Then test the user flow: enter a title and amount, choose a category, save, return to the list, verify the expense and total, close and reopen the app, and verify persistence. React Native's testing guidance recommends testing user-visible behavior and combining unit, integration, and device-level tests where appropriate.

## 12. Suggested build sequence

Complete the project in small stages:

1. Define the fields, categories, currency rule, and data model.
2. Build the list screen with a hard-coded sample array.
3. Add the form and validation.
4. Add SQLite persistence and migrations.
5. Add filtering, totals, deletion, and empty states.
6. Add accessibility checks and tests.
7. Build on Android and iOS, then test upgrade/install and offline behavior.
8. Prepare privacy disclosures and a release checklist.

This order keeps the UI moving while each stage adds one kind of complexity.

## 13. Exercises with answers

### Exercise 1: Choose a storage type

Should `amount` be stored as the text `"12.99"`, a floating-point number, or integer minor units?

**Answer:** Integer minor units are a simple reliable choice for currencies with two decimal places: `$12.99` becomes `1299` cents. For currencies with a different number of minor-unit digits, use currency-aware rules rather than assuming two.

### Exercise 2: Prevent SQL injection

Why is `INSERT ... VALUES (?, ?)` safer than building SQL with string interpolation?

**Answer:** Bound parameters keep the user value as data rather than executable SQL. A title containing quote characters cannot change the structure of the query.

### Exercise 3: Calculate the filtered total

The visible list contains 1299 cents and 500 cents. What is the total in stored units, and how should it be displayed in USD?

**Answer:** Store/sum `1799` cents and format it as `$17.99` using locale-aware currency formatting.

## 14. Challenges with answers

### Challenge A: Add a category filter

Implement an “All” filter and one category filter, then calculate the total for only the visible entries.

**One possible answer:**

```ts
const filtered = selected === 'All'
  ? expenses
  : expenses.filter((expense) => expense.category === selected);

const totalMinor = filtered.reduce((total, expense) => total + expense.amountMinor, 0);
```

Keep the total's currency consistent. Do not combine USD and EUR as if they were the same unit.

### Challenge B: Handle invalid input

List at least four values the form should reject or normalize.

**Answer:** Reject an empty title, a title beyond the documented length, zero or negative amount, non-numeric amount, invalid category, and invalid date. Trim leading/trailing title spaces. Provide a clear field-level error and keep the draft available for correction.

### Challenge C: Plan a release test

Write a short manual test plan for the first production build.

**Answer checklist:**

- Fresh install opens and the database initializes.
- Add, list, filter, total, delete, and relaunch persistence all work.
- Invalid input and database failure show useful messages.
- Screen reader labels and large text remain usable.
- Offline use works because version one is local.
- Android and iOS release builds use the expected identifiers and version.
- Privacy declarations accurately describe any analytics or diagnostics added.

## Key takeaways

- A capstone becomes manageable when you split data, validation, storage, UI, and tests into clear parts.
- Use integer minor units for simple money arithmetic and parameterized queries for database writes.
- Empty, loading, error, and confirmation states are part of the feature, not afterthoughts.
- Test core user journeys on real platform builds as well as with fast unit tests.
- Keep the initial product scope small; treat cloud sync, accounts, and receipts as separate projects with their own security and privacy work.

## Further reading

- [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
- [Expo Router core concepts](https://docs.expo.dev/router/basics/core-concepts/)
- [Expo: Using libraries](https://docs.expo.dev/workflow/using-libraries/)
- [React Native: Testing](https://reactnative.dev/docs/testing-overview)
- [React Native: Accessibility](https://reactnative.dev/docs/accessibility)
