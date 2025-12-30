# How to Push to GitHub

I attempted to push your code to `https://github.com/Devipriya-ux/Marketing-information.git`, but **Git is not installed** on this system.

To push the code manually, please follow these steps on a machine with Git installed:

1.  **Initialize the repository:**
    ```bash
    git init
    ```

2.  **Add all files:**
    ```bash
    git add .
    ```

3.  **Commit the code:**
    ```bash
    git commit -m "Initial commit of Marketing Web App"
    ```

4.  **Add the remote repository:**
    ```bash
    git remote add origin https://github.com/Devipriya-ux/Marketing-information.git
    ```

5.  **Push to the branch (e.g., main):**
    ```bash
    git branch -M main
    git push -u origin main
    ```
