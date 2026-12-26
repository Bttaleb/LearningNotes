A container where data is stored in nodes consisting of a single data item and a reference to the next node
Similar to a chain: each link contains a single piece of data, connected to the links immediately adjacent to it (follow chain to the last link, no jumping)
#### The Node
Each link in the chain is called a **node** and contains two things:
1. `value` -> whats being stored in our container
2. `next` -> a reference that refers to the next item in the list
```cpp
class Node {
	public Node(int value) {
		this.Value = value;
		this.Next = null;
	}
	public Node Next;
	public int Value;
}
```
Node Chains: Singly, Doubly, Sorted