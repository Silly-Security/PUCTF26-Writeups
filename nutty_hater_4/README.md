# nutty_hater_4

Apparently, the "Hater" has set up a date to gather all the haters together, and they are planning to do something big.

However, the NuttyShell Intelligence Agency has decided that it is not necessary to stop the "Hater" from doing his thing, because love is more powerful than hate.

Please find out the last game the "Hater" played on his phone.

Remember to replace all space characters with underscore characters (\_) and capitalize each word.
If the name of the game is "Nutty shell ultimate edition", the flag would be "PUCTF26{Nutty_Shell_Ultimate_Edition}".

> Author: Ryan

Flag Format: `PUCTF26{[a-zA-Z0-9_]{1,50}}`

Hint (Free): The name of the game account in nutty_hater_4 is changed to reflect the email.

# Write Up

> Writer: dvex

## First Instinct

My instinct is that the target probably uses android, since play store/Google is much easier to OSINT than app store.

In nutty_hater_3, I found a Roblox group called Anti Nuttyshell Accelerator Labs with the following description:

![roblox group](./assets/roblox_group.png)

So I believe the next step is to find the gmail of this person.

## Earlier Clues

In the previous challenge, I found this post:

![bluesky post](./assets/bluesky_post.png)

The steam account info I got in steamhistory.net:

![steam history](./assets/steam_history.png)

The user changed to the name Xtreme_Chad1337 for some time before changing back to nutthychud.

## Finding the Gmail

I could not find any more clues, so I went to epieos.com, an email searching website that I found on OSINT Framework. I started making educated guesses and brute forcing gmail combinations that contains the words `nuttychud`, `Xtreme_Chad`, and/or `1337`. Somehow that led me to this gmail:

![gmail info](./assets/gmail_info.png)

The profile picture and last update are consistent with what I found so far, so this is probably the target gmail.

## Dead End

From the Roblox group description I thought the next step is to get google calendar info since it mentions November. The google Calendar link is private so I can’t access it.

Then I remember ghunt maybe can get the Calendar info, so I tried using that. But it doesn’t work because the project is unmaintained. I wasted another hour using some reverse username search tools like sherlock and no new results came, so I gave up for a while. :/

## Running GHunt After the Fix

After the fix is announced, I typed the following command to the remote connection:

```
PS C:\Users\Cyrus> ncat 0.tcp.jp.ngrok.io 11647
command: ghunt email nuttychud1337@gmail.com

     .d8888b.  888    888                   888
    d88P  Y88b 888    888                   888
    888    888 888    888                   888
    888        8888888888 888  888 88888b.  888888
    888  88888 888    888 888  888 888 "88b 888
    888    888 888    888 888  888 888  888 888
    Y88b  d88P 888    888 Y88b 888 888  888 Y88b.
     "Y8888P88 888    888  "Y88888 888  888  "Y888 v2

             By: mxrch (≡ƒÉª @mxrchreborn)
       Support my work on GitHub Sponsors ! ≡ƒÆû


         > GHunt 2.3.3 (≡ƒò╖  Spider Edition) <

≡ƒÄë You are up to date !

[+] Stored session loaded !
[+] Authenticated !

≡ƒÖï Google Account data

[+] Custom profile picture !
=> https://lh3.googleusercontent.com/a-/ALV-UjXQ6R1drK4cCXXPiT_Uyk_3tU7s3LgNc9whHW9uHMlhFeN3ZV8

[-] Default cover picture

Last profile edit : 2026/03/03 07:53:03 (UTC)

Email : nuttychud1337@gmail.com
Gaia ID : 105537409293886803091

User types :
- GOOGLE_USER (The user is a Google user.)

≡ƒô₧ Google Chat Extended Data

Entity Type : PERSON
Customer ID : Not found.

≡ƒîÉ Google Plus Extended Data

Entreprise User : False

[+] Activated Google services :
- Meet

≡ƒÄ« Play Games data

[+] New token for playgames has been generated

[+] Found player profile !

Username : NuttyChud1337
Player ID : a_4279126058039620043
Avatar : https://play-lh.googleusercontent.com/n2E1SEZhkLSgYX0vzRtXvUrc5D4DtNZKj4EFMX_Bk_-yY5Da9HKb4L2iG7tjajZY8RVr
[~] Getting player profile...

[+] Profile is public !

[+] Played to 1 games
[+] Got 0 achievements

[+] Last played game : Earn to Die 2 (2026-03-07 16:08:57 UTC)

≡ƒù║ Maps data

Profile page : https://www.google.com/maps/contrib/105537409293886803091/reviews

[-] No review.

≡ƒùô Calendar data


[+] Public Google Calendar found !

Calendar ID : nuttychud1337@gmail.com
Calendar Timezone : Asia/Hong_Kong

[+] 1 event dumped ! Showing the last 1 one...

ΓòöΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòñΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòñΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòù
Γòæ              Name               Γöé   Datetime (UTC)    Γöé Duration Γòæ
ΓòƒΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓö╝ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓö╝ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓòó
Γòæ Anti NuttyShell Siege Operation Γöé 2026/03/09 05:00:00 Γöé 5 hours  Γòæ
ΓòÜΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòºΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòºΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓòÉΓò¥

≡ƒùâ Download link :
=> https://calendar.google.com/calendar/ical/nuttychud1337@gmail.com/public/basic.ics
```

# Flag

Turns out ghunt just directly give the last game played, so the game is Earn to Die 2.

The flag is `PUCTF26{Earn_To_Die_2}`.
