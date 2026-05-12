Mkdir LibrarySystem
cd LibrarySystem
git init
echo "Library System Project" > README.md
echo "This project manages books and users." >> README.md

git add README.md
git commit -m "Add README file with project description"

git branch feature/add-books
git checkout feature/add-books
echo "Harry Potter" > books.txt
echo "The Hobbit" >> books.txt
echo "Pride and Prejudice" >> books.txt

git add books.txt
git commit -m "Add books list"
git checkout main
git merge feature/add-books
