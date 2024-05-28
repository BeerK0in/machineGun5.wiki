
## Table Of Contents

1. [NetTime](https://github.com/BeerK0in/machineGun5/wiki/Windows-Administrator#nettime)
1. [Process Lasso](https://github.com/BeerK0in/machineGun5/wiki/Windows-Administrator#process-lasso)
1. [Task Scheduler](https://github.com/BeerK0in/machineGun5/wiki/Windows-Administrator#task-scheduler)
1. [O&O ShutUp10++](https://github.com/BeerK0in/machineGun5/wiki/Windows-Administrator#oo-shutup10)
1. [System Updates](https://github.com/BeerK0in/machineGun5/wiki/Windows-Administrator#system-updates)
1. [Independent DNS](https://github.com/BeerK0in/machineGun5/wiki/Windows-Administrator#independent-dns)


***


## NetTime

Every 3.14159265359 minutes somebody files a ticket or asks in the 1337 channels why Gunbot is throwing an error about their clock being out of sync. The simple fact is, Windows Time management is garbage across many versions of the Operating System. It's designed for your friendly daily driver, it's not designed for financial trading.
     
In order to make sure you're always in alignment, I highly suggest you install this free tool called NetTime.
     
See: http://www.timesynctool.com/
     
Configure it to start with Windows. I have mine update every hour on my trade instances. Boom, problem solved! 

***


## Process Lasso

This program is so next level I can't understand why it's not already included in the core Windows code. If you've used Windows for any considerable amount of time over the last 30 years I'm sure you know that explorer.exe (the GUI) sucks a big one and loves to lock up, crash, do stupid shit.
     
If it starts going then your system responsiveness stops and you're either going to enter into a crash cycle or you're going to sit and wait. Often both. This program, thank the Gods, is free, and totally fixes this amongst a number of other Windows related core problems.
     
See: https://bitsum.com/
     
This programs author adapted a WinRar style license nag when the program starts. You'll always be able to click continue and use the program. Though I'm willing to believe that gets him more legitimate purchases because the software is amazing. You do not need to turn on any extra features. Just install it, have start with Windows, then minimize it to your system tray. Done. Lots of problems solved. Tits.

If you'd like to make sure it never negatively interacts with Gunbot, you can specify it's executable to always have elevated privileges as well never be hindered. I'd recommend doing this as well if you have the time to spare for some light customization. Simply right click on Gunbot inside their active process list and you can make changes there.

***


## Task Scheduler

Task Scheduler is the Chess Master to putting a shortcut in the startup folder. If you want to schedule something to happen inside Windows, this is how you properly do it.

 See: https://www.windowscentral.com/how-create-automated-task-using-task-scheduler-windows-10

 See: https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page
     
 There are plenty of YouTube Tutorial videos on how to use this as well.
     
 What you want to do is make sure that Gunbot starts as soon as your computer starts or if you have automatic login (see: no password/security), then as soon as the user has logged in.
     
 Friendly Tip: the "Start in (optional)" box when you're creating a new Action needs to point to your Gunbot installation directory. If not, it'll default to /system32/  ...@_@

***


## O&O ShutUp10++

This is a free piece of security software that in one click can limit all of the spying / telemetry inside the Windows 10 / 11 operation systems. Not to mention all of the advertising and automatic installs of bloatware.

It's privacy centered and fully customizable. Even if you just run their Recommended Settings and look at nothing else you'll be in much better shape.

https://www.oo-software.com/en/shutup10

This is highly recommended if you're trading in the home environment because it simply removes so much nonsense from your operating system. You'll keep a more stable connection to the internet simply because it's not doing thirty things to spy on you or downloading the newest version of candy crush.

Highly recommended for all Windows based computers, even if you're not trading on them, make sure to run this!

***


## System Updates

 Ah the bane of all Windows administrators. You know how I handle this? I suspend updates until I'm doing my monthly server maintenance. Then I properly shutdown the bot, run OS and security updates, and start the bot back up again.

 You'll want to pay attention if you're trading on a spare computer from inside your home. Modern versions of Windows 11 don't actually let you pause updates for any longer then five weeks at a time. This means once a month is still an option but if you forget and slack it's very likely Windows will forcefully shutdown Gunbot while in the middle of an update then restart the system.

 This can lead to corrupted order books amongst a host of other problems. You do not want the software to ever shutdown unexpectedly like this.

 I'd like to recommend that you never trade in anything but Windows Server environments. Here you can still manually turn on and off updates indefinitely. They're also much more secure and robust given they're not designed for anything but server related activities.

 This is exactly what you need for your trade bot. Low overhead, no nonsense, no thrills, just the OS and Gunbot. Nobody touches it for anything else.

 Recommended!

***


## Independent DNS

 "A DNS resolver is a type of server that manages the  name to address  translation, in which an IP address is matched to domain name and sent back to the computer that requested it. DNS resolvers are also known as recursive resolvers. Computers are configured to talk to specific DNS resolvers, identified by IP address. Usually, the configuration is managed by the user s Internet Service Provider (ISP) on home or wireless connections, and by a network administrator on office connections. Users can also manually change which DNS resolver their computers talk to." -Boring Guy

  So, it turns out to be pretty important that you ditch your Internet Service Providers DNS servers. Most of them are doing absolutely nothing but sniffing / AI inspecting the hell out of it so they can sell your data. In worse places they're absolutely restricting what content you can access on the internet via these servers. Sometimes they'll remove your ability to access Crypto platforms altogether, or re-route you to their own services.
     
 If you want a free open internet where it's more difficult to spy / restrict what you do and where you go, then you need to use privacy designed and oriented DNS servers! This is very simple to do, ANYONE CAN DO THIS. I recommend CloudFlare as they do not inspect any data and are consistently the fastest DNS servers across the globe.
     
 Outside of their traditional DNS services, they also have two additional DNS servers you can use. One is anti-malware / zero day, it does not filter any results it just blocks active mal / spy / viral / zerodays. (like command and control servers, etc.) The other is a family friendly DNS server that automatically blocks "adult" content as well active mal/spy/viral/zerodays.
     
 See: https://www.cloudflare.com/learning/dns/what-is-1.1.1.1/

 See: https://www.cloudflare.com/dns/
     

 "What's CloudFlare? I want to use Google Everything"
     
 See: https://en.wikipedia.org/wiki/Google_Public_DNS

***
