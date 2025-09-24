# ❓ What's The Difference

## 1️⃣ Ephemeral State
```dart
class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;
}
```
The snippet above could have issues occuring for example:
- State (_counter) lives inside the widget (CounterWidget).
- Uses setState to rebuild only that widget.
- Other widgets in the app cannot access _counter unless you pass it down manually.

## 2️⃣ Scoped Model
```dart
class CounterModel extends Model {
  int _counter = 0;
}
```

The snippet above could also have issues occuring for example:
- State (_counter) lives inside a model class (CounterModel), not in the widget itself.
- State persists as long as the ScopedModel is in the widget tree (can be app-wide).
- Any widget wrapped in ScopedModelDescendant<CounterModel> can read and modify _counter.



## 3️⃣ Advantages of Using App State (Scoped Model)
1. Cleaner Code
2. Reactive Updates
3. Scales Better for Large Apps