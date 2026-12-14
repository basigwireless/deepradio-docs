# Lab Setup

The Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver are two separate computers, each with its own SDR. A Wi-Fi router connects them to a small local network, so files such as recordings, trained models and flowgraphs can be copied between them, and either unit can be operated remotely from a laptop. This chapter describes the network, explains how to log in with SSH, and gives step-by-step instructions for transferring files with FileZilla.

## Network overview

Figure L.1 shows the set-up. The router creates the Wi-Fi network *Deep Radio<sup>®</sup>*. The transmitter and the receiver each connect to it through a USB Wi-Fi dongle and always use the same (static) IP address, so they can always be found at the same address. A laptop can join the same network to control both units. The Wi-Fi network is only used for control and file transfer; the experiments themselves use the separate over-the-air RF link between the two SDRs.

<figure markdown>
![Deep Radio® lab network](images/lab-fig1.webp)
<figcaption>Figure L.1: Deep Radio<sup>®</sup> lab network</figcaption>
</figure>

**Network settings and login details**

| **Device**             | **IP address**           | **Username**       | **Password** | **Notes**                                 |
|:-----------------------|:-------------------------|:-------------------|:-------------|:------------------------------------------|
| Wi-Fi router           | `192.168.0.1`            | –                  | see manual  | Admin page at http://192.168.0.1          |
| Wi-Fi network          | –                        | SSID: `Deep Radio` | see manual  | Joined by both units and by laptops       |
| Deep Radio<sup>®</sup> Transmitter | `192.168.0.150` (static) | `deepradio`        | see manual  | SSH and FileZilla installed               |
| Deep Radio<sup>®</sup> Receiver    | `192.168.0.160` (static) | `deepradio`        | see manual  | Receiver SDR; SSH and FileZilla installed |
| Laptop (optional)      | automatic (DHCP)         | –                  | –            | Needs an SSH client and FileZilla         |

Both units run an SSH server, which allows remote login and secure file transfer (SFTP) on port 22, and both have the FileZilla client installed.

**Note:** the default passwords are listed in the printed manual and are shared across the lab, so they are not published here. If the router is connected to a campus or internet network, change the router admin password and the user passwords, and keep a record of the new ones with the lab equipment.

## Connecting to the network

1.  Switch on the router and wait about a minute for the Wi-Fi network to appear.

2.  Switch on the transmitter and the receiver. They join the *Deep Radio<sup>®</sup>* network automatically when they start.

3.  To use a laptop, connect it to the Wi-Fi network **Deep Radio<sup>®</sup>** with the Wi-Fi password given in the printed manual. The router gives it an address automatically.

4.  Check that each unit can be reached. On Linux or macOS open a terminal, and on Windows open Command Prompt or PowerShell, and type:

    ```bash
    $ ping 192.168.0.150
    $ ping 192.168.0.160
    ```

    A reply such as `64 bytes from 192.168.0.150: time=3.2 ms` means the unit is reachable. Press Ctrl+C to stop `ping` on Linux and macOS (on Windows it stops after four replies).

5.  To check the address of a unit from its own desktop, open a terminal on it and type `hostname -I`. The transmitter should show 192.168.0.150 and the receiver 192.168.0.160.

## Remote login with SSH

SSH (Secure Shell) opens a terminal on a remote computer over the network. All commands typed in it run on the remote unit, exactly as if they were typed on its own keyboard.

1.  Open a terminal on the laptop, or on one of the units (for example on the receiver, to log in to the transmitter).

2.  Log in to the transmitter:

    ```bash
    $ ssh deepradio@192.168.0.150
    ```

    To log in to the receiver instead, use `ssh deepradio@192.168.0.160`.

3.  The first time you connect, SSH asks whether you trust the computer: type `yes` and press Enter. This is asked only once per computer.

4.  Enter the unit password (given in the printed manual). Nothing appears on the screen while you type it; this is normal.

5.  The prompt changes to show the remote computer. Commands now run on the remote unit, for example:

    ```bash
    $ ls                      # list the files in /home/deepradio
    $ python3 fmdemod.py       # run a script on the remote unit
    ```

6.  Type `exit` to close the connection.

Programs with windows, such as Deep Radio<sup>®</sup> Forge, need a graphical connection. On Linux, connect with `ssh -X deepradio@192.168.0.150` and start the program from that terminal; its window then opens on the laptop. For regular work with graphical tools, it is simpler to sit at the unit itself.

Single files can also be copied from the command line with `scp`. For example, to copy a recording from the receiver to the transmitter, run on the receiver:

```bash
$ scp capture.dat deepradio@192.168.0.150:/home/deepradio/
```

## Transferring files with FileZilla

FileZilla is a graphical file-transfer program. It shows the files on the local computer and on the remote unit side by side, and files are copied by dragging them from one side to the other. It connects to the units with **SFTP** (SSH File Transfer Protocol), which uses the same username, password and port (22) as SSH. Figure L.2 shows the main parts of the FileZilla window.

<figure markdown>
![Parts of the FileZilla window](images/lab-fig2.webp)
<figcaption>Figure L.2: Parts of the FileZilla window</figcaption>
</figure>

-   **(1) Quickconnect bar:** the address, username, password and port of the remote unit.

-   **(2) Message log:** the progress of the connection and any errors.

-   **(3) Local site:** the files on the computer where FileZilla is running.

-   **(4) Remote site:** the files on the unit you are connected to.

-   **(5) Transfer queue:** files waiting to be copied, and the failed and successful transfers.

### Connecting with Quickconnect

1.  Open FileZilla: on the transmitter or receiver, open it from the applications menu or type `filezilla` in a terminal. On a laptop, install it from filezilla-project.org first (the free FileZilla Client).

2.  In the Quickconnect bar, enter the details of the unit you want to connect to. For the transmitter: **Host:** `sftp://192.168.0.150` **Username:** `deepradio` **Password:** the unit password **Port:** `22`

    For the receiver, use the host `sftp://192.168.0.160`. The `sftp://` prefix is important: without it, FileZilla tries plain FTP, which the units do not use, and the connection fails.

3.  Click **Quickconnect**.

4.  The first time you connect, an **Unknown host key** dialog appears. Tick **Always trust this host, add this key to the cache** and click **OK**.

5.  The message log shows *Directory listing of "/home/deepradio" successful*, and the right-hand pane (Remote site) lists the files on the unit.

### Copying files

1.  In the left-hand pane (Local site), go to the folder that contains the file, or the folder where a downloaded file should go. Double-click a folder to open it, and double-click `..` to go up one level.

2.  In the right-hand pane (Remote site), go to the matching folder on the unit in the same way.

3.  **To upload** (local to remote), drag the file from the left pane to the right pane, or right-click it and choose **Upload**.

4.  **To download** (remote to local), drag the file from the right pane to the left pane, or right-click it and choose **Download**.

5.  Several files can be selected with Ctrl+click or Shift+click, and whole folders can be dragged in the same way.

6.  Watch the transfer queue at the bottom of the window. When the transfer finishes, the file appears under **Successful transfers**. If a file with the same name already exists, FileZilla asks whether to overwrite it, rename the new file or skip it.

7.  When finished, click **Server › Disconnect** (or the disconnect icon in the toolbar).

### Saving the units in the Site Manager

Instead of typing the details each time, save both units once in the Site Manager:

1.  Click **File › Site Manager** and then **New site**. Name it *Deep Radio<sup>®</sup> Transmitter*.

2.  Set **Protocol** to *SFTP – SSH File Transfer Protocol*, **Host** to `192.168.0.150` and **Port** to `22`.

3.  Set **Logon Type** to *Normal*, **User** to `deepradio` and **Password** to the unit password.

4.  Click **New site** again and add *Deep Radio<sup>®</sup> Receiver* with the host `192.168.0.160` and the same settings.

5.  Click **OK** to save. From then on, open the Site Manager, choose a unit and click **Connect**.

### Example: copying a recording from the receiver to the transmitter

Captures recorded on the receiver (for example in Experiments 6, 10 or 12) are often needed on the transmitter, or the other way round for trained models and flowgraphs. Because FileZilla is installed on both units, they can exchange files directly, without a laptop:

1.  On the **receiver**, open FileZilla.

2.  Connect to the transmitter: Host `sftp://192.168.0.150`, Username `deepradio`, the unit password, Port `22`, then **Quickconnect**.

3.  In the left pane (the receiver), open the folder that contains the recording, for example `/home/deepradio/recordings`.

4.  In the right pane (the transmitter), open the destination folder, for example `/home/deepradio/Downloads`.

5.  Drag `capture.dat` from the left pane to the right pane and wait until it appears under **Successful transfers**.

6.  On the transmitter, check that the file has arrived, for example with `ls -lh /home/deepradio/Downloads`. The file size should match the size on the receiver.

## Troubleshooting

| **Problem**                                              | **What to check**                                                                                                                                                                               |
|:---------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ping` gets no reply                                     | Is the computer connected to the ‘Deep Radio<sup>®</sup>’ Wi-Fi network? Is the Wi-Fi dongle plugged in to the unit? Is the router switched on? Check the unit’s address with `hostname -I`.                |
| `Connection refused` (SSH or FileZilla)                  | The SSH server is not running on the unit. On the unit, run `sudo systemctl start ssh` (and `sudo systemctl enable ssh` to start it automatically).                                             |
| FileZilla: ‘Connection timed out’ or ‘could not connect’ | Use the `sftp://` prefix or choose SFTP in the Site Manager, and port 22. Check the IP address and that `ping` works.                                                                           |
| ‘Authentication failed’ or ‘Permission denied’           | Check the username (`deepradio`, lower case) and the unit password. Passwords are case-sensitive.                                                                                                        |
| ‘Host key has changed’ warning                           | The unit was reinstalled or its address was given to another computer. If you are sure it is the right unit, remove the old key with `ssh-keygen -R 192.168.0.150` (or .160) and connect again. |
| Upload fails with ‘Permission denied’                    | You are writing to a folder the user cannot change. Upload into `/home/deepradio` or one of its sub-folders.                                                                                    |
