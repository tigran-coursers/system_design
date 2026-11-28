# System Design: Visual Exercises

This course teaches the basics of system design. System design means planning the parts of a software system and how they work together. You will not write application code. You will draw and improve diagrams.

You already know basic Java, web applications, and databases. Each module adds a few new ideas. Then you use them on a small, practical problem.

## Course modules

Do the modules in order. Each module uses ideas from the modules before it.

| # | Module | Difficulty | Time |
|---|--------|-----------|------|
| 01 | [Request flow](01-request-flow/README.md) | Easy | 30 min |
| 02 | [Notes app](02-notes-app/README.md) | Easy | 40 min |
| 03 | [Image upload](03-image-upload/README.md) | Easy | 40 min |
| 04 | [More traffic](04-more-traffic/README.md) | Medium | 50 min |
| 05 | [Caching](05-caching/README.md) | Medium | 50 min |
| 06 | [Notifications](06-notifications/README.md) | Medium | 60 min |
| 07 | [Failure recovery](07-failure-recovery/README.md) | Advanced | 60 min |
| 08 | [URL shortener](08-url-shortener/README.md) | Advanced | 75 min |
| 09 | [Chat system](09-chat-system/README.md) | Advanced | 75 min |
| 10 | [Ticket booking](10-ticket-booking/README.md) | Hard | 90 min |
| 11 | [News feed](11-news-feed/README.md) | Hard | 90 min |
| 12 | [Marketplace](12-marketplace/README.md) | Final challenge | 120 min |

Times are estimates. Take more time if you need it.

## What is in each module

Every module folder has exactly three files:

1. `README.md`: the explanation, key terms, and hints. Read it first.
2. `TASK.md`: the scenario, your tasks, and a "Done when" checklist.
3. `diagram.drawio`: your starter board. You do all your work here.

The boards change as the course gets harder:

- **Easy:** all components are in a *component bank*. You move and connect them.
- **Medium:** some components are given. You add a few parts that you choose.
- **Advanced and hard:** you get a small design with problems. You find and fix them.
- **Final:** you get an empty board. You design everything.

## Tools: draw.io

Use **draw.io** (also called diagrams.net). It is free.

- **Desktop app (recommended):** download it from <https://www.drawio.com/>. It opens `.drawio` files directly.
- **Web app:** go to <https://app.diagrams.net/>. Choose **File > Open from > Device**.
- **VS Code (optional):** the "Draw.io Integration" extension also opens the file.

### Open, edit, and save

1. Open the module's `diagram.drawio` file in draw.io.
2. Look at the page tabs at the bottom. Some boards have more than one page.
3. Drag a shape to move it. Double-click a shape or an arrow to edit its text.
4. To copy a shape, select it and press `Ctrl+D` (`Cmd+D` on Mac).
5. Save with **File > Save** (`Ctrl+S` or `Cmd+S`). Keep the name `diagram.drawio` and keep it in the same folder.

In the web app, the browser may download a new copy. If this happens, replace the old `diagram.drawio` with the new file.

### Connect shapes with attached arrows

1. Move the mouse over a shape. Small blue arrows appear.
2. Drag from a blue arrow to the other shape.
3. Release when the other shape has a blue outline.
4. Test it: move one shape. The arrow must follow. If it does not, the arrow is not attached. Delete it and try again.

### Export a PNG for sharing

1. Open the page you want to share.
2. Choose **File > Export as > PNG**.
3. Keep "Include a copy of my diagram" turned on, then click **Export**.
4. Share the PNG in the class chat. Do not save it in the module folder. Your real work is the `diagram.drawio` file.

## How to label your diagram

Clear labels make your design easy to discuss.

- **Components:** write the name and the job. Example: `Application Server (Java)`.
- **Arrows:** write a step number, an action, and the data. Example: `2. SELECT note by id`.
- **Separate flows:** use a page per flow, or a letter before the number. Example: `S1` for save steps, `R1` for read steps.
- **Work that happens later:** use a dashed arrow. You will learn this in Module 06.
- **Explanations:** write short answers in note shapes on the board. Copy a note with `Ctrl+D` if you need more.
- **Numbers:** mark every workload number as an *exercise assumption*. These numbers are for practice, not facts about real systems.

### Colors on the boards

| Color | Meaning |
|-------|---------|
| Blue | Clients, such as a browser or a phone app |
| Green | Your servers and workers |
| Yellow cylinder | Databases |
| Orange cylinder | File storage |
| Purple | Helpers, such as load balancers, caches, and queues |
| Grey dashed | Outside services, such as an email or payment provider |
| Red | Problems and risks |
| Dashed white box | A part that you must choose |

## Work and class discussion

- Save your work in the same `diagram.drawio` file. Do not create extra files.
- There is no written report. Put short explanations in notes on the board.
- There is often more than one good design. In class, you explain your choices. Say what each choice gives you (benefits) and what it costs (costs).

## Optional reading

[Designed to Scale](https://designedtoscale.app/) has extra reading about system design. It is optional. Everything you need for this course is in this folder.

Start with [Module 01: Request flow](01-request-flow/README.md).
