# User Search Cards

A simple **user search interface** built with **HTML, CSS, and JavaScript**.  
Users can search for names in a card layout, and if no user is found, a friendly message is displayed. The search supports **case-sensitive first-letter matching**.

---

## Features

- Displays a list of user cards with:
  - Profile picture
  - Name
  - Bio
- Live search functionality:
  - Filters users as you type
  - Capitalizes the first letter of the input for better matching
  - Shows **“No user Found 😢”** if no results match
- Clean card design with blurred background effect

---

## Technologies Used

- HTML
- CSS
- JavaScript (Vanilla JS)

---

## How It Works

1. **User Data**

   - Stored in a JavaScript array of objects containing `name`, `pic`, and `bio`.

2. **Displaying Users**

   - `showUsers(arr)` function loops through the array and creates a card for each user dynamically.

3. **Search Functionality**
   - Listens for input events on the search box.
   - Automatically capitalizes the first letter of the input.
   - Filters users based on the input using `startsWith`.
   - If no user matches, displays a message: **“No user Found 😢”**.

---

## How to Use

1. Clone or download the repository.
2. Open `index.html` in a browser.
3. Type a name in the search input to filter users.
4. If no matching user is found, a message will appear.

---

## Example

- Searching for `Am` will show:

  - Amisha Rathore
  - Amita Mehta

- Searching for `Diya` will show:

  - Diya Bansal

- Searching for `Xyz` will show:
  - **No user Found 😢**

---

## Demo

**Before Search**
<img width="1919" height="905" alt="Screenshot 2025-09-24 152754" src="https://github.com/user-attachments/assets/88ae6209-5b30-4de6-a70d-372adb323170" />

**After Search**

<img width="1911" height="898" alt="Screenshot 2025-09-24 165417" src="https://github.com/user-attachments/assets/d88fdcce-47f1-4ec3-bacb-65aea40eb6c6" />

---

## Author

- Developed by **Niraj Kumar Verma**
