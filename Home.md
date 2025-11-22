Welcome to the TaskTrack-Lite wiki!

# TaskTrack Lite – Wiki Home

Welcome to the TaskTrack Lite project Wiki. This Wiki documents the purpose of the app, its design decisions, features, progress updates, and version history. TaskTrack Lite is a simple Android task manager app created using MIT App Inventor. The app allows users to add tasks, mark them complete, delete tasks, and save everything automatically using TinyDB.

---

## 📌 Project Overview

**TaskTrack Lite** is a clean, single-screen task tracking app built for simplicity.  
The app focuses on quick input, easy interaction, and offline persistence.

### Core Purpose  
People often rely on scattered notes, phone reminders, or memory to manage tasks.  
TaskTrack Lite provides a simple, reliable place to store daily to-dos.

### Core Features
- Add new tasks  
- Mark tasks ✓ complete and • incomplete  
- Delete selected tasks  
- Tasks save automatically with TinyDB  
- Simple one-screen design

### Platform
- Built using **MIT App Inventor**  
- Android compatible  
- TinyDB storage  
- GitHub used for documentation and version control

---

## 📂 Documentation Sections
- [Design and Wireframes](./Design-and-Wireframes)
- [Project Updates and Changelog](./Project-Updates-and-Changelog)
- [GitHub Repository](https://github.com/RFogarty91/TaskTrack-Lite)

---

## 📎 Useful Links
- **GitHub Repository:** https://github.com/RFogarty91/TaskTrack-Lite  
- **ReadMe:** https://github.com/RFogarty91/TaskTrack-Lite#readme  

---

This Wiki will continue to be updated through the final submission week.  



# Design and Wireframes

This page documents the visual layout planning for TaskTrack Lite.  
Wireframes help shape the user interface before implementation and make sure the design stays simple and intuitive.

---

## ✏️ Hand-Drawn Wireframe

The first version of the layout was created on paper to quickly explore spacing and structure without distractions.

**Screen Layout (Conceptual):**

```
-----------------------------------
|        TaskTrack Lite           |
-----------------------------------
| [Add a task...        ][Add]    |
-----------------------------------
| • Buy groceries                |
| ✓ Finish homework              |
| • Call supervisor              |
-----------------------------------
| [Delete Selected Task]         |
-----------------------------------
```

### Key Layout Choices
- Single screen for all tasks  
- Large Add button next to the text input  
- ListView shows all tasks with clear bullet (•) or checkmark (✓)  
- Delete button positioned separately to avoid accidental taps  
- Simple spacing and easy finger reach zones  

---

## 🖥️ Digital Wireframe (Online Tool)

After the paper layout, an online wireframe was created for cleaner spacing and alignment.  
This version confirmed:
- Ideal ListView height  
- Proper button placement  
- Clear text area visibility  
- Balanced margins  

---

## 🎨 UI Philosophy

- **Minimalistic:** No extra screens or complex icons  
- **Clear actions:** Add → Toggle → Delete  
- **Accessible:** Large tap areas, readable text  
- **Consistent:** Same layout on all Android device sizes  
- **Offline-first:** Works without internet  

---

## 🧩 Components Used (MIT App Inventor)

- Label (App Title)  
- TextBox (Task Input)  
- Button: Add Task  
- ListView: Display Tasks  
- Button: Delete Task  
- TinyDB: Persistent Storage  

---

# Project Updates and Version ChangeLog

This page captures all project updates from Week 2 through final submission.  
It shows how TaskTrack Lite evolved from an outline into a complete working Android app.

---

## ✅ Version ChangeLog

### **v1.0 (Week 2 – Initial Outline)**
- Created the TaskTrack Lite outline including project description, problem, platform, functionality, and initial wireframes.

### **v1.1 (Week 5 – Wireframe Expansion)**
- Added hand-drawn and online wireframes.
- Expanded design section of the outline.
- Created GitHub repository and initial Wiki pages.

### **v1.2 (Week 7 – Partial Build)**
- Added Add Task and Delete Task functionality in MIT App Inventor.
- Connected TinyDB for local data saving.
- Updated README and Wiki with early screenshots.
- Performed initial testing using MIT AI Companion.

### **v1.3 (Week 8 – Full App Completed)**
- Completed the full TaskTrack Lite app.
- Implemented:
  - Add Task  
  - Toggle Complete (✓/•)  
  - Delete Task  
  - TinyDB full persistence  
- Improved UI spacing and layout readability.
- Uploaded the TaskTrackLite.aia project file to GitHub.
- Updated README and Wiki to reflect the final app build.

### **v1.4 (Final Submission Planning)**
- Add final screenshots.
- Clean up README and Wiki formatting.
- Optional enhancement: Filter tasks (All / Active / Completed).

---

## 📌 Summary of App Status
The app is now fully functional, stable, and ready for final submission.

---

## 📎 GitHub Links

- **Repository:** https://github.com/RFogarty91/TaskTrack-Lite  
- **README:** https://github.com/RFogarty91/TaskTrack-Lite#readme  
- **Wiki Home:** https://github.com/RFogarty91/TaskTrack-Lite/wiki  









