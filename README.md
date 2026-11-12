<div align="center">

# 🗨️ LAN Messaging System

**A local-network chat system: a Windows Service acts as the message server and a WPF desktop app acts as the client.**

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Service](https://img.shields.io/badge/Windows%20Service-.NET%20Framework%204.7.2-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow?style=for-the-badge)

</div>

---

## 📖 Overview

The goal of this project is a simple chat system for computers on the same LAN. A **Windows Service** runs in the background as the central server and routes messages between users. A **WPF client** lets each user connect with a username and send messages to other users.

> Built for the **Windows Desktop Programming** course.

## 🧩 Architecture

```mermaid
flowchart LR
    A["💻 ChatClientApp<br/>(WPF)"] -- "MSG|sender|receiver|body" --> S["🖥️ Lan Messaging System<br/>(Windows Service)"]
    S -- "MSG / ACK" --> A
    B["💻 ChatClientApp<br/>(WPF)"] <--> S
```

| Project | Type | Framework | Purpose |
|---|---|---|---|
| `ChatClientApp` | WPF desktop app | .NET 8 | User interface and TCP client |
| `Lan Messaging System` | Windows Service | .NET Framework 4.7.2 | Background message server |

## 📨 Message Protocol

Messages are plain text lines sent over TCP, with fields separated by `|`:

```text
TYPE|SENDER|RECEIVER|BODY
```

| Type | Direction | Meaning |
|---|---|---|
| `MSG` | client ⇄ server | A chat message from `SENDER` to `RECEIVER` |
| `ACK` | server → client | Acknowledgement |

## 🚧 Current Status

| Component | Status |
|---|---|
| Client networking (`ChatClient`): connect, send, background listener, disconnect, events for the UI | ✅ Done |
| Message protocol parsing on the client | ✅ Done |
| WPF user interface | 🚧 Not started (empty window) |
| Windows Service server logic | 🚧 Scaffold only (`OnStart` / `OnStop` are empty) |

## 🚀 Getting Started

### Prerequisites

- Windows 10/11
- [Visual Studio 2022+](https://visualstudio.microsoft.com/) with the **.NET desktop development** workload
- .NET 8 SDK and .NET Framework 4.7.2 developer pack

### Build

1. Clone the repository:
   ```bash
   git clone https://github.com/Happytyagi1/Windows-Desktop-Programming-Project.git
   ```
2. Open `Lan Messaging System.slnx` (server) or `ChatClientApp/ChatClientApp.sln` (client) in Visual Studio.
3. Select **Build → Build Solution**.

### Using the client library

The `ChatClient` class exposes events so a UI can react to the network:

```csharp
var client = new ChatClient();
client.MessageReceived += (sender, receiver, body) => { /* show message */ };
client.ErrorOccurred   += error => { /* show error */ };
client.Disconnected    += () => { /* update UI */ };

client.Connect("192.168.1.10", 5000, "alice");
client.SendChatMessage("bob", "Hi Bob!");
client.Disconnect();
```

## 📁 Project Structure

```
.
├── Lan Messaging System.slnx
├── Lan Messaging System/        # Windows Service (server)
│   ├── Program.cs               # Service entry point
│   └── Service1.cs              # OnStart / OnStop
└── ChatClientApp/               # WPF client
    ├── MainWindow.xaml          # UI
    └── Networking/
        └── ChatClient.cs        # TCP client, protocol, events
```

<div align="center">

Made with ❤️ by **Happy Tyagi** and [**Nate Neal**](https://github.com/Nate-Neal)

</div>
