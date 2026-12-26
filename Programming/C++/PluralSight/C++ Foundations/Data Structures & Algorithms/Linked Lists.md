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

#### Doubly Linked List
Provides forward iteration from start to end of list, and reverse iteration from end to start
- if you can navigate to the previous node, then the list can be iterated forward and backward
```cpp
template <typename TNode>
class DoublyLinkedListNode
{
	public:
		DoublyLinkedListNode<TNode>* Previous;
		DoublyLinkedListNode<TNode>* Next;
		TNode Value;
	
	DoublyLinkedListNode(DoublyLinkedListNode<TNode>* prev = nullptr, 
	                     DoublyLinkedListNode<TNode>* next = nullptr,
	                     TNode value)
	: Previous(prev), Next(next), Value(value) {}
};
```
### Connecting Doubly Linked Nodes Into a List
```cpp
// 1. Allocate three separate nodes on the heap
//    [nullptr <- 1 -> nullptr]   [nullptr <- 2 -> nullptr]   [nullptr <- 3 -> nullptr]
Node* node1 = new Node(1);
Node* node2 = new Node(2);
Node* node3 = new Node(3);

// 2. Link forward (Next) and backward (Previous) pointers
//    nullptr <- [1] <-> [2] <-> [3] -> nullptr
node1->Next = node2;
node2->Previous = node1;

node2->Next = node3;
node3->Previous = node2;
```
#### Adding Values Using AddHead
A couple different ways to declare and add elements to our list
```cpp
// 1. Stack allocation
DoublyLinkedList<int> list1;          // default initialization
DoublyLinkedList<int> list2{};        // Brace / value initialization
for (int i = 1; i < 5; ++i)
{
	ints.AddHead(i);                  // Adding to our list, using dot (.) operator
}

// 2. Heap Allocation with Raw pointer (new/delete)
DoublyLinkedList<int>* list3 = new DoublyLinkedList<int>(); // Explicit type
auto* list4 = new DoublyLinkedList<int>(); // Type deduction (compiler deduces type)
list3->AddHead(10);                   // Use arrow (->) operator

delete list3;                         // Required to prevent memory leaks!!!
delete list4;

// 3. Non-Owning Pointer or Reference to an exisiting list
DoublyLinkedList<int> original;

DoublyLinkedList<int>& ref = original;   // Reference alias (use .)
DoublyLinkedList<int>* ptr = &original;  // Non-owning pointer (use ->, never delete!)
ref.AddHead(10);
ptr->AddHead(20);
```
An implementation for `AddHead()` might look like
```cpp
void AddHead(T value)
{
	// allocate new node
	DoublyLinkedListNode<T>* adding = new DoublyLinkedListNode(T value, Head, nullptr);
	
	if (Head != nullptr) 
	{
		Head->Prev = adding; // update previous pointer to new node	
	}
	
	Head = adding; // set head pointer to new node
	
	if (Tail == nullptr) // if list was empty (tail is null)
	{
		Tail = Head;     // Then Head and Tail are the same
	}
	Count++;
}
```

### Removing a Node
- Find Node to delete
- Remove the found node
We care about three cases:
1. Our list is empty
2. Single Node
3. Multiple Nodes (if first, remove head; if last, remove tail; nodes between requires connecting two nodes together)