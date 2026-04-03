---
name: dev-flutter-patterns
description: "Build Flutter widgets, manage state with Riverpod providers, and handle localization in Dart apps. Use when creating or modifying Flutter/Dart code, working with Riverpod state management, or structuring provider architecture. Triggers: flutter, dart, widget, riverpod, provider, StatelessWidget, StatefulWidget, ConsumerWidget, state management, AsyncNotifier, l10n"
---

# Flutter + Riverpod Development Patterns

## Quick Reference

| Rule | Do | Don't |
|------|----|-------|
| Widget instances | `const Padding(...)` | Non-const when all args are const |
| List items | `key: ValueKey(item.id)` | Omit keys in dynamic lists |
| Provider naming | `$example`, `$loadExample` | `exampleProvider` without `$` prefix |
| UI strings | `ref.watch($l10n).label` | Hardcoded `"Hello"` in widgets |

## Use `const` widget instances whenever possible

```dart
return const Padding(
  padding: EdgeInsets.all(8.0),
  child: Icon(Icons.star),
);
```

## Provide unique keys to widget instances in lists

```dart
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    final item = items[index];
    return Tile(
      key: ValueKey(item.id),
      data: item,
    );
  },
);
```

## Always prefix provider declarations with `$`

```dart
final $example = Provider<Example>((ref) {
  return Example();
});
```

## For providers needing initialization, create `$load<Name>` and `$name` pair

The `$load` provider handles async initialization; the `$name` provider unwraps it synchronously for consumers.

```dart
final $loadExample = FutureProvider<Example>((ref) async {
  // Async initialization logic
});

final $example = Provider<Example>((ref) {
  final asyncValue = ref.watch($loadExample);
  return switch (asyncValue) {
    AsyncData(:final value) => value,
    _ => throw Exception('Example is not initialized'),
  };
});
```

## Use `AsyncValue` for asynchronous loading states

```dart
class ExampleNotifier extends AsyncNotifier<State> {
  @override
  Future<State> build() async {
    return fetchData();
  }

  Future<void> refresh() async {
    state = const AsyncValue.loading();
    try {
      state = AsyncValue.data(await fetchData());
    } catch (e, st) {
      state = AsyncValue.error(e, st);
    }
  }
}
```

## Never hardcode strings in UI — watch `$l10n` instead

Create a `ConsumerWidget` and access localized strings via the `$l10n` provider.

```dart
class Example extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final l10n = ref.watch($l10n);
    return Text(l10n.exampleHelloWorld);
  }
}
```
