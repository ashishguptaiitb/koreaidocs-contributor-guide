---
title: Shortcut to start Mintlify local build
description: Keyboard shortcut to quickly launch local docs build
sidebar_label: mint dev shortcut
---

## Keyboard shortcut to launch local docs build

Follow these steps to create a keyboard shortcut that launches the Mintlify local development server:

1. Create a batch file named `mint-local-build.bat` in your `Documents` folder.

    ![The mint-local-build.bat file in the Documents folder.](../assets/mint-kbd-shortcut1.png)

2. Open the file in a text editor and add the following lines. Replace the path with the path to your local docs repository.

    ```bat
    cd /d "C:\Users\<your-name>\Documents\GitHub\v2docs"
    cmd /k mint dev
    ```

    ![The batch file in Notepad++ with the cd and mint dev commands.](../assets/mint-kbd-shortcut2.png)

3. Save the file. Right-click the file, select **Send to**, and then select **Desktop (create shortcut)**.

    ![The Send to menu with the Desktop (create shortcut) option.](../assets/mint-kbd-shortcut3.png)

4. On the desktop, right-click the new shortcut and select **Properties**. On the **Shortcut** tab, click the **Shortcut key** box and press `Ctrl + Alt + M`. Click **OK**. You can use any other shortcut of your choice.

    ![The Shortcut key box set to Ctrl + Alt + M.](../assets/mint-kbd-shortcut4.png)

5. Press `Ctrl+Alt+M` to start the local docs build.
