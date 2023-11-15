# Queue

```
class Stack {
  constructor() {
    this.items = [];
  }

  // Create (Push) operation
  push(element) {
    this.items.push(element);
  }

  // Read (Peek) operation
  peek() {
    return this.items[this.items.length - 1];
  }

  // Update operation (not standard)
  update(oldElement, newElement) {
    const index = this.items.lastIndexOf(oldElement);
    if (index !== -1) {
      this.items.splice(index, 1, newElement);
    }
  }

  // Delete (Pop) operation
  pop() {
    return this.items.pop();
  }
}

// Example usage:
const myStack = new Stack();

// Create
myStack.push(10);
myStack.push(20);
myStack.push(30);

// Read
console.log("Top element:", myStack.peek());

// Update (not standard)
myStack.update(20, 25);

// Delete
const poppedElement = myStack.pop();

console.log("Popped element:", poppedElement);
console.log("Stack after operations:", myStack.items);
```