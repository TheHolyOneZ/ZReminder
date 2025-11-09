# ZReminder
A **hybrid, modular, and fully interactive Discord reminder ecosystem** — what began as a simple `!remind` command has evolved into a complete reminder empire. Built for Discord bots using `discord.py`, TheZs Reminder System turns time management into a seamless, visual, and deeply configurable experience.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# 🕐 TheZs Reminder System

A **hybrid, modular, and fully interactive Discord reminder ecosystem** — what began as a simple `!remind` command has evolved into a complete reminder empire. Built for Discord bots using `discord.py`, TheZs Reminder System turns time management into a seamless, visual, and deeply configurable experience.

---

## ⚙️ Overview

This system is a **hybrid command cog**, meaning it supports both prefix and slash (`/`) commands. It requires no extra setup — simply drag the cog into your bot's extensions folder and load it.

**Core Highlights:**

* Full interactive UI: modals, dropdowns, buttons, embeds
* Smart time parser (natural input: `in 2h`, `tomorrow 6pm`, `2025-12-25 14:00`)
* Per-server admin control system with roles, channels, and limits
* Persistent data storage (user, guild, and history)
* Statistics, analytics, and export system
* Fully ephemeral UI operations — clutter-free user experience

---

## 🚀 Getting Started

### Step 1: Open the Control Panel

Use the hybrid command:

```
/zremind
```

Or prefix alternative (if configured):

```
!zremind
```

This opens the **Reminder Control Panel**, a persistent interactive embed for managing all reminders.

---

## 🧭 The User Interface

### 🏠 Main Control Panel (`⏰ ZReminder Control Panel`)

**Embed Fields:**

* **📊 Quick Stats:** Active, recurring, one-time, paused, completed counts
* **🎯 Priority Breakdown:** Visual color-coded priorities
* **⭐️ Next Reminder:** Nearest scheduled reminder with timestamp
* **📊 Your Usage:** Displays server-imposed limits

**Available Buttons:**

| Button            | Function                                      |
| ----------------- | --------------------------------------------- |
| ➕ **Create**      | Opens modal to create a new reminder          |
| 📋 **List**       | View and manage all active reminders          |
| 📜 **History**    | Shows a chronological log of reminder actions |
| 📊 **Stats**      | Opens detailed analytics embed                |
| 📂 **Categories** | View and manage personal categories           |
| 💾 **Export**     | Download all reminders as `.json` backup      |
| ❓ **Help**        | Explains current panel and usage              |

---

## 🧱 Creating Reminders

Triggered by pressing **➕ Create** on the main panel.

### 📋 Modal: `AdvancedReminderModal`

Fields:

| Field                    | Description                                         |
| ------------------------ | --------------------------------------------------- |
| **Reminder Message**     | What to remind you about                            |
| **Time (Your Timezone)** | Natural text time (`in 2h`, `tomorrow 18:00`, etc.) |
| **Priority (1-4)**       | Low → Urgent, affects color and icon                |
| **Category**             | Organize by keyword (work, study, etc.)             |
| **Recurring**            | `once`, `daily`, `weekly`, `monthly`                |

### 🕒 Supported Time Inputs

TheZs Reminder System includes an advanced **natural language time parser**, allowing flexible human-friendly inputs. Examples of valid formats:

| Example Input      | Description                             |
| ------------------ | --------------------------------------- |
| `in 30s`           | 30 seconds from now                     |
| `in 5m`            | 5 minutes from now                      |
| `in 2h`            | 2 hours from now                        |
| `in 3d`            | 3 days from now                         |
| `in 1w`            | 1 week from now                         |
| `tomorrow`         | Same time, next day                     |
| `tomorrow 18:00`   | Tomorrow at 6:00 PM                     |
| `next monday`      | The next Monday after today             |
| `2025-12-25 14:00` | Specific date and time                  |
| `23:45`            | Today at 11:45 PM (or tomorrow if past) |

If an invalid time string is entered, the modal displays helpful examples automatically.

After submission, a **destination selection embed** appears:

* Dropdown to choose a channel if multiple are configured
* Otherwise prompts to reply with channel mention, ID, or name

**Confirmation Embed:**
Displays summary (message, time, channel, type, priority, category, ID).

---

## 📋 Managing Reminders

Access via **List** button.

### 📋 Embed: `Your Active Reminders`

Shows 5 reminders per page, with:

* Title = priority + type emoji (`🔄` recurring, `⏱️` one-time)
* Time (absolute + relative)
* Category, ID, paused state

**UI Components:**

* Dropdown (row 2): Select reminder for management
* Category Filter (row 0): Filter reminders by category
* Page Selector (row 1): Navigate pages

**Available Buttons:**

| Button                       | Action                                               |
| ---------------------------- | ---------------------------------------------------- |
| ✏️ **Edit**                  | Opens modal to modify message/time/priority/category |
| 🗑️ **Delete**               | Deletes selected reminder                            |
| 😴 **Snooze**                | Delay reminder by input duration (modal)             |
| ⏸ **Pause** / ▶️ **Unpause** | Temporarily disable or re-enable reminder            |
| ◀️ **Back**                  | Return to main panel                                 |
| ❓ **Help**                   | Context help for this page                           |

---

## 📜 Reminder History

Access via **History** button.

### Embed: `Reminder History`

Displays your last 1000 actions with emojis and timestamps.

Actions include:

* ✅ Completed
* 😴 Snoozed
* ❌ Missed
* 🗑️ Deleted
* ➕ Created
* ✏️ Edited
* ⏸ Paused
* ▶️ Unpaused

**Buttons:**

| Button                | Action                      |
| --------------------- | --------------------------- |
| 🗑️ **Clear History** | Deletes all history entries |
| ◀️ **Back**           | Returns to main panel       |
| ❓ **Help**            | Shows explanation           |

---

## 📊 Statistics & Analytics

Access via **Stats** button.

### Embed: `Detailed Statistics & Analytics`

Sections:

* **Overview:** Total created, completed, missed, snoozed, deleted
* **Performance:** Active counts, completion rate
* **Categories:** Distribution across user categories

**Purpose:** Track your productivity trends over time.

---

## 📂 Category Management

Access via **Categories** button.

### Embed: `Category Management`

Displays current categories, usage counts, and a short description.

**Buttons:**

| Button        | Action                                    |
| ------------- | ----------------------------------------- |
| ⚙️ **Manage** | Opens modal to add/remove/list categories |
| ◀️ **Back**   | Return to main panel                      |
| ❓ **Help**    | Category-specific help                    |

**Modal:** `ManageCategoriesModal`

* `Action:` add / remove / list
* `Category Name:` name to modify or list

---

## 🧠 Additional Features

### 🔄 Snooze Modal

Postpone a reminder by entering a relative duration (e.g., `30m`, `1h`, `2d`).

### ⏸ Pause / ▶️ Unpause System

Temporarily disables a reminder without deleting it.

### 💾 Export Button

Exports user reminder data as a `.json` file.

---

## 🛠️ Admin Control Panel

Command: `/zreminder-admin`
For admins or managers (defined via configuration).

### Embed: `ZReminder Admin Control Panel`

Displays:

* Role Configuration (User + Manager roles)
* Channel Configuration (command + destination channels)
* Reminder Limits (per user)
* Server Statistics (reminder totals)

**Navigation Buttons:**

| Button          | Section                         |
| --------------- | ------------------------------- |
| 👥 **Roles**    | Configure user/manager roles    |
| 📍 **Channels** | Restrict usage and destinations |
| ⚡ **Limits**    | Set per-user reminder caps      |
| 📊 **Stats**    | View global statistics          |
| 🔄 **Reset**    | Reset all guild configuration   |

**Subsections include modals:**

* `SetUserRoleModal`
* `SetManagerRoleModal`
* `SetCommandChannelsModal`
* `SetDestinationChannelsModal`
* `SetLimitsModal`

Each section dynamically updates the embed with new configuration details.

---

## 📈 Server Analytics (Admin)

### Embed: `Detailed Server Statistics`

Fields include:

* Total and active users
* Active, recurring, and one-time reminders
* Completion rates and daily completions
* Average reminders per user

---

## 🧩 Hybrid Command Integration

The cog supports both **slash** and **prefix** commands. Core commands:

```
/zremind – Open personal reminder panel
/zreminder-admin – Admin control panel
```

Both commands open persistent interactive embeds controlled via Discord's UI.

---

## 🧾 Summary

| Feature              | Description                         |
| -------------------- | ----------------------------------- |
| Hybrid Command       | Works with slash or prefix          |
| Full UI System       | Modals, dropdowns, buttons, embeds  |
| Natural Time Parsing | Flexible language support           |
| Priority Levels      | 1–4 with emojis                     |
| Recurrence           | once/daily/weekly/monthly           |
| Categories           | Add, remove, list custom types      |
| History Tracking     | Logs all user actions               |
| Export System        | Backup as JSON                      |
| Admin Panel          | Role, channel, and limit management |
| Statistics           | User and server analytics           |

---

## 🧭 First Steps Summary

1. Use `/zremind` to open your control panel.
2. Press **Create** to make your first reminder.
3. Enter a time like `in 2h` or `tomorrow 8:00`.
4. Choose destination channel, set type and priority, confirm.
5. Manage reminders through **List** or pause/snooze/edit.
6. Explore **Stats** and **Categories** for deeper control.
7. Admins configure limits, roles, and channels via `/zreminder-admin`.

---

### The license is at the very top of the file, lines 1–134.
