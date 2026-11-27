# MSc. SC677 701 Advanced Data Analysis
**🧑‍💼 Course Lecturer** \
**Asst. Prof. Prem Junsawang**
> **Lecturer at KKU** \
> Faculty of Science, Department of Statistics, Khon Kaen University 

---

## Description
**Project:**  วิธีการดาวน์โหลด และขั้นตอนการใช้ Virsual Environment (venv) ของ Python และ Github<br>
**Subject:** SC677 701 Advanced Data Analysis การวิเคราะห์ข้อมูลขั้นสูง<br>
**Semester** Second/2026, Department of Statistics, Faculty of Science, Khon Kaen University<br>
**Name:** Supawit Chaingam (Ps)<br>
**Student ID:** 695020003 - 1<br>

---

## Installation
### 1. Based Python and Github
1. Download and Install Python (v. 3.10 or more over) from [python.org](https://www.python.org/)
2. Download and Install Git from [git-scm.com](https://git-scm.com/)
3. From the 1. and 2. if installation completed, open the Terminal or Command Prompt and check the version of python and git installation.

### 2. Project Cloning (Github)
Copy the repository link from Github and use 
```bash
git clone [https://github.com/](https://github.com/)<username>/MSC_ADA_2026.git
cd MSC_ADA_2026
```

### 3. Create Virtual Environment (venv)
1. Create virtual environment `venv.` in the project's folder
```bash
# Researved for Windows
python -m venv .venv
```

2. Activate venv
```bash
   # Reserved for Windows (PowerShell)
   .venv\Scripts\Activate.ps1

   # Researved for Linux/MacOs
   source .venv/bin/activate

   # Reserved for Windows (Command Prompt)
   .venv\Scripts\activate
```
*when venv activated, the `(.venv)` will show in from of the command line in thhe terminal*

### 4. Libraries
Update `pip` to latest version at first and then install the essential packgaes for the project
*(For this project, the library pandas numpy requests jupyter are installed)*

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

## Essential Commands for `venv` and `pip`
| Command | Purpose and Function |
| :--- | :--- |
| `python -m venv .venv` | Creates a Virtual Environment named `.venv` to isolate this project's libraries from the system's main environment (on macOS/Linux, use `python3`) |
| `.venv\Scripts\Activate.ps1` | Activates the virtual environment on Windows PowerShell (if using Command Prompt, use `.venv\Scripts\activate`, and on macOS/Linux, use `source .venv/bin/activate`) |
| `deactivate` | Deactivates (exits) the current Virtual Environment to return to the system's main environment |
| `pip install <package_name>` | Downloads and installs the specified Python library or third-party package into the current environment |
| `pip list` | Displays a list of all installed packages along with their version numbers in the current environment |
| `pip freeze > requirements.txt` | Exports a list of all installed packages and their versions and saves it into the `requirements.txt` file to share with others so they can install the exact same setup |
| `pip install -r requirements.txt` | Reads the list of packages from the `requirements.txt` file and automatically installs all libraries according to the specified versions |

## Essential Commands for Git
| Command | Purpose and Function |
| :--- | :--- |
| `git init` | Initializes a new Local Git Repository in the current project folder so Git can start tracking file changes |
| `git status` | Checks the status of files in the project, such as modified files, newly created files, or files staged for Commit (Staging Area) |
| `git add .` | Adds all modified files to the Staging Area in preparation before saving changes (to specify a particular file, use `git add <file_name>`) |
| `git commit -m "..."` | Saves the changes of files in the Staging Area into the Local Repository's history, accompanied by a message describing the edits inside quotation marks |
|`git branch`| Check the status of branch
|`git switch <branch_name>`| Switch to the <> branch
|`git push -u origin your-branch-name`| Push the new branch to the github
| `git branch -M main` | Renames the current project's main branch to `main` to match GitHub's standard |
| `git remote add origin <url>` | Connects the local repository on your machine to a Remote Repository on GitHub at the specified `<url>`, naming the connection point `origin` |
| `git push -u origin main` | Uploads (pushes) all commit history from the local `main` branch up to the Remote Repository (`origin`) on GitHub |
| `git pull` | Fetches and updates the latest changes from the Remote Repository on GitHub and merges them into your local code |
| `git clone <url>` | Copies (downloads) the entire project, including its edit history, from a Remote Repository at `<url>` onto your computer |
```[cite: 1, 2, 5]