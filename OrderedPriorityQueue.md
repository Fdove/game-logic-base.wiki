# Definition
Namespace: GLB.Collections.Generic
```csharp
public class OrderedPriorityQueue<TElement, TPriority>
```

# Constructors
```csharp
public OrderedPriorityQueue();
```
```csharp
public OrderedPriorityQueue(IComparer<TPriority>? comparer);
```

# Properties
```csharp
public IComparer<TPriority> Comparer;
```
```csharp
public int Count;
```
```csharp
public IReadOnlyList<(TElement element, TPriority priority)> OrderedItems;
```

# Methods