Before modifying any files, you should make sure you are in the right branch. Branches can be created through issues (TODO Add issues guide page). If you are unsure of what branch you should be working in, ask.

In the bottom left of VS Code, you will see something like the following:
<img width="331" alt="image" src="https://github.com/user-attachments/assets/8ab3ea36-e426-4cfe-8924-4252fb1e0b79">



## Pushing Files
Assuming you are in folder with the Precision2 repository, you should see an Icon like the following on the left of VS Code: 
<img width="39" alt="image" src="https://github.com/user-attachments/assets/673046bc-c352-4796-9f5c-bb3b6dcddd66">

Clicking this icon will open the source control pane, from which you can perform all necessary git actions.

### Staging Changes
Git tracks all files in the repository, unless it is told not to in the `.gitignore` file. So, every file that you modify will show up under `Changes`. If you hover over a file in this section, there are a few buttons to press (Shown below), most notably being the plus icon, but there are also buttons for reverting changes. 

<img width="345" alt="image" src="https://github.com/user-attachments/assets/eee570c5-4ffb-47cc-9471-3502d802058e">

Stage a change by pressing the plus button. Staged changes will be tracked in the commit that you make. If you stage a change, and wish to upstage the file, you can hover over it again and press the minus button.

### Making a commit
Making a commit in git is a way to track individual changes to files. This allows us to go back and undo or see changes that have been made. Before committing, you must add a **commit comment**. The commit comment should briefly describe the change(s) you have made to the file(s), which can be typed in the Message box at the top of the source control panel, shown below.

<img width="344" alt="image" src="https://github.com/user-attachments/assets/2ca8cad8-f9db-4349-9be1-15cbd9b67d28">

If you don't need your code to be pushed to the server right now, but just want to track changes you have made, you can simply press the blue commit button. However, If you want to have your code updated on the server
