# To-Do-list
# simple to do app
import json

try:
    with open("tasks.json", "r") as file:
        tasks = json.load(file)
except:
    tasks = []

def save_tasks():
    with open("tasks.json", "w") as file:
        json.dump(tasks, file)

def show_tasks():
    if not tasks:
        print("No tasks yet.")
    else:
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task}")

while True:
    print("\n1.Add a Task \n2.See The Task \n3.Delete The Task\n4.Exit")
    choice = input("Choose: ")
    
    if choice == "1":
        task = input("Enter a Task: ")
        tasks.append(task)
        save_tasks()

    elif choice == "2":
        show_tasks()

    elif choice == "3":
        show_tasks()
        try:
            num = int(input("Task number to delete: "))
            tasks.pop(num - 1)
            save_tasks()
        except ValueError:
            print("Enter a number")
        except IndexError:
            print("Invalid task number")

    elif choice == "4":
        break
