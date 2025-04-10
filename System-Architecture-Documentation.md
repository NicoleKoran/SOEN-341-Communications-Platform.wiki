##  System Architecture Documentation

### Overall Architecture (Block Diagram)

Our system follows a simple client-server architecture using a single Express server (`server.js`) for the backend and a lightweight JSON-based storage for persistence. The frontend is written in HTML, CSS, and JavaScript.

We use three main layers:
- **Frontend** – HTML/CSS/JS UI that interacts with the server via fetch calls
- **Backend** – Express server exposing REST API endpoints
- **Storage** – JSON files acting as a local "database"

Here’s a visual block diagram of the architecture:

![Block Diagram](path/to/your/block-diagram.png)

> Replace with actual path or URL like:  
> `![Block Diagram](https://github.com/NicoleKoran/SOEN-341-Communications-Platform/wiki/Detailed-Block-Diagram-%E2%80%90-Overall-Architecure)`

---

###  UML Class Diagram

The system is not modularized into packages with 10+ classes, but it does implement three main entities which drive all functionality:
- `User`
- `Chat`
- `Message`

Each entity has its own properties and behavior (e.g., sending messages, replying, managing chats). The UML diagram below summarizes these core domain models and their relationships:

![UML Class Diagram](path/to/your/class-diagram.png)

---

###  Logical Grouping (Package Analogy)

Although we don’t use formal packages like in Java or Python, our project can be logically grouped into:

| **Logical Group** | **Files** | **Purpose** |
|-------------------|-----------|-------------|
| **Frontend** | `index.html`, `login.html`, `script.js`, `login.js`, `styles.css` | Handles the UI and user interactions |
| **Backend** | `server.js` | Manages API routes, logic, and data access |
| **Storage** | `users.json`, `chats.json`, `database.json` | Stores persistent data for users, chats, and messages |
| *(Optional)* **Upload Handler** | included in `server.js` | Handles profile picture validation and uploads |

---

###  Note on Project Structure

> This project uses a **monolithic file-based structure** for simplicity and portability. It is not split into multi-class packages, so the class diagram represents the **entire system** rather than a specific package.
