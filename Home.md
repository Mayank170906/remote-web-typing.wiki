# Welcome to the Remote Web Typing Wiki!

**Remote Web Typing** is a simple Flask web application that allows you to remotely type text on your computer from any device (like a phone or tablet) on the same network.

This is particularly useful for situations where you need to transfer text from a device to a computer without a direct copy-paste mechanism, such as during online exams, working with virtual machines, or in other restricted environments.

## 🌟 Key Features

* **Web-Based Interface**: Accessible from any device (phone, tablet, another computer) on the same local network.
* **Live Clipboard Viewer**: Displays the current content of the server's clipboard on the web page, updating in real-time.
* **Remote Typing**: Send text from the web interface to have it automatically typed out on the server machine.
* **Adjustable Speed**: Control the typing speed (Fast, Normal, Slow) to suit different applications.
* **Cancel Functionality**: Immediately stop an ongoing typing job with a single click.

---

## ⚠️ Important Security Warning

> This application is designed for use on a **trusted private network only**.
>
> It binds to `0.0.0.0`, making it accessible to any device on your network. **There is no authentication.**
>
> **Anyone on your network can view your clipboard and make your computer type.**
>
> Do not expose this application to the internet or run it on an untrusted network (like public Wi-Fi).

---

## ⚙️ How It Works

1.  A **Flask** web server runs on the host machine, serving a simple, self-contained HTML page.
2.  A background thread continuously monitors the host's clipboard using **pyperclip**. Any new copied text is sent to the web interface.
3.  When you submit text through the web form, a new thread is started to handle the typing job.
4.  This thread uses **pyautogui** to simulate individual keystrokes on the host machine, effectively "typing" out the text you sent.
5.  A short delay before typing begins gives you time to focus the cursor on the desired input field (e.g., a text editor, a browser search bar, etc.).