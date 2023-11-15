# MaxHeap
```
class MaxHeap {
  constructor() {
    this.heap = [];
  }

  // Add a new element to the heap
  insert(value) {
    this.heap.push(value);
    this.bubbleUp();
  }

  // Remove and return the maximum element from the heap
  extractMax() {
    if (this.heap.length === 0) {
      return null;
    }

    const max = this.heap[0];
    const lastElement = this.heap.pop();

    if (this.heap.length > 0) {
      this.heap[0] = lastElement;
      this.heapify();
    }

    return max;
  }

  // Move a newly added element to its correct position in the heap
  bubbleUp() {
    let index = this.heap.length - 1;

    while (index > 0) {
      const parentIndex = Math.floor((index - 1) / 2);

      if (this.heap[index] <= this.heap[parentIndex]) {
        break;
      }

      // Swap the element with its parent
      [this.heap[index], this.heap[parentIndex]] = [this.heap[parentIndex], this.heap[index]];
      index = parentIndex;
    }
  }

  // Move the root element to its correct position in the heap after removal
  heapify() {
    let index = 0;

    while (true) {
      const leftChildIndex = 2 * index + 1;
      const rightChildIndex = 2 * index + 2;
      let maxIndex = index;

      if (leftChildIndex < this.heap.length && this.heap[leftChildIndex] > this.heap[maxIndex]) {
        maxIndex = leftChildIndex;
      }

      if (rightChildIndex < this.heap.length && this.heap[rightChildIndex] > this.heap[maxIndex]) {
        maxIndex = rightChildIndex;
      }

      if (maxIndex === index) {
        break;
      }

      // Swap the element with its maximum child
      [this.heap[index], this.heap[maxIndex]] = [this.heap[maxIndex], this.heap[index]];
      index = maxIndex;
    }
  }
}
```

# Example usage:
```
const maxHeap = new MaxHeap();
maxHeap.insert(5);
maxHeap.insert(10);
maxHeap.insert(3);
maxHeap.insert(8);
maxHeap.insert(1);

console.log("Max Heap:", maxHeap.heap);

console.log("Extracted Max Element:", maxHeap.extractMax());
console.log("Max Heap after Extraction:", maxHeap.heap);
```

# MinHeap
```
class MinHeap {
  constructor() {
    this.heap = [];
  }

  // Add a new element to the heap
  insert(value) {
    this.heap.push(value);
    this.bubbleUp();
  }

  // Remove and return the minimum element from the heap
  extractMin() {
    if (this.heap.length === 0) {
      return null;
    }

    const min = this.heap[0];
    const lastElement = this.heap.pop();

    if (this.heap.length > 0) {
      this.heap[0] = lastElement;
      this.heapify();
    }

    return min;
  }

  // Move a newly added element to its correct position in the heap
  bubbleUp() {
    let index = this.heap.length - 1;

    while (index > 0) {
      const parentIndex = Math.floor((index - 1) / 2);

      if (this.heap[index] >= this.heap[parentIndex]) {
        break;
      }

      // Swap the element with its parent
      [this.heap[index], this.heap[parentIndex]] = [this.heap[parentIndex], this.heap[index]];
      index = parentIndex;
    }
  }

  // Move the root element to its correct position in the heap after removal
  heapify() {
    let index = 0;

    while (true) {
      const leftChildIndex = 2 * index + 1;
      const rightChildIndex = 2 * index + 2;
      let minIndex = index;

      if (leftChildIndex < this.heap.length && this.heap[leftChildIndex] < this.heap[minIndex]) {
        minIndex = leftChildIndex;
      }

      if (rightChildIndex < this.heap.length && this.heap[rightChildIndex] < this.heap[minIndex]) {
        minIndex = rightChildIndex;
      }

      if (minIndex === index) {
        break;
      }

      // Swap the element with its minimum child
      [this.heap[index], this.heap[minIndex]] = [this.heap[minIndex], this.heap[index]];
      index = minIndex;
    }
  }
}

// Example usage:
const minHeap = new MinHeap();
minHeap.insert(5);
minHeap.insert(10);
minHeap.insert(3);
minHeap.insert(8);
minHeap.insert(1);

console.log("Min Heap:", minHeap.heap);

console.log("Extracted Min Element:", minHeap.extractMin());
console.log("Min Heap after Extraction:", minHeap.heap);

```