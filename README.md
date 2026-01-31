# OpenClaw Android Workaround

This repository contains a workaround to allow the `openclaw` CLI tool to run on Android, which is not an officially supported platform.

## The Problem

When trying to install or run `openclaw` on Android, two main issues occur:

1.  **Missing Native Module:** The application fails immediately with `Error: Cannot find module '@mariozechner/clipboard-android-arm64'`. This is because a core dependency does not support the Android platform.
2.  **Incorrect Temp Directory:** After fixing the first issue, the application fails again with `EACCES: permission denied, mkdir '/tmp/openclaw'`. This is because the application tries to write to the `/tmp` directory, which is not permitted in the standard Android/Termux environment.

This guide provides the necessary patches to solve both issues.

## The Fix / Workaround

The fix involves two main parts:

1.  **Dummy Package:** We trick the application into thinking the missing clipboard module is present by creating a fake, empty package with the correct name.
2.  **Source Code Patch:** We directly edit a file in the `openclaw` source code to change the hardcoded, non-writable temporary directory (`/tmp`) to a safe, writable location within the user's home directory.

**The trade-off is that any clipboard functionality within `openclaw` will not work.**

This repository contains the `dummy-clipboard` package required for the first part of the fix.

## How to Reproduce the Fix

To get a working local installation of `openclaw`, follow these steps:

1.  **Clone this repository** or make sure the `openclaw-android-fix` directory is on your system.

2.  **Create a new, separate directory** for your `openclaw` installation and navigate into it.

    ```bash
    mkdir ~/my-openclaw-app
    cd ~/my-openclaw-app
    ```

3.  **Initialize a new npm project.**

    ```bash
    npm init -y
    ```

4.  **Install `openclaw` locally.** This will add `openclaw` and all its dependencies to a `node_modules` folder inside your project.

    ```bash
    npm install openclaw
    ```

5.  **Install the dummy package.** This command installs our local dummy package, fixing the "Cannot find module" error.

    **Note:** The path to the `dummy-clipboard` directory must be correct. The command below assumes that `my-openclaw-app` and `openclaw-android-fix` are in the same parent directory (e.g., both are in `~`). Adjust the path if your directory structure is different.

    ```bash
    npm install ../openclaw-android-fix/dummy-clipboard
    ```

6.  **Patch the Logger File.** This is the crucial step to fix the permission error. You need to edit the `openclaw` source code to change the hardcoded log directory.
    *   **Open the file:** `~/my-openclaw-app/node_modules/openclaw/dist/logging/logger.js`
    *   **Find this line:**
        ```javascript
        export const DEFAULT_LOG_DIR = "/tmp/openclaw";
        ```
    *   **And change it to this:**
        ```javascript
        export const DEFAULT_LOG_DIR = path.join(os.homedir(), ".openclaw", "logs");
        ```
    *   **You also need to add the `os` import.** At the top of the file, add this line:
        ```javascript
        import os from "node:os";
        ```

7.  **Run `openclaw`!** The application should now be fully functional. You can run it by using the path to the executable in your `node_modules` folder.

    ```bash
    ./node_modules/.bin/openclaw onboard
    ```

8.  **(Optional) Create an alias.** To make it easier to run, you can add an alias to your shell's configuration file (e.g., `~/.zshrc` or `~/.bashrc`).

    ```bash
    # Make sure to use the absolute path to your installation
    alias openclaw='~/my-openclaw-app/node_modules/.bin/openclaw'
    ```

    Reload your shell (`source ~/.zshrc`) and you can use `openclaw` from anywhere.

---

## Troubleshooting History

This section logs the steps taken to diagnose and solve the `openclaw` installation issue.

1.  **Initial Error:** The process started with the `Cannot find module '@mariozechner/clipboard-android-arm64'` error when `openclaw` was run.
2.  **Investigation:** We determined that `@mariozechner/clipboard` is a library that uses platform-specific native binaries. We used `google_web_search` to find the library's documentation and confirmed it does not support the Android platform.
3.  **Failed Global Fixes:** Several attempts were made to fix the global `npm` installation, but all failed with a persistent `ENOTEMPTY: directory not empty` error.
4.  **Manual Cleanup:** Due to the unrecoverable state of the global installation, the only solution was to instruct the user to manually delete the directory with `rm -rf /data/data/com.termux/files/usr/lib/node_modules/openclaw`.
5.  **Local Workaround (Part 1):** With the global installation gone, we pivoted to a local, self-contained solution. We created a "dummy" package to satisfy the missing module requirement.
6.  **Success & Packaging:** The dummy package was installed locally, and the "Cannot find module" error was resolved. The fix was packaged into the `openclaw-android-fix` directory.
7.  **Broken Symlink:** After packaging the fix, we discovered the symbolic link created by `npm` was broken. The link was repaired by re-running `npm install` with the correct path to the dummy package.
8.  **Second Error (Permission Denied):** After fixing the module issue, a new error appeared: `EACCES: permission denied, mkdir '/tmp/openclaw'`.
9.  **Final Fix (Source Code Patch):** We diagnosed this as a hardcoded directory path in the `openclaw` source code. We located the file (`dist/logging/logger.js`) and patched it to use a writable directory in the user's home folder instead of `/tmp`. This resolved the final issue.
