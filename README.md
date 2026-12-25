# DevPlern

**Code. Chill. Create.**

พื้นที่ทำงานของนักพัฒนาบน Windows ที่เริ่มจาก terminal รวม Command Prompt, PowerShell, Git Bash และ WSL ของทุกโปรเจกต์ไว้ในหน้าต่างเดียว
A developer workspace for Windows that starts from the terminal and keeps the Command Prompt, PowerShell, Git Bash and WSL of all your projects in one window.

**[ดาวน์โหลด / Download DevPlern-Setup.exe](https://github.com/nicecs15/devplern-releases/releases/latest/download/DevPlern-Setup.exe)** · [ทุกรุ่น / All versions](https://github.com/nicecs15/devplern-releases/releases)

## ไทย

- แผงงานรวม terminal ของทุกโฟลเดอร์ ตั้งชื่อได้ ปิดแล้วเปิดใหม่ชื่อและแชท Claude Code ล่าสุดกลับมา
- รันคำสั่งของโปรเจกต์ (npm, Go, Cargo, .NET, docker compose ฯลฯ) ด้วย Ctrl+Shift+R
- แจ้งเมื่อคำสั่งนานๆ เสร็จ หรือ Claude Code รอคำตอบ
- ห้าธีม (ทะเล ลากูน เสจ กลางคืน ชายหาด) หรือเปลี่ยนตามโหมดของ Windows
- คัดลอกผลลัพธ์ของคำสั่งล่าสุดด้วย Ctrl+Shift+O และเปิด terminal ที่เพิ่งปิดกลับมาด้วย Ctrl+Shift+Z
- หน้าจอภาษาไทยและอังกฤษ แสดงภาษาไทยใน terminal ได้ถูกต้อง
- ไม่เก็บสถิติ ต่ออินเทอร์เน็ตเฉพาะตอนเช็กและดาวน์โหลดรุ่นใหม่จาก devplern.pages.dev หรือหน้านี้ถ้าเว็บใช้ไม่ได้ (ปิดได้)

**วิธีใช้:** ดาวน์โหลด `DevPlern-Setup.exe` เปิดแล้วกดติดตั้ง ไม่ต้องใช้สิทธิ์ผู้ดูแล จากนั้นเปิดได้จากเมนู Start ใช้ได้กับ Windows 10/11 64 บิต ที่มี WebView2 (Windows 11 มีมาให้แล้ว) เมื่อมีรุ่นใหม่ โปรแกรมจะแจ้งและอัปเดตให้ได้

**Windows เตือนว่าไม่รู้จักผู้เผยแพร่:** โปรแกรมยังไม่มีใบรับรองของ Windows ตรวจได้ว่าไฟล์ตรงกับที่เผยแพร่ โดยเทียบผลของคำสั่งนี้กับ `SHA256SUMS.txt` ของรุ่นนั้น

```
certutil -hashfile DevPlern-Setup.exe SHA256
```

## English

- A task panel with the terminals of every folder. Names, and the last Claude Code chat of each terminal, come back after a restart
- Run the commands of a project (npm, Go, Cargo, .NET, docker compose and more) with Ctrl+Shift+R
- Tells you when a long command ends or Claude Code waits for an answer
- Five themes (Sea, Lagoon, Sage, Night, Shore), or one that follows the mode of Windows
- Copy the output of the last command with Ctrl+Shift+O, reopen a closed terminal with Ctrl+Shift+Z
- In Thai and English, with Thai text shown correctly in the terminal
- Collects no statistics. It uses the internet only to look for and download new versions from devplern.pages.dev, or this page if that is down (can be turned off)

**How to use it:** download `DevPlern-Setup.exe`, open it and press Install. No administrator is needed. From then on, open DevPlern from the Start menu. It needs 64-bit Windows 10 or 11 with WebView2 (part of Windows 11). DevPlern tells you about new versions and can update itself. `devplern.exe` is the same file under the name its updates use.

**Windows warns about an unknown publisher:** the program has no Windows certificate yet. To check that your file is the published one, compare the result of the command above with `SHA256SUMS.txt` of that version.
