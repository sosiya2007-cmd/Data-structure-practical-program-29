# Priority Queue Implementation using list

pq = []

def enqueue():
    item = int(input("Enter element: "))
    pq.append(item)
    pq.sort()   # maintain priority (smallest element first)
    print(item, "inserted")

def dequeue():
    if len(pq) == 0:
        print("Queue Underflow")
    else:
        item = pq.pop(0)
        print(item, "deleted")

def display():
    if len(pq) == 0:
        print("Queue is empty")
    else:
        print("Priority Queue elements:", pq)

while True:
    print("\n1.Enqueue 2.Dequeue 3.Display 4.Exit")
    ch = int(input("Enter choice: "))
    
    if ch == 1:
        enqueue()
    elif ch == 2:
        dequeue()
    elif ch == 3:
        display()
    elif ch == 4:
        break
    else:
        print("Invalid choice")# Data-structure-practical-program-29
