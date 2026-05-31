## LAB 1 PROCEDURES

This document explains how to work on Lab 1 and submit your work. Lab 1 consists of three exercises in `lab1-task1` through `lab1-task3`.

### Prerequisites
- .NET 8 SDK installed
- Git installed (if using the Git workflow)
- A code editor (VS Code recommended)

## Workflows

### Option A: Clone with Git and work locally
1. Clone your repository and open it in your editor. Run the following commands in your terminal:
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
2. Run each task from the lab's main folder or inside the task folder. When your terminal is in the lab's main folder, run:
```bash
dotnet run --project lab1-task1
dotnet run --project lab1-task2
dotnet run --project lab1-task3
```
3. **Work by hand first**, then edit the `Program.cs` files:
   - **Read** the instructions at the top of each `Program.cs` file
   - **Work through the problems by hand** using the specified method (truth tables, PNAO, or inference rules)
   - **Fill in the expressions** in the Console.WriteLine statements with your hand-calculated results
   - **Run the program** to verify your hand work matches the computer's output
4. Commit and push your changes. When your terminal is in the lab's main folder, run:
```bash
git add lab1-task1/Program.cs lab1-task2/Program.cs lab1-task3/Program.cs
git commit -m "Complete Lab 1 tasks"
git push origin main
```

### Option B: Download ZIP, work locally, then paste into GitHub
1. Download the repository ZIP from the Code menu on GitHub and extract it.
2. Open the folder in your editor.
3. For each task, work by hand first, then edit and run locally. When your terminal is in the lab's main folder, run:
```bash
cd lab1-task1
dotnet run
# Work through the problems by hand using the specified method
# Fill in Program.cs with your hand-calculated expressions, then run again to verify
```
4. When done, open your repository in the browser. For each `Program.cs` in `lab1-task1` through `lab1-task3`:
   - Open the file, click the pencil icon, paste your updated code, and commit the change.

### Option C: Use the GitHub web editor only
1. Open your repository on GitHub.
2. For each folder `lab1-task1` through `lab1-task3`:
   - Open `Program.cs`, click the pencil icon, read the top comment
   - **Work through the problems by hand first** using the specified method
   - Fill in the Console.WriteLine statements with your hand-calculated expressions, then commit
3. **Important**: You cannot run code in the web editor to verify your answers. Use Option A or B if you want to test your hand work against the computer's calculations.

## Running and building
- From a task folder: `dotnet run`
- From the lab's main folder: `dotnet run --project lab1-taskN` where N is 1–3
- Optional: `dotnet build` to check compilation for all projects (run from the lab's main folder)

## What to edit
- Only edit these files:
  - `lab1-task1/Program.cs`
  - `lab1-task2/Program.cs`
  - `lab1-task3/Program.cs`

## What to submit
- Ensure the three `Program.cs` files are committed and pushed to your repository. Double check by refreshing the repository in your browser and checking that each file is updated.
- Verify on GitHub that your changes are present in `lab1-task1` through `lab1-task3`.
- Your submitted code should contain the expressions that match your hand-calculated solutions.

## Important: Hand Work First
The key to success in this lab is **working by hand first**:

1. **lab1-task1 (Truth Tables)**: Build complete truth tables on paper before touching the code
2. **lab1-task2 (PNAO)**: Apply precedence rules step-by-step on paper before filling in expressions  
3. **lab1-task3 (Inference Rules)**: Show each reduction step and rule name on paper before coding

The C# program is your verification tool - you're done when your hand calculations match the program output.


