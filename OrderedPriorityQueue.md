# OrderedPriorityQueue
```mermaid
classDiagram
	class OPQ["OrderedPriorityQueue#lt;TElement,TPriority#gt;"] {
		+Comparer : System.Collections.Generic.IComparer<TPriority>
		+Count : int
		+OrderedItems : List<#40;TElement,TPriority#41;>
		+OrderedPriorityQueue#lt;TElement,TPriority#gt;()
		+OrderedPriorityQueue#lt;TElement,TPriority#gt;(System.Collections.Generic.IComparer<TPriority>? comparer)
		+Clear()
		+Dequeue()
		+Enqueue(element : TElement, priority : TPriority)
		+Peek()
		+TryDequeue(element : TElement, priority : TPriority)
		+TryPeek(element : TElement, priority : TPriority)
		+GetEnumerator() : IEnumerator<#40;TElement,TPriority#41;>
	}
```
