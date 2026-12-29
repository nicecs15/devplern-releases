# DevPlern

**Code. Chill. Create.**

พื้นที่ทำงานของนักพัฒนาบน Windows ที่เริ่มจาก terminal รวม Command Prompt, PowerShell, Git Bash และ WSL ของทุกโปรเจกต์ไว้ในหน้าต่างเดียว

A developer workspace for Windows that starts from the terminal and keeps the Command Prompt, PowerShell, Git Bash and WSL of all your projects in one window.

**[ดาวน์โหลด / Download DevPlern-Setup.exe](https://github.com/nicecs15/devplern-releases/releases/latest/download/DevPlern-Setup.exe)** · [ทุกรุ่น / All versions](https://github.com/nicecs15/devplern-releases/releases) · [เว็บไซต์ / Website](https://devplern.pages.dev)

ฟรี ใช้กับ Windows 10 และ 11 / Free, for Windows 10 and 11

![หน้าไฟล์ที่แก้ใน DevPlern: ของเดิมข้างของใหม่ พร้อมคอมเมนต์ที่จะส่งให้ผู้ช่วย](images/devplern-th.png)

## ไทย

**ทุกโปรเจกต์ในหน้าต่างเดียว**

- แผงงานรวม terminal ของทุกโฟลเดอร์ ตั้งชื่อได้ ปิดแล้วเปิดใหม่ชื่อและแชท Claude Code ล่าสุดกลับมา
- หน้าภาพรวม (Ctrl+Shift+L) บอกว่า terminal ไหนทำงานอยู่ ไหนว่าง และไหนรอคุณ พิมพ์ถึง Claude Code ได้จากตรงนั้น ถ้ายังทำงานอยู่ข้อความจะต่อคิวให้
- แจ้งเมื่อคำสั่งนานๆ เสร็จ หรือ Claude Code รอคำตอบ

**ตรวจงานที่ AI เขียนก่อนรวม** (Ctrl+Shift+G)

- คอมเมนต์บนบรรทัดที่แก้ แล้วส่งทั้งหมดให้ Claude Code หรือผู้ช่วยตัวอื่นในข้อความเดียว
- โค้ดมีสีตามภาษา ดูของเดิมกับของใหม่ข้างกันได้ และแก้เล็กน้อยได้ตรงนั้นเลย
- ย้อนเฉพาะส่วนที่ไม่ชอบ เปลี่ยนใจก็เอากลับมาได้ ถ้าย้อนทั้งไฟล์ ฉบับที่แก้ไว้จะไปอยู่ในถังขยะ
- แยกงานเป็น branch ในโฟลเดอร์ของตัวเอง (git worktree) ให้ผู้ช่วยหลายตัวทำพร้อมกันโดยไม่ชนกัน แต่ละงานมีพอร์ตของตัวเองในตัวแปร `PORT`
- ดูงานที่แยกไว้ทั้งงานแล้วรวมกลับ ถ้าแก้ชนกันจะไม่มีอะไรเปลี่ยน หรือเปิดหน้า Pull Request ของ GitHub, GitLab หรือ Bitbucket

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

![Changed files in DevPlern: the old beside the new, with a comment to send to an assistant](images/devplern-en.png)

**Every project in one window**

- A task panel with the terminals of every folder. Names, and the last Claude Code chat of each terminal, come back after a restart
- An overview (Ctrl+Shift+L) of which terminals are working, which are free and which wait for you. Write to Claude Code from there; while it is busy, your message waits in a queue
- Tells you when a long command ends or Claude Code waits for an answer

**Review what AI wrote before you merge it** (Ctrl+Shift+G)

- Comment on changed lines, then send all comments to Claude Code or another assistant in one message
- See code in colour, the old and the new side by side, and make small changes right there
- Undo only the part you do not like, and bring it back if you change your mind. If you undo a whole file, the changed version goes to the Recycle Bin
- Give each task a branch in a folder of its own (git worktree), so that several assistants can work at once without getting in each other's way. Each task gets a port of its own in the variable `PORT`
- Look at a separate task as a whole and merge it back. If the changes collide, nothing is touched. Or open the pull request page of GitHub, GitLab or Bitbucket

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
