# Definition
Namespace: GLB.Collections.Generic
```csharp
public class OpenPriorityQueue<TElement, TPriority>
```

# Constructors
```csharp
public OpenPriorityQueue();
```
```csharp
public OpenPriorityQueue(IComparer<TPriority>? comparer);
```

# Properties
```csharp
public IComparer<TPriority> Comparer;
```
```csharp
public int Count;
```
```csharp
public IReadOnlyList<(TElement element, TPriority priority)> OrderedElements;
```
```csharp
public TElement this[int index];
```

# Methods
```csharp
public void Clear();
```
```csharp
public TElement Dequeue();
```
```csharp
public void RemoveAt(int index)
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
		[MaybeNullWhen(false)] out TPriority priority);
```
```csharp
public bool TryPeek(
		[MaybeNullWhen(false)] out TElement element,
		[MaybeNullWhen(false)] out TPriority priority);
```
