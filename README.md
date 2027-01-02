# DevPlern

**Code. Chill. Create.**

พื้นที่ทำงานของนักพัฒนาบน Windows ที่เริ่มจาก terminal รวม Command Prompt, PowerShell, Git Bash และ WSL ของทุกโปรเจกต์ไว้ในหน้าต่างเดียว

A developer workspace for Windows that starts from the terminal and keeps the Command Prompt, PowerShell, Git Bash and WSL of all your projects in one window.

**[ดาวน์โหลด / Download DevPlern-Setup.exe](https://github.com/nicecs15/devplern-releases/releases/latest/download/DevPlern-Setup.exe)** · [ทุกรุ่น / All versions](https://github.com/nicecs15/devplern-releases/releases) · [เว็บไซต์ / Website](https://devplern.pages.dev)

ฟรี ใช้กับ Windows 10 และ 11 / Free, for Windows 10 and 11

![กระดานงานใน DevPlern: งานที่รอคุณ กำลังทำ ยังไม่เริ่ม และเสร็จแล้ว พร้อมขั้นของแต่ละงาน](images/board-th.png)

## ไทย

**ทุกโปรเจกต์ในหน้าต่างเดียว**

- แผงงานรวม terminal ของทุกโฟลเดอร์ ตั้งชื่อได้ ปิดแล้วเปิดใหม่ชื่อและแชท Claude Code ล่าสุดกลับมา
- หน้าภาพรวม (Ctrl+Shift+L) บอกว่า terminal ไหนทำงานอยู่ ไหนว่าง และไหนรอคุณ พิมพ์ถึง Claude Code ได้จากตรงนั้น ถ้ายังทำงานอยู่ข้อความจะต่อคิวให้
- แจ้งเมื่อคำสั่งนานๆ เสร็จ หรือ Claude Code รอคำตอบ

**สั่งงานผู้ช่วยจากกระดานเดียว** (Ctrl+Shift+L แล้วเลือก "งาน")

- จดงาน เลือกผู้ช่วยที่มีในเครื่อง แล้วสั่งเริ่ม กระดานบอกว่าแต่ละงานอยู่ขั้นไหน ตั้งแต่แผน ลงมือ ตรวจ commit push จนถึงรวม งานที่รอคุณอยู่บนสุด
- Claude Code รับงานไปทำได้เลย หรือให้เสนอแผนก่อนก็ได้ ส่วน Codex, Gemini และตัวอื่น กดปุ่มเดียวเพื่อวางงานใน terminal
- แตกงานใหญ่เป็นงานย่อย ผู้ช่วยอ่านโค้ดแล้วเสนอ คุณเลือกและแก้ก่อนลงกระดาน
- หน้าโปรเจกต์รวมคำสั่งใน CLAUDE.md, AGENTS.md และ GEMINI.md สกิล และสรุปงานที่เก็บเป็นไฟล์ .md
- DevPlern ไม่ push ไม่รวม และไม่ลบอะไรเอง คุณเป็นคนกดทุกครั้ง

![เลือกงานย่อยที่ผู้ช่วยเสนอ แก้ชื่อและรายละเอียดได้ก่อนเพิ่มลงกระดาน](images/split-th.png)

**เส้นงานใต้ terminal** (ตั้งแต่ 0.8.0)

- บอกว่างานใน terminal ที่เปิดอยู่ถึงขั้นไหน งานจากกระดานใช้ขั้นของงานนั้น โปรเจกต์อื่นดูจาก git ว่าแก้ commit หรือ push แล้วหรือยัง เมื่อถึงตาคุณจะมีปุ่มไปขั้นต่อไป
- แมว หมา หรือเป็ดวิ่งเมื่อมีอะไรทำงานอยู่ ยกขาเรียกเมื่อรอคุณตอบ ดีใจเมื่อ push ครบ และหลับเมื่อว่าง เลือกตัวหรือปิดได้ในการตั้งค่า > หน้าตา

![เส้นงานสามแบบ: แมววิ่งตอนกำลังทำงาน หมายกขาเรียกตอนรอคำตอบ เป็ดดีใจตอน push ครบแล้ว](images/trail-th.png)

**ตรวจงานที่ AI เขียนก่อนรวม** (Ctrl+Shift+G)

- คอมเมนต์บนบรรทัดที่แก้ แล้วส่งทั้งหมดให้ Claude Code หรือผู้ช่วยตัวอื่นในข้อความเดียว
- โค้ดมีสีตามภาษา ดูของเดิมกับของใหม่ข้างกันได้ และแก้เล็กน้อยได้ตรงนั้นเลย
- ย้อนเฉพาะส่วนที่ไม่ชอบ เปลี่ยนใจก็เอากลับมาได้ ถ้าย้อนทั้งไฟล์ ฉบับที่แก้ไว้จะไปอยู่ในถังขยะ
- แยกงานเป็น branch ในโฟลเดอร์ของตัวเอง (git worktree) ให้ผู้ช่วยหลายตัวทำพร้อมกันโดยไม่ชนกัน แต่ละงานมีพอร์ตของตัวเองในตัวแปร `PORT`
- ดูงานที่แยกไว้ทั้งงานแล้วรวมกลับ ถ้าแก้ชนกันจะไม่มีอะไรเปลี่ยน หรือเปิดหน้า Pull Request ของ GitHub, GitLab หรือ Bitbucket

![หน้าไฟล์ที่แก้ใน DevPlern: ของเดิมข้างของใหม่ พร้อมคอมเมนต์ที่จะส่งให้ผู้ช่วย](images/devplern-th.png)

**ใช้ทุกวัน**

- ค้นหาชื่อไฟล์และข้อความทั้งโฟลเดอร์ แล้วเปิดตรงบรรทัดนั้นในโปรแกรมแก้โค้ดที่คุณใช้ (Ctrl+Shift+H)
- รวม error จาก build และเทสต์ไว้ในรายการเดียว คลิกแล้วไปที่บรรทัดนั้น หรือส่งให้ผู้ช่วยแก้ (Ctrl+Shift+X)
- รันคำสั่งของโปรเจกต์ (npm, Go, Cargo, .NET, docker compose ฯลฯ) ด้วย Ctrl+Shift+R
- คัดลอกผลลัพธ์ของคำสั่งล่าสุดด้วย Ctrl+Shift+O และเปิด terminal ที่เพิ่งปิดกลับมาด้วย Ctrl+Shift+Z
- หน้าจอภาษาไทยและอังกฤษ แสดงภาษาไทยใน terminal ได้ถูกต้อง
- ห้าธีม (ทะเล ลากูน เสจ กลางคืน ชายหาด) หรือเปลี่ยนตามโหมดของ Windows

**ความเป็นส่วนตัว:** ไม่เก็บสถิติ ต่ออินเทอร์เน็ตเฉพาะตอนเช็กและดาวน์โหลดรุ่นใหม่จาก devplern.pages.dev หรือหน้านี้ถ้าเว็บใช้ไม่ได้ (ปิดได้)

**วิธีใช้:** ดาวน์โหลด `DevPlern-Setup.exe` เปิดแล้วกดติดตั้ง ไม่ต้องใช้สิทธิ์ผู้ดูแล จากนั้นเปิดได้จากเมนู Start ใช้ได้กับ Windows 10/11 64 บิต ที่มี WebView2 (Windows 11 มีมาให้แล้ว) เมื่อมีรุ่นใหม่ โปรแกรมจะแจ้งและอัปเดตให้ได้

**Windows เตือนว่าไม่รู้จักผู้เผยแพร่:** โปรแกรมยังไม่มีใบรับรองของ Windows ตรวจได้ว่าไฟล์ตรงกับที่เผยแพร่ โดยเทียบผลของคำสั่งนี้กับ `SHA256SUMS.txt` ของรุ่นนั้น

```
certutil -hashfile DevPlern-Setup.exe SHA256
```

## English

![The task board of DevPlern: tasks waiting for you, in progress, not started and done, with the steps of each](images/board-en.png)

**Every project in one window**

- A task panel with the terminals of every folder. Names, and the last Claude Code chat of each terminal, come back after a restart
- An overview (Ctrl+Shift+L) of which terminals are working, which are free and which wait for you. Write to Claude Code from there; while it is busy, your message waits in a queue
- Tells you when a long command ends or Claude Code waits for an answer

**Hand out work from one board** (Ctrl+Shift+L, then "Tasks")

- Write a task down, pick an assistant you have and start it. The board shows the step each task is on: plan, work, review, commit, push or merge. What waits for you is at the top
- Claude Code takes a task straight away, or proposes a plan first. For Codex, Gemini and others, one button pastes the task into the terminal
- Split big work into smaller tasks: an assistant reads the code and proposes them, you choose and change them before they go on the board
- The project page has the instructions in CLAUDE.md, AGENTS.md and GEMINI.md, the skills, and the summaries of tasks kept as .md files
- DevPlern never pushes, merges or deletes by itself: you press the button each time

![Choosing the smaller tasks an assistant proposed; names and details can be changed first](images/split-en.png)

**The trail under the terminal** (since 0.8.0)

- Shows how far the work in the open terminal is. A task from the board brings its own steps; any other project is read from git: changed, committed or pushed. When it is your turn, a button takes you to the next step
- A cat, dog or duck runs while something works, raises a paw when an answer from you is needed, cheers when everything is pushed and sleeps when nothing goes on. Choose one, or none, in Settings > Look

![Three trails: the cat runs while work goes on, the dog raises a paw for an answer, the duck cheers when everything is pushed](images/trail-en.png)

**Review what AI wrote before you merge it** (Ctrl+Shift+G)

- Comment on changed lines, then send all comments to Claude Code or another assistant in one message
- See code in colour, the old and the new side by side, and make small changes right there
- Undo only the part you do not like, and bring it back if you change your mind. If you undo a whole file, the changed version goes to the Recycle Bin
- Give each task a branch in a folder of its own (git worktree), so that several assistants can work at once without getting in each other's way. Each task gets a port of its own in the variable `PORT`
- Look at a separate task as a whole and merge it back. If the changes collide, nothing is touched. Or open the pull request page of GitHub, GitLab or Bitbucket

![Changed files in DevPlern: the old beside the new, with a comment to send to an assistant](images/devplern-en.png)

**Every day**

- Search file names and text in the whole folder, and open the very line in the code editor you already use (Ctrl+Shift+H)
- The errors of builds and tests in one list: go to the line, or ask an assistant to fix them (Ctrl+Shift+X)
- Run the commands of a project (npm, Go, Cargo, .NET, docker compose and more) with Ctrl+Shift+R
- Copy the output of the last command with Ctrl+Shift+O, reopen a closed terminal with Ctrl+Shift+Z
- In Thai and English, with Thai text shown correctly in the terminal
- Five themes (Sea, Lagoon, Sage, Night, Shore), or one that follows the mode of Windows

**Privacy:** it collects no statistics. It uses the internet only to look for and download new versions from devplern.pages.dev, or this page if that is down (can be turned off).

**How to use it:** download `DevPlern-Setup.exe`, open it and press Install. No administrator is needed. From then on, open DevPlern from the Start menu. It needs 64-bit Windows 10 or 11 with WebView2 (part of Windows 11). DevPlern tells you about new versions and can update itself. `devplern.exe` is the same file under the name its updates use.

**Windows warns about an unknown publisher:** the program has no Windows certificate yet. To check that your file is the published one, compare the result of the command above with `SHA256SUMS.txt` of that version.
