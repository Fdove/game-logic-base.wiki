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
```csharp
public void Clear();
```
```csharp
public (TElement element, TPriority priority) Dequeue();
```
```csharp
public void Enqueue(TElement element, TPriority priority);
```
```csharp
public TElement Peek();
```
```csharp
public bool TryDequeue(
		[MaybeNullWhen(false)] out TElement element,
		[MaybeNullWhen(false)] out TPriority priority)
```
```csharp
public bool TryPeek(
            [MaybeNullWhen(false)] out TElement element,
            [MaybeNullWhen(false)] out TPriority priority)
```
