# My course

> **Instructor:** this is the AI-TA starter template. AI-TA copies it into your course's GitHub organisation as `<prefix>-starter` (*Course → Settings → GitHub → Create the starter repository*), and each student gets a private copy of that. Before students make their copies:
> 1. Add your course's packages to `environment.yml`. It is the course's only environment file: you and your TAs build your environment from it too. AI-TA has already put the course's name and kernel name into this README and `environment.yml`; if you copied this template by hand, change the placeholder names (the title, and the environment name in section 3) yourself.
> 2. Add helper code students should start from in `src/course_kit/` (rename it if you like), and data in `data/`.
> 3. Delete this box.
>
> No solutions here: students see everything in this repository. Assignments reach students from AI-TA, not from here.

Your repository for the course. You do the labs here and keep your own code in `src/`.

| Folder | What goes in it |
|---|---|
| `labs/` | Lab notebooks you download from the course page on AI-TA |
| `src/course_kit/` | Your package: code you want to reuse moves here from the labs |
| `tests/` | Tests for your package (`pytest`) |
| `data/` | Small data files; large ones go in `data/raw/` (see `data/README.md`) |
| `environment.yml` | The course's Python environment |
| `course-settings/` | JupyterLab settings for the course, installed with the environment. Leave it as it is |

## 1. Install the tools (once)

You need **Git**, **Miniforge** (which provides `conda`), and a GitHub account (make one free at https://github.com).

**Windows**
1. Install Miniforge: download `Miniforge3-Windows-x86_64.exe` from https://conda-forge.org/download/ and run it (installing *for just me* is fine).
2. Open **Miniforge Prompt** from the Start menu. Use it for every command below.

**macOS**
1. Open Terminal and run `xcode-select --install` (this provides Git).
2. Download the Miniforge installer for your Mac (Apple silicon or Intel) from https://conda-forge.org/download/ and run it with `bash Miniforge3-*.sh`. Close and reopen Terminal.

**Linux**
1. Install Git with your package manager (`sudo apt install git` on Ubuntu).
2. Download `Miniforge3-Linux-x86_64.sh` from https://conda-forge.org/download/, run it with `bash Miniforge3-*.sh`, and reopen the terminal.

## 2. Get your repository

AI-TA makes your own private copy of this repository. Only you and the course staff can see it, and you use it for the whole course.

1. Open the course on AI-TA. Under **Your repository**, press **Link GitHub** and approve, so AI-TA knows your GitHub username.
2. Press **Create my repository**. AI-TA makes `<course>-<your-github-username>` and GitHub e-mails you an invitation. Accept it (the page has a link to it too).
3. Copy the repository to your laptop. The page shows the exact command; it looks like:

   ```bash
   git clone https://github.com/<organisation>/<course>-<your-github-username>.git
   cd <course>-<your-github-username>
   ```

   If Git asks you to sign in, run `gh auth login` after section 3, choose *GitHub.com → HTTPS → Login with a web browser*, and answer **Yes** to *Authenticate Git with your GitHub credentials*. If you were already signed in to `gh`, run `gh auth setup-git` instead.

## 3. Create the course environment

In the repository's folder:

```bash
conda env create -f environment.yml
conda activate mycourse
python -m ipykernel install --user --name mycourse --display-name "My course"
nbstripout --install
```

- The `ipykernel` line registers the environment as a kernel. Course notebooks ask for it by that name, so they run in this environment.
- `nbstripout --install` keeps notebook outputs (plots, printed data) out of your commits, so your history stays readable.

## 4. Start JupyterLab

Every time you work on the course:

```bash
cd <your-repository>
conda activate mycourse
jupyter lab
```

## 5. The AI-TA tutor

The environment includes the AI-TA panel for JupyterLab. Download a lab notebook from the course page on AI-TA, put it in `labs/`, and open it. Then open the speech-bubble tab in the right sidebar.

1. **Sign in**: press *Sign in* and approve the link, or paste the connect key from the assignment page.
2. **Ask** about the question you are working on. The panel follows the cell you are in, and the tutor sees your current answer. It gives hints, not answers.
3. **Submit** from the panel when you are done. Your grade and feedback appear in the panel once they are released. Submitting is the only way to hand in a lab: committing to GitHub doesn't submit anything.

If the panel says it needs a newer version: `conda activate mycourse`, then `pip install -U jupyterlab-aita`, and restart JupyterLab.

**VS Code instead of JupyterLab.** Install the **Python** and **Jupyter** extensions, open your repository folder, and choose the `mycourse` environment as the notebook's kernel. For the tutor, add a cell at the top of a lab and run `import aita; aita.panel()`. Save (Ctrl+S, or Cmd+S) before you ask: it reads the saved notebook.

## 6. Saving your work

Work on the `main` branch. Commit often, and push at the end of every session. In JupyterLab's Git panel (the Git icon in the left sidebar):

1. Save the notebook. Under *Changed*, press **+** next to each file to save in Git. They move to *Staged*.
2. Type a short summary at the bottom, such as "Lab 1: first plots", and press **Commit**.
3. Press the **push** button (the cloud with an up arrow). If it fails, run `gh auth login` in a terminal once (or `gh auth setup-git` if you are already signed in), then push again.

The same from a terminal:

```bash
git add labs/ src/
git commit -m "Lab 1: first plots"
git push
```

**Committing is not submitting.** GitHub keeps your work safe; AI-TA grades only what you submit from its panel. Your repository is private: don't copy from other students' repositories, and don't make yours public before the course ends.

## 7. Your own code

When a function in a lab is worth keeping, move it into `src/course_kit/`, import it in the lab, and add a test in `tests/`. Run the tests with `pytest`.

## Getting course updates

Your repository is a copy of the course's starter, not linked to it, so `git pull` doesn't bring course changes. New labs come from the course page. When the course changes a starter file (a new package in `environment.yml`, say), the announcement names the files and how to get them.

## If the installation fails

- Read the last lines of the error; then ask on the course page, with the error text and your operating system.
- `Found conflicts!` or `UnsatisfiableError`: the `conda` you are running is probably not Miniforge's. Run `conda info`: *base environment* should be a `miniforge3` folder. If not, install Miniforge as in section 1, open a new terminal, and try again.
- `CondaValueError: prefix already exists`: the environment is already there. Bring it up to date with `conda env update -f environment.yml --prune`.
- `git clone` or `git push` says *repository not found*, though you can open your repository on GitHub: Git is using a GitHub login your laptop saved earlier for another account (on a Mac, in the keychain). Run `gh auth setup-git`, then forget the old login with `printf "protocol=https\nhost=github.com\n\n" | git credential reject`, and try again.
- If a notebook says *Kernel not found*, choose **My course**. If it isn't listed, run the `ipykernel` line from section 3 again.
