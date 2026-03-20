# Lab Report — The Quantum Widget Exploit

**Name:** Oun Vireak  
**Username:** g11-oun-vireak  
**Date:** 2026-03-20

---

## Level 2 — Testing the Script

I ran three test commands to check if the script works correctly.

- Alice bought 5 widgets — it worked and was saved to the log
- Hacker_Bob tried to buy 200 — rejected because not enough stock
- Eve tried to use -3 — rejected because it is not a valid number

The inventory dropped from 100 to 95 and only Alice's purchase was recorded in sales.log.

![Level 2](screenshot_level2.png)

---

## Level 3 — The Race Condition

I ran the bot swarm 5 times and recorded the result each time.

| Run | Inventory Left |
|-----|---------------|
| 1   | 66            |
| 2   | 68            |
| 3   | 68            |
| 4   | 82            |
| 5   | 72            |

The number was different every time and never reached 0. This is because all 50 bots ran at the same time. They all read the inventory, did the math, and wrote back their own result — overwriting each other. So the final number was always wrong. This is called a TOC-TOU race condition.

![Level 3](screenshot_level3.png)

---

## Level 4 — Fixing the Bug

I added `flock` to the script so only one bot can update the inventory at a time. After the fix, I ran the bot swarm again and the inventory reached exactly 0. The bug is fixed.

![Level 4](screenshot_level4.png)

---

## Level 5 — Partner Attack

My partner g11-loun-rotha ran their bot swarm against my script. The result was still 0 and all their purchases were recorded in my log file. The lock worked against an outside user too.

![Level 5](screenshot_level5.png)

---

## Level 6 — Secure Drop Zone

I created a script called `create_dropzone` to make a shared folder. I named the folder `vendor_reports`. I used the sticky bit so anyone can add files but nobody can delete files that belong to someone else.

The permission shown is `drwxrwxrwt` — the `t` at the end means the sticky bit is on.

![Level 6](screenshot_level6.png)

---

## Level 7 — Cleanup Script

I created a script called `cleanup` that sorts files into folders by their extension. After running it, all files were moved into the right folders: `log/`, `csv/`, and `tmp/`.

![Level 7 part 1](screenshot_level7a.png)

![Level 7 part 2](screenshot_level7b.png)

![Level 7 part 3](screenshot_level7c.png)
