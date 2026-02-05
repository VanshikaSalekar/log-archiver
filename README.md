# 📦 Log Archive CLI Tool

A simple command-line tool to automatically archive log files by compressing them into `.tar.gz` format and storing them in a separate directory. This tool helps keep systems clean while preserving logs for future reference.

🔗 **Project Page:** [https://roadmap.sh/projects/log-archive-tool](https://roadmap.sh/projects/log-archive-tool)

🔗 **GitHub Repository:** [https://github.com/VanshikaSalekar/log-archiver.git](https://github.com/YourUsername/log-archiver)

## 🚀 Features

- Accepts any log directory as input
- Compresses logs into `.tar.gz` archives
- Stores archives in a dedicated folder
- Maintains an archive history log
- Works as a CLI tool
- Can be automated using cron (scheduler)
- Works on macOS and Linux

## 🛠️ Tech Stack

- **Bash Shell Scripting**
- **Unix/Linux Commands:** `tar`, `date`, `mkdir`
- **Cron** (for automation)

## 📂 Project Structure
```
log-archiver/
├── log-archive.sh      # Main script
├── archives/           # Compressed log archives
├── archive.log         # Archive history log
└── README.md           # Documentation
```

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/VanshikaSalekar/log-archiver.git
cd log-archiver
```

**Or create from scratch:**
```bash
mkdir log-archiver
cd log-archiver
```

### 2️⃣ Create the Script File
```bash
nano log-archive.sh
```

Paste the script code and save it.

### 3️⃣ Make Script Executable
```bash
chmod +x log-archive.sh
```

## ▶️ Usage

### Basic Command
```bash
./log-archive.sh <log-directory>
```

### Examples
```bash
./log-archive.sh /var/log
```

or
```bash
./log-archive.sh mylogs
```

## 📦 Output Example

### Archive File
```
archives/logs_archive_20240205_113210.tar.gz
```

### Log File (`archive.log`)
```
[Thu Feb 5 11:32:10 IST 2026] Archive created: logs_archive_20240205_113210.tar.gz
```

## ⏰ Automation with Cron (macOS/Linux)

### Open cron editor:
```bash
crontab -e
```

### Run the tool every day at midnight:
```bash
0 0 * * * /path/to/log-archiver/log-archive.sh /var/log
```

### Check cron jobs:
```bash
crontab -l
```

## 💡 Advanced Improvements (Future Scope)

- Delete old logs after archiving
- Keep only last N archives
- Email notifications
- Upload archives to cloud (AWS S3, Google Drive)
- Remote server backup using SCP/RSYNC
- CLI flags (e.g., `--days`, `--size`, `--dir`)
- Config file support

## 📌 Real-World Use Case

This tool simulates real DevOps log management workflows where:

- Servers generate large log files daily
- Logs must be archived to save disk space
- Automation is required to avoid manual work

## 👨‍💻 Author

**Developed by:** Vanshika Salekar  
**Role:** Web Developer / DevOps Learner

## 📜 License

This project is open-source and free to use for educational purposes.

---

⭐ **If you like this project, give it a star on GitHub!**
