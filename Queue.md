# Queue

```
class Queue {
  constructor() {
    this.items = [];
  }

  // Create (Enqueue) operation
  enqueue(element) {
    this.items.push(element);
  }

  // Read (Peek) operation
  peek() {
    return this.items[0];
  }

  // Update operation (not standard for queues)
  update(oldElement, newElement) {
    const index = this.items.indexOf(oldElement);
    if (index !== -1) {
      this.items.splice(index, 1, newElement);
    }
  }

  // Delete (Dequeue) operation
  dequeue() {
    return this.items.shift();
  }
}

// Example usage:
const myQueue = new Queue();

// Create
myQueue.enqueue(10);
myQueue.enqueue(20);
myQueue.enqueue(30);

// Read
console.log("Front element:", myQueue.peek());

// Update (not standard)
myQueue.update(20, 25);

// Delete
const dequeuedElement = myQueue.dequeue();

console.log("Dequeued element:", dequeuedElement);
console.log("Queue after operations:", myQueue.items);

```