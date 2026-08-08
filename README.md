# ============================
# Library Management System
# Search Book
# ============================

books = [
    {"id": "101", "title": "Python Programming", "author": "Guido van Rossum", "quantity": 5},
    {"id": "102", "title": "C Programming", "author": "Dennis Ritchie", "quantity": 3},
    {"id": "103", "title": "Java Programming", "author": "James Gosling", "quantity": 4}
]

def search_book():
    print("\n----- Search Book -----")
    search = input("Enter Book ID or Book Title: ").strip().lower()

    found = False

    for book in books:
        if book["id"].lower() == search or book["title"].lower() == search:
            print("\nBook Found!")
            print("Book ID  :", book["id"])
            print("Title    :", book["title"])
            print("Author   :", book["author"])
            print("Quantity :", book["quantity"])
            found = True
            break

    if not found:
        print("\nBook not found.")

search_book()
