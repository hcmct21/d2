import json
import os
from datetime import datetime

TODO_FILE = "todos.json"

def load_todos():
    if os.path.exists(TODO_FILE):
        with open(TODO_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return []

def save_todos(todos):
    with open(TODO_FILE, "w", encoding="utf-8") as f:
        json.dump(todos, f, ensure_ascii=False, indent=4)

def show_todos(todos):
    if not todos:
        print("📭 Danh sách công việc trống!")
        return
    print("\n=== DANH SÁCH CÔNG VIỆC ===")
    for i, todo in enumerate(todos, 1):
        status = "✅" if todo["done"] else "⭕"
        print(f"{i}. {status} {todo['task']}  (Thêm lúc: {todo['created']})")

def add_todo(todos):
    task = input("Nhập công việc mới: ").strip()
    if task:
        todos.append({
            "task": task,
            "done": False,
            "created": datetime.now().strftime("%d/%m/%Y %H:%M")
        })
        print("✅ Đã thêm công việc!")
    else:
        print("⚠️ Công việc không được để trống!")

def mark_done(todos):
    show_todos(todos)
    if not todos:
        return
    try:
        num = int(input("Nhập số thứ tự công việc đã hoàn thành: ")) - 1
        if 0 <= num < len(todos):
            todos[num]["done"] = True
            print("✅ Đã đánh dấu hoàn thành!")
        else:
            print("❌ Số thứ tự không hợp lệ!")
    except ValueError:
        print("❌ Vui lòng nhập số!")

def delete_todo(todos):
    show_todos(todos)
    if not todos:
        return
    try:
        num = int(input("Nhập số thứ tự công việc muốn xóa: ")) - 1
        if 0 <= num < len(todos):
            deleted = todos.pop(num)
            print(f"🗑️ Đã xóa: {deleted['task']}")
        else:
            print("❌ Số thứ tự không hợp lệ!")
    except ValueError:
        print("❌ Vui lòng nhập số!")

def main():
    todos = load_todos()
    print("🚀 Chào mừng đến với Simple Todo List!")

    while True:
        print("\n" + "="*40)
        print("1. Xem danh sách công việc")
        print("2. Thêm công việc mới")
        print("3. Đánh dấu hoàn thành")
        print("4. Xóa công việc")
        print("5. Thoát")
        print("="*40)

        choice = input("Chọn chức năng (1-5): ").strip()

        if choice == "1":
            show_todos(todos)
        elif choice == "2":
            add_todo(todos)
            save_todos(todos)
        elif choice == "3":
            mark_done(todos)
            save_todos(todos)
        elif choice == "4":
            delete_todo(todos)
            save_todos(todos)
        elif choice == "5":
            print("👋 Tạm biệt! Dữ liệu đã được lưu.")
            break
        else:
            print("❌ Lựa chọn không hợp lệ!")

if __name__ == "__main__":
    main()
