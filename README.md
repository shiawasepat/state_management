# ❓ What's the Difference

Looking at both programs/projects, there's not really anything different (apart from the 'Decrement' button inside **app_state_codelab**) 

Below are other differences other than their looks based on UI.

# 🔍 State Management Approach

| App State Management | Ephemeral State Management |
| --- | --- |
| Uses the scoped_model package (scoped_model: ^2.0.0) |  Uses built-in Flutter state management (StatefulWidget + setState) | 
Implements a separate CounterModel class that extends Model | No external dependencies for state management |
| State is managed globally and can be shared across multiple widgets | State is local to the widget and managed with _counter variable | 
| Uses ScopedModel and ScopedModelDescendant for state management | Uses setState() to trigger UI updates |



# 🎛️ UI Functionality
```app_state_codelab``` has both **Increment** and **Decrement** buttons with a Counter that can go both up and down

```ephemeral_state_codelab``` Only has an **Increment** buttonand a counter that can only go up

# 📦 Dependencies
app_state_codelab has:
 
```yaml 
scoped_model: ^2.0.0 dependency
```

ephemeral_state_codelab:
```txt
**No external state management dependencies**
```

# 🏗️ Architecture Differences
```app_state_codelab:```
* Separates business logic (CounterModel) from UI
* Better for sharing state across multiple screens/widgets
* More complex but scalable approach

```ephemeral_state_codelab:```

* Simple, widget-local state management
* Perfect for temporary UI state that doesn't need to be shared
* Simpler but less scalable for complex apps