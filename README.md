# Programming---Thoughtful-Solitaire-
Thoughtful Solitaire with an optimal solver: weighted A* finds a win fast, IDA* proves the shortest one, and hidden cards test how it plans with missing information.

Requirements:
- Python 3.9 or newer
- tkinter 
- No third-party packages

Run:
Keep the three files in the same folder, then: python ui.py

Controls:
Hide or show a card (setup phase) - Click a column card or stick chip
Hide 3 random card - Random button
Start the solver - Start Solver (in setup) or Solve (play), or press S
Play by hand - Play myself
Move a card - Drag it
Send a card to its best spot - Double-click it
Draw a card or recycle waste pile - Clock the stock
Undo - Ctrl+Z (Windows) / Cmd+Z (Mac) 
Peek at hidden cards - P
New game - N

Division of Labor
Facto [e.g. solver: A*, IDA*, heuristic]
Gochuico [e.g. hidden cards and replanning]
Oliva [e.g. UI and animation]
Shujah [e.g. experiments, slides, documentation]