@startuml
class Car

Driver - Car : drives >
Car *- Wheel : have 4 >
Car -- Person : < owns

@enduml

```mermaid
classDiagram
	class WorkQueue {
		-_workQueue : priorityQueue#lt;WorkEntity, int#gt;
		+Do(goContext : GameObjectContext)
		+Enqueue(work : IWork, count : int, priority: int)
	}
	
	class WorkResult {
		<<enumeration>>
		CONTINUE
		END
		ERROR
	}
	WorkQueue --> WorkResult : nested
	
	class WorkEntity {
		+work : IWork
		+count : int
	}
	WorkQueue --> WorkEntity : nested
	
	class IWork {
		<<interface>>
		+Do(goContext : GameObjectContext) WorkQueue.WorkResult
	}
	WorkQueue --> IWork : nested
	IWork --> WorkResult
	WorkEntity o-- IWork
```

# Implementation Example
```csharp
public class WorkQueue {
	
	public static enum WorkResult {
		CONTINUE,
		END,
		ERROR
	}
	
	public interface IWork {
		WorkQueue.WorkResult Do(GameObjectContext goContext);
	}
	
	public class WorkEntity {
		public WorkEntity(IWork work, int count = 1) {
			_work = work;
			_count = count;
		}
		
		private IWork _work
		public work {
			get { return _work; }
			private set { _work = value; }
		}
		
		private int _count;
		public count {
			get { return _count; }
			set { _count = value; }
		}
	}
	
	private PriorityQueue<WorkEntity, int> _workQueue = new();
	private List<Tuple<WorkEntity, int>> _enqueueList = new();
	private readonly object _workEntityEnqueueListLock = new();
	
	public void Do(GameObjectContext goContext) {
		lock (_workEntityEnqueueListLock) {
			foreach (var workEntityTuple in _enqueueList) _workQueue.Enqueue(workEntityTuple.Item1, workEntityTyple.Item2);
		}
		
		if (_workQueue.Count == 0) return;
		
		WorkEntity workingEntity = _workQueue.Peek();
		WorkResult workResult = workingEntity.work.Do(goContext);
		if (workResult == WorkResult.ERROR) {
			// Exception Handling
		}
		else if (workResult == WorkResult.END) {
			workingEntity.count -= 1
			if (workingEntity.count <= 0) {
				_workQueue.Dequeue();
			}
		}
	}
	
	public void Enqueue(IWork work, int count, int priority) {
		lock (_workEntityEnqueueListLock) {
			_enqueueList.Add(new(new WorkEntity(work, count), priority));
		}
	}
	
}
```