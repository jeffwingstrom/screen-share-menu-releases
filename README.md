<img src="docs/images/icon.png" width="128" alt="Screen Share Menu icon">

# Screen Share Menu

A macOS menu bar app for connecting to other Macs with Screen Sharing, and to Windows PCs with Microsoft's Windows App. It finds Macs on your local network, can scan other networks you choose, remembers the computers you use, and can wake them when they are asleep.

**[Download the latest version](https://github.com/jeffwingstrom/screen-share-menu-releases/releases/latest)** · [What's new in each version](https://github.com/jeffwingstrom/screen-share-menu-releases/releases)

## Install

1. Download the disk image and open it.
2. Drag Screen Share Menu to Applications, and open it from there.
3. Allow local network access when macOS asks. The app needs it to find and wake Macs.

Its icon appears in the menu bar, not in the Dock. After that, the app can [update itself](#using-the-app).

Requires macOS 14 or later, on Apple silicon or Intel. High Performance mode needs Apple silicon on both Macs. The app is notarized by Apple.

## Features

- **LAN Scanner (Macs/Bonjour):** lists other computers on your local network that have Screen Sharing turned on, and updates as they come and go. Shows each Mac's icon and IP address, or its model while you hold the Shift key. Click **Save** next to one to keep it in Saved Hosts.
- **Subnet Scanners:** can scan networks that you choose, such as an office network over a VPN, and list the Macs and Windows PCs they find. A green dot means that this Mac is connected to the network.
- **Windows PCs:** open in Microsoft's Windows App, in a window or in full screen.
- **SSH and file sharing:** scans can also check which computers have SSH or file sharing turned on. One click opens a session in Terminal, or the shared folders in Finder. They can look for other devices that have either one too.
- **Info buttons:** click the **i** next to the name of a section to read what it does and how it works.
- **Saved Hosts:** keeps Macs and PCs you add by name, address and port. The port defaults to 5900 for a Mac, and 3389 for a PC.
- **Wake:** sends a Wake-on-LAN packet to a saved host that has a MAC address.
- **High Performance mode:** can request Screen Sharing's High Performance mode, with one or two virtual displays. Set a default, then choose differently for any saved host.
- **Scaling:** can turn on Screen Sharing's scaling when you connect, as a default or for one saved host.
- **Full screen:** can switch new sessions to full screen, as a default or for one saved host. Hold Shift to skip it once.
- **Settings in the menu:** hold the Option key to see them. You can also hide sections of the menu that you don't use.
- **Menu order:** drag the sections of the menu, the subnets and the saved hosts into the order you like.
- **Recent Connections:** keeps the last 10 hosts you opened. Click the **x** next to one to remove it, or choose **Clear All History**.
- **Connect to Server…:** connects to an address you type, with an optional port.
- **Open at Login:** can start the app when you log in.
- **Updates:** checks for a new version once a day, and offers it in the menu.
- **iCloud:** can keep your saved hosts, subnets, connection defaults and the look of the menu the same on all your Macs.
- **Menu bar icon:** in color, or in one color like the icons from Apple.

## The interface

The app is a menu in the menu bar. Its settings show in the menu while you hold the Option key. The Macs and addresses in these pictures are made up.

### The menu

<img src="docs/images/menu.png" width="425" alt="The menu, with sections for the LAN Scanner, Saved Hosts and Subnet Scanners, a reminder of two keys next to the name of each, and then commands">

Click the monitor and pointer in the menu bar to open it. Click a Mac to connect, or choose **Connect** in its submenu if it has one.

- **LAN Scanner (Macs/Bonjour)** lists the Macs found nearby, with the icon and IP address of each one. **Save** adds one to Saved Hosts, and changes to **Saved**. Click **Saved** to take it out again.
- **Saved Hosts** lists the Macs and PCs you keep, with their IP addresses. The dot is green if the host [is available](#using-the-app), and gray if it isn't. A host has the same icon as the Mac with its name or address under LAN Scanner, and keeps it when that Mac isn't nearby. An arrow means the host has a MAC address, and opens a submenu with **Connect** and **Wake**. The **x** deletes the host. Hold the Option key to turn each **x** into **Edit**. **Add Host…** opens the [host editor](#the-host-editor).
- **Subnet Scanners** lists the networks you added, with their numbers, how many Macs and PCs the last scan found, and when. The dot is green while this Mac is connected to the network, directly or over a VPN. Otherwise it is only an outline. **Scan All** appears once you have two.
- **Recent Connections** opens a list of the last 10 hosts, and **Connect to Server…** asks for an address.
- **Check for Updates…** (Command-U) changes to **🟢 Update to** and a version number when a new version is found.
- The gray text next to the name of each section is a reminder of two keys. Hold Option (⌥) to [change settings](#changing-settings), and Shift to see each Mac's model and [open sessions in a window](#using-the-app). You can also click one of them to keep that key on, and [hide the reminder](#using-the-app).
- **Import Settings…**, **Export Settings…**, **Reset All Settings** and the app's version show only while you hold Option. The version is a link to the [app's page on GitHub](https://github.com/jeffwingstrom/screen-share-menu-releases).

### Changing settings

<img src="docs/images/menu-option.png" width="425" alt="The menu while the Option key is held, with an eye next to the name of each section and next to four of the commands, option icons and an Edit button on each saved host, and settings with checkboxes">

Hold the Option key while the menu is open. The settings appear, and the menu stays open when you click one. To keep them there without holding the key, turn on **Sticky Option Key**. Then press Option once to show the settings, and again to hide them. The menu always opens without them.

In the sections:

- **The eye** hides a section or shows it again. While it is hidden, only its name shows, and only while you hold Option.
- **The other eye**, next to the reminder of the two keys, hides the reminder in that section or shows it again.
- **Show IP Address** shows the addresses in LAN Scanner or in Saved Hosts. Each has its own setting.
- **Show Hardware Icons** shows the picture of each computer in LAN Scanner or in Saved Hosts. Each has its own setting too.
- **Show Host Availability** shows the dot that says whether a saved host can be reached. **Show Availability Icon Before Host Name** puts the dot in front of the name.
- **Show Available Hosts Only** leaves out the saved hosts that don't answer. They come back when they do.
- **Show Section Header** shows the name of the section and everything next to it. While it is off, the header's place stays empty until you let go of Option.
- **Show Subnet Availability** shows the dot that says whether this Mac is connected to a subnet. **Show Availability Icon Before Subnet Name** puts the dot in front of the name.
- **Show Available Subnets Only** leaves out the subnets that this Mac isn't connected to. They come back when it connects to them.
- **Show Subnet Numbers** shows each subnet's range next to its name.
- **Default for Macs** and **Default for PCs** set what connections use unless a saved host has its own choice, with the same icons as the hosts below them.

Each saved host shows **Edit** instead of the **x**, and the icons for its options. Click an icon to turn it on or off for that host:

| Icon | Color | Meaning |
| --- | --- | --- |
| **Scaling** | Blue | The other Mac's screen shrinks to fit the window |
| **Full screen** | Green | The session switches to full screen |
| **High Performance** | Orange | High Performance mode is requested. The first icon turns it on and off, and the second one adds a second virtual display. **N/A** means that the host is an Intel Mac, which can't use this mode |

An icon is gray while its option is off. Clicking it sets that option for the one host, so it no longer follows the default. To follow the default again, click **Edit** and choose **Use default**. While the icons show, clicking the name of a saved host does nothing, so that missing an icon doesn't open a session.

A PC has only two icons, both green. The first is for full screen, and the second asks Windows App to use all of your displays. Windows App may still use only one.

A subnet's menu has [settings of its own](#a-subnets-submenu).

Below the sections:

- **The eye** next to **Recent Connections**, **Connect to Server…**, **Check for Updates…** and **Quit Screen Share Menu** hides that command or shows it again. See [Hide a command](#using-the-app).
- **Hide This Mac** leaves out the Mac you are using. See [Hide this Mac](#using-the-app).
- **Keyboard Hints** shows the reminder of the two keys next to every section.
- **Color Menu Bar Icon** changes the icon in the menu bar.
- **Sticky Option Key**, **Open at Login** and **Sync with iCloud** are on or off. A line below **Open at Login** or **Sync with iCloud** says if there is a problem.
- **Check for Updates Daily** looks for a new version once a day.

Hold Option and Shift together to see **Settings…** too, which opens the older [Settings window](#the-settings-window).

### Changing the order

At first, the sections are LAN Scanner, Saved Hosts and then Subnet Scanners. Drag a section's header to move the section. Drag a subnet or a saved host to move it among the others. A small handle shows when you point to something you can drag. If the Mac has a red dot, the dot stays in that place instead. The commands below the sections stay in place.

### Seeing each Mac's model

<img src="docs/images/menu-shift.png" width="425" alt="The menu while the Shift key is held, with the model of each Mac instead of its IP address, and the words in a window next to a Mac and a PC">

Hold the Shift key while the menu is open. The IP addresses change to each Mac's model, such as **Mac Studio**, with **Intel** after it for an Intel Mac. The address stays if the app doesn't know the model. **Edit Subnets…** changes to **Add Subnet…**, which opens the subnet editor with a new subnet ready for its name.

Shift also keeps a session out of full screen, so a Mac or PC that would open in full screen says **in a window**. See [Skip full screen once](#using-the-app).

### When full screen needs permission

<img src="docs/images/permission.png" width="463" alt="The menu with Permission needed and a red Open System Settings button above the sections, and a red dot next to the Mac called Studio in two sections">

A red dot next to a Mac means that its session would open in full screen, but macOS doesn't allow that yet. **Permission needed.** then shows above the sections of the menu, with an **Open System Settings…** button. Both go away once you give permission. See [Use full screen](#using-the-app).

### Info boxes

<img src="docs/images/info-box.png" width="736" alt="A box beside the menu that explains what the Subnet Scanners look for, and what the gray buttons and the green dot mean">

Click the **i** next to a section's name to read what the section looks for. Click it again to close the box.

### A subnet's submenu

<img src="docs/images/subnet-menu.png" width="450" alt="A subnet's submenu, with four Macs, two Windows PCs and two other devices, each with an SSH and an SMB button, and checkboxes named Scan SSH and Scan SMB next to the name of each section. The bottom row has the time of the last scan, a choice of what to scan for, and a Scan button">

Point to a subnet to see what the last scan found, each with its IP address and how long it took to answer. Macs, PCs and other devices have a section each. Click a name to connect.

- **Scan SSH** and **Scan SMB** look for SSH and file sharing in that section. Both are off at first. Turning one on scans the subnet for that section right away. If you turn it off and on again while the menu is open, the results come back without another scan.
- **SSH** is purple if the computer has SSH turned on, and opens a session in Terminal.
- **SMB** is blue if it has file sharing turned on, and opens its shared folders in Finder.
- A gray button means that the computer didn't answer to that in the last scan.
- **Scan for:** shows a list of what to look for. **Scan** checks the subnet again. Both leave the menu open.

<img src="docs/images/subnet-option.png" width="450" alt="The same submenu while the Option key is held, with an eye next to the name of each section and after each Scan SSH and Scan SMB checkbox, and three settings below each section">

Hold the Option key to change the sections:

- **The eye next to a name** hides the section or shows it again. Scans look only for what shows.
- **The eye next to Scan SSH or Scan SMB** hides that checkbox and its buttons in that section, or shows them again. Scans don't look for what is hidden.
- **Show IP Address**, **Show Latency** and **Show Each Mac Only Once** are below each section. They are the same in every subnet.

Drag a header to move its section in every subnet.

### The host editor

<img src="docs/images/host-editor.png" width="440" alt="The Edit Host window, with a choice of Mac or Windows PC, and the host's name, address, port, options and MAC address">

Opens from **Add Host…**, or from **Edit** next to a saved host while you hold Option. **High Performance**, **Scaling** and **Full Screen** follow the defaults unless you choose something else here. A PC has only the choice for full screen. Leave the MAC address empty if you don't need to wake the computer.

### The subnet editor

<img src="docs/images/subnet-editor.png" width="590" alt="The Edit Subnets window, with a name, range, name server and choice of what to scan for, for each of two subnets">

Opens from **Edit Subnets…** in the menu. Each subnet has a name, a range, an optional name server and a **Scan for** choice, which also has the SSH and file sharing choices of each section. Drag the handles on the left to change the order in the menu. The window opens tall enough to show all of your subnets, up to 70% of the height of the screen.

### The Settings window

<img src="docs/images/settings.png" width="590" alt="The Settings window, with a table of saved hosts above the default options">

Everything you need is in the menu, but the older Settings window is still there. To open it, hold Option and Shift and choose **Settings…**, or press Command-comma while the menu is open. It has the same settings as the menu, and a few more things:

- **Menu order** and **Order of results** move the sections without a mouse or trackpad.
- The table lists every saved host, even those that **Hide This Mac** leaves out of the menu.
- **Send Test Wake Packet** tests [Wake](#using-the-app) for the selected host.

The table shows what each host will use when you connect, including the defaults. Click an icon to switch it, and double-click a host to edit it. **IP** is in black, or white in dark mode, if you saved the host by its address. For a host saved by name, the address is gray. It was looked up while Settings was open, and is only for information, because the app connects to the name. A dash means that no address was found. **N/A** means that the option doesn't work with that Mac or PC.

To change the table:

- Drag a column's header to move the column, or drag the border to its right to change its width.
- Double-click the border to fit the column to its contents.
- Hold the Option key and double-click any border to fit every column.

## Using the app

**Allow local network access.** macOS asks for this the first time the app runs. Discovery and Wake need it. You can change it later in System Settings > Privacy & Security > Local Network.

**Connect.** Choose a Mac or PC from the menu. A saved host with a MAC address has a submenu with **Connect** and **Wake**.

**Connect to a Windows PC.** PCs open in Microsoft's [Windows App](https://apps.apple.com/app/id1295203466), which asks for your user name and password. If you don't have it, the menu offers to open its page in the App Store. On the PC, turn on **Remote Desktop** in Settings > System. Windows Home doesn't have it.

- To add a PC, click **Save** next to one that a scan found, or choose **Add Host…** and then **Windows PC**.
- For full screen, hold Option and click the first green icon next to the PC. It needs no permission from macOS. To skip it once, hold Shift and click the PC.
- To open every PC in full screen, hold Option and click the first green icon next to **Default for PCs**, under Saved Hosts.
- High Performance mode and scaling are only for Macs.

**Use High Performance mode.** Hold Option and click the first orange icon next to **Default for Macs**, under Saved Hosts. Click the second one too for two virtual displays. Both Macs need Apple silicon and macOS 14 or later. The app doesn't request the mode for a Mac that it knows is an Intel Mac, whatever you choose. It learns the model when a Mac with the same name or address appears under LAN Scanner, and remembers it for saved hosts. Apple recommends at least 75 Mbps for one 4K display, and UDP ports 5900 to 5902 must be reachable.

**Use scaling.** Hold Option and click the blue icon next to **Default for Macs** to shrink the other Mac's screen to fit the window. It works with or without High Performance mode.

**Choose differently for one Mac.** Hold the Option key in the menu and click its icons under Saved Hosts, or click **Edit** and set **High Performance**, **Scaling** or **Full Screen**. Those choices also apply when you pick the same address and port under LAN Scanner, Subnet Scanners or Recent Connections, or type them in **Connect to Server…**.

**Use full screen.** Hold Option and click the green icon next to **Default for Macs**. The session switches once you have signed in. The app needs your permission to control Screen Sharing. Until you give it, sessions open in a window, and the menu shows a red dot next to each Mac that would use full screen. Click **Open System Settings…** near the top of the menu to give it. In System Settings it's listed as **ScreenShareMenu**, and where depends on your version of macOS:

- **macOS 27.3 or later:** a note beside the System Settings window shows what to click. In Privacy & Security > System & App Protection Override, click **+** and choose ScreenShareMenu. Click **Choose Apps**, then **+**, open **Utilities**, and double-click **Screen Sharing**. Change **Ask First** to **Always** and click **Done**. macOS asks for your password or Touch ID twice. You don't need **Override System Protections**, which would let the app control your whole Mac.
- **macOS 27.0 to 27.2:** click **Open System Settings** in the message from macOS. In Privacy & Security > Device Control and Data Access, turn on ScreenShareMenu.
- **macOS 26 or earlier:** do the same, but the list is called Accessibility.

Before 27.3, macOS can't limit this to one app, so it says that ScreenShareMenu would like to control your Mac. The app uses it only to switch Screen Sharing to full screen. If ScreenShareMenu isn't in the list, click **+** and add it from Applications.

Wait for one session to open before you connect to another Mac. The app follows only the latest connection, and uses its full screen choice for the next window to appear.

**Skip full screen once.** Hold the Shift key while the menu is open. Each Mac that would open in full screen says **in a window** instead of showing its button. Keep holding Shift and click one, and that session stays in a window. For a saved host with a submenu, **Connect** changes to **Connect in a Window**. Your settings don't change. It doesn't work for **Connect to Server…**.

**Open at login.** Move the app to your Applications folder and open it from there. Then hold Option in the menu and turn on **Open at Login**.

**Add a host.** Click **Save** next to a discovered Mac, or choose **Add Host…**. MAC addresses can be entered as `AA:BB:CC:DD:EE:FF`, `AA-BB-CC-DD-EE-FF`, `AABB.CCDD.EEFF` or `AABBCCDDEEFF`.

**Find computers on other networks.** Choose **Add Subnet…** in the menu, which is called **Edit Subnets…** once you have one, and add a name and a range such as `10.0.1.0/24`. Each range must use private addresses and can be `/22` at the largest, which is 1,022 addresses.

- Scans run only when you ask. Click **Scan** in a subnet's submenu, or **Scan All** next to **Subnet Scanners** in the main menu, which appears once you have two subnets. The buttons leave the menu open so you can watch the results arrive. Command-R also scans all subnets, and closes the menu.
- Scans look for Macs and PCs at first. To change that, click the button next to **Scan for:** in the subnet's menu, and tick what you want.
- The menu shows how many Macs and PCs the last scan of each subnet found, and when. The app remembers these results after you quit. A computer on the list may have gone to sleep or changed its address since then, so scan again if you can't connect.
- Each subnet's range is shown next to its name. To hide the ranges, hold Option and turn off **Show Subnet Numbers**.
- To add another subnet, hold Shift and choose **Add Subnet…**.
- To change the order of the subnets, drag them up or down in the menu, or in **Edit Subnets…**.
- The app scans only through a VPN, or on a network this Mac is directly connected to. Otherwise it could contact strangers' devices on a network that uses the same addresses. If a range is larger than the network this Mac is on, the app scans only this Mac's part of it.
- Macs show their DNS name if they have one, or else their IP address. If your usual DNS server has no full name for a Mac on your own network, the app asks the Mac itself. Otherwise, it asks the subnet's first address, which is normally the router. If names come from somewhere else, enter that server's address under **Name server** in **Edit Subnets…**.
- A PC without a DNS name shows the name in its Remote Desktop certificate, which is normally the PC's own name.
- Each computer's IP address is shown next to its name, with how long it took to answer in the last scan. To hide either one, hold Option in the subnet's menu and turn off **Show IP Address** or **Show Latency** below the section.
- A Mac with several addresses, such as Ethernet and Wi-Fi, is listed once for each. To see only the one that answered fastest, hold Option in the subnet's menu and turn on **Show Each Mac Only Once**. The app recognizes the same Mac by its full name, so addresses without one are always listed.
- A Mac you saved is listed under the name you gave it. If you saved it with only its address as the name, its subnet lists the name found on the network instead.
- When you save a Mac that has no name, the app asks for one.
- A Mac that gave its own name is saved by that name, such as `studio.local`, which works only on the same network.
- A Mac named by the router is still saved by IP address, because other DNS servers may not know its name. A Mac saved by IP address stops working if its address changes, so ask for a reserved address or a DNS name.
- Ask whoever runs the network before you scan it, because security tools can report scans.

**Connect with SSH or open shared folders.** In a subnet's menu, turn on **Scan SSH** or **Scan SMB** in a section to look for them there. That starts a scan. Each section of each subnet has its own choice.

- **SSH** opens in Terminal, which uses your user name on this Mac and asks for the password. To use another name, type `ssh name@address` in Terminal yourself.
- **SMB** opens in Finder, which asks for a user name and password if it needs them.
- To find servers, routers and other devices, tick **Other Devices** under **Scan for:**, and then turn on **Scan SSH**, **Scan SMB** or both in that section. Scans then check every address for those. Click a device's name to connect with the first one it has. They aren't included in the number of Macs and PCs in the menu.
- A gray **SSH** button can mean that Remote Login is turned off, or that a firewall or the VPN blocks TCP port 22. For **SMB**, it is File Sharing and TCP port 445. The app doesn't check other ports.
- A colored button means that the computer answered, not that your account may sign in.

**Edit a host.** Hold the Option key while the menu is open. The **x** next to each saved host turns into **Edit**, which opens that host in a window.

**Hide a section of the menu.** Hold Option and click the eye next to its name. Click it again to show the section. Nothing is deleted, and your saved hosts still keep their own options when you connect from another section. Command-R doesn't scan while Subnet Scanners is hidden. With iCloud sync on, your other Macs hide it too. If you hide all three sections, **Settings…** always shows in the menu.

**Hide a section's header.** Hold Option and turn off **Show Section Header** in that section. Its rows stay in the menu, without the name, the **i**, the key hints and **Scan All**. Command-R still scans all subnets while the menu is open. Turn it on again to move or hide the section, because that takes the header. The key hints come back as you left them.

**Hide the keyboard hints.** Hold Option and click the eye next to a hint to hide it in that section. Click it again to show it. You can also turn off **Keyboard Hints** to hide all of them, and turn it on to show them all. The Option and Shift keys still work.

**Hide a command.** Hold Option and click the eye next to **Recent Connections**, **Connect to Server…**, **Check for Updates…** or **Quit Screen Share Menu**. The command then shows only while you hold Option. Command-K, Command-U and Command-Q still work while the menu is open. When there is a new version, the menu shows **🟢 Update to** even if you hid **Check for Updates…**.

**See which hosts are available.** The dot next to a saved host is green if Screen Sharing answers on that Mac, or Remote Desktop on that PC. It is gray if nothing answers within a few seconds, such as when the host is asleep or turned off, or when it needs a VPN that isn't connected. The app checks when you open the menu, and every 10 seconds while it is open. It only connects to the host's port and doesn't sign in. To see only the hosts that answer, hold Option and turn on **Show Available Hosts Only**. That also leaves out a sleeping Mac, so turn it off to use **Wake**. To stop the checks, turn off both this setting and **Show Host Availability**.

**Change the order of saved hosts.** Drag them up or down in the menu. They are sorted by name until you move one. After that, a new host goes last.

**Move a section of the menu.** Drag its header up or down. You can also pick an order under **Menu order** in the [Settings window](#the-settings-window), which works without a mouse or trackpad.

**Delete a host.** Click the **x** next to a saved host in the menu. It doesn't ask first. You can also click **Saved** next to a computer that a scanner found. To undo that, click **Save**. The host comes back with its settings if the app is sure that it is the same computer.

**Keep a key on.** Click **⌥ edit** or **Shift mode** next to the name of a section to keep that key on. Its picture is filled in until you click it again or press the key.

**Hide this Mac.** The menu leaves out saved hosts and recent connections that lead to the Mac you are using, such as one that syncs from your other Macs. To show them, hold Option and turn off **Hide This Mac**. If this Mac is the only saved host, the menu says **No Saved Hosts** while it is hidden, and **No Other Saved Hosts** below it while it shows. The app recognizes this Mac by its own IP addresses and `127.0.0.1`. An address with a port other than 5900 always stays, because it can be a tunnel to another Mac.

**Start over.** Hold Option, choose **Reset All Settings** and confirm to remove every saved host and subnet, and set everything else to how it is after a first install. Recent connections, **Open at Login** and **Sync with iCloud** stay as they are.

**Move your settings with a file.** Hold Option and choose **Export Settings…** to save your settings in a file. On another Mac, or later on this one, hold Option and choose **Import Settings…** to use them. The file has the same settings that sync with iCloud: saved hosts, subnets, connection defaults and how the menu looks. Importing asks first, and then replaces those settings instead of adding to them. With **Sync with iCloud** on, that reaches your other Macs too. The file isn't encrypted, so anyone who opens it can read the names and addresses of your hosts.

**Close a window or quit.** Command-Q and Command-W close the window you are using, and the app keeps running. To quit, choose **Quit Screen Share Menu** in the menu.

**Update the app.** The app checks for a new version once a day. When there is one, the menu shows **🟢 Update to** and the version number. Choose it to read what's new, then click **Install Update**. The app checks the download, replaces itself and opens again with your settings. Save any changes you are making to a host or subnet first.

- To check now, choose **Check for Updates…** in the menu, or press Command-U while it is open.
- To stop the daily check, hold Option and turn off **Check for Updates Daily**.
- To check, the app downloads a small file from GitHub. It doesn't send your settings, or any information about your Macs.
- Versions 1.15 and earlier can't update themselves. Install a newer one by hand once.

**Sync with iCloud.** Hold Option in the menu and turn on **Sync with iCloud** on each Mac. They must all use the same Apple Account. The first time, the app combines the lists from your Macs. If two of them have the same host or subnet, it keeps the one from the Mac that started to sync first. Subnets count as the same only if their ranges are identical, so `10.0.0.0/23` and `10.0.1.0/24` both stay, even with the same name. Delete the one you don't need.

- It syncs saved hosts, subnets, the order of both, and the defaults for Macs and PCs.
- It also syncs how the menu looks: the order of the sections, which sections and commands are hidden, and the settings for what they show, in the menu and in each subnet's menu. **Keyboard Hints** and **Color Menu Bar Icon** sync too. The first time, each setting comes from the Mac that shared it first. Settings that you never changed don't replace the ones on your other Macs.
- Everything else stays on each Mac, including **Hide This Mac**, **Sticky Option Key**, **Open at Login**, scan results, recent connections and permissions.
- If you change the same host on two Macs, the newest change wins. Changes normally arrive within a few minutes.
- Deleting a host or subnet removes it from every Mac that syncs. **Reset All Settings** does that too, and resets the settings that sync. To reset only one Mac, turn off **Sync with iCloud** there first.
- Turning it off leaves the settings on that Mac as they are.
- Names, addresses and MAC addresses of your hosts are stored in your iCloud account. If they belong to an employer, check that this is allowed.

**Change the menu bar icon.** It is in color to begin with. For the one-color version, hold Option and turn off **Color Menu Bar Icon**.

**Set up Wake.** Edit the saved host and enter its MAC address, because saving a discovered Mac doesn't fill it in. On the Mac you want to wake, turn on "Wake for network access" in System Settings. To test it, select the host in the [Settings window](#the-settings-window) and click **Send Test Wake Packet**.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No Macs are found | Screen Sharing is turned on for the other Mac, both Macs are on the same network, and local network access is allowed. |
| A subnet says "Not Connected to This Network" | For another network, the VPN is connected and carries traffic for that range. For your own network, the range includes this Mac's IP address. |
| A Mac is missing from a subnet | It is awake with Screen Sharing on, its address is in the range, and the VPN allows TCP port 5900. **Scan for:** includes Mac Screen Sharing. |
| A PC is missing from a subnet | It is awake with Remote Desktop on, its address is in the range, and the VPN allows TCP port 3389. **Scan for:** includes Windows Remote Desktop. |
| A PC doesn't open | Windows App from Microsoft is installed on this Mac. |
| Macs in a subnet show only addresses | The router or name server knows their names, and the VPN allows DNS (UDP port 53) to it. If the router isn't the subnet's first address, enter it under **Name server** in **Edit Subnets…**. |
| Wake does nothing | The MAC address belongs to the network connection the Mac is using, and both Macs are on the same local network. The packet is a broadcast, so routers normally don't forward it. "Packet sent" means it left this Mac, not that the other Mac woke up. |
| High Performance isn't used | Both Macs have Apple silicon and macOS 14 or later, and the other Mac has no other High Performance session open. Each Mac allows only one at a time. |
| Sessions don't open in full screen | Full screen is on by default or for that saved host, and the menu doesn't say **Permission needed.** The switch happens only if you sign in within two minutes. |
| The app doesn't open at login | **Open at Login** is on in the menu while you hold Option, and the app is allowed in System Settings > General > Login Items. |
| The app doesn't update | It is in your Applications folder, not opened from the disk image, and this Mac can reach github.com and raw.githubusercontent.com. |
| Settings don't sync | Sync with iCloud is on for both Macs, and they use the same Apple Account. An employer that manages a Mac can turn off iCloud. |
| A recent connection never worked | Hosts are added when Screen Sharing opens, even if signing in then fails. |

## Privacy and security

- Connections open in Apple's Screen Sharing, Terminal and Finder, or in Microsoft's Windows App, which do the signing in. This app never sees your passwords.
- It has no analytics. Your hosts and settings stay on your Mac, unless you turn on **Sync with iCloud**. Then they are also in your own iCloud account.
- It scans a subnet only when you ask, and disconnects from each address without signing in.
- Updates are signed, and the app refuses one that was changed.
- It isn't sandboxed, because sandboxed apps can't switch Screen Sharing to full screen.

This repository holds only the downloads. The source code isn't published here.
