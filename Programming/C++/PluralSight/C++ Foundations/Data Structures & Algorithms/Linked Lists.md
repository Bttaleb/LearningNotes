A container where data is stored in nodes consisting of a single data item and a reference to the next node
Similar to a chain: each link contains a single piece of data, connected to the links immediately adjacent to it (follow chain to the last link, no jumping)
#### The Node
Each link in the chain is called a **node** and contains two things:
1. `value` -> whats being stored in our container
2. `next` -> a reference that refers to the next item in the list
```cpp
// Creating a Node
class Node
{
	public:
	int Value;
	Node* next;
	
	Node(int value) {
		this->Value = value
		this->Next = nullptr;
	}
}
// Connecting a Node to a list
Node head = new Node(1); // allocate a single Node with Value = 1 || Next = nullptr
head.Next = new Node(2); // new node Value = 2, updated first node's (head) next member
head.Next.Next = new Node(3);
```

#### Singly Linked List Node
```cpp
template <typename TNode>
class LinkedListNode
{
	public:
		TNode Value;
		Node* Next;
	
	LinkedListNode(TNode value, LinkedList<TNode> next = nullptr) :
		Value(value), Next(next) {}
}
```