[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/qYzHzOCI)
## Lab 1: Boolean Logic and Expressions (Three Exercises)

Complete the three exercises in `lab1-task1` through `lab1-task3`. Each folder contains a `Program.cs` with clear instructions at the top comment.

### Folder structure
```
Lab-1/
├── lab1-task1/
│   ├── Program.cs
│   └── lab1-task1.csproj
├── lab1-task2/
│   ├── Program.cs
│   └── lab1-task2.csproj
├── lab1-task3/
│   ├── Program.cs
│   └── lab1-task3.csproj

```

### What you will do
For each task, you must **work by hand first**, then use the C# program to verify your answers:

1. **Read the instructions** in each `Program.cs` file carefully
2. **Work by hand** using the specified method for that task:
   - **Task 1 (Truth Tables)**: Build complete truth tables on paper first
   - **Task 2 (PNAO)**: Solve order of operations problems by hand using Parentheses → NOT → AND → OR
   - **Task 3 (Inference Rules)**: Reduce expressions step-by-step on paper using the inference rules
3. **Edit the `Program.cs`** to fill in the empty expressions with your hand-calculated results
4. **Run the program** to verify your hand work matches the computer's calculations
5. **You are done** when your hand-calculated answers match the program output

- Do not add new files. Only edit the three `Program.cs` files.
- The C# code is for verification only - the learning happens when you work through problems by hand.

## Choose how you want to work

You can complete the lab in any of the three ways below.

### Option A: Clone with Git and work locally
1. Install the prerequisites: .NET 8 SDK, Git, and a code editor (VS Code recommended).
2. Clone your repository. Run the following commands in your terminal:
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
3. Open the folder in your editor.
4. Run each exercise and make changes:
   - From inside the task folder. When your terminal is in the lab's main folder, first run:
     ```bash
     cd lab1-task1
     dotnet run
     # edit Program.cs, then run again
     ```
   - Or from the lab's main folder using project targeting:
     ```bash
     dotnet run --project lab1-task1
     dotnet run --project lab1-task2
     dotnet run --project lab1-task3
     ```
5. Save, commit, and push. When your terminal is in the lab's main folder, run:
```bash
git add lab1-task1/Program.cs lab1-task2/Program.cs lab1-task3/Program.cs
git commit -m "Complete Lab 1 tasks"
git push origin main
```

### Option B: Download ZIP, work locally, then paste changes into GitHub
1. On your repository page, click Code > Download ZIP.
2. Extract the ZIP and open the folder in your editor.
3. For each task, run and edit locally. When your terminal is in the lab's main folder, run:
```bash
cd lab1-task1
dotnet run
# edit Program.cs, then run again
```
4. When finished, go back to your repository in the browser.
5. For each task file (`lab1-task1/Program.cs`, etc.):
   - Open the file on GitHub.
   - Click the pencil icon to edit.
   - Paste the contents from your local `Program.cs`.
   - Add a short commit message and click Commit changes.


- Or from the lab's main folder: `dotnet run --project lab1-taskN` (replace N with 1–3)
- Optional build step: `dotnet build` (run from the lab's main folder)

## What to submit
- Ensure all three `Program.cs` files are updated and committed to your repository.
- Verify the changes are visible on GitHub under `lab1-task1` through `lab1-task3`.
- Your submitted code should contain the expressions that match your hand-calculated solutions.

## Task Details

### lab1-task1: Truth Tables
- **Method**: Build truth tables on paper for NOT, AND, OR, and composite expressions
- **Process**: Fill in every row of each truth table by hand, then paste the expressions into the Console.WriteLine statements
- **Verification**: Run the program to confirm your hand-built tables match C#'s boolean evaluation

### lab1-task2: PNAO (Order of Operations)
- **Method**: Apply Parentheses → NOT → AND → OR precedence rules by hand
- **Process**: Show every step of evaluation on paper, then paste the original expressions into Console.WriteLine statements
- **Verification**: Run the program to confirm your hand-calculated final values match C#'s evaluation

### lab1-task3: Inference Rules
- **Method**: Apply base rules (NotTrue, AndFalse, etc.) and step rules (AndStepLeft, etc.) by hand
- **Process**: Show each reduction step and rule used on paper, then paste the original expressions into Console.WriteLine statements
- **Verification**: Run the program to confirm your hand-calculated final values match C#'s evaluation







