# 🧪 Lab Instructions — 2.4 Creating, Moving and Deleting Files

---

>💬 **Tip:** Paste this study guide into ChatGPT and ask for **more instructions** by specifying:  
>- “Provide step-by-step lab instructions for this objective.”  
>- “Include which Linux distro to use (Debian/Ubuntu or RHEL/Fedora).”  
>- “Show examples of installing, verifying, and managing desktop and server applications.”  
>- “Include minimal command-line practice for package management and development tools.”  
>- “Focus only on what is most important for passing the LPI Linux Essentials exam.”  

>This will prompt ChatGPT to give **practical, exam-focused lab steps** for each section.

---

## 1️⃣ Create a Safe Practice Area
- Go to your home directory: `cd ~`
- Make a lab folder: `mkdir lab_24`
- Enter it: `cd lab_24`

## 2️⃣ Create Files and Directories
- Create files: `touch file1.txt file2.txt file3.txt`
- Create directories: `mkdir dirA dirB`
- Verify: `ls -l`

## 3️⃣ Case Sensitivity Check
- Create similar names: `touch Test.txt test.txt`
- View results: `ls`
- Note: Linux treats both as different files

## 4️⃣ Moving & Renaming Files
- Move file1 into dirA: `mv file1.txt dirA/`
- Rename file2: `mv file2.txt notes.txt`
- Move and rename file3 into dirB: `mv file3.txt dirB/report.txt`

## 5️⃣ Copying Files & Directories
- Copy notes.txt into dirA: `cp notes.txt dirA/`
- Copy dirA recursively: `cp -r dirA dirA_backup`
- Verify: `ls -R`

## 6️⃣ Simple Globbing Practice
- Create additional test files: `touch a1 a2 a3 b1 b2 demo.txt`
- List files beginning with “a”: `ls a*`
- Remove files beginning with “b”: `rm b*`
- Remove all .txt: `rm *.txt`  (be cautious)

## 7️⃣ Deleting Files & Directories
- Remove a single file: `rm a1`
- Remove non-empty directory (recursive): `rm -r dirA_backup`
- Remove empty directory: `rmdir dirB`
- Try removing a non-empty dir to see the error: `rmdir dirA`

## 8️⃣ Cleanup
- Return home: `cd ~`
- Remove all lab content: `rm -r lab_24`

✔️ This lab covers creation, moving, copying, case sensitivity, globbing, and deletion—exactly what 2.4 requires.
