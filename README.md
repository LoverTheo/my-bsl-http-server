<div align="center">

# 🌐 BSL HTTP Server

**A low-level web server built from scratch with raw sockets**

![Language](https://img.shields.io/badge/Language-BSL-0f766e?style=for-the-badge)
![Port](https://img.shields.io/badge/Port-8080-2563eb?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-e11d48?style=for-the-badge)

</div>

---

## 📖 Project Description

This server is written in the **Bonezegei Scripting Language (BSL)** with the **BSL Socket Library**. It listens on port 8080, reads each raw HTTP request, checks the requested path, and sends back an HTML response with the matching status line and headers. Its purpose is to show how a web server works underneath web frameworks.

| Route | Status | Page |
|:---:|:---:|---|
| `/` | 🟢 200 OK | Welcome page |
| `/about` | 🟢 200 OK | Project details |
| Any other path | 🔴 404 Not Found | Custom error page |

## ⚙️ Installation and Setup

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. In the Extensions tab, install the **Bonezegei Scripting Language Formatter**.
3. Install the BSL interpreter by following the extension's guide (or the [BSL repository](https://github.com/bonezegei/Bonezegei_Scripting_Language)). On macOS or Android, use GitHub Codespaces and the Linux steps.
4. Clone this repository and open its folder.
5. Install the socket library:
   ```bash
   bzg install socket
   ```
6. Run the server from the repository root:
   ```bash
   bonezegei src/http.bzg
   ```
7. Stop it with `Ctrl+C`.

## 🚀 Usage

With the server running, open these in a browser:

- http://localhost:8080/
- http://localhost:8080/about
- http://localhost:8080/anything (shows the 404 page)

Or check the headers from a terminal (in Windows PowerShell, type `curl.exe`):

```bash
curl -i http://localhost:8080/about
```

## 📸 Screenshots

### 🏠 Home (`/`)
![Home page](documentation/home.PNG)

### ℹ️ About (`/about`)
![About page](documentation/about.PNG)

### ⚠️ 404 Not Found
![404 page](documentation/404.PNG)

### 💻 Terminal
![Terminal running the server](documentation/terminal.PNG)

## 📄 License

Released under the [MIT License](LICENSE).
