# Chapter 015: ScrollView, FlatList, and SectionList

## Goals

Choose a suitable scrolling component, render collections with stable keys, show empty/loading states, and use sections when rows belong under headings.

## 1. Pick a component based on the content

- **`ScrollView`:** A short screen with a small, known amount of content. It renders all children at once.
- **`FlatList`:** A long or changing collection of similar rows. It virtualizes content so it can render items as needed.
- **`SectionList`:** A collection grouped into named sections, such as contacts grouped by first letter.

For 5 static settings, a `ScrollView` may be simplest. For hundreds of search results, a `FlatList` is usually a better starting point. Do not put an unbounded list inside a `ScrollView` just to make it scroll; that can defeat virtualization and create nested-scroll problems.

## 2. Render a `FlatList`

`FlatList` receives data and a `renderItem` function. Give each item a stable key that identifies the same record after sorting or insertion.

```tsx
type Note = { id: string; title: string; preview: string };

function NoteList({ notes }: { notes: Note[] }) {
  return (
    <FlatList
      data={notes}
      keyExtractor={note => note.id}
      renderItem={({ item }) => (
        <Pressable onPress={() => openNote(item.id)}>
          <Text style={{ fontWeight: '700' }}>{item.title}</Text>
          <Text>{item.preview}</Text>
        </Pressable>
      )}
    />
  );
}
```

Do not use the array index as a key if items can move or be deleted. Stable keys help React preserve the correct row state.

## 3. Empty, loading, and error states

A list screen needs more than rows. It should show what is happening when there is no data, data is loading, or a request fails.

```tsx
function Results({ items, loading, error, reload }) {
  if (loading) return <ActivityIndicator accessibilityLabel="Loading results" />;
  if (error) {
    return (
      <View>
        <Text>Could not load results.</Text>
        <Pressable onPress={reload}><Text>Try again</Text></Pressable>
      </View>
    );
  }

  return (
    <FlatList
      data={items}
      keyExtractor={item => item.id}
      renderItem={({ item }) => <ResultRow item={item} />}
      ListEmptyComponent={<Text>No results yet.</Text>}
      contentContainerStyle={items.length === 0 ? { flexGrow: 1, justifyContent: 'center' } : undefined}
    />
  );
}
```

The exact state model depends on the app. Keep an empty result distinct from a network failure so the user knows whether there is simply no content or the app could not retrieve it.

## 4. Pull to refresh

`FlatList` supports pull-to-refresh through `refreshing` and `onRefresh`. The boolean should remain true while the refresh operation is in progress.

```tsx
<FlatList
  data={items}
  keyExtractor={item => item.id}
  renderItem={({ item }) => <ResultRow item={item} />}
  refreshing={refreshing}
  onRefresh={refreshItems}
/>
```

In `refreshItems`, set refreshing to true, load fresh data, handle errors, and set it back to false in a `finally` block. Do not leave the indicator running after a failure.

## 5. Add headers, footers, and separators

`ListHeaderComponent`, `ListFooterComponent`, and `ItemSeparatorComponent` let a list show supporting UI without placing the entire list inside another scroll container.

```tsx
<FlatList
  data={notes}
  keyExtractor={note => note.id}
  renderItem={({ item }) => <NoteRow note={item} />}
  ListHeaderComponent={<Text>Recent notes</Text>}
  ItemSeparatorComponent={() => <View style={{ height: 1, backgroundColor: '#ddd' }} />}
  ListFooterComponent={<Text>End of notes</Text>}
/>
```

## 6. Group data with `SectionList`

Use `SectionList` when items have meaningful headings. Each section contains a `title` and a `data` array.

```tsx
const sections = [
  { title: 'Today', data: [{ id: 'a', title: 'Buy milk' }] },
  { title: 'Tomorrow', data: [{ id: 'b', title: 'Call Sam' }] },
];

<SectionList
  sections={sections}
  keyExtractor={item => item.id}
  renderSectionHeader={({ section }) => <Text>{section.title}</Text>}
  renderItem={({ item }) => <Text>{item.title}</Text>}
/>
```

If an item ID can repeat in different sections, include the section identity in the key so the final key is unique.

## 7. Data changes and rendering

`FlatList` is a `PureComponent` and uses shallow comparisons. Provide new arrays and objects when list data changes; do not mutate the existing array. If `renderItem` depends on values outside `data`, pass a changing `extraData` value when necessary so the list knows to update.

```tsx
<FlatList
  data={tasks}
  extraData={selectedTaskId}
  keyExtractor={task => task.id}
  renderItem={({ item }) => (
    <TaskRow task={item} selected={item.id === selectedTaskId} />
  )}
/>
```

Before adding memoization or complicated tuning, measure performance and make sure row components are not doing expensive work unnecessarily.

## 8. `ScrollView` for short content

Use `ScrollView` for a profile, help page, or short form whose contents are all needed at once. If the screen can grow long, move repeated content into a virtualized list.

```tsx
<ScrollView contentContainerStyle={{ padding: 20 }}>
  <ProfileHeader />
  <Text>Short biography goes here.</Text>
  <Preferences />
</ScrollView>
```

## 9. Large-list tips

- Use stable IDs for keys.
- Keep each row focused and reasonably lightweight.
- Avoid putting a `FlatList` inside a same-direction `ScrollView` without a specific reason.
- Use `getItemLayout` only when row dimensions are truly fixed and you can calculate offsets correctly.
- Add pagination only when needed and guard against duplicate page requests.
- Check the current FlatList documentation for virtualization settings before tuning them.

## Exercises

1. Which component suits a short profile screen: `ScrollView` or `FlatList`?
2. Which component suits a searchable catalog with hundreds of products?
3. Why is `key={index}` risky when users can delete rows?
4. What two props enable pull-to-refresh on `FlatList`?
5. What can happen if a FlatList's `data` array is mutated in place?

### Exercise answers

1. `ScrollView` is reasonable for a short profile screen with a small, known amount of content.
2. `FlatList` is a good starting choice because it virtualizes the rows.
3. After deletion, indexes shift and React can associate a row's old state with a different item.
4. `refreshing` and `onRefresh`.
5. Shallow comparisons may not detect the change, leaving the list stale or rendering incorrectly. Create a new array instead.

## Challenge: searchable task list

Given a `tasks` array and `query` string, derive a filtered array by matching task titles case-insensitively. Render it in a `FlatList` with stable keys, a row press handler, and a helpful empty state.

### Challenge answer

```tsx
const visibleTasks = tasks.filter(task =>
  task.title.toLowerCase().includes(query.trim().toLowerCase())
);

<FlatList
  data={visibleTasks}
  keyExtractor={task => task.id}
  renderItem={({ item }) => (
    <Pressable onPress={() => openTask(item.id)}>
      <Text>{item.title}</Text>
    </Pressable>
  )}
  ListEmptyComponent={<Text>No tasks match your search.</Text>}
/>
```

If `query` is empty, every task matches. In a real screen, distinguish “no tasks exist” from “no tasks match” when that difference helps the user.

## Key takeaway

Choose scrolling based on the size and structure of your content: `ScrollView` for short pages, `FlatList` for long collections, and `SectionList` for grouped rows. Stable keys, immutable data updates, and clear empty/error states make lists reliable.

## References

- [React Native: ScrollView](https://reactnative.dev/docs/scrollview)
- [React Native: FlatList](https://reactnative.dev/docs/flatlist)
- [React Native: SectionList](https://reactnative.dev/docs/sectionlist)
