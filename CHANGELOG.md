# Changelog

All notable changes to DELOS are documented in this file, newest first. DELOS uses one version number on every platform, and each version lists its changes per platform: **Android** ([DELOS-android](https://github.com/DELOS-STREAM/DELOS-android)), **Linux** ([DELOS-linux](https://github.com/DELOS-STREAM/DELOS-linux)) and **Apple** ([DELOS-apple](https://github.com/DELOS-STREAM/DELOS-apple)), in beta on TestFlight from 1.7.0. A change on several platforms is listed under each of them.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and DELOS adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html); what counts as its public API is declared in [VERSIONING.md](https://github.com/DELOS-STREAM/DELOS-android/blob/main/docs/VERSIONING.md).

Versions up to 1.6.3 were released for Android only; 1.7.0 is the first release for Android and Linux. The 0.x versions are development versions, not published releases; 0.1.0 to 0.15.0 are reconstructed or tagged milestones of the history. 1.0.0 is the first public release.

What is not tested on real hardware, and the devices DELOS is tested with: [Android](https://github.com/DELOS-STREAM/DELOS-android/blob/main/docs/NOT_VERIFIED.md), [Linux](https://github.com/DELOS-STREAM/DELOS-linux/blob/main/docs/NOT_VERIFIED.md).

## [Unreleased]

### Android

#### Added
- **Light PlayStation side:** the PlayStation side follows the light theme too, with a light moving background of its own.
- **Theme Auto:** DELOS follows your device's light or dark mode and changes with it at once. It is the default now; a theme you have already saved stays.

#### Changed
- **DELOS version on the start screen:** it stands in the bottom right corner, on the PC and the PlayStation side.
- **XBOX in capitals:** the texts write the name the way it is officially written now.
- **Links to a diagnostic log:** the log you send with a problem report opens on the DELOS website.

#### Fixed
- **Video settings your device can really play:** DELOS now tries out what your device can decode and leaves out resolutions and frame rates that do not work. If a saved setting asks for too much, the stream starts in the closest one that works instead of ending with an error.
- **DELOS starts on phones with a reduced screen resolution:** on some phones, HONOR for example, it closed a few seconds after every start. (by [@KeithKirenai](https://github.com/KeithKirenai), [#339](https://github.com/DELOS-STREAM/DELOS-android/pull/339))
- **Playing over a VPN:** DELOS finds out how the way to the PC really leads. A PC behind any VPN gets a picture, and a PC at home keeps the full speed while a VPN is on.
- **Remote Input stays connected:** using the device as a controller for the PC in front of you no longer ends after ten seconds with a video error, and the screen says what it does.
- **Statistics and DELOS Geranos:** the statistics no longer lie over the touch controls.
- **Dual screens:** the game on the second screen changes at once, with a short glide that no longer slows the main screen down.
- **TV remote and the DELOS keyboard:** the remote now moves on the keyboard, types and closes it.
- **Light theme:** circles, cards and buttons no longer have black lines at their sides.
- **Small covers and pictures:** the covers under Last played, small avatars and logos are smooth instead of jagged, above all on a TV.
- **Devices and pairing on small screens:** titles, names and states are shown whole. The circles get smaller first, then the names stand beside them.
- **Streaming time on the home screen:** the texts under a game are no longer cut at the top while you change games.

### Apple (beta, not yet on TestFlight)

#### Added
- **iPhone Duo in every pose:** the welcome shows what DELOS does closed, open, bent like a book and standing on a table, and the tutorial lets you try each pose. Both halves of the display are always used, no cover lies on the fold, and everything glides to its new place when you bend or open the phone.
- **Light PlayStation side:** the PlayStation side follows the light theme too, with a light moving background of its own.
- **Theme Auto:** DELOS follows your device's light or dark mode and changes with it at once. It is the default now; a theme you have already saved stays.

#### Changed
- **DELOS version on the start screen:** it stands in the bottom right corner, on the PC and the PlayStation side.
- **XBOX in capitals:** the texts write the name the way it is officially written now.

#### Fixed
- **Playing over a VPN:** a PC behind a VPN now sends a picture instead of only connecting. DELOS sees on its own that the way leads through a VPN.
- **Remote Input stays connected:** using the device as a controller for the PC in front of you no longer ends after a few seconds, and the screen says what it does.
- **Light theme:** the selected row of the side menu is no longer bright yellow, and the letters in the settings search are no longer grey.
- **Many PCs or consoles:** the circles stand in one row that scrolls sideways. They no longer lie over the button and the texts on a closed iPhone Duo, are cut at the screen's edge or turn grey.
- **Adding a PlayStation on an iPhone:** the title, the consoles found and their states are shown whole.
- **Devices and pairing on small iPhones:** titles and names are shown whole, the circles get a little smaller instead.
- **Statistics and DELOS Geranos:** on iPhone and iPad the statistics no longer lie over the touch controls.
- **Small covers and pictures:** the covers under Last played, small avatars and logos are smooth instead of jagged, above all on Apple TV.

## [1.7.4] - 2026-12-27
_Lower latency everywhere, smooth streams and a steady camera on the Steam Deck, and a library that no longer stutters or waits for a sleeping PC._

### Android

#### Fixed
- **Lower latency:** the picture reaches the screen sooner, most of all in 60 FPS streams on 120 Hz screens and on Snapdragon devices with Android 13 or newer, which now always decode in their fastest mode.
- **Streams that did not start on Wi-Fi 7:** on some devices the connection broke down just as a stream started. It now stays up.
- **DELOS no longer freezes when the PC is asleep or off:** coming back to the library works at once.
- **Smoother library:** moving through your games one by one no longer stutters, and the decorations around it use less power.
- **Readable text everywhere:** the stream menu and everything else drawn over the game is readable in the light theme too, and the smallest texts are larger.
- **Streams at unusual screen sizes:** a stream at the device's own resolution or at a custom size now starts even when that size is an odd number of pixels.
- **Sound after a Wi-Fi hiccup:** delayed sound catches up with the picture instead of staying late.
- **PlayStation buttons:** a press lost on the way to the console is sent again much sooner.
- **PC names:** DELOS no longer calls every PC a Vibepollo while it connects and pairs.
- **Holding a direction at the end of the library:** the row goes round once and runs on, or stops at the end, instead of creeping along with no game selected.

### Linux

#### Fixed
- **Smoother streams without HDR in Game Mode:** on a Steam Deck, frames are no longer left out while the statistics, the menu or the mouse are busy, and the picture arrives sooner.
- **A stick set as a mouse in Steam:** the game's camera no longer stutters back while you turn it, with or without HDR, and it turns as far as you push the stick. The same goes for any mouse captured by the stream.
- **Smoother library:** moving through your games one by one no longer stutters, and the decorations around it use less power.
- **Readable text everywhere:** the stream menu and everything else drawn over the game is readable in the light theme too, and the smallest texts are larger.
- **Streams at unusual screen sizes:** a stream at the screen's own resolution or at a custom size now starts even when that size is an odd number of pixels.
- **Controllers:** the sticks and buttons are read more often, which shortens the way to the game on screens faster than 60 Hz.
- **Sound after a Wi-Fi hiccup:** delayed sound catches up with the picture instead of staying late, and a lost packet no longer holds it up.
- **PlayStation buttons:** a press lost on the way to the console is sent again much sooner.
- **PC names:** DELOS no longer calls every PC a Vibepollo while it connects and pairs.
- **Holding a direction at the end of the library:** the row goes round once and runs on, or stops at the end, instead of creeping along with no game selected.

### Apple (beta, TestFlight 1.7.3 build 10703.1; Mac 1.7.4)

#### Fixed
- **Lighter interface:** the decorations of the interface and the Nebula and Bokeh backgrounds use less power.
- **Lower latency:** after a late picture the stream catches up instead of staying a little behind.
- **Readable text everywhere:** the stream menu and everything else drawn over the game is readable in the light theme too, and the smallest texts are larger.
- **The device's own resolution:** streams at the device's own resolution should now start on iPhone Duo and on other iPhones with an odd screen size.
- **Opening the stream menu by touch:** a swipe from the very bottom edge now opens the stream menu instead of leaving DELOS or doing nothing.
- **Sound after a Wi-Fi hiccup:** delayed sound catches up with the picture instead of staying late.
- **PlayStation buttons:** a press lost on the way to the console is sent again much sooner.
- **PC names:** DELOS no longer calls every PC a Vibepollo while it connects and pairs.
- **Holding a direction at the end of the library:** the row goes round once and runs on, or stops at the end, instead of creeping along with no game selected.

## [1.7.3] - 2026-12-24
_The full Home and your own look on TVs, smoother menus on Android TV and Apple TV, calmer fast scrolling everywhere, and streams on iPhone and iPad that close and return properly._

### Android

#### Added
- **Problem reports from a TV:** Android TV now shows a QR code after you share the log or report a problem, so you finish on your phone.

#### Changed
- **The full Home on TVs:** Android TV now shows the game's description, ratings, developer and publisher right on Home, as tablets do.
- **Smoother menus on Android TV:** moving between games and through menus is lighter work for TVs and TV boxes. They draw a simpler look, without glows and with still backgrounds.
- **Your own look on Android TV:** the theme, background, blur and opacity can now be chosen on a TV too.
- **Room at the edges of a TV:** the interface keeps a safe distance from the edges, so a TV that crops the picture cuts nothing off.
- **Calmer fast scrolling:** when you hold a direction, games pass at a steady pace and their details appear where you stop.
- **DELOS background:** the Animated background setting has a new name, so it is not confused with App background.
- **Softer scrolling on Android TV:** the row of games now glides and slows down gently, as on other devices.

#### Fixed
- **Colors of cards and menus:** they now follow the color palette you choose instead of staying blue.
- **App settings on tablets and TVs:** the rows no longer run under the help panel.
- **Game info on Android TV:** the page no longer runs under the logo and the button hints while you scroll.
- **Nebula on TVs:** the Nebula background no longer breaks into squares.
- **View button on NVIDIA Shield TV:** the View (−) button of a controller now opens the side menu.
- **Settings on Android TV:** opening Settings on a TV no longer freezes DELOS or restarts the TV.
- **Settings tabs on Android TV:** the tabs now stay in place while you move over them, and Up from the first setting takes you to the open tab.
- **Steady HDR brightness:** the Compact statistics and the volume dial no longer change the brightness of an HDR stream.
- **HDR on more devices:** the HDR setting now also shows on devices that support HDR but describe it differently.

### Apple (beta, TestFlight 1.7.3 build 10703)

#### Added
- **Problem reports from Apple TV:** Apple TV now shows a QR code when you report a problem, so you finish on your phone.

#### Changed
- **The full Home on Apple TV:** Home now shows the game's description, ratings, developer and publisher, as on an iPad.
- **Faster menus on Apple TV:** the stream menu, Settings and the settings search open and move faster. Apple TV draws a simpler look: plain panels, still backgrounds and no glows.
- **Lighter sharpening:** Sharpen only needs clearly less graphics power, which helps most on older Apple TVs.
- **Calmer fast scrolling:** when you hold a direction, games pass at a steady pace and their details appear where you stop.
- **DELOS background:** the Animated background setting has a new name, so it is not confused with App background.

#### Fixed
- **Colors of cards and menus:** they now follow the color palette you choose instead of staying blue.
- **Leaving DELOS during a stream:** on iPhone and iPad the stream now closes properly when you go to the Home Screen and connects again when you return. A short look at your notifications does not interrupt it.
- **Disconnect and Quit app:** you are back in the library at once, even when the PC answers slowly.
- **Games row on Apple TV:** the row now always moves along with the selected game, and jumping from the first game to the last keeps it selected.
- **Fast scrolling through games:** pressing quickly past the last game no longer makes the row jump or leaves the selected game off the screen.
- **Sound on Apple TV:** the sound should no longer crackle or drop out on an Apple TV that is busy with a demanding stream.
- **Virtual display on Vibepollo:** DELOS no longer turns off the PC's own virtual display setting, and with it the automatic frame limit.
- **Siri Remote on Home:** the remote now reaches your games right after DELOS opens.
- **Ending a stream:** DELOS could crash in rare cases at the moment a stream ended.
- **Screenshots on iPhone:** a screenshot of an HDR stream made with the iPhone's buttons is no longer upside down.
- **Settings tabs on Apple TV:** switching tabs quickly now always selects the first setting of the new tab.
- **Settings search on Apple TV:** the selected result is always fully visible.
- **HDR on PCs without it:** when your PC cannot stream HDR, DELOS now tells you and streams in SDR.
- **Mouse clicks from a controller:** a click you hold while turning mouse emulation off no longer stays pressed on the PC.
- **Guide button tip:** the tip after the stream menu tour now shows for your connected controller even if you last touched the screen.

### Linux

#### Added
- **Rumble feel in Settings:** you can now choose the Rumble feel in Settings, for each game and for PlayStation.

#### Changed
- **Full look on a TV:** DELOS in Steam's Big Picture on a TV now has all its effects, and DELOS Pearl and DELOS Tide in Settings.
- **Calmer fast scrolling:** when you hold a direction, games pass at a steady pace and their details appear where you stop.
- **DELOS background:** the Animated background setting has a new name, so it is not confused with App background.

#### Fixed
- **Your own Steam Input layouts on the Steam Deck:** DELOS now follows the controller layout you set in Steam, so a stick used as a mouse should no longer jitter. Not tested on a Steam Deck yet. (by [@waspsoton](https://github.com/waspsoton), [#56](https://github.com/DELOS-STREAM/DELOS-linux/issues/56))
- **Sound in long streams:** if the sound stops during a stream, DELOS starts it again, and the back buttons and the stream menu keep working.
- **Smoother Balanced:** slow camera pans with Balanced frame pacing no longer judder.
- **Waiting for the PC:** if the PC is still waking up or starting, DELOS tries again instead of failing at once.
- **Clear messages when a stream cannot start:** DELOS now says why, for example when the PC no longer knows this device.
- **Fast and ultrawide screens:** Warp Drive and Warp 2 now start at high frame rates, and so do streams at 5120 × 1440 and above 240 Hz.
- **Streaming over a VPN:** streams through a VPN now use smaller packets that fit the connection.
- **HDR on PCs without it:** DELOS tells you when the PC cannot stream HDR and continues in SDR.
- **Virtual controller:** the PC no longer keeps the virtual controller after a stream.
- **Colors of cards and menus:** they now follow the color palette you choose instead of staying blue.

## [1.7.2] - 2026-12-22
_A tour of the stream menu, the Guide button straight to your PC, smoother camera pans with Balanced, Steam's keyboard on the Steam Deck, and smoother streams on Apple TV._

### Android

#### Added
- **Stream menu tour:** the first time you open the stream menu, a short tour explains its buttons one by one. You can try each one, go back or end the tips. Back in the game, a tip shows how to send Guide to your PC.

#### Changed
- **Side menu on tablets and TVs:** on a tablet, a large window or a TV the side menu floats over the content as a rounded box, as on the iPad.
- **Mouse wheel:** with a mouse (a Chromebook, Samsung DeX) the wheel now scrolls the library and lists smoothly, a line per notch.
- **Guide button:** the Guide (Xbox, PS, Home) button now goes straight to your PC, so the Steam overlay or Game Bar opens with one press. The stream menu opens with Select + Start pressed together, or a tap of Back.

#### Fixed
- **Smooth camera pans with Balanced:** Balanced frame pacing no longer skips a frame when frames arrive a little unevenly, so smooth camera movement no longer jitters, as it did since 1.7.0.
- **Game details in the library:** every game in the library now gets its description, ratings and facts, not only the one you stopped on for a moment.
- **Library on tablets and big screens:** the game's description and tags use the whole width beside the ratings, so the tags no longer have to scroll.
- **Readable labels:** the grey labels under the ratings and in the facts card get brighter over a bright game background, just enough to stay readable.
- **Download card:** the card that shows artwork and metadata downloads blurs the covers under it again, not just the background.
- **Tutorial:** pressing Select + Start in the tutorial's stream lesson now opens the stream as it should. The demo menu and the Game info card blur what is behind them, and the button to press is no longer cut off when it turns into "Nice!".
- **Hints on TVs:** the first-use hints on a TV now show the Guide and PS buttons too; on the few TVs that keep that button for themselves, holding Back sends it instead.

### Linux

#### Added
- **On-screen controls on touch screens:** the Steam Deck's screen and other touch screens can show the on-screen gamepad during a stream (not checked in a real stream yet).
- **PyroWave in HDR:** PyroWave streams now show in HDR on HDR screens (not checked on an HDR screen yet).
- **Warp Drive and Warp 2:** the PC renders two or four times as many frames, for the lowest latency (not checked against a PC yet).
- **Stream menu tour:** the first time you open the stream menu, a short tour explains its buttons one by one. You can try each one, go back or end the tips. Back in the game, a tip shows how to send Guide to your PC.
- **Tips in the first stream:** the first stream shows how to open the stream menu, and the first PlayStation stream shows its buttons, as on Android.
- **Discord status:** while you play, your Discord profile shows the game you stream with DELOS, its cover and how long you have played; outside a stream it shows where in DELOS you are. You can turn it off in Settings → Appearance.

#### Changed
- **Guide button:** the Guide (Xbox, PS, Home) button now goes straight to your PC, so the Steam overlay or Game Bar opens with one press. The stream menu opens with Select + Start pressed together, or a tap of Back.
- **Side menu on big screens:** on a large monitor or a TV the side menu floats over the content as a rounded box, as on the iPad.

#### Fixed
- **Game details in the library:** every game in the library now gets its description, ratings and facts, not only the one you stopped on for a moment.
- **Steam's keyboard:** text typed on Steam's keyboard (Steam + X) now reaches your PC exactly as you type it, accents, digits and @ included, whatever keyboard layout the PC uses. A keyboard you plug in still works as before, so games read it as usual.
- **Language on the Steam Deck:** in Game Mode DELOS now uses Steam's language when you have not chosen one, even if the desktop is in another language.
- **Steam button on the Steam Deck:** the Steam button stays Steam's, so Steam + X opens only Steam's keyboard, not the Game Bar on your PC. L4 sends Guide to your PC.
- **Steam Deck on the desktop:** started from the desktop, one press of the D-pad, A or B moved DELOS twice; now it moves once.
- **Library on big screens:** in a wide window or on a TV the game's description and tags use the whole width beside the ratings, so the tags no longer have to scroll.
- **Readable labels:** the grey labels under the ratings and in the facts card get brighter over a bright game background, just enough to stay readable.
- **Download card:** the card that shows artwork and metadata downloads blurs the covers under it again, not just the background.
- **Stream menu button on the Steam Deck:** the tips and the tutorial now say R4 opens the stream menu, as it does.
- **Tutorial:** the demo menu and the Game info card blur what is behind them, and the button to press is no longer cut off when it turns into "Nice!".
- **Safer updates:** the installer checks a new version before it replaces the one you have, and if an update goes wrong you can go back to the previous version with `delos-installer.sh --rollback`. Only one previous version is kept, and removing DELOS removes it too. (by [@waspsoton](https://github.com/waspsoton), [#44](https://github.com/DELOS-STREAM/DELOS-linux/pull/44))

### Apple (beta, TestFlight 1.7.2 build 10702.6)

#### Added
- **Stream menu tour:** the first time you open the stream menu, a short tour explains its buttons one by one. You can try each one, go back or end the tips. Back in the game, a tip shows how to send Guide to your PC.
- **Updates on the Mac:** the Mac version from the website now finds new versions itself, downloads them and installs them with one press, then starts DELOS again.
- **Discord status on the Mac:** while you play, your Discord profile shows the game you stream with DELOS, its cover and how long you have played; outside a stream it shows where in DELOS you are. You can turn it off in Settings → Appearance.

#### Changed
- **Guide button:** the Home (Guide) button now goes straight to your PC, so the Steam overlay or Game Bar opens with one press. The stream menu opens with Select + Start pressed together.
- **Side menu on the Mac:** the side menu floats over the content as a rounded box, as on the iPad.
- **Start screen lined up:** the PCs on the start screen and the players under Who's playing? line up with the DELOS logo.
- **DELOS Pearl settings in the stream menu:** its settings open together as one group under Mode.
- **Background:** the edges of the background darken softly, as on Android.
- **The name DELOS:** the app now writes its name as DELOS everywhere, in every language.
- **Interface size on the Mac:** on a big screen or a TV the Mac shows the interface at the iPad Pro's size, with more room for your games.

#### Fixed
- **Streams on Apple TV:** the Apple TV now shows the stream through the system's own video layer, as other streaming apps do, so 4K 60 FPS HDR streams play more smoothly and HDR works on every tvOS version. Effects such as DELOS Pearl and DELOS Tide still work.
- **Apple TV switching the TV's mode:** when the Apple TV switches the TV to the stream's frame rate, DELOS now follows the new rate, so a 60 FPS stream no longer stutters on a TV that was set to 50 Hz.
- **Smooth camera pans with Balanced:** Balanced frame pacing no longer skips a frame when frames arrive a little unevenly, so smooth camera movement no longer jitters.
- **Game details in the library:** every game in the library now gets its description, ratings and facts, not only the one you stopped on for a moment.
- **Library on tablets and big screens:** the game's description and tags use the whole width beside the ratings, so the tags no longer have to scroll.
- **Keyboard on the iPhone:** the DELOS keyboard in a stream sat too far to the right, partly off the screen; now it fills the screen's width.
- **Lighter HDR:** HDR streams on the iPhone, iPad and Mac take half the memory per frame, which leaves more room for smooth playback.
- **Video renderer in Debug info:** testers can switch how the video is drawn in Settings → About → Debug info, to compare when a stream is not smooth.
- **Readable labels:** the grey labels under the ratings and in the facts card get brighter over a bright game background, just enough to stay readable.
- **Smoother library on the Mac and Apple TV:** the moving background, the game art's slow tilt, the pulse around the selected game and animated covers now play on their own, so the library stays smooth even on a 4K TV at 144 Hz. Everything looks the same as before; the Mac also no longer draws at a needlessly high resolution.
- **Tutorial:** pressing Select + Start in the tutorial's stream lesson now opens the stream as it should, and the Game info card blurs the covers behind it.
- **Hints on Apple TV:** the first-use hints on Apple TV now show the Guide and PS buttons too.

## [1.7.1] - 2026-12-20
_Liquid glass on Android and Linux, an interface that follows the real size of your screen, swiping between tabs, layouts that fit every screen, and fixes for Bluetooth sound, the controller on Linux and streams on Apple TV._

### Linux

#### Added
- **Update from inside DELOS:** When a new version is out, Update downloads it, checks it, installs it and starts DELOS again, as on Android. It works for the standard package, the Flatpak and the Arch package; the Arch package asks for your password.

#### Changed
- **Liquid glass:** buttons, chips and badges are clear glass that bends the light, and tips, the settings help, menus, cards and dialogs blur what lies behind them so their text reads well, like on Apple devices. Their edges catch a soft light at the top and bottom, a thin dark line at their sides sets them off the background, and big glass blurs only lightly, so the background still shows through.
- **Glass follows the tilt on the Steam Deck:** the bright edge of the glass moves round as you tilt the Steam Deck, as on Android and iPad.
- **Stream menu in glass:** the stream menu's buttons, the Screenshot button and its pop-up cards are liquid glass over the game, like on the iPad, with a lighter shadow under the buttons. A help text no longer splits a number from its unit (such as 60 fps) across two lines.
- **New installer:** DELOS-Installer opens one DELOS window that walks you through the install and always brings the newest version. When DELOS is already installed, it offers Update, Repair or Remove.
- **Interface scale:** on a handheld's own screen DELOS now uses the screen's real size, so text and buttons are as large as on other handhelds. Settings → Appearance → Interface scale makes everything smaller or larger (80–120 %); Automatic puts it back.
- **Easier to read:** the status bar, the button hints, the tabs and the small texts (settings help, labels, badges, game info) are larger.
- **Settings header:** in Settings, PlayStation settings and app settings, the title, the tabs and a round search (or Reset all) button share one row, so the list and its help are taller. Tabs scroll when they do not fit. PlayStation settings can be searched too.
- **Swipe between tabs:** on a touch screen, swiping sideways over the settings or the artwork changes the tab; the page follows your finger and the next tab slides in, also with L1 and R1.
- **Settings values:** a setting's value stands beside its name whenever there is room, and long values are never cut off. On narrow screens every setting in the list shows its value in a wide selector under its name, a long name beside a switch takes two lines instead of scrolling, the help under the list keeps one height while you move through it, and a setting's help always starts with its name.
- **Statistics:** the Overlay button in the stream menu now opens its own page: turn the statistics on or off, pick Full or Compact and make them smaller or larger (80–120 %). The size is also in Settings → Display → Statistics.
- **First start:** after the tutorial and the device check, DELOS opens its start screen, where you can pair a PC or a PlayStation, instead of a screen for PCs only.
- **Side menu:** the menu grows wider when your streaming time needs the room, instead of cutting it short.
- **Smoother rows:** the soft edge of a row of covers or tabs fades away as the row reaches its end, the old game name glides away when you move to the next game, and the settings tabs keep the chosen tab first.
- **Game facts as tiles:** the developer, publisher, release date, port, engine and series of a game show as small tiles with icons.
- **The name DELOS:** the app now writes its name as DELOS everywhere, in every language.
- **Tab buttons named for your controller:** the LB/RB (or L1/R1) badges beside the tabs follow the controller you hold.
- **Easier number entry:** number fields take a decimal comma too and open the number keyboard.
- **Light theme game menu:** the game menu reads well in the light theme.
- **Settings help on small screens:** the settings help fits small screens.
- **Kishi V3 Pro feels PS5 haptics (not checked on a V3 Pro yet):** the Razer Kishi V3 Pro now plays a PS5 game's DualSense haptics as detailed vibration in both grips, like the V3 Pro XL, instead of plain rumble.

#### Fixed
- **Controller keeps working:** a rare error no longer stops the controllers for the rest of the session, and in Steam's Game Mode the menus no longer ignore the controller after Steam's own menu was open.
- **DELOS starts again on the Steam Deck:** a DELOS left running on the desktop no longer stops it from starting in Game Mode.
- **Smoother scrolling on Linux:** the glow around the chosen cover is drawn once instead of on every frame, so scrolling the library stutters far less. DELOS also keeps more covers and backgrounds ready, so scrolling back and forth stays smooth on the Steam Deck.
- **PC names on the start screen:** a long name breaks only between words or after a hyphen, never in the middle of a word.
- **Bitrate slider:** the knob sits where its value is: the track grows by steps, so 80 Mbps no longer sits at the far left.
- **Tips name each button once:** a tip that shows its buttons in the text no longer repeats them at its end.
- **Start screen hints:** A says Open on PC settings and the profile, Pair on the add circle and Connect on a PC or console.
- **Settings values centred:** a setting's value, arrows, slider or switch sit in the middle of its row again, also under a note such as "From profile".
- **Battery icon:** its empty part no longer lets a red game background show through, so it never looks red while charging.
- **Moving the window:** when DELOS runs in a window, drag it by the empty part of the top bar; its buttons and the PC | PlayStation switch still work.
- **Small screens:** dialogs, menus, the problem and update cards and the device details fit small screens, the installer fits a small window, and a focused button never touches the edge of its card.
- **Game info:** while you scroll, the page no longer shows behind the top bar, and its end stays clear of the button hints.
- **Library end:** the last game's cover rests in the corner again instead of leaving an empty space after it.
- **Game menu:** the Metadata menu and the IGDB match list open beside their cover again.
- **Start screen:** the D-pad no longer lands on the PC | PlayStation switch; L1 and R1 change it.
- **Tips:** a tip now appears like a bubble: it taps onto what it points at with a ripple, half a second after the screen opens, sits right beside the thing it explains, and the thing it points at stays bright above the darker background. The game's name on a focused cover stays clear of the Game info button. Its Close button sits at the bottom in the middle, and and every tip has fully round ends, however tall it is. On the smallest screens the Game info tip shows too.
- **Animated artwork speed:** animated covers and backgrounds from SteamGridDB play at their own speed again, on the home screen and in the artwork picker; before, they could run too slow or too fast.
- **Stream statistics:** the scrolling row of readings fades at its ends without blurring, so a word sliding in no longer looks cut off.

### Android

#### Changed
- **Liquid glass:** buttons, chips and badges are clear glass that bends the light, and tips, the settings help, menus, cards and dialogs blur what lies behind them so their text reads well, like on Apple devices. Their bright edge catches the light and moves round the glass as you tilt the device, a thin dark line at their sides sets them off the background, and big glass blurs only lightly, so the background still shows through.
- **Stream menu in glass:** the stream menu's buttons, the Screenshot button and its pop-up cards are liquid glass over the game, like on the iPad, with a lighter shadow under the buttons. A help text no longer splits a number from its unit (such as 60 fps) across two lines.
- **Interface scale:** DELOS now uses the real size of your screen, so text and buttons are as large on a small handheld or a phone as on a 7-inch handheld. Settings → Appearance → Interface scale makes the whole interface smaller or larger (80–120 %); Automatic puts it back.
- **Easier to read:** the status bar, the button hints, the tabs and the small texts (settings help, labels, badges, game info) are larger.
- **Settings header:** in Settings, PlayStation settings and app settings, the title, the tabs and a round search (or Reset all) button share one row, so the list and its help are taller. Tabs keep their names on phones and scroll when they do not fit. PlayStation settings can be searched too.
- **Start screen on phones:** the PC | PlayStation switch sits in the top bar, so the start screen fits without scrolling.
- **Tablets:** on a large tablet the library shows the game's details and ratings beside a bigger cover row, game info puts the story beside the launch trailer, the start screen shows the chosen PC with its last played games, and the settings help grows with the screen.
- **Swipe between tabs:** on a touch screen, swiping sideways over the settings or the artwork changes the tab; the page follows your finger and the next tab slides in, also with L1 and R1.
- **Settings values:** a setting's value stands beside its name whenever there is room, and long values are never cut off. On narrow screens every setting in the list shows its value in a wide selector under its name, a long name beside a switch takes two lines instead of scrolling, the help under the list keeps one height while you move through it, and a setting's help always starts with its name.
- **Statistics:** the Overlay button in the stream menu now opens its own page: turn the statistics on or off, pick Full or Compact and make them smaller or larger (80–120 %). The size is also in Settings → Display → Statistics.
- **First start:** after the tutorial and the device check, DELOS opens its start screen, where you can pair a PC or a PlayStation, instead of a screen for PCs only.
- **Side menu:** the menu grows wider when your streaming time needs the room, instead of cutting it short.
- **Smoother rows:** the soft edge of a row of covers or tabs fades away as the row reaches its end, the old game name glides away when you move to the next game, and the settings tabs keep the chosen tab first.
- **Game facts as tiles:** the developer, publisher, release date, port, engine and series of a game show as small tiles with icons.
- **The name DELOS:** the app now writes its name as DELOS everywhere, in every language.
- **Kishi V3 Pro feels PS5 haptics (not checked on a V3 Pro yet):** the Razer Kishi V3 Pro now plays a PS5 game's DualSense haptics as detailed vibration in both grips, like the V3 Pro XL, instead of plain rumble.
- **Easier number entry:** number settings accept a decimal comma and open a number keyboard.

#### Fixed
- **Sound over Bluetooth:** the game's sound no longer gets quieter after a minute while the interface sounds stay loud.
- **PC names on the start screen:** a long name breaks only between words or after a hyphen, never in the middle of a word.
- **Bitrate slider:** the knob sits where its value is: the track grows by steps, so 80 Mbps no longer sits at the far left.
- **Tips name each button once:** a tip that shows its buttons in the text no longer repeats them at its end.
- **Start screen hints:** A says Open on PC settings and the profile, Pair on the add circle and Connect on a PC or console.
- **Settings values centred:** a setting's value, arrows, slider or switch sit in the middle of its row again, also under a note such as "From profile".
- **Battery icon:** its empty part no longer lets a red game background show through, so it never looks red while charging.
- **Shoulder buttons named like your controller:** the tab badges say LB and RB on an Xbox-style controller and L1 and R1 on a PlayStation one, like the button hints.
- **Settings help on small screens:** the help's icon gets smaller so the text fits, and with reduced motion the help steps through its pages.
- **Small screens:** dialogs, menus, the problem and update cards and the device details fit small screens, and a focused button never touches the edge of its card.
- **Game info:** while you scroll, the page no longer shows behind the top bar.
- **Library end:** the last game's cover rests in the corner again instead of leaving an empty space after it.
- **Game menu:** the Metadata menu and the IGDB match list open beside their cover again.
- **Start screen:** the D-pad no longer lands on the PC | PlayStation switch; L1 and R1 change it.
- **Tips:** a tip now appears like a bubble: it taps onto what it points at with a ripple, half a second after the screen opens, sits right beside the thing it explains, and the thing it points at stays bright above the darker background. The game's name on a focused cover stays clear of the Game info button. Its Close button sits at the bottom in the middle, and every tip has fully round ends, however tall it is. On the smallest screens the Game info tip shows too. On your first PlayStation stream, the tip about your PlayStation's buttons stands in the middle of the screen, clear of the statistics and the game's menu.
- **Dialogs above the keyboard:** on phones a dialog stays above the keyboard, so its fields stay reachable while you type.
- **Light theme:** the game menu's card is light in the light theme, so its options and the red Quit app are easy to read; in the dark theme the red is a little lighter too.
- **Stream statistics:** the scrolling row of readings fades at its ends without blurring, so a word sliding in no longer looks cut off.

### Apple (beta, TestFlight 1.7.0 build 10700.8)

On TestFlight as a new build of 1.7.0.

#### Changed
- **Interface scale:** DELOS now uses the real size of your screen, so text and buttons are as large on an iPhone or iPad as on a 7-inch handheld, and a little larger on big iPads. Settings → Appearance → Interface scale makes the whole interface smaller or larger (80–120 %); Automatic puts it back.
- **Easier to read:** the status bar, the button hints, the tabs and the small texts (settings help, labels, badges, game info) are larger.
- **Settings header:** in Settings, PlayStation settings and app settings, the title, the tabs and a round search (or Reset all) button share one row, so the list and its help are taller. Tabs keep their names on iPhone and scroll when they do not fit. PlayStation settings can be searched too.
- **Start screen on iPhone:** the PC | PlayStation switch sits in the top bar, so the start screen fits without scrolling.
- **iPad:** on a large iPad the library shows the game's details and ratings beside a bigger cover row, game info puts the story beside the launch trailer, the start screen shows the chosen PC with its last played games, and the settings help grows with the screen.
- **Artwork on iPhone:** the artwork picker and its filter use a compact layout that fits the iPhone screen.
- **Swipe between tabs:** swiping sideways over the settings or the artwork changes the tab; the page follows your finger and the next tab slides in, also with L1 and R1.
- **Settings values:** a setting's value stands beside its name whenever there is room, and long values are never cut off. On narrow screens every setting in the list shows its value in a wide selector under its name, a long name beside a switch takes two lines instead of scrolling, the help under the list keeps one height while you move through it, and a setting's help always starts with its name.
- **Statistics:** the Overlay button in the stream menu now opens its own page: turn the statistics on or off, pick Full or Compact and make them smaller or larger (80–120 %). The size is also in Settings → Display → Statistics.
- **Smoother rows:** the soft edge of a row of covers or tabs fades away as the row reaches its end, the old game name glides away when you move to the next game, and the settings tabs keep the chosen tab first.
- **Game facts as tiles:** the developer, publisher, release date, port, engine and series of a game show as small tiles with icons.
- **Easier-to-read glass:** tips, the settings help, menus, cards and dialogs blur what lies behind them, so their text reads better; small buttons, chips and badges stay clear glass that bends the light.
- **First start:** after the tutorial and the device check, DELOS opens its start screen, where you can pair a PC or a PlayStation.
- **Side menu:** the menu grows wider when your streaming time needs the room, instead of cutting it short.
- **Tab buttons named for your controller:** the LB/RB (or L1/R1) badges beside the tabs follow the controller you hold.
- **Easier number entry:** number fields take a decimal comma too and open the number keyboard.
- **W A S D:** the W, A, S and D keys move the focus like the arrow keys.
- **Version on the welcome screen:** the first screen shows which version of DELOS you have.
- **Kishi V3 Pro feels PS5 haptics (not checked on a V3 Pro yet):** the Razer Kishi V3 Pro now plays a PS5 game's DualSense haptics as detailed vibration in both grips, like the V3 Pro XL, instead of plain rumble.

#### Fixed
- **Streams start on Apple TV:** DELOS no longer closes the moment a stream starts on an Apple TV.
- **Smoother settings on iPhone and iPad:** switching settings tabs with L1/R1 no longer stutters, even into the long Controls tab.
- **Smoother home screen on iPad:** holding the D-pad through the games no longer stutters at the soft edges of the row.
- **PC names on the start screen:** a long name breaks only between words or after a hyphen, never in the middle of a word.
- **Bitrate slider:** the knob sits where its value is: the track grows by steps, so 80 Mbps no longer sits at the far left.
- **Tips name each button once:** a tip that shows its buttons in the text no longer repeats them at its end.
- **Start screen hints:** A says Open on PC settings and the profile, Pair on the add circle and Connect on a PC or console.
- **Settings values centred:** a setting's value, arrows, slider or switch sit in the middle of its row again, also under a note such as "From profile".
- **Battery icon:** its empty part no longer lets a red game background show through, so it never looks red while charging.
- **Settings help on small screens:** the help's icon gets smaller so the text fits, and with reduced motion the help steps through its pages.
- **iPad details:** the developer and publisher card on the home screen has a fixed width and lines up with the ratings.
- **Small screens:** dialogs, menus, the problem and update cards and the device details fit small screens, and a focused button never touches the edge of its card.
- **iPhone:** the library filter shows its choices again, and the filter, "Who's playing?" and the problem card keep clear of the Dynamic Island and dim the screen behind them as they should.
- **Game info:** while you scroll, the page no longer shows behind the top bar.
- **Start screen:** the D-pad no longer lands on the PC | PlayStation switch; L1 and R1 change it.
- **Last played on iPad:** the PC card on the start screen shows the games you last played right after DELOS starts, not only after the library was opened.
- **Tips:** a tip now appears like a bubble: it taps onto what it points at with a ripple, half a second after the screen opens, sits right beside the thing it explains, and the thing it points at stays bright above the darker background. The game's name on a focused cover stays clear of the Game info button. Its Close button sits at the bottom in the middle, and every tip has fully round ends, however tall it is. On the smallest screens the Game info tip shows too. On your first PlayStation stream, the tip about your PlayStation's buttons stands in the middle of the screen, clear of the statistics and the game's menu.
- **Typing in a dialog on iPhone:** text fields in dialogs (the SteamGridDB key, a PC's address, a PIN, renaming) keep the keyboard again; before, the focus jumped between the field and Save and nothing could be typed.
- **Enter the SteamGridDB key from your phone:** the QR code screen shows its code and steps again instead of an empty screen.
- **Edge blur on the tabs:** the settings and artwork tabs blur softly at their edges again, like the other rows.
- **Turning your iPad or iPhone:** DELOS turns with you to either landscape side, so a controller with its cable on the other side works too, and Control Center opens from the top again. With iPadOS's Windowed Apps, the iPad still plays a turn to portrait before it stays in landscape; choose Full Screen Apps under Settings → Multitasking & Gestures to avoid it.
- **Light theme:** the info chips on Home and the red Quit app in menus are easy to read again; in the dark theme the red is a little lighter too.
- **Menus and popups:** the little arrow of a menu or a setting's popup is one piece of glass with it, no longer a darker piece stuck onto its edge.
- **Stream menu:** the shadow under the buttons is lighter, and a help text no longer splits a number from its unit (such as 60 fps) across two lines.
- **Stream statistics:** the scrolling row of readings fades at its ends without blurring, so a word sliding in no longer looks cut off.

## [1.7.0] - 2026-12-17
_The first public release for Linux and a TestFlight beta for Apple, DELOS Pearl guided by our own Nacre model, a smoother DELOS Tide, a device benchmark and PlayStation internet play._

### Android

**A sharper, smoother DELOS that knows your device.** DELOS Pearl now runs on our own neural model, DELOS Tide adds frames more smoothly, and a short benchmark tells you which of them your device can handle. PlayStation streams work over the internet too, a new tutorial and short tips show you around, and every screen now fits phones, tablets, TVs and handhelds of any shape.

#### Added
- **Device benchmark for DELOS Pearl and DELOS Tide:** After the tutorial, DELOS tests your device's graphics chip for about half a minute under the same load as a real stream and shows, per stream size, whether DELOS Pearl, DELOS Tide and both together fit. A device that slows down after a while under full load is judged at both speeds, so a setting that only fits before it slows down shows yellow, not red. Settings, the PlayStation and per-game settings and the stream menu then show a green dot (fits), a yellow one (on the edge: it runs, but some frames may drop) or a red one (too slow: greyed out and turned off). DELOS Tide is also greyed out when the screen is too slow for extra frames, such as 60 fps on a 90 Hz screen. The result can be switched to other frame rates with L1 / R1, and a red result says up to which frame rate it would fit. You can run the test again in Settings → Display, and Ignore benchmark limits lets you turn on a red option anyway (not recommended). On TVs, Pearl and Tide are hidden.
- **DELOS Pearl upscaler:** The upscaler is now called DELOS Pearl, and its Pearl mode replaces the old modes. Guided by Nacre 1.2, the pilot version of our own model trained by the DELOS team, it keeps edges, text and surface texture sharp with little halo, and calms compression blocks, ringing and flicker. It works with every codec, including PyroWave, and can be switched live in the stream menu.
- **Smoother DELOS Tide:** DELOS Tide now makes its extra frames between two real pictures instead of guessing ahead, so motion is much smoother for a slightly later picture. Moving edges, the HUD and characters the camera follows stay clean, and frames stay even when a game misses a frame or the graphics chip slows down. It works with every codec, including PyroWave, and runs more smoothly together with Pearl's supersampling.
- **PlayStation internet play:** Turn on Play over the internet in the PlayStation settings, or tick it while pairing a PS5, to play your PS5 from anywhere through PSN; both networks must allow a direct connection. You sign in to PSN once: the sign-in stays on your device, encrypted, until you choose Sign out of PSN, and pairing with another PSN account signs the old one out. On mobile data the stream keeps to a lower bitrate you can set, and an optional switch keeps a home stream going when Wi-Fi drops. (by [@Seth-0](https://github.com/Seth-0), [#193](https://github.com/DELOS-STREAM/DELOS-android/pull/193))
- **New tutorial and tips:** A new tutorial shows the controls for the way you play, with a controller, touch or keyboard and mouse, in five short lessons that wait for you to try each step. If you already use DELOS, you see it once after this update, with the intro and without creating a profile again. Short tips then appear the first time you reach Home, Game info and the stream menu, right next to what they talk about.
- **Ambient mode:** The black bars around the game can show a soft background made from the game itself, blurred or glowing. It can also cut off black bars a game draws inside its own picture, such as in film-style cutscenes, and fill that space too. Turn it on in Settings → Appearance or in the stream menu under More → Visuals.
- **DELOS Pearl and DELOS Tide beyond Snapdragon (not verified on such a device yet):** DELOS Tide now also works on devices with other graphics chips by working out the motion itself. Both are tested only on Snapdragon devices so far, not yet on MediaTek, Exynos or Google Tensor phones and handhelds. If you have such a device, please tell us how they look and run.
- **Edge blur:** Rows and lists that continue past the edge of a panel now blur softly as they fade out. Choose Off, Soft or Strong in Settings → Appearance, also in the PlayStation settings.
- **Surround sound on Auto:** A new Auto choice for Surround sound streams 7.1 or 5.1 when your device can play it, such as a sound system or spatial audio, and stereo otherwise. The statistics show the sound you get.
- **Camera cutout:** Phones with a camera hole or notch get a Camera cutout setting under Display → Picture. Beside the cutout keeps the game next to the camera, and Whole screen draws it under the camera as before. (requested on Discord, [#166](https://github.com/DELOS-STREAM/DELOS-android/issues/166))
- **Device details:** After the device benchmark's result, a second page shows what DELOS found on your device: its name, system, processor, graphics chip and driver, screen and memory. Settings → About → Device details shows it again; include it when you report a problem.
- **PlayStation automatic bitrate on mobile data:** A new switch lets the console adapt the bitrate on mobile data and hotspots while you keep a fixed bitrate at home. It never goes above your bitrate for metered networks.
- **Internet play at a glance:** With a PS5 paired, the PlayStation start screen shows under the greeting whether internet play is on, and where to turn it on when it is not.
- **Neural model:** A Neural model setting, in Settings and on the stream menu's upscaler page, shows which neural network guides DELOS Pearl: Nacre, our own model trained by the DELOS team, in its pilot version 1.2.
- **Sharpness per mode:** DELOS Pearl and Sharpen only now each remember their own Sharpness. In Sharpen only, the Neural model and Supersampling quality rows are hidden, because that mode does not use them.
- **Razer Kishi V3 Pro / Pro XL vibrate in DELOS:** Plugged in by cable, these controllers now rumble in your games. Allow USB access once when Android asks. If the controller pauses after you change its own vibration strength, the rumble comes back when it wakes up. With Interface haptics on, the Kishi also answers in the menus with short clicks.
- **Kishi V3 Pro XL feels PS5 haptics:** On the Razer Kishi V3 Pro XL, a PS5 game's DualSense haptics now play as detailed vibration in both grips, with a deep rumble underneath, instead of plain rumble. Games on a PC through Vibepollo that use DualSense haptics play the same way. The Rumble feel choice is hidden for PlayStation streams while the XL is plugged in, because it does not apply.
- **W A S D on a keyboard:** W, A, S and D move the focus in DELOS like the arrow keys, except while you type in a field.

#### Changed
- **Stream statistics:** Full groups your readings around a frame-timing chart, and Compact is a slim notch at the top that keeps the key readings still and runs the rest past in a row you can swipe. Both stay visible in the stream menu where they fit and hide readings your stream cannot have.
- **Balanced and Smoothest video:** Balanced shows each new frame at the next screen refresh, so the picture reacts sooner. Smoothest video and Balanced with FPS limit no longer let a delay build up.
- **Interface haptics with their own feel:** The handheld and your controllers now answer each action in its own way, the same in both hands: a short sharp tick when you move, a firm thunk when you select, a gentle low swell when you go back, a double buzz on an error and a rising sweep when you switch tabs. The feels are a bit stronger and clearly different from each other.
- **Every screen fits your screen:** The start screen, settings search, Game info, the tutorial, the PlayStation PIN, the device benchmark, statistics and Who's playing? now switch to a layout that fits small and square screens and bigger interface sizes, instead of cutting text or running off the edge.
- **Smooth scrolling with the D-pad:** Holding the D-pad now glides the Home game row, the Game info rows and the stream menu's tiles smoothly and eases them to a stop, like the filter, instead of stepping cover by cover.
- **Room around the focused button:** Buttons in a row sit closer together and make room for the one you focus, so the focus ring never touches its neighbours.
- **Home game info follows your move:** The game's details under its title slide in from the side you move to.
- **Settings on the start screen:** Both sides of the start screen now have their own settings button, under your PCs or your consoles, and the side menu no longer has a settings item. These settings apply to every PC or every console.
- **Sharper default resolution on big screens:** Until you pick a resolution, tablets, TVs and computer monitors now stream at 1080p in their own shape. Phones and handhelds keep a lighter 720p size.
- **PlayStation 4 and PlayStation 5:** PlayStation settings first ask which console, and each keeps its own settings; a PS4 only shows what it can stream. A PS4 is labelled PS4 on the start screen and has its own icon.
- **Xbox and other gamepads stay Xbox pads:** A gamepad that is not a PlayStation controller no longer sends its gyroscope by default, so the PC keeps its Xbox button prompts, sound and rumble. Turn on Settings → Controls → Gyroscope on other gamepads to use its gyroscope.
- **Tablet library layout:** On taller screens such as 4:3 tablets, the row of games now stays at the bottom of the screen and the game background grows to fill more of it. ([#96](https://github.com/DELOS-STREAM/DELOS-android/issues/96), [#98](https://github.com/DELOS-STREAM/DELOS-android/issues/98))
- **PlayStation resolution stays yours:** A PlayStation stream always keeps the resolution you picked instead of dropping to 720p after repeated connection drops.
- **No more "too heavy" message during a stream:** If your device drops frames with DELOS Pearl, supersampling or DELOS Tide, the help of those settings tells you afterwards what to lower.
- **Recently played on Android TV:** The DELOS row on the Android TV and Google TV home screen shows the last games you played on each PC, newest first, with their wide covers. Select one to start it.
- **Game trailers:** Games show only their Steam trailers, which start in the best quality and step down only if your connection cannot keep up.
- **Lighter statistics:** The moving row of the Compact statistics now moves an even 30 times a second and rests in between instead of waking at every screen refresh, so watching the statistics takes less from your device while you play.
- **PlayStation bitrate unlock:** Unlock bitrate now goes up to 100 Mbit/s instead of 200, because a PS5 never sends more.
- **PlayStation frame pacing:** Phase lock is no longer offered for PlayStation streams, because a console cannot support it; if you had it chosen, the stream uses Lowest latency.
- **Stream start:** The settings line in the tunnel now also says whether the stream is SDR or HDR.
- **Screenshot button:** It now sits just above the last tile of the stream menu and steps aside when something else needs the space.
- **Start screen row lines up:** The PCs and consoles on the start screen, and the avatars in Who's playing?, line up with the DELOS logo and keep their names clear of the focus ring.
- **Long-press menu on Home:** Holding a cover's button opens its menu right away, where the cover comes to rest.
- **Settings lists fade alike:** Settings lists now fade the same at the top and the bottom.
- **Removing a PlayStation console:** Select Undo in the removal message to get your console back without pairing again.
- **Android TV banner:** The DELOS tile on Android TV and NVIDIA Shield home screens shows the new artwork of the island at sunset.
- **TV remote:** The tutorial shows a remote control icon when you use a TV remote.
- **AYN handhelds:** On AYN handhelds such as the Odin and the Thor, DELOS recognises the built-in controls and shows their own buttons in hints and the tutorial.
- **Version on the welcome screen:** The welcome screen shows the DELOS version in its bottom-right corner.

#### Removed
- **Fewer stream notices:** DELOS no longer shows the note that the gamepad type may change because of motion sensor emulation.

#### Fixed
- **Smoother DELOS Tide in PlayStation streams:** With DELOS Tide on, a PS5 game, especially one at 30 fps, no longer judders in HDR: every frame now gets its planned moment on the screen, also in PC streams with Lowest latency (not verified in a PS5 stream yet).
- **Black stream:** A stream that connects but never shows a picture now ends after 10 seconds with a message instead of staying black. (by [@waspsoton](https://github.com/waspsoton))
- **Switching the upscaler or frame generation:** Turning them on or off in the stream menu no longer makes the picture go black or flash for a moment.
- **Stream menu:** Keys and mouse buttons you hold when the stream menu opens are let go on the PC, so none stays stuck down. (by [@waspsoton](https://github.com/waspsoton))
- **Starting a game right after Quit game:** A game started while the previous one is still being quit waits until the quit is done, so the late quit can no longer close the new game. (by [@waspsoton](https://github.com/waspsoton))
- **No restart loop with the screen off:** Turning the screen off during a PlayStation stream no longer makes DELOS start and close the stream over and over in the background; the stream comes back once when the screen is on again.
- **First stream on a new device:** A new install on a phone or tablet whose screen is not 16:9 now streams in the screen's own shape right away, instead of 16:9 at 1280 × 720.
- **Total latency in the statistics:** The statistics now show the total latency in every stream, measured the same way on every device and video format: half the ping, the PC's time and the time from a complete picture until DELOS hands it to the screen, including DELOS Tide's small delay. The frame-time chart stays inside its box.
- **Resolution on 16:10 screens:** On a Steam Deck or a 16:10 tablet the video resolution starts at the screen's own HD size, and the PlayStation settings offer the console's sizes instead of showing them as unavailable.
- **PlayStation start:** The controller's B button cancels a PlayStation start again. Coming back to a stream after switching networks starts a fresh connection instead of dropping you to the console list.
- **Mouse clicks from a controller:** A click held in mouse emulation is let go when the controller disconnects or mouse emulation is turned off, instead of staying pressed on the PC.
- **Controller after a game start:** When you cancel a start or come back from a stream and the game has moved in the row, the controller focus now lands on the screen instead of on nothing.
- **Screenshots in HDR streams:** Taking a screenshot no longer fails in an HDR stream with sharpening or the upscaler on.
- **Tutorial on tall phones:** The "How do you play?" cards no longer cover Select and Skip the tutorial on phones with a long, narrow screen. The cards shrink a little when space is short, and the page keeps a clear gap above the buttons on every screen.
- **No benchmark during a stream:** The device benchmark never runs while a stream is on; it waits until the stream ends.
- **Texts that no longer get cut:** Names under the start screen circles, settings help next to the list, the per-game settings title, Game info ratings and dates, and stream menu labels in Spanish, Portuguese, French, Ukrainian and Japanese now show in full.
- **Dialogs on small screens:** A dialog taller than the screen now scrolls its fields and keeps Save and Cancel visible.
- **Stream menu on narrower handhelds:** On devices such as the Retroid Pocket 5, the Odin 2 Mini or the AYN Thor, the first and last stream menu tiles always rest fully on the screen.
- **Settings lists at their ends:** Scrolling to the first or last row of any settings list now goes all the way, so the row and its glow are never half under the faded edge.
- **PC that no longer accepts this device:** When the PC refuses to start a game because it no longer knows this device's pairing, DELOS now says so and tells you to check the device in the host's web UI or pair again. ([#184](https://github.com/DELOS-STREAM/DELOS-android/issues/184))
- **Glow of focused buttons:** A focused pill-shaped button, such as Create profile or a dialog's buttons, now glows along its whole shape instead of showing a round blob in its middle.
- **Pressing a focused row:** The highlight around a focused settings row or list item now squeezes together with the row when you press it, instead of staying behind.
- **Game info only opens on purpose:** Scrolling with a trackpad or mouse wheel over a game's cover no longer opens its game info; click the Game info label instead.
- **Sharpen only with DELOS Tide:** Turning the upscaler on or off in the stream menu while DELOS Tide is on now switches the sharpening at once.
- **Full-screen viewer with a trackpad or mouse:** A trackpad swipe or a tilt of the mouse wheel now moves exactly one screenshot or video and stops at the first and last.
- **Games started from a link:** A game started from a link or shortcut now opens with the DELOS tunnel instead of sliding in from the side.
- **Quit confirmation:** Links that open a game without its title now show the name from the PC when available, or a generic confirmation.
- **PlayStation sign-in:** Sony's sign-in page now fades in and out like the rest of DELOS instead of sliding in from the side.
- **Show hidden apps only where it helps:** The side menu no longer offers Show hidden apps on the start screen, where no games are shown. It appears once a PC's games are open and one of them is hidden.
- **PlayStation sound setting:** Sound on this device no longer shows on devices that cannot take a USB controller, where it did nothing.
- **HDR shortcut named right:** The stream menu's Send keys list now shows the HDR toggle as Win + Alt + B (HDR), which is what it sends, instead of ALT + B. ([#188](https://github.com/DELOS-STREAM/DELOS-android/issues/188))
- **Texts for every system:** Help texts that DELOS also shows on Linux no longer talk about Android: the mouse pointer setting is now called Local mouse pointer, and the language, clock, background and version texts speak of the system.
- **Select on Nvidia Shield TV:** The Select button of a controller on a Shield TV now reaches the game instead of opening the stream menu. (by [@atldirectlogic](https://github.com/atldirectlogic), [#293](https://github.com/DELOS-STREAM/DELOS-android/pull/293))
- **Android emulator on a Mac:** DELOS no longer crashes after you choose a profile in the Android emulator on an Apple-silicon Mac. ([#290](https://github.com/DELOS-STREAM/DELOS-android/issues/290))
- **Welcome screen asks for your input:** The welcome screen asks only for what your device has: the OK button of a TV remote, the controller's button, Return, or a tap on a touchscreen.
- **Reports after DELOS stopped responding:** A problem report after DELOS froze now shows where it got stuck, so the freeze can be found and fixed. ([#185](https://github.com/DELOS-STREAM/DELOS-android/issues/185))
- **Shorter diagnostic log for rumble:** Rumble no longer fills the diagnostic log, so the start of a stream stays in it.
- **Clipboard errors:** When sending or getting the clipboard fails, the message no longer shows technical details that could include the copied text.

### Linux

**The first public release of DELOS for Linux.** It streams from your PC and your PlayStation, with DELOS Pearl, DELOS Tide and the same interface as on Android, and installs on the Steam Deck (SteamOS) and most other Linux systems. The Linux version was Lee's idea ([@waspsoton](https://github.com/waspsoton)). He joined the DELOS team, which for now is just the two of us, and he looks after DELOS for Linux. Thanks, Lee! Below is what changed since the Linux previews.

#### Added
- **Device benchmark for DELOS Pearl and DELOS Tide:** On first start, DELOS tests your graphics chip for about half a minute under the same load as a real stream and shows, per stream size, whether DELOS Pearl, DELOS Tide and both together fit. A device that slows down after a while under full load is judged at both speeds, so a setting that only fits before it slows down shows yellow, not red. Settings, the PlayStation and per-game settings and the stream menu then show a green dot (fits), a yellow one (on the edge: it runs, but some frames may drop) or a red one (too slow: greyed out and turned off). DELOS Tide is also greyed out when the screen is too slow for extra frames, such as 60 fps on a 90 Hz screen. The result can be switched to other frame rates with L1 / R1, and a red result says up to which frame rate it would fit. You can run the test again in Settings → Display, and Ignore benchmark limits lets you turn on a red option anyway (not recommended). Unavailable settings are now shown fully grey.
- **DELOS installer for Linux:** Download one file and double-click it: it offers the package that fits your system, installs it and can add DELOS to Steam with its artwork for Game Mode. Run it again to update or remove DELOS.
- **DELOS Pearl and DELOS Tide on Linux:** The upscaler, Sharpen only and frame generation work in Linux streams too, from Settings or the stream menu, with the same Nacre 1.2, the pilot version of our own model trained by the DELOS team, and the same cleaner picture as on Android. They work in SDR and HDR, and on PyroWave streams, which are SDR only.
- **DELOS Pearl upscaler:** The upscaler is now called DELOS Pearl, and its new Pearl mode replaces the old modes: it keeps edges, text and fine detail sharp while calming the blocks and noise of compression. Pearl and DELOS Tide get their own icons.
- **Smoother DELOS Tide:** DELOS Tide now makes its extra frames between two real pictures instead of guessing ahead, so motion is much smoother for a slightly later picture. Fast camera turns and moving edges look cleaner too.
- **PlayStation internet play:** Turn on Play over the internet in the PlayStation settings to play your PS5 from anywhere through PSN; both networks must allow a direct connection. On mobile data the stream keeps to a lower bitrate you can set, and an optional switch keeps a home stream going when Wi-Fi drops. (by [@Seth-0](https://github.com/Seth-0), [#193](https://github.com/DELOS-STREAM/DELOS-android/pull/193))
- **Tutorial and tips:** A tutorial shows the controls for the way you play, with a controller, touch or keyboard and mouse, in five short lessons that wait for you to try each step. Short tips then appear the first time you reach Home, Game info and the stream menu, right next to what they talk about.
- **Ambient mode:** The black bars around the game can show a soft background made from the game itself, blurred or glowing. Turn it on in Settings → Appearance or in the stream menu under More → Visuals.
- **One Linux package for SteamOS and most systems:** The standard package brings its own video and encryption libraries, so it runs on the Steam Deck and other systems without missing libraries.
- **Linux frame pacing:** Choose how DELOS presents frames in SDR streams; Lowest latency stays the default, with Balanced, Balanced with FPS limit, Smoothest video and Fast V-Sync too. PC streams can also use Phase lock once frame timing is on in Vibepollo.
- **HDR only on HDR screens on Linux:** DELOS offers HDR only when your screen can show it, so an SDR monitor no longer gets an HDR stream it cannot show.
- **Edge blur:** Rows and lists that continue past the edge of a panel blur softly as they fade out. Choose Off, Soft or Strong in Settings → Appearance, also in the PlayStation settings.
- **Smooth scrolling with a controller:** Holding the D-pad glides the game row, the Game info rows and the stream menu's tiles smoothly and eases them to a stop, and buttons in a row make room for the one you focus.
- **Stream statistics on Linux:** The new statistics work on Linux too, with the Compact notch over the game, and a PyroWave stream shows its decoding time.
- **DELOS Pearl and DELOS Tide on PyroWave:** PyroWave streams now get DELOS Pearl, Sharpen only and DELOS Tide like the other codecs, and you can turn them on and off live in the stream menu. With all of them off, PyroWave still shows its picture directly for the lowest delay.
- **DELOS Tide beyond Snapdragon (not verified on such a device yet):** DELOS Tide now also works on devices with other graphics chips by working out the motion itself. If you have such a device, please tell us how it looks and runs.
- **PlayStation streams wait in the background on Linux:** Minimise DELOS or stay in Steam's menu, and your PS5 session is kept for five minutes, so the game is back at once when you return.
- **Brightness, zoom and touch sensitivity on Linux:** On a built-in screen, such as the Steam Deck's, the stream menu's brightness slider sets the screen's brightness while you play. On touch screens you can pinch to zoom the picture of an SDR stream and set the touch sensitivity.
- **Surround sound on Auto:** A new Auto choice for Surround sound streams 7.1 or 5.1 when your device can play it, such as a sound system or spatial audio, and stereo otherwise. The statistics show the sound you get.
- **Remove letterboxing:** With Ambient mode on, DELOS can cut off the black bars a game draws inside its own picture, such as in film-style cutscenes, and fill that space with the ambient background instead, in HDR streams too (not verified on Linux hardware yet).
- **Interface haptics on Linux (not verified on Linux hardware yet):** With a controller that can vibrate connected, it answers each action in its own way, the same in both hands, as on Android: a light tick when you move, a fuller click when you select, a soft one when you go back, a double tap on an error and a short sweep when you switch tabs. A wired Razer Kishi V3 Pro / Pro XL plays them as short clicks. Turn it off with Haptics in the side menu or Settings → Controls; the switch shows only while such a controller is connected.
- **Sign in to PSN once:** Turning Play over the internet off and on again no longer asks you to sign in. The sign-in stays on your device, encrypted, until you choose Sign out of PSN under the switch.
- **Internet play while pairing:** When you pair a PS5, tick Also play over the internet and the same Sony sign-in turns on internet play too, so you sign in only once.
- **Device details:** After the device benchmark's result, a second page shows what DELOS found on your device: its name, system, processor, graphics chip and driver, screen and memory. Settings → About → Device details shows it again; include it when you report a problem.
- **PlayStation automatic bitrate on mobile data:** A new switch lets the console adapt the bitrate on mobile data and hotspots while you keep a fixed bitrate at home. It never goes above your bitrate for metered networks.
- **Internet play at a glance:** With a PS5 paired, the PlayStation start screen shows under the greeting whether internet play is on, and where to turn it on when it is not.
- **Neural model:** A new Neural model setting, in Settings and on the stream menu's upscaler page, shows which neural network guides DELOS Pearl: Nacre, our own model trained by the DELOS team, in its pilot version 1.2.
- **Sharpness per mode:** DELOS Pearl and Sharpen only now each remember their own Sharpness. In Sharpen only, the Neural model and Supersampling quality rows are hidden, because that mode does not use them.
- **Diagnostic log saved to Downloads on Linux:** Share diagnostic log saves the log to your Downloads folder and opens the folder for you.
- **Removing DELOS on Linux signs it out of PSN:** The installer's remove option keeps your settings and paired consoles but deletes the PSN sign-in, so a reinstall asks you to sign in again for Play over the internet.
- **DualSense haptics on Linux (not verified on Linux hardware yet):** A DualSense plugged in by cable plays a PC game's haptic effects on its own haptic motors when the PC sends them (Vibepollo), and the Haptic rumble feel turns ordinary rumble into haptic vibration, as on Android.
- **Razer Kishi V3 Pro / Pro XL vibrate in DELOS on Linux (not verified on Linux hardware yet):** Plugged in by cable, these controllers now rumble in your games. The installer asks once to add the small device rule this needs. If the controller pauses after you change its own vibration strength, the rumble comes back when it wakes up.
- **Kishi V3 Pro XL feels DualSense haptics on Linux (not verified on Linux hardware yet):** On the Razer Kishi V3 Pro XL, a PS5 game's DualSense haptics now play as detailed vibration in both grips, with a deep rumble underneath, instead of plain rumble. Games on a PC through Vibepollo that use DualSense haptics play the same way. The Rumble feel choice is hidden for PlayStation streams while the XL is plugged in, because it does not apply.
- **W A S D on a keyboard:** W, A, S and D move the focus in DELOS like the arrow keys, except while you type in a field.

#### Changed
- **DELOS Pearl's network, Nacre 1.2:** Pearl is now guided by Nacre, our own model trained by the DELOS team, in its pilot version 1.2. It sharpens edges a little less than before, with less halo around them, and keeps the fine texture of surfaces, on small and big screens alike.
- **Stream statistics:** Full groups your readings around a frame-timing chart, and Compact is a slim notch at the top that keeps the key readings still and runs the rest past in a row you can swipe. Both stay visible in the stream menu where they fit and hide readings your stream cannot have.
- **Steam Deck trackpads on Linux:** The pointer moves smoothly and precisely, a firm press clicks as in Steam, and the left trackpad scrolls like a touch screen. In Game Mode the trackpads also work in DELOS itself.
- **DELOS Pearl cleans compression ringing and flicker better:** Pearl now calms the ringing next to edges, keeps still parts of the picture steady from frame to frame, and with DELOS Tide on keeps fine detail across frames. A repeated frame shows the last picture again instead of being worked on twice.
- **Even DELOS Tide frames on a slowing graphics chip:** When your device slows its graphics chip down during play, DELOS Tide shows its frames a moment later but evenly, instead of stuttering. A 60 fps game on a 120 Hz screen keeps its frames on time and never falls into that slower mode.
- **DELOS Pearl and DELOS Tide together:** DELOS Tide runs more smoothly when Pearl supersamples the picture, and Pearl sharpens a little less on its own when a small stream plays on a small screen. Their help says plainly that both are made by the DELOS team.
- **Faster HDR streams on Linux:** With DELOS Pearl and DELOS Tide off, each frame of an HDR stream is drawn about 2 ms sooner, because DELOS no longer prepares a copy that nothing uses.
- **Balanced and Smoothest video:** Balanced shows each new frame at the next screen refresh, so the picture reacts sooner. Smoothest video and Balanced with FPS limit no longer let a delay build up.
- **Interface haptics with their own feel:** The handheld and your controllers now answer each action in its own way, the same in both hands: a short sharp tick when you move, a firm thunk when you select, a gentle low swell when you go back, a double buzz on an error and a rising sweep when you switch tabs. The feels are a bit stronger and clearly different from each other.
- **Settings on the start screen:** Both sides of the start screen now have their own settings button, under your PCs or your consoles, and the side menu no longer has a settings item. These settings apply to every PC or every console.
- **Sharper default resolution on big screens:** Until you pick a resolution, tablets, TVs and computer monitors now stream at 1080p in their own shape. Phones and handhelds keep a lighter 720p size.
- **PlayStation 4 and PlayStation 5:** PlayStation settings first ask which console, and each keeps its own settings; a PS4 only shows what it can stream. A PS4 is labelled PS4 on the start screen and has its own icon.
- **Xbox and other gamepads stay Xbox pads:** A gamepad that is not a PlayStation controller no longer sends its gyroscope by default, so the PC keeps its Xbox button prompts, sound and rumble. Turn on Settings → Controls → Gyroscope on other gamepads to use its gyroscope.
- **PlayStation resolution stays yours:** A PlayStation stream always keeps the resolution you picked instead of dropping to 720p after repeated connection drops.
- **No more "too heavy" message during a stream:** If your device drops frames with DELOS Pearl, supersampling or DELOS Tide, the help of those settings tells you afterwards what to lower.
- **Game trailers:** Games show only their Steam trailers, which start in the best quality and step down only if your connection cannot keep up.
- **Lighter statistics:** The moving row of the Compact statistics now moves an even 30 times a second and rests in between instead of waking at every screen refresh, so watching the statistics takes less from your device while you play.
- **PlayStation bitrate unlock:** Unlock bitrate now goes up to 100 Mbit/s instead of 200, because a PS5 never sends more.
- **PlayStation frame pacing:** Phase lock is no longer offered for PlayStation streams, because a console cannot support it; if you had it chosen, the stream uses Lowest latency.
- **Stream start:** The settings line in the tunnel now also says whether the stream is SDR or HDR.
- **Screenshot button:** It now sits just above the last tile of the stream menu and steps aside when something else needs the space.
- **Removing a PlayStation console:** Select Undo in the removal message to get your console back without pairing again.

#### Removed
- **Fewer stream notices:** DELOS no longer shows the note that the gamepad type may change because of motion sensor emulation.

#### Fixed
- **Smoother DELOS Tide:** With DELOS Tide on, a game at 30 fps no longer judders on a 90 or 120 Hz screen: every frame now waits for its planned moment on the screen (not verified in a stream on Linux hardware yet).
- **DELOS Tide at 60 fps on a 90 Hz screen:** Tide no longer makes in-between frames that could never be shown in time, which made the picture stutter. A 60 fps game on a 90 Hz screen, such as the Steam Deck OLED's, now plays without them; 120 Hz and 30 fps games are unchanged.
- **DELOS Tide picture:** Characters the camera follows, the HUD and still objects no longer get dragged along with moving scenery. A 30 fps game that now and then misses a frame no longer makes the extra frames uneven.
- **PSN sign-in in the Steam Deck's Game Mode:** Signing in to PSN to pair a PlayStation no longer ends on a black page. Sony's page now opens inside DELOS, and you can fill it in with the controller, the trackpads or the touch screen; the Steam keyboard comes up when you pick a text field. While Sony's page loads, DELOS shows its own loading screen on the PlayStation background instead of a blank page. Passkeys don't work there: choose Can't sign in with passkey to sign in with an e-mail or a QR code, or use your password. ([#37](https://github.com/DELOS-STREAM/DELOS-linux/issues/37))
- **DELOS for Linux on the Steam Deck:** After an update over an older version, streams start and the Deck's controls work again. When a library DELOS needs is missing, DELOS says so instead of freezing.
- **Black stream:** A stream that connects but never shows a picture now ends after 10 seconds with a message instead of staying black. (by [@waspsoton](https://github.com/waspsoton))
- **Switching the upscaler or frame generation:** Turning them on or off in the stream menu no longer makes the picture go black or flash for a moment.
- **Stream menu:** Keys and mouse buttons you hold when the stream menu opens are let go on the PC, so none stays stuck down. (by [@waspsoton](https://github.com/waspsoton))
- **Starting a game right after Quit game:** A game started while the previous one is still being quit waits until the quit is done, so the late quit can no longer close the new game. (by [@waspsoton](https://github.com/waspsoton))
- **Smooth mouse wheel:** Scrolling with a mouse wheel now glides smoothly everywhere in DELOS and speeds up when you spin the wheel fast; on the home screen the wheel scrolls the row of games sideways. A touchpad keeps its own scrolling.
- **PlayStation start without a black screen on Linux:** Starting a PS5 stream with HDR now goes straight from the PlayStation tab into the hyperspace tunnel, as on Android, instead of showing a black screen first.
- **DELOS Tide lighter when the stream is larger than the screen on Linux:** With a stream bigger than the window, such as 1080p on the Steam Deck, Tide now works at the window's size, which costs the graphics chip less.
- **Linux streaming settings:** Full colour range and the PC resolution scale now reach the PC, View at top center places the picture, and turning off controller battery reports stops them.
- **First stream on a new device:** A new install on a screen that is not 16:9, such as the Steam Deck's, now streams in the screen's own shape right away, instead of 16:9 at 1280 × 720.
- **Resolution on 16:10 screens:** On a Steam Deck or a 16:10 tablet the video resolution starts at the screen's own HD size, and the PlayStation settings offer the console's sizes instead of showing them as unavailable.
- **Total latency in the statistics:** The statistics now show the total latency in every stream, measured the same way on every device and video format: half the ping, the PC's time and the time from a complete picture until DELOS hands it to the screen, including DELOS Tide's small delay. The frame-time chart stays inside its box.
- **Total latency in PlayStation streams on Linux:** The statistics now show the Total latency of a PS5 stream instead of a dash.
- **Cancelling a game start on Linux:** B while a game starts now stops the start at once, and the controller works in DELOS again right away.
- **PlayStation start:** The controller's B button cancels a PlayStation start again. Coming back to a stream after switching networks starts a fresh connection instead of dropping you to the console list.
- **HDR exit on the Steam Deck:** The glowing rings when you leave an HDR stream are smooth again, and no old picture flashes up as the stream closes.
- **Mouse clicks from a controller:** A click held in mouse emulation is let go when the controller disconnects or mouse emulation is turned off, instead of staying pressed on the PC.
- **Controller after a game start:** When you cancel a start or come back from a stream and the game has moved in the row, the controller focus now lands on the screen instead of on nothing.
- **Screenshots in HDR streams:** Taking a screenshot no longer fails in an HDR stream with sharpening or the upscaler on.
- **Settings on Linux:** Switches that only work on Android phones and tablets, such as screen orientation and the Joy-Con fix, no longer show.
- **No benchmark during a stream:** The device benchmark never runs while a stream is on; it waits until the stream ends.
- **Settings lists at their ends:** Scrolling to the first or last row of any settings list now goes all the way, so the row and its glow are never half under the faded edge.
- **PC that no longer accepts this device:** When the PC refuses to start a game because it no longer knows this device's pairing, DELOS now says so and tells you to check the device in the host's web UI or pair again. ([#184](https://github.com/DELOS-STREAM/DELOS-android/issues/184))
- **PSN sign-in after pairing another account:** Pairing a PlayStation with a different PSN account now signs the old account out of PSN, so turning on internet play later never uses the old account.
- **PlayStation bitrate on metered networks on Linux:** On a network your system marks as metered, a console stream now keeps to the bitrate for metered networks.
- **Tutorial on tall phones:** The "How do you play?" cards no longer cover Select and Skip the tutorial on phones with a long, narrow screen. The cards shrink a little when space is short, and the page keeps a clear gap above the buttons on every screen.
- **Glow of focused buttons:** A focused pill-shaped button, such as Create profile or a dialog's buttons, now glows along its whole shape instead of showing a round blob in its middle.
- **Pressing a focused row:** The highlight around a focused settings row or list item now squeezes together with the row when you press it, instead of staying behind.
- **Game info only opens on purpose:** Scrolling with a trackpad or mouse wheel over a game's cover no longer opens its game info; click the Game info label instead.
- **Sharpen only with DELOS Tide:** Turning the upscaler on or off in the stream menu while DELOS Tide is on now switches the sharpening at once.
- **Full-screen viewer with a trackpad or mouse:** A trackpad swipe or a tilt of the mouse wheel now moves exactly one screenshot or video and stops at the first and last.
- **Games started from a link:** A game started from a link or shortcut now opens with the DELOS tunnel instead of sliding in from the side.
- **Quit confirmation:** Links that open a game without its title now show the name from the PC when available, or a generic confirmation.
- **PlayStation sign-in:** Sony's sign-in page now fades in and out like the rest of DELOS instead of sliding in from the side.
- **Show hidden apps only where it helps:** The side menu no longer offers Show hidden apps on the start screen, where no games are shown. It appears once a PC's games are open and one of them is hidden.
- **PlayStation sound setting:** Sound on this device no longer shows on devices that cannot take a USB controller, where it did nothing.
- **HDR shortcut named right:** The stream menu's Send keys list now shows the HDR toggle as Win + Alt + B (HDR), which is what it sends, instead of ALT + B. ([#188](https://github.com/DELOS-STREAM/DELOS-android/issues/188))
- **Texts for every system:** Help texts that DELOS also shows on Linux no longer talk about Android: the mouse pointer setting is now called Local mouse pointer, and the language, clock, background and version texts speak of the system.
- **Debug info on Linux:** The first row now shows your Linux system and its release instead of Android, and Share diagnostic log says that it saves the log to your Downloads folder.
- **No screen saver during a stream on Linux:** The screen no longer dims or locks while a stream runs. ([#41](https://github.com/DELOS-STREAM/DELOS-linux/issues/41))
- **Welcome screen asks for your input:** The welcome screen asks only for what your device has: the controller's button, Return, a click, or a tap on a touchscreen.
- **Shorter diagnostic log for rumble:** Rumble no longer fills the diagnostic log, so the start of a stream stays in it.
- **Clipboard errors:** When sending or getting the clipboard fails, the message no longer shows technical details that could include the copied text. (Linux: by [@waspsoton](https://github.com/waspsoton), [#15](https://github.com/DELOS-STREAM/DELOS-linux/pull/15))

### Apple (beta, TestFlight 1.7.0 build 10700.7)

**The first version of DELOS for iPhone, iPad, Apple TV and Mac.** iPhone, iPad and Apple TV get it as a public beta through Apple's TestFlight app; the invite link is on the [DELOS Discord](https://discord.gg/XabhKyw4w6). The Mac app is a notarized disk image on the [DELOS for Apple release page](https://github.com/DELOS-STREAM/DELOS-apple/releases/tag/v1.7.0). The App Store release follows.

#### Added
- **PC streaming:** Find PCs on your network or add one by address, pair with a PIN or a one-time code and stream their games with a controller, keyboard, mouse or touch. DELOS wakes a sleeping PC when it knows how.
- **PlayStation Remote Play:** Pair a PS5 or PS4 on the PlayStation side of the start screen and stream it like a PC game, with the DualSense's motion, touchpad, rumble, adaptive triggers and light bar. Swipe or press L1 and R1 to switch sides.
- **PlayStation internet play:** Turn on Play over the internet in the PlayStation settings, or tick Also play over the internet when you pair a PS5, to play it from anywhere through PSN; both networks must allow a direct connection. You sign in to PSN once: the sign-in stays on your device, encrypted, until you choose Sign out of PSN. The start screen shows whether it is on. (based on work by [@Seth-0](https://github.com/Seth-0))
- **PlayStation bitrate on mobile data:** On mobile data and hotspots a console stream keeps to a lower bitrate you set, and Automatic bitrate on metered networks lets the console adapt it while you keep a fixed bitrate at home.
- **PlayStation streams that hold on:** When the picture stops for 10 seconds, DELOS reconnects by itself and keeps your resolution. Leave DELOS for a few seconds and the same stream is still there when you come back.
- **PlayStation voice chat and gyro aiming:** Your microphone can talk in the console's party chat, and gyro aiming adds the controller's turn to the right stick. A tap on Select clicks the touchpad and a hold presses Create.
- **Profiles:** Each player gets a profile with an avatar, its own look, stream settings and default PC. Deleting one can be undone.
- **Welcome film and tutorial:** A short film with an original soundtrack by [@Meitoncz](https://github.com/Meitoncz) welcomes you, and a controls tutorial follows the first profile. Settings → About plays both again.
- **Library:** Your games show with covers, backgrounds, logos, play times and badges, and you can filter them by genre, theme, HDR and length. Hide games you do not want to see and show them again from the side menu.
- **Game info:** Press Down or swipe up on a cover for a page about the game with its story, ratings, screenshots, Steam trailers and similar games.
- **Screenshot and trailer viewer:** Screenshots and trailers open full-screen with a glass dock, and one trackpad swipe moves exactly one picture. Trailers open with Play focused; Left and Right seek 5 seconds and show +5 s or −5 s.
- **Artwork:** Choose a game's cover, wide cover, background and logo from SteamGridDB, animated ones too. Add your SteamGridDB key by scanning a QR code with your phone instead of typing it.
- **Per-game settings:** App settings in a game's menu can change any stream setting for that game only, with Reset all and Undo.
- **Settings:** Settings cover the stream, display, audio, controls and the look of the app, with help for every option and a search. Dark and light themes, eight palettes and eleven animated backgrounds set the look.
- **Every screen fits your screen:** The start screen fits iPhones in landscape and Apple TV. Dialogs, settings help, the PlayStation PIN, the device benchmark, the tutorial, search and Game info adapt to small screens.
- **Smoother controller movement:** Rows glide with momentum and ease to a stop, and buttons make room around the one you focus. The top bar no longer stretches.
- **Edge blur:** Rows, lists, menus and dialogs blur softly as they fade at the edge; choose Off, Soft or Strong in Settings → Appearance or in PlayStation settings. Apple TV, Low Power Mode and Reduce Motion use a plain fade instead.
- **Aspect ratio and resolutions:** Pick the stream's shape first (your screen's own, 16:9, 16:10, 21:9, 32:9, 4:3 or 3:2), and the resolution list shows sizes of that shape by their exact numbers. Frame rates up to 240 FPS appear on screens that reach them.
- **Camera cutout:** On an iPhone with a notch or the Dynamic Island, the Camera cutout setting under Display → Picture can keep the game beside the cutout, or draw it under the cutout with Whole screen. (requested on Discord)
- **DELOS Pearl upscaler:** Our own upscaler, guided by Nacre 1.2, the pilot version of our own model trained by the DELOS team, keeps edges, text and fine detail sharp while calming the blocks, ringing and flicker of compression. A Neural model setting shows the network in use. Sharpen only and supersampling are there too. Each mode keeps its own Sharpness, and the Neural model and supersampling settings show only in DELOS Pearl mode.
- **DELOS Tide frame generation:** DELOS Tide makes extra frames between two real pictures, so motion looks much smoother on a fast screen for a slightly later picture. Choose 2×, 3× or 4× in Settings or the stream menu; both DELOS Pearl and DELOS Tide switch on and off during a stream without a pause, and frames stay even when the device slows down.
- **DELOS Pearl and DELOS Tide only where they fit:** A device benchmark after the tutorial measures your graphics chip under full load, as a stream loads it, and shows per stream size whether DELOS Pearl, DELOS Tide and both together fit; skip it with B and run it again in Settings → Display. Its result goes on to the device it ran on (name, system, chip, graphics, display and memory), which Settings → About → Device details also shows. A green, yellow (on the edge: it runs, some frames may drop) or red dot and a "Based on the device benchmark" note show the result for your resolution and frame rate in Settings, the PlayStation settings, a game's settings and the stream menu; what is red is greyed out or turned off, also on PyroWave, unless you turn on Ignore benchmark limits. DELOS Tide is also greyed out when the screen is too slow for extra frames. The benchmark never runs during a stream: one that is running stops when a stream starts and finishes after it. A device that slows down after a while under full load is judged at both speeds, so a setting that only fits before it slows down shows yellow, not red.
- **Ambient mode:** The black bars around the game can show a soft background made from the game itself, blurred or glowing. Turn it on in Settings → Appearance or in the stream menu under More → Visuals.
- **Remove letterboxing:** With Ambient mode on, DELOS can cut off the black bars a game draws inside its own picture, such as in film-style cutscenes, and fill that space with the ambient background instead.
- **HDR:** Screens that show HDR10 can play HDR streams from a PC or a PlayStation.
- **PyroWave:** Choose PyroWave as the codec for a sharp, low-latency picture from a Vibepollo PC on a fast network, with sharper colour (4:4:4) as an option. Needs an iPhone 12, iPad Air 4, Apple TV 4K (3rd generation), an M1 Mac or newer. In Picture in Picture on iPhone and iPad the PyroWave picture pauses until you return.
- **Surround and spatial audio:** 5.1 and 7.1 streams keep every channel: spatial audio on AirPods, clean virtual surround with little delay on the built-in speakers and real channels on HDMI or AirPlay. Auto picks 7.1, 5.1 or stereo for your output and shows what you get.
- **Frame pacing:** Choose how frames reach the screen: Lowest latency (the default), Balanced, Balanced with FPS limit, Smoothest video, Fast V-Sync, or Phase lock for PC streams.
- **Stream statistics:** The Overlay tile shows a full glass panel with every step from the network to the screen and a frame-time chart, or a slim frosted notch at the top with frame rate, ping, total latency and frame loss. Total latency is measured the way Moonlight measures it, the same on every device and codec. Readings that need attention change colour. The notch's moving row takes very little from your device while you play.
- **Launch and exit scenes:** A tunnel with the game's logo shows each step while the stream connects, with the codec and whether it is SDR or HDR, and a short scene plays when you leave.
- **Stream menu:** A glass dock holds Resume, Disconnect, Quit, bitrate, the upscaler, frame generation and the statistics, with more pages for the display, controller, input and PC. Open it with the Home button, a swipe, Select + Start on Apple TV or a button combination you choose.
- **Screenshots:** The stream menu's camera saves the game picture to Photos, or to Pictures/DELOS on a Mac.
- **Controllers:** Controllers send their motion, touchpad and battery to the PC, with rumble feels you can pick and a strength from 0 to 100 %; both halves of a Joy-Con pair rumble. Rumble comes back by itself when a controller's vibration fails for a moment, and on an iPad the rumble tests in Debug info play on your controller.
- **Razer Kishi V3 Pro / Pro XL vibrate in DELOS:** Plugged in by cable, these controllers rumble in your games on a Mac and on an iPad with an M-series chip. On the iPad, turn on the DELOS driver once in Settings; DELOS shows you the way (the iPad driver comes in a later beta, once Apple approves it). If the controller pauses after you change its own vibration strength, the rumble comes back when it wakes up. With Interface haptics on, the Kishi also answers in the menus with short clicks.
- **PS5 haptics on the Razer Kishi V3 Pro XL:** In PS5 games the Kishi V3 Pro XL plays the DualSense's detailed vibration, with its own rhythm and pitch, and a deep rumble underneath it. PC games with DualSense haptics do the same when Vibepollo sends them. The controller vibration strength still applies; the rumble feel choices are hidden there, as they do not change this vibration.
- **Touch, keyboard and mouse:** iPhone and iPad offer touch modes, on-screen game controls and Apple Pencil (Apple Pencil not verified on a device yet), and every device has a full on-screen keyboard. A hardware keyboard, mouse and trackpad work in the app and in the stream.
- **Volume dial:** On iPhone and iPad the volume buttons show a round glass dial with the level and the output, in the app and during a stream.
- **Sound on this device:** On iPhone and iPad the game's sound stays on the device when a DualSense is plugged in by cable. Turn it off in Settings → Audio to hear the game on the controller.
- **Mac app:** DELOS runs as a Mac app in a window or full screen, with its own language choice in Settings → About.
- **Apple TV (not verified on a device yet):** The Siri Remote and controllers drive the whole app with matching button hints, and the Top Shelf shows your recent games to start them at once. The icon shows the island of DELOS at sunset.
- **Picture in Picture and external displays (not verified on a device yet):** On iPhone and iPad a stream can keep playing in Picture in Picture when you leave DELOS, or move to an attached monitor or TV.
- **Network help:** Test link measures your connection and recommends a bitrate, and a line under the status bar warns about mobile data or Wi-Fi drops.
- **Clipboard and live bitrate:** Smart Clipboard Sync carries your clipboard to the PC and back, and the bitrate can change during a stream.
- **Links and shortcuts:** `art://` links and `.art` shortcut files can pair a PC, open its library or start a game, always after asking you.
- **Problem reports:** After a crash, a freeze or a failed stream DELOS offers to report it with a log cleaned of addresses, names, keys and your PSN account; a report after a freeze shows where DELOS got stuck. Nothing is sent without you.
- **Sounds and haptics:** Every action has its own interface sound, and the iPhone or your controller answers with its own clearly different feel: a short sharp tick when you move, a firm thunk when you select, a gentle low swell when you go back, a double buzz on an error and a rising sweep when you switch tabs.
- **VoiceOver:** Buttons, settings and menus are read out with their names and values.

#### Changed
- **PlayStation 4 and PlayStation 5:** PlayStation settings first ask which console, and each keeps its own settings, from resolution and bitrate (up to 100 Mbit/s unlocked, because a PS5 never sends more) to sound and controls; a PS4 only shows what it can stream.
- **Sharper default resolution on big screens:** Until you pick a resolution, iPad, Apple TV and Mac stream at 1080p in your screen's shape. iPhone keeps a lighter 720p size.
- **Xbox and other gamepads stay Xbox pads:** A gamepad that is not a PlayStation controller does not send its gyroscope by default, so the PC keeps its Xbox button prompts, sound and rumble. Turn on Gyroscope on other gamepads to use it.
- **Game trailers:** Games show only their Steam trailers, which start in the best quality and step down only if your connection cannot keep up.
- **PlayStation frame pacing:** Phase lock is not offered for PlayStation streams, because a console cannot support it; if you had it chosen, the stream uses Lowest latency.
- **Removing a PlayStation console:** Select Undo in the removal message to get your console back without pairing again.

#### Fixed
- **Stream menu:** Keys and mouse buttons you hold when the stream menu opens are let go on the PC, so none stays stuck down.
- **PSN sign-in after pairing another account:** Pairing a PlayStation with a different PSN account signs the old account out of PSN, so turning on internet play later never uses the old account.

## [1.6.3] - 2026-12-02
_Low-latency audio for TV boxes, the SteamGridDB key from your phone, update checks every time you open DELOS and a fast diagnostic log._

### Android

#### Added
- **SteamGridDB key on a TV**: Scan a QR code with your phone and paste the key there instead of typing it on the TV (requested on Discord, [#157](https://github.com/DELOS-STREAM/DELOS-android/issues/157)).
- **Low-latency audio**: Turn it on in Audio settings if stereo sound lags behind the picture on a TV box connected over HDMI. Turn off System equalizer to use it; surround sound keeps normal playback. (based on [@olibols](https://github.com/olibols)'s Artemis pull request [#567](https://github.com/ClassicOldSong/moonlight-android/pull/567), [#161](https://github.com/DELOS-STREAM/DELOS-android/issues/161))

#### Changed
- **Updates**: DELOS looks for a new version every time you open it and every 15 minutes while you are in its menus, not only once a day, so a new release shows up right away. It never checks during a stream.

#### Fixed
- **Diagnostic log**: Preparing the log in Debug info could take minutes and look stuck on "Reading…", and Share did nothing in the meantime. It is now ready in a few seconds, a progress bar shows how far it is, and Share waits for it. (reported on Reddit by stratzilla)
- **Korean, Japanese and Chinese**: The streaming time under a game was cut off at the bottom. Its lines are now taller in these languages, so the whole text shows. (reported on Discord by LAMBO, [#164](https://github.com/DELOS-STREAM/DELOS-android/issues/164))

## [1.6.2] - 2026-12-02
_Starts again on Android 10 to 12._

### Android

#### Fixed
- **Android 10 to 12**: DELOS closed right after its start screen on Android 10, 11 and 12. It opens again; the intro's wave effect needs Android 13, older devices show the intro without it. (reported on GitHub by [@KiriByte](https://github.com/KiriByte), [#160](https://github.com/DELOS-STREAM/DELOS-android/issues/160))

## [1.6.1] - 2026-12-01
_Your reports, fixed and polished._

### Android

#### Added
- **Aspect ratio**: Pick the shape of your stream (16:9, 16:10, 21:9 and more). The resolution list then only shows sizes that fit it.

#### Changed
- **Clearer settings help**: Every option now explains what it does and when to pick it, in all ten languages. ([#158](https://github.com/DELOS-STREAM/DELOS-android/issues/158))
- **TV remote buttons**: On a TV, the button hints show your remote's keys until you connect a controller. ([#151](https://github.com/DELOS-STREAM/DELOS-android/issues/151))
- **Small touches**: A Back hint in the library, units next to typed values (FPS, Mbps) and more room between tabs on TVs.

#### Fixed
- **Stream menu on TVs**: Press Select + Start to open it, since the TV keeps the Guide button for itself. ([#154](https://github.com/DELOS-STREAM/DELOS-android/issues/154))
- **Touch at the bottom of the stream**: Taps near the bottom edge now reach your game. ([#159](https://github.com/DELOS-STREAM/DELOS-android/issues/159))
- **Ethernet**: TV boxes on a cable no longer show a crossed-out Wi-Fi icon. ([#156](https://github.com/DELOS-STREAM/DELOS-android/issues/156))
- **Android TV home screen**: The DELOS tile shows the DELOS banner instead of the old one. ([#155](https://github.com/DELOS-STREAM/DELOS-android/issues/155))
- **Library messages**: Clearer instructions when no PC is paired or the PC is offline. ([#106](https://github.com/DELOS-STREAM/DELOS-android/issues/106))

## [1.6.0] - 2026-11-30
_Android TV and Google TV: a smooth interface at 60 fps most of the time, a calmer TV look, a stream menu fitted to TVs, smoother 4K streams on MediaTek TVs and TV remote fixes._

### Android

#### Changed
- **Smooth interface on TVs and TV boxes**: on a TV the library ran at a few frames per second. The library, game info, the menus, settings and loading a PC's library now run at 60 fps on the test TV. On Android TV and Google TV devices, menus and panels use dark plates instead of a live blur, soft glows, shadows and the focus sweep are left out, full-screen gradients and the background are drawn once and reused, and the game background changes without a cross-fade, with the neighbouring games' backgrounds prepared ahead. Everywhere, a screen where nothing moves no longer redraws, a focus move redraws only the covers that change, a key press asks the system for full speed, and artwork decodes at background priority.
- **TV look**: on a TV the background is a still Contour picture and only the palette can be changed; the background kind, the game background's blur and its opacity are fixed. Loading a PC's library and launching a game show one calm loader: a circle with an orbiting arc, the title and the connection status, on a dark shade of the palette.
- **TV remote Info key**: the Info key is left to the TV again (its picture and signal info) instead of opening the context menu.
- **Stream menu on TVs**: on a TV the stream menu leaves out what cannot work there: in More the touch rows (zoom, touch sensitivity, on-screen controls) and screen brightness; the More help no longer mentions them. The tiles and the More page are nearly solid, since a TV has no blur behind them, and soft shadows and glows are left out, so the menu and its More page move smoothly over a 4K stream. On every device the Upscaler and Frame generation tiles are left out where they cannot run (on a TV, and Frame generation in a PyroWave stream), and a device without a touchscreen hides the touch rows too.
- **PlayStation background on TVs**: on a TV the PlayStation background is still, like the PC one: its gradient, glows and two light lines without the dust. Switching between the PC and PlayStation tabs changes it at once instead of fading, so the switch stays smooth.

#### Fixed
- **4K streams on MediaTek TVs**: the app asked a MediaTek decoder for its highest possible speed, which a TV's 4K decoder refused, so the stream ran without its low-latency settings and dropped about ten frames a second. The decoder is now asked for the stream's own frame rate. A decoder that refused every setting made the app retry forever and block the next stream; the attempts now end.
- **Focus ring on the start screen**: the gold ring between the PC and console circles jumped instead of gliding when you moved quickly, right after switching between the PC and PlayStation tabs, or while the circles were still rising. It now glides on every move and follows the circle while it moves.
- **No battery on TVs**: devices without a battery (TVs, TV boxes) showed an empty battery at 0 %. The indicator is now hidden there.
- **Joy-Con rumble on Switchroot**: on a Nintendo Switch running Switchroot (LineageOS), the system merges both Joy-Cons into one controller, which the 1.5.0 pair rule did not recognise, so a game that used mostly one motor still shook only one half. The merged controller now gets the stronger motor value on both halves too. Found, fixed and checked in games by [u/Ok_Sheepherder6658](https://www.reddit.com/user/Ok_Sheepherder6658/).
- **TV remotes that look like a joystick**: some Bluetooth TV remotes (for example TCL's) report a joystick for a single extra axis, so DELOS took them for a controller and ignored the TV remote keys: the remote could not open menus or finish the tutorial. A remote is now recognised by the missing stick. The red key now opens the side menu and the green key the right menu; on remotes whose menu key opens the TV's own menu (TCL), the blue key or holding OK opens the context menu.
- **TV remote in the tutorial**: the tutorial read a remote's keys before they became pad buttons, so the colour keys and holding OK did nothing in its lessons. It now gets them like the rest of the app.

## [1.5.0] - 2026-11-29
_Per-app settings for every stream setting, clearer and regrouped Settings, a tidier stream menu, interface haptics on controllers, and many fixes from community feedback._

### Android

#### Added
- **Per-app settings for everything**: App settings now offer every setting of the Stream, Display, Audio and Controls tabs, with the same sections, order and rows as Settings; interface sounds and haptics, how the stream menu opens, the second-screen rows, "Use external display" and "Claim all USB devices" (they describe the device, not a game) stay app-wide. A stream-menu change (touch mode, on-screen controls, touch sensitivity, local cursor, statistics overlay, upscaler, frame generation, gyro smoothing, rumble feel and intensity) is now kept for the app that is running and shows as custom in its settings; main Settings stay as they were. On a PlayStation stream the statistics overlay is kept in the PlayStation settings. The Joy-Con fix switch now reaches the stream.
- **Stream menu categories**: More now opens category sub-pages ordered like Settings: Display, Controller, Input and PC on PC streams; Console, Display, Controller and Input on PlayStation. Empty categories stay hidden, and Back restores focus to the category or nested control that opened the page.
- **USB DualSense rumble as haptics**: on PC streams without native haptic waveforms, the Haptic rumble feel turns classic low/high motor rumble into left/right voice-coil waveforms on a wired DualSense, respecting rumble intensity and the USB haptics switch. Native PC haptics take over for the rest of the stream as soon as they arrive; PlayStation haptics, Bluetooth and other controllers keep their existing paths. With two wired DualSense controllers the first one owns the voice coils and the second keeps motor rumble, so each player feels their own rumble; a DualSense unplugged and plugged back in gets Haptic rumble again; and motors still running when Haptic takes over are stopped first, so they cannot keep going.
- **Interface haptics on controllers**: with interface haptics on, each interface cue (moving, selecting, going back, an error) now also gives a short pulse on every connected game controller that can vibrate (Android 12 or newer), besides the device's own vibration. Toasts and announcements stay silent as before. A USB controller that DELOS drives itself (Claim all USB devices, wired DualSense) is not reached.
- **Rumble on both Joy-Con halves**: when a left and a right Joy-Con play as one controller, each half now gets the stronger of the game's two motor values, so both hands feel the rumble; before, a game that used mostly one motor shook only one half. A single Joy-Con and other controllers are unchanged.
- **Swipe between PC and PlayStation**: on the start screen a finger can drag the PC and PlayStation pages sideways like the game info gallery. The pages follow the finger, the PlayStation background fades in with the drag and the colors and tab switch halfway; letting go settles on the nearer page, or on the one a quick flick points to. A row that scrolls sideways (more PCs than fit) keeps its own drag. L1, R1 and a tap on a tab work as before.
- **Picture scale on PlayStation streams**: the PlayStation stream menu's More page has a Video scale mode row (Fit, Fill, Stretch), under Display before Zoom. A change rescales the running picture at once and is saved for the next console stream.
- **Touch settings in Settings**: on a device with a touchscreen, Settings → Controls shows the touchscreen settings again: Mouse and touch has the touchscreen mode, trackpad and touch sensitivity, drag and drop and zoom memory, and a new On-screen controls section has the virtual gamepad options. Without a touchscreen (Android TV) these rows stay hidden, in Settings, search and App settings. A touchscreen mode picked in the stream menu now stays for the next streams; the separate "Remember mouse mode" switch is gone.
- **144, 165 and 240 FPS**: Video frame rate can offer 144, 165 and 240 FPS. Like 90 and 120, they appear above the screen's own refresh rate only with **Show all frame rates** on, so the switch now adds choices on 120 Hz screens too. A 144, 165 or 240 Hz screen keeps its own rate marked Native.

#### Changed
- **Settings grouping**: all eight tabs now keep related settings together under localized sections, with rumble, motion, mouse, physical keyboard, on-screen keyboard, Send keys and clipboard separated in Controls and colors, backgrounds and interface options separated in Appearance. HDR sits in Stream → Video right under the codec (and PyroWave's color detail), Picture-in-Picture moves to Display → Displays, statistics controls share one section, and diagnostic tools sit together in About; PlayStation settings use the same headings with HDR under the codec on the Stream tab and observer PiP under Picture → Displays. Apart from the Video quality changes below, every setting keeps its name, key, default, stored value, dependency and visibility rules; Android is the grouping reference for the subsequent Apple port.
- **Video quality order**: Stream → Video quality starts with resolution, frame rate, bitrate and codec, then PyroWave's color detail, HDR (moved here from Display → Picture, also in App settings), Test link and Use recommended bitrate; the custom resolution, frame rate and bitrate follow in the same order, then the metered bitrate and the frame-rate switch. PyroWave's color row now shows only while PyroWave is the codec, in Settings and App settings. "Higher frame rates" is renamed **Show all frame rates**, and its description no longer speaks of 90 or 120 FPS only.

#### Fixed
- **Focus rings enter with their controls**: the shared ring on PC and PlayStation start pages, settings lists, menus, profile choices and the full keyboard now follows the focused item's own entrance delay, fade and rise instead of appearing early. Settings rows bring in the whole control, including its focus plate; reduced motion adds no separate ring animation.
- **Circle labels**: the label under a focused circle on the start screen (PC and PlayStation), Devices and pairing sits further down, so the enlarged circle's ring no longer almost touches the text.
- **Console in use**: when the console refuses a stream because another device (PS Portal, the PS app or another DELOS) is using Remote Play, the error now says so and how to fix it. A crashed Remote Play and a Remote Play version DELOS does not support yet get their own explanation too (update the console's system software or DELOS).
- **Rumble intensity range**: rumble intensity now goes from 0 to 100 %; stronger settings could clip the motors and made the scale misleading.

## [1.4.1] - 2026-11-28
_Problem reports now include PlayStation streams, with the console's and the PSN account's details removed; broken pairing answers are refused; the second-screen stream page matches the stream menu._

### Android

#### Fixed
- **PlayStation streams in problem reports**: the PlayStation stream wrote its messages (connection, reconnects, lost pictures, audio gaps, network test, background sessions) only to the system log, so a problem report from a console stream had nothing about it. They now go to the diagnostic log as well. Before anything is shared, the console's name, network address and MAC, its registration key and the PSN account ID are removed, the same way PC names and addresses are; the cleaning step did not know them before.
- **Broken registration answers refused**: when a console's answer during pairing carried a registration key, session key or MAC that was not valid hexadecimal text, DELOS read it as garbage bytes and stored the console anyway, so the console was in the list but its streams could not start. Pairing now stops with an error in that case, so it can be tried again.
- **Stream page on a second screen**: on dual-screen devices such as the AYN Thor, the stream page on the second screen still had the tiles of 1.3: no DELOS Tide tile, and on a PlayStation stream a Keyboard tile and Quit game. It now has the same tiles as the stream menu (on a PlayStation Brightness, Rest mode and the Create and microphone buttons under More) and a DELOS Tide page with the switch and 2×, 3× or 4×. Checked in the screen previews; not tested on a real dual-screen device.

## [1.4.0] - 2026-11-28
_PlayStation 5 streaming through Remote Play, DELOS Tide frame generation (beta), wired DualSense haptics and adaptive triggers, a new intro and tutorial, and a sound set made for DELOS._

### Android

#### Added
- **PlayStation Remote Play** ([#25](https://github.com/DELOS-STREAM/DELOS-android/issues/25)): DELOS streams a PlayStation 5 on the home network. A new PC | PlayStation switch on the start screen opens the PlayStation side with its own blue look; pairing finds the console, signs in to PlayStation Network for the account and takes the 8-digit PIN the console shows. Tested on the AYN Odin with a PS5; a PS4 and play over the internet are not tested.
- **PlayStation streams**: a console stream runs in the same stream screen as a PC game, with HEVC up to 1080p at 60 fps, HDR where the display supports it, the upscaler, the statistics overlay and the stream menu (Brightness instead of Bitrate, Rest mode instead of Quit, Create on the More page). DELOS wakes a console from rest mode, finds it again when its address changed, and opens a new session by itself after ten seconds of silence.
- **Back into the stream** ([#121](https://github.com/DELOS-STREAM/DELOS-android/issues/121)): leaving a PlayStation stream for the home screen or another app keeps the session for five minutes. Opening DELOS again returns straight into the stream, without waking the console or the launch tunnel.
- **PlayStation settings**: PlayStation streams have settings of their own, so PC settings stay as they are: resolution, frame rate, codec, upscaler, audio buffer and more. The bitrate is automatic by default; a fixed bitrate goes from 2 to 50 Mbit/s, or to 200 Mbit/s once unlocked, on a slider coloured green, orange and red for the chosen resolution. Upscaler, supersampling and frame generation changed in the stream menu are kept for the next console stream.
- **PlayStation controls on a handheld**: with a controller that is not a PlayStation one, Select is the touchpad click and holding Back on the AYN Odin is Create; fingers on the screen act as the touchpad, which a setting turns off. Gyro aiming adds the device's turn to the right stick, always or while L2 is held, with a sensitivity for each axis; the stream menu's More page switches it and sets the sensitivities. The on-screen controls show a DualSense layout on a console stream.
- **Microphone on PlayStation** ([#124](https://github.com/DELOS-STREAM/DELOS-android/issues/124)): a PlayStation setting sends the device's microphone to the console for voice chat, after Android's microphone permission. The stream menu's More page mutes it.
- **Wired DualSense** ([#125](https://github.com/DELOS-STREAM/DELOS-android/issues/125)): a DualSense on USB plays haptics and adaptive trigger effects in PC and PlayStation streams. Android asks for the USB permission once and keeps it when "Always" is chosen; a switch in the PC and PlayStation settings turns this off, and another keeps the stream's sound on the device instead of the controller. DualSense speaker sound is not available over Remote Play.
- **Native DualSense haptics from Vibepollo** ([#139](https://github.com/DELOS-STREAM/DELOS-android/issues/139)): with a wired DualSense and a Vibepollo host that has the "DualSense USB audio and haptics" component installed, the game's own haptic waveform reaches the controller, as on a PlayStation, instead of plain rumble. Other hosts and controllers keep rumble. Tested in Returnal on the AYN Odin.
- **DualSense volume**: a wired DualSense's media volume is set to its maximum when DELOS starts, so its haptics and speaker are not left too weak by a low controller volume; DELOS's own level matching then sets the loudness.
- **Volume dial and DualSense level matching** ([#125](https://github.com/DELOS-STREAM/DELOS-android/issues/125)): hardware volume keys show a glass dial below the centre of the screen, with a spring-animated gold ring, output icon and 0–100% readout, instead of Android’s panel. With a USB DualSense, stream audio, interface sounds and the intro use automatic software level matching without changing the controller’s haptics. Overview trailers remain outside this audio path.
- **DELOS Tide frame generation (beta)**: between two pictures of the game DELOS shows generated ones, 2×, 3× or 4×, in PC and PlayStation streams, SDR and HDR. It is set in Settings, per game and on its own tile in the stream menu, and the statistics show the game's and the generated frame rate. It needs a graphics driver with frame extrapolation (Snapdragon) and can show warping on fast camera turns.
- **Beta label**: DELOS Tide and the upscaler carry a BETA badge in Settings and on their stream menu pages, in place of the earlier Experimental badge on DELOS Tide. Both work, but their picture and performance still depend on the device and the game.
- **Intro and controls tutorial**: the first launch opens with a short intro with its own sound: glowing dust gathers into the DELOS logo on black, bursts in a shockwave that opens the animated background, then "Your island. Your gateway to the world of gaming." Then you pick controller or touch and learn the controls in three short chapters (getting around, playing, PlayStation), each lesson on the real menus and waiting for the real button or gesture. It ends with "Let's start" to pair your first device; Settings › About › Replay the welcome plays it all again. Existing users see it once after updating.
- **Interface sounds**: DELOS has its own sound set of water drops and bubbles, made for it with the Csound synthesis system. Every action has its sound: moving, choosing, going back, opening, errors, switches, slider steps, tabs, tutorial lessons, undo and stream screenshots. New sounds also play when the context menu opens and closes, for info, warning and success messages, when a controller connects or disconnects, and when a stream starts or ends. Each sound has four slightly different versions picked at random, so repeated moves do not sound mechanical, and all sounds are matched to the same loudness.
- **Windows Back shortcuts**: an optional Controls setting makes a Back tap send Guide for Game Bar and a short hold (0.3 s) open Task View with Win+Tab. Guide still opens the stream menu on a tap and stays pressed on the PC while held; PlayStation streams keep their existing controls. The controller tutorial includes the same saved switch and adapts its Guide lessons when it is enabled.
- **Art for host utilities**: Desktop, Virtual Display, Remote Input, Remote Monitor, Steam Big Picture, Terminate, Resume, Disconnect, Playnite and Xbox entries of Sunshine, Apollo, Vibepollo, Vibeshine and their forks get DELOS's own bundled art. They are recognised by the host's fixed identifier or exact name and are never looked up online, so a utility no longer gets a random game's cover.
- **Network signal warning**: on a phone or tablet with a SIM, the status bar shows the cellular signal in four bars with the network's name (5G, LTE) left of Wi-Fi. When a stream would run over a weak signal (two bars or fewer) or there is no signal, or when the Wi-Fi link is unstable, a short line under the status bar says so and what to do; it goes away by itself when the connection is fine again. Devices without a modem, such as the AYN Odin, show no cellular bars. Not verified on real hardware yet: the cellular part needs a device with a SIM. (original idea and code by [@xoniq](https://github.com/xoniq), finished by [@Meitoncz](https://github.com/Meitoncz), [#134](https://github.com/DELOS-STREAM/DELOS-android/pull/134))
- **Stream screenshots**: the stream menu has a camera button at its top right; it saves a PNG of the game picture in Pictures/DELOS, without the menu or statistics. Pressing it sends a gentle wave from the button over the picture with a short flash and a few sparks, and the button turns into a check reading "Saved" once the picture is written. An HDR picture is converted to an ordinary image with its highlights softened, so it does not look washed out. Android's own screenshots still capture everything as before. (original idea and code by [@xoniq](https://github.com/xoniq), finished by [@Meitoncz](https://github.com/Meitoncz), [#136](https://github.com/DELOS-STREAM/DELOS-android/pull/136))
- **Android TV remotes**: on an Android TV or Google TV, a TV remote now operates DELOS without a controller or touch. Menu and Info open the context menu, Play/Pause is the right menu button, Channel or Page Up/Down step through the tabs, and the yellow and blue keys act as Y and X. On a remote without a Menu key, holding OK opens the context menu, and the tabs of the settings screens can be reached with the D-pad. The contributor reported remote navigation working on a RayNeo Pocket TV Pro (Android TV 14). Other devices are not affected. (by [@xoniq](https://github.com/xoniq), [#130](https://github.com/DELOS-STREAM/DELOS-android/pull/130))
- **Lighter look on Android TV**: the first profile created on an Android TV starts with the still background, no hero blur and reduced motion, because TV hardware is usually slower than a handheld. Every option can be turned back on in Settings → Appearance, and profiles that already exist keep their look. (by [@xoniq](https://github.com/xoniq), [#130](https://github.com/DELOS-STREAM/DELOS-android/pull/130))

#### Changed
- **Stream menu**: the PC stream menu has a Frame generation tile; Brightness moved to the More page. Help texts in settings and in the stream menu can be scrolled with a finger and travel on after a pause.
- **Focus plate in settings**: the plate behind the focused settings row is frosted glass that blurs the background, like the top bar.
- **Stream end message**: the message after a stream that ended by itself names the PC or console.
- **Statistics colors**: high network delay, packet loss and low frame rates now color their numbers, in the compact statistics line and in the full statistics panel. The compact line stays at the top center, both keep their border. (original idea and code by [@xoniq](https://github.com/xoniq), finished by [@Meitoncz](https://github.com/Meitoncz), [#135](https://github.com/DELOS-STREAM/DELOS-android/pull/135))

#### Fixed
- **Controller input on an external TV**: the handheld keeps input focus while the TV shows the stream and its menu. The same input route sends controller buttons and sticks to the host when the menu is closed and handles them locally when it is open. Not verified on real hardware yet.
- **Back on the PC dashboard**: Back on a PC's dashboard returns to the start screen.
- **Covers on wide, low screens**: home covers keep their 2:3 shape on wide stages lower than 1080.
- **Metadata pill**: the metadata pill no longer flashes when DELOS starts.
- **Double interface sounds**: in the stream menu, the keyboard over the stream and the trailer player, Android's own click played together with the DELOS sound. Only the DELOS sound plays now, and a sound in the stream menu is no longer cut short after the menu was opened again.
- **Smoother stream menu**: the focus ring's glow and the tiles' shadows were blurred again for every frame, and each focus move waited for its sound to start. Both are fixed: on the AYN Odin over a PlayStation stream the menu skips about a third as many screen refreshes while the focus moves. The menu still draws 60 frames a second over a stream.
- **One player per DualSense**: a DualSense that DELOS drives over USB no longer also appears as a second controller through Android, so Steam and games see a single DualSense.
- **PlayStation controllers in firmware copies**: controllers whose name says DualSense or DualShock but that report another maker, such as the built-in pad of some handhelds, get the PlayStation layout and glyphs.
- **Back from a TV stream**: leaving a stream shown on an external TV returns to DELOS on the handheld at once, without the window sliding in from the side.
- **Back from Settings on the PlayStation side**: Settings opened from the start screen's side menu return to the start screen, PC or PlayStation side, instead of a PC dashboard.

## [1.3.3] - 2026-11-24
_Virtual displays set up on the host work again with Vibepollo and Vibeshine._

### Android

#### Fixed
- **Virtual display on Vibepollo and Vibeshine**: with "Use Virtual Display" off, DELOS told the host to stream the physical display, which overrode a host set to always stream on a virtual display, so games opened on the main monitor. DELOS now only asks for a virtual display when the switch is on and otherwise leaves the choice to the host. Checked against the Vibepollo and Vibeshine source; not yet tested on a Vibeshine host (reported by Reddit users).

## [1.3.2] - 2026-11-21
_A clearer update card that opens straight from Check now. 1.3.1 was skipped: its tag points at a commit that was never released._

### Android

#### Changed
- **Update card**: the offer of a new version sits in the centre of the screen, wider, with a deep shadow and over a blur of what lies behind it, like the problem report card. Both cards slightly dim the screen behind them and lose the A and B icons on their buttons.
- **Check now**: when it finds a new version, the update card opens at once over Settings instead of waiting until you return to the home screen.

#### Fixed
- **Update and problem cards** keep the D-pad on their buttons; before, a press could move the focus to the screen behind them.
- **Update card** shows the release's italic summary line without its Markdown underscores.

## [1.3.0] - 2026-11-21
_Game info with Steam trailers and a screenshot viewer, Phase lock frame pacing, a smoother interface on Android handhelds, and mouse, trackpad and keyboard everywhere._

### Android

#### Added
- **Game info** ([#107](https://github.com/DELOS-STREAM/DELOS-android/issues/107)): press Down on a game (or swipe its cover up, tap the "Game info" chip, or scroll down over it with a mouse or trackpad) and the dashboard continues into a page about the game. The cover flies into the header next to the title, the critic and player ratings, the age rating, Play, App settings and your streaming time; below follow the summary and story, screenshots and trailers, details, links and similar games. The background blurs deeper as you scroll, and Back, Up or pulling the page down returns to the dashboard. The data and pictures load from IGDB and Steam, which see your IP address.
- **Steam trailers and screenshots** ([#112](https://github.com/DELOS-STREAM/DELOS-android/issues/112), [#117](https://github.com/DELOS-STREAM/DELOS-android/issues/117)): when a game is on Steam, its trailers play inside the app without ads and start at once, and its full-size screenshots replace IGDB's. Every trailer gets its own preview frame in the carousel. Games without Steam media fall back to YouTube and IGDB; nothing opens a browser or the YouTube app.
- **Screenshot and trailer viewer** ([#110](https://github.com/DELOS-STREAM/DELOS-android/issues/110)): a full-screen viewer with a glass dock: timeline, play/pause, 5 s back and forward, previous/next, sound and volume; on a screenshot, page dots. Swipe sideways with a finger or two fingers on a trackpad and the next item slides in; double-tap the left or right side to skip 5 s; L1/R1 browse with a controller. A tap shows or hides the dock, which hides by itself after 3 s while a video plays.
- **Phase lock** frame pacing ([#115](https://github.com/DELOS-STREAM/DELOS-android/issues/115)): each new frame is shown at the last moment that still makes the next screen refresh, so a frame that arrives a little late is not pushed a whole refresh back. It is listed first in frame pacing (hidden for PyroWave). Not yet measured on a device.
- **Side menu** ([#98](https://github.com/DELOS-STREAM/DELOS-android/issues/98)): its header shows the connected PC with a live status dot (online, streaming, connecting, asleep, offline) and a card with your total streaming time and your last stream.
- **Mouse and trackpad** across the app: hovering focuses an item without scrolling the page, a right click (or two-finger click) opens the item's menu, and the wheel scrolls lists and the library row.
- **Hardware keyboard**: every action has a key (arrows, Enter, Esc, Tab for the side menu, O for the menu, F for filter and search, [ and ] for tabs), shown in the hint bar.
- **Settings**: In Settings and the per-app settings, the right menu button (Start) on a choice or slider opens the full list of values or the slider, so a controller sees every option at once.

#### Changed
- **Library filter**: each row (genres, themes, HDR…) takes several values at once. The library changes only when you confirm with "Show N apps", which counts the matching games as you pick.
- **Touch**: a tap on a cover only selects it and shows its background and info; a tap on the selected cover starts the game, so looking at a game never launches it by accident.
- **Navigation**: moving up or down goes to the first item of the next row and back to the item you came from. Focus rings and glows no longer touch the neighbouring item; spacing widened on many screens.
- **Glass**: see-through panels, badges and pills blur what lies behind them. Inside game info they are tinted instead, because the background there is blurred already and per-panel blur cost smoothness.
- **Press animation**: Buttons, covers and rows share one press animation that starts the moment you touch them.
- **Settings presentation**: Frame pacing and codec lists show the familiar choices first; the problem report card is centred and wider; the GPU impact chip shows a chip icon again.

#### Fixed
- **Smoother interface** ([#113](https://github.com/DELOS-STREAM/DELOS-android/issues/113)): game info no longer blurs each panel separately over its animated background, and scrolling, focus moves and Settings do less work per frame. Measured on the AYN Odin 2: about 2 % stuttering frames instead of 15 %, with quieter fans.
- **SGSR 2** uses the previous frames again on moving pictures; before, a bug made it upscale most frames on their own. On the Odin no artifacts were seen; the gain in detail was not measured.
- **Cover gestures**: A cover swiped up is no longer cut off at the top and follows the finger; pulling game info down to close no longer makes the cover jump ([#109](https://github.com/DELOS-STREAM/DELOS-android/issues/109)).
- **Back navigation**: Back closes an open menu before the game info page behind it, and the side menu no longer opens over game info or the viewer.
- **Game info spacing**: Tags, age badges and links that wrap to a new line in game info keep their spacing ([#111](https://github.com/DELOS-STREAM/DELOS-android/issues/111)).

## [1.2.0] - 2026-11-17
_Touch everywhere, the last input decides the hints, new controller glyphs, Guide and Back for the stream menu, anchored on-screen controls; the project moves to the DELOS-STREAM organization._

### Android

#### Added
- **Button hints** use the approved complete Xbox, DualSense, DualShock 4 and Joy-Con font glyphs, including menu buttons, shoulders, triggers, sticks, D-pad and Guide. Nintendo physical confirm/back stays south/east (B/A); unknown pads keep their existing labels. The fonts also include keyboard, mouse and trackpad symbols, used by the keyboard and mouse hints. No extra disc is drawn around a complete cap. Physical controller verification is pending ([#100](https://github.com/DELOS-STREAM/DELOS-android/issues/100)).
- **Touch** (issue [#92](https://github.com/DELOS-STREAM/DELOS-android/issues/92)): every choice row now has an option list: a card at the row with the current value checked and focused, a long list scrolls, a tap beside it closes it. It replaces the context menu of the first version. This covers all Settings tabs, the per-app settings, the side menu's Theme and Background, Debug info and the stream menu's Mode, Supersampling quality and Touchscreen mode; rows that were only toggles in disguise (Theme, Animations, Companion dimming, Default PC, Statistics position, the display rows) have one too.
- **Touch**: a tap on the focused slider row opens a popup with a ◀ and a ▶ button (hold to repeat, faster the longer it is held), the slider, and the value as a number to tap and type with the on-screen keyboard (the bitrate in Mbit/s); the value is validated, rounded to the slider's grid and clamped to its range. It works on every slider, also the stream menu's. The controller is unchanged. Covered by unit tests; tested on the AYN Odin 2 Portal Max (Android 13).
- **Touch**: the launch scene and the stream's loader have a small Cancel pill at the bottom, and every touch on them is blocked, so nothing underneath reacts.
- **Touch**: a swipe in from the left edge opens the side menu on the screens that have it; the panel, the scrim and the blur follow the finger (pulled past fully open the panel moves a little further, damped), and on release it opens past 40 % of its width or with a fast swipe, else it springs back. A swipe to the left on the open menu closes it the same way. With reduced motion the panel does not follow and a long enough swipe toggles it. With Android's gesture navigation a 200 dp band in the middle of the left edge is kept from Back for it; with 3-button navigation the whole edge works. The decisions are covered by unit tests; tested on the AYN Odin 2 Portal Max (Android 13).
- **On-screen controls opacity** ([#92](https://github.com/DELOS-STREAM/DELOS-android/issues/92), [#101](https://github.com/DELOS-STREAM/DELOS-android/issues/101)): a slider in Settings → Controls (on devices with a touchscreen) and on the stream menu's More page, where it changes the running on-screen controls at once. Both set the same value of the profile. Covered by unit tests; tested on the AYN Odin 2 Portal Max (Android 13).
- **Input hints**: The last input is the current input ([#103](https://github.com/DELOS-STREAM/DELOS-android/issues/103)): a touch, a mouse, a keyboard key or a controller's button or stick decides what the hints show, also with a controller connected (connecting or disconnecting a pad only changes which glyphs a controller gets; unplugging it brings back what was used before). With touch the hint bar and the stream menu keep only the main action with a tap symbol, with a mouse the same with the font's left-click cap, with a keyboard the font's Return, Esc and arrow key caps. Pills that a finger presses keep working, and their button glyph shows only for an input that has that button; the toast's Y only for a controller. The Cancel pill of the launch, the stream's loader and the portal (link test, waking a PC) shows while a finger, a mouse or a keyboard is the input and gives way with a controller, with a fade, a slight scale and slide (only a fade with reduced motion); the portal no longer needs a first tap to offer it. Covered by unit tests with event sequences; tested on the AYN Odin 2 Portal Max (Android 13).
- **Library filter**: Touch, mouse and keyboard: the library's Filter stays in the hint bar as a pill without a glyph, and a tap on it opens the filters like Y ([#103](https://github.com/DELOS-STREAM/DELOS-android/issues/103)); with a controller it is the Y hint again. Covered by a unit test; tested on the AYN Odin 2 Portal Max (Android 13).
- **Back button**: Touch, mouse and keyboard: a round back button at the left of the status bar, before DELOS, on every screen that can go back ([#103](https://github.com/DELOS-STREAM/DELOS-android/issues/103)). It does what B does and gives way with a controller, the brand gliding with it. Covered by a unit test; tested on the AYN Odin 2 Portal Max (Android 13).

#### Changed
- **Project organization**: The project moved to the [DELOS-STREAM](https://github.com/DELOS-STREAM) organization and the repository is now `DELOS-STREAM/DELOS-android` ([#99](https://github.com/DELOS-STREAM/DELOS-android/issues/99)). The update check, About, the reports and every link point there; the old addresses redirect, so 1.0.0 and 1.1.0 still find this update.
- **Stream menu**: Guide/Home and Back during a stream ([#102](https://github.com/DELOS-STREAM/DELOS-android/issues/102)): a tap of the controller's Guide/Home button or of the device's built-in Back button opens the stream menu and sends nothing to the PC; a hold of half a second sends Guide to the PC (Steam overlay, Game Bar), pressed while the button is still held. L3 + R3 no longer opens the stream menu by default: your own stream menu buttons (Settings → Controls) stay, are none by default, keep a combination you recorded, and can be cleared (Not set). The Hold Back for Guide setting of 1.1.0 is removed, as a hold is now always Guide (a tap of Back no longer sends Back to the PC). Covered by unit tests; tested on the AYN Odin 2 Portal Max (Android 13).
- **Touch** (issue [#92](https://github.com/DELOS-STREAM/DELOS-android/issues/92)): the option list and the slider popup of settings rows are now the stream menu's popover card with its caret, grown out of the tapped row: vertically centred on it (never closer than 24 to the screen's edges), growing out of its caret to the right (the caret on the card's left edge, pointing into the row at its right part, left of the value; it flips to the left only when the right has no room), with the shell's real background blur under the card (the stream menu has no blur source and keeps the translucent glass), opening and closing like the stream menu's popover, without dimming. The slider popup is twice as wide with large touch targets: ◀ ▶ buttons of 96, a value field 88 high with its unit, a 96 high track. The controller is unchanged. Tested on the AYN Odin 2 Portal Max (Android 13).
- **Glass caret**: One caret for every glass card that points at something (the dashboard's context menu, the settings popover, the stream menu's popover, all four sides): the average of the two carets that were used (60 wide, 24 high, a slightly rounded base and tip), drawn by one function.

#### Fixed
- **Touch context menus**: A long press on a cover of the library (and on any element with a context menu: PC circles, unpaired PCs, customized settings rows) opens its context menu by touch. It never worked: only a tap was handled, the menu opened by Start or X only (not a regression of the touch pull request). A tap is unchanged. Covered by a unit test; tested on the AYN Odin 2 Portal Max (Android 13).
- **Touch** on settings rows ([#92](https://github.com/DELOS-STREAM/DELOS-android/issues/92)): a first tap focuses a row and shows its help, a tap on the focused row changes it; the switch and a choice's arrows take their own taps (◀ goes back), and a focused choice row with several values lists them to pick from. Keys and the gamepad are unchanged. Tested by touch on a Galaxy Tab S9+ (Android 16). (by [@Mimir-apk](https://github.com/Mimir-apk), [#93](https://github.com/DELOS-STREAM/DELOS-android/pull/93))
- **Cancellation**: The link test (and waking a PC) can be cancelled by touch: a tap shows a Cancel button, and taps no longer reach the screen underneath. The link test was tested on a Galaxy Tab S9+ (Android 16); waking a PC was not tested. (by [@Mimir-apk](https://github.com/Mimir-apk), [#93](https://github.com/DELOS-STREAM/DELOS-android/pull/93))
- **In-app updates**: The update card no longer stays on Installing until the app restarts when Android's install prompt cannot be shown; the install ends as failed. Covered by a unit test; not reproduced on a device. (by [@Mimir-apk](https://github.com/Mimir-apk), [#93](https://github.com/DELOS-STREAM/DELOS-android/pull/93))
- **Launch cancellation**: Starting a game can be cancelled at any moment, by B and by touch, in every phase of the loader: before, B did nothing once the stream window had opened (and the first phase lasts under a second). Cancelling ends only the connection attempt and returns to the library; the game on the PC keeps running. Covered by unit tests; tested on the AYN Odin 2 Portal Max (Android 13).
- **Stream menu**: The stream menu's swipe up no longer starts at the very edge of the screen, where Android's gesture bar takes it: it starts in the bottom 18 % of the screen above the system's gesture strip. A tap outside the stream menu (above or beside the tiles) closes it; it never quits or disconnects and the tap does not reach the game.
- **On-screen controls**: Back, Guide, Start and the trackpad are centred again. An old layout that only repeated a default (stored by an earlier version, or by Artemis before it, for the screen size of that time) kept them left of the centre; it is dropped, and a layout saved by earlier versions is converted once. Layouts are now the same on every resolution and screen shape: only the controls you changed are stored, each against its side of the screen (the left edge, the right edge or, for the middle controls, the centre) in units of the screen's height, and the default layout is never stored. The controls are also laid out on the area they are drawn in rather than on the display size Android reports ([#101](https://github.com/DELOS-STREAM/DELOS-android/issues/101)).

#### Removed
- **Guide shortcut**: The **Hold Back for Guide** setting of 1.1.0: a hold of Back (or of Guide) now always sends Guide, and a tap opens the stream menu ([#102](https://github.com/DELOS-STREAM/DELOS-android/issues/102)).
- **L3 + R3** as the default stream-menu buttons: the combination is empty by default and stays recordable in Settings → Controls (a recorded one, L3 + R3 included, is kept) ([#102](https://github.com/DELOS-STREAM/DELOS-android/issues/102)).

## [1.1.0] - 2026-11-16
_Hold Back for Guide and updated libraries._

### Android

#### Added
- **Guide shortcut**: Hold Back for Guide (Settings → Controls, off by default): holding a gamepad's Back button for half a second sends Guide (the Xbox button) to the PC, for handhelds without a Guide button; a short press still sends Back, on release. Requested on Reddit ([#90](https://github.com/DELOS-STREAM/DELOS-android/issues/90)); tested in a stream on the AYN Odin 2 Portal Max.

#### Security
- **Libraries** updated: BouncyCastle 1.87 (fixes in certificate and key parsing), OkHttp 5.5.1, jmDNS 3.6.5, Gson 2.15.0, Haze 2.1.0, and the build tool Gradle 9.9.1.

## [1.0.0] - 2026-11-16
_The first public release: console-style streaming client for Android handhelds with in-app updates and report upload._

Everything listed under 0.1.0 to 0.15.0 below is part of this release; this section lists what is new since 0.15.0.

### Android

#### Added
- **In-app updates**: Delos checks the latest GitHub release once a day (Settings → About → Check for updates, on by default; Check now asks at once), shows a card on the start and home screens with the release notes, and on Update downloads the APK, checks its SHA-256 against the release's `SHA256SUMS.txt` and hands it to Android's installer. Nothing is installed without your yes and Android's prompt; Later hides the offer for 3 days. Not verified on a device.
- **Problem reports** with the log attached: in a build that has the Delos report service (`DELOS_REPORTS_URL`), "Report this problem" (the card, and a new "Report a problem" row in Debug info) uploads the cleaned log to a small Cloudflare Worker (`tools/report-worker/`) that keeps it for 30 days behind a link, and opens the GitHub draft with that link in it. "Save the log to Downloads instead" keeps the earlier behavior, and a failed upload falls back to it with a toast that names the reason. Nothing is sent before the user chooses. The service runs on Cloudflare; on 2026-11-16 a report from the AYN Odin 2 Portal Max uploaded its log and opened the GitHub draft with the link.

#### Changed
- **Default appearance**: A new installation starts with the look chosen for DELOS: the Delos palette, the dark theme (also when the system is light), the Contour background, game colors and game backgrounds on (blur 5, opacity 80 %) and the interface at 100 %. Existing settings are kept.

#### Security
- **Updater security**: The updater contacts only `api.github.com` (and the GitHub download host after you press Update), over HTTPS with redirects checked and a 250 MB limit; the downloaded file is deleted unless its SHA-256 matches the published checksum. See [docs/UPDATES.md](https://github.com/DELOS-STREAM/DELOS-android/blob/main/docs/UPDATES.md).
- **Report privacy**: A report log is cleaned twice before it is stored: on the device by the scrubber, and by the report service, which repeats the pattern rules (addresses, e-mail addresses, URL queries, ids, keys, tokens) and says how many matches it still changed. Anyone who has the link can read the log for 30 days; the service holds no credentials and keeps no address.

## [0.15.0] - 2026-11-15
_Streaming time, stream encryption readout, security hardening, updated delos-common-c._

### Android

#### Added
- **Streaming time**: Delos counts how long each app was streamed, per profile and PC, and shows the total and when it was last streamed on the home screen ("0 hours" and "Never" before the first stream).
- **Stream encryption readout**: Debug info shows what the last stream encrypted (video, audio, control), and the full statistics panel has an "Encryption" row. It reports what the PC negotiated; nothing is enforced.
- **Library licenses**: The license texts of the bundled libraries are packaged in the APK. The app does not display them yet.

#### Changed
- **Launch tunnel**: The launch tunnel weights the palette colors: the main color is stronger (×1.5), the second color stronger (×1.3) and the third color weaker (×0.5).
- **Text overflow**: Text that does not fit on one line (context menu titles and items, row values, app names) scrolls with a fading edge while it is focused instead of being cut off.
- **Translations**: The stream start warnings (HDR10, HEVC, AV1, PyroWave), the connection messages of a stream start, the mouse emulation and custom key messages and the service labels are translated into the ten languages; they were English only.

#### Removed
- **Root build variant**: The unused "root" build variant with its input capture helper. It was never part of a build.

#### Fixed
- **Stream cancellation**: Leaving a stream while it is still connecting (Home, lock, a lost surface) stops the connection; before, the next start could fail with "stream operation still running". Not verified on a device.
- **SteamGridDB**: A reply from SteamGridDB that is not its JSON (a Wi-Fi sign-in page, a maintenance page) no longer crashes the app while the library is open; it shows a message.
- **Stream profiles** are saved atomically: an interrupted save no longer loses every stream profile.
- **Stream callbacks**: A stream that starts before the previous one is fully closed keeps its back, menu and keyboard callbacks.
- **External display**: The control screen of an external-display stream no longer repeats its "no stream" message every 500 ms after it closed.
- **PyroWave**: a crash at the end of a 10-bit/HDR stream or on an HDR switch. Not verified on a device.
- **PyroWave**: release builds no longer send the stack-dump signal to a stalled video thread, which could deadlock it.
- **Native code**: failed allocations, thread attaches and lookups are handled instead of crashing the process. Not verified on a device.
- **SteamGridDB**: Release builds keep the class the SteamGridDB match file is read into; code shrinking could drop its fields.
- **Controllers**: A USB Xbox controller announces its buttons to the PC, and an Xbox One controller no longer reports the guide button as held until it is pressed once.
- **IPv6 addresses**: Adding a PC by an IPv6 address typed without brackets (`2001:db8::1`) uses the whole address instead of reading its last group as the port.
- **App list**: The app list of a PC appears with its first answer instead of one poll later.
- **Problem reports**: "Report this problem" opens the report form made for the app, which asks only for what the app cannot fill in.

#### Security
- **External launches**: A launch from outside Delos (a shortcut made by another app, an intent of another app, an opened `.art` file) asks before it starts a game, opens a PC or sends Wake-on-LAN, like `art://launch` links. Launches that Delos makes itself are signed and start without a prompt.
- **Backup exclusions**: The pairing key, the client certificate and id, the PC database and the diagnostic logs are excluded from cloud backup and device-to-device transfer. A restored or transferred installation pairs with its PCs again.
- **Certificate pinning**: A paired PC is accepted only with its pinned certificate; a certificate that the system trusts no longer passes as well.
- **PC identity**: An unverified HTTP reply of a paired PC no longer changes its stored name, addresses or MAC address.
- **Host identifiers**: The id a host sends is validated before it names files or database rows; a host with an invalid id is not added.
- **SteamGridDB**: A game name in a SteamGridDB search is sent as one path segment, so a name with "/" cannot reach another endpoint with the user's API key.
- **Intent privacy**: Text that another app passes in an intent is no longer shown in the stream result overlay.
- **Streaming core**: delos-common-c, the streaming core, is updated with the changes of moonlight-common-c: replayed RTSP and control messages, STUN answers from the wrong address or with a bad length, oversized or malformed video frames, empty audio packets and ENet disconnects meant for another peer are rejected; a use-after-free of queued controller input and uninitialised bytes in the keep-alive ping are fixed. Not yet tested on a real stream.

## [0.14.0] - 2026-11-14

_Variable refresh rate, new palettes and avatars, UI sounds, rumble fixes._

### Android

#### Added
- **Variable refresh rate** setting (Auto / On / Off). Unverified on real VRR hardware.
- **Palettes and avatars**: Eight colour palettes with dark muted backgrounds, and sixteen illustrated adult avatars (Owl, Hacker, Wolf and Dragon added).
- **UI sounds**: A UI sound set called Soft; UI sounds follow the media volume.
- **Hidden apps** shown through "Show hidden apps" carry an eye-slash badge.
- **Controller diagnostics**: Rumble and controller-state diagnostics.

#### Changed
- **Animated hero**: The animated hero loops with a cross-fade and keeps a Gaussian blur.
- **App terminology**: A library entry is called an app, not a game, where it can be Desktop or a program.

#### Fixed
- **Paired PCs**: An offline PC stays shown as paired.
- **Rumble diagnostics** no longer crash on Android 13.

#### Removed
- **Gyro and vibrations**: The "Fix gyro handling and vibrations" setting: it did not help. The stuck rumble with gyro on is documented as a host DualSense emulation bug.

## [0.13.0] - 2026-11-12

_Screen shapes, dual screen with companion pages._

### Android

#### Added
- **Screen shapes**: Layouts for other screen shapes: the shell adapts to the window size, with a debug shape simulator.
- **Dual-screen support**: a Main screen setting, and a companion screen with pages for every screen of the app. Tested on emulators only, not on a real Thor.
- **Companion dimming**: Idle dimming of the companion screen (Off, 1, 2, 5, 10 minutes).
- **Handheld displays**: Documentation of the target handhelds' displays.

#### Changed
- **Shell layout**: The shell is landscape only and keeps clear of the display cutout.
- **Compact layouts** for the home row, settings tabs, artwork and the stream menu on small or square stages.
- **Menu placement**: The context menu and stream menu popover are placed on the real stage.

#### Fixed
- **Home grid**: A very narrow stage (a square window) crashed the home grid.
- **Background coverage**: The hero and animated background cover every window shape.

#### Removed
- **Home grid**: The Home grid layout; the row stays.

## [0.12.0] - 2026-11-10

_Localization in ten languages._

### Android

#### Added
- **Ten languages**: the shell and the stream follow the Android per-app language, with settings search that understands each language.

#### Changed
- **App language**: Help, shortcut and external-display screens follow the app language on Android 10 to 12.
- **Translation length**: The longest translations are shortened to fit their slots.

## [0.11.0] - 2026-11-10

_Stream defect fixes, bundled app art, diagnostics and problem reports._

### Android

#### Added
- **Background diagnostics**: a rolling on-device log with personal data scrubbed, a device info block, and a problem report card offered on the next start after a crash or ANR, with a prefilled GitHub issue. "Keep diagnostic logs" switch in Settings > About.
- **Bundled app art**: Island-style hero art for the bundled apps (Desktop, Remote Input).

#### Changed
- **Streaming activity**: The streaming activity is split into smaller parts and renamed DelosStreamActivity.
- **Refresh rate**: The stream plans for the refresh rate the display runs after the mode switch.
- **Launch links** and shortcuts poll the PC right away.
- **Icon audit**: every icon reviewed against its meaning.
- **Home rendering**: Less drawing work on the home screen: the focus glow is blurred once per shape, and the dimming behind a context menu no longer recomposes the tiles (the effect was not measured).

#### Fixed
- **Text input**: Long text no longer gets stuck when typing into the stream.
- **Keyboard focus**: Keys held on the host are released when the stream loses focus.
- **Surface dimensions**: Surface size after turning the upscaler off, and the Picture-in-Picture aspect ratio.
- **Mac keyboard**: Right Alt as Command (Mac) shows the Command glyph.

## [0.10.0] - 2026-11-09

_Gyro smoothing, context menu redesign, Game activity refactor begins._

### Android

#### Added
- **Gyro smoothing** (off by default), available per game and in the stream menu.
- **Contribution templates**: Issue forms, a pull request template and CONTRIBUTING.
- **Settings badges**: Impact chips and a custom-settings badge for games with their own settings.

#### Changed
- **Gyro options** are named External gamepad gyroscope and Built-in device gyroscope.
- **Context menu**: The context menu is a glass card anchored to its element, with submenus and danger rows.
- **Upscaler settings**: Live upscaler changes in the stream menu are kept for the game automatically.
- **Dashboard spacing**: More dashboard spacing between covers.

## [0.9.0] - 2026-11-07

_Link guidance, latency work, SGSR verification, per-game settings redesign._

### Android

#### Added
- **Link guidance**: test the link and get a recommended bitrate for PyroWave, H.264, HEVC and AV1, with a hint in the stream menu.
- **Latency statistics**: A latency section in the statistics and measurement logging.
- **Impact chips** (GPU, latency, network) next to settings rows.
- **Per-game settings** with a hero banner, reset with Undo and per-tab counts.

#### Changed
- **SGSR** 1 and SGSR2-DV are checked against the official reference; the upscaler modes are renamed accordingly.
- **Stream scheduling**: Stream threads get higher priority and stay on the big cores; SGSR drops stale frames and limits the GPU work in flight (the effect on latency was not measured).
- **Supersampling** level 1 is labelled 1.33x.

#### Fixed
- **Artwork loading** with animated tiles, takedown placeholders and temporary SteamGridDB failures.

## [0.8.0] - 2026-11-07

_Hero art, artwork page redesign, PyroWave 4:4:4, Sharpen only, settings motion._

### Android

#### Added
- **Hero and artwork**: Tilting hero art on the home screen, and the artwork page redesigned with SteamGridDB filters and animated artwork.
- **PyroWave 4:4:4** as a manual chroma setting.
- **Sharpen only**: A Sharpen only upscaler mode.
- **Handheld settings**: Option to hide phone-oriented settings for the handheld-first phase.

#### Changed
- **Settings motion**: The settings tabs, top menu and lists glide with one focus plate and calm scrolling.
- **Codec bitrates**: Separate bitrates per video codec; PyroWave bitrate follows the effective chroma.
- **Animated covers** play on the visible tiles.
- **PyroWave diagnostics** in the statistics panel.

#### Fixed
- **Hero animation**: Hero flashes while an animation is released.
- **Metadata search** ranks console-only entries last instead of dropping them.

## [0.7.0] - 2026-11-04

_Illustrated avatars, quit and exit flow, launch transition._

### Android

#### Added
- **Profile avatars**: Twelve illustrated profile avatars.
- **Launch transition**: A launch transition into the stream and a matching exit through the portal, with the animated background fading in.
- **Launch links** for ES-DE from the app context menu.

#### Changed
- **Quitting apps**: Quitting an app waits until the PC has really quit it and reports the real result.
- **Upscaler sharpening**: The upscaler sharpens the stream when it is turned on.
- **Legacy cleanup**: Dead classic menu and asset paths removed; on-screen keyboards decoupled.
- **Product flavors**: The product flavor naming is dropped.

#### Fixed
- **Poster access**: Exported poster reads are limited to the box-art cache.
- **Confirmations**: Ordinary confirmations that had no reason are removed.

## [0.6.0] - 2026-10-30

_Game metadata, library filters, HDR badges, launcher icon._

### Android

#### Added
- **Metadata and filters**: Game metadata badges and library filters.
- **HDR badges**: Unverified HDR badges (HDR/SDR unverified) in the library.
- **PyroWave bitrate**: Live PyroWave bitrate recommendations.
- **Launcher icon**: A Delos ring-and-moon launcher icon.

#### Changed
- **Codec bitrates**: Bitrates are remembered per codec and games inherit them.
- **Stream menu shortcut** sees gamepad buttons.
- **Help and filters**: Concise help panels and a polished filter modal.

#### Fixed
- **Artwork refresh** after cancelling the picker.
- **Upscaler controls**: The supersampling row needing two presses and a black flash when the HDR PyroWave upscaler changed.
- **Per-game settings**: Per-game overrides for shortcuts, the PyroWave bitrate reset, a right-menu race and search.

## [0.5.0] - 2026-10-28

_Per-game settings, SGSR upscaling, external display, help panels, Phosphor icons._

### Android

#### Added
- **Per-game settings**: Per-game stream and display settings.
- **Stream quality**: Live stream quality controls and SGSR upscaling, also on PyroWave, and native-resolution supersampling.
- **External display** support, including an HDR result.
- **Help panels** explaining settings and stream controls.

#### Changed
- **Phosphor icons** replace the interface symbols.
- **Wi-Fi keep-alive**: The packet loss option is renamed Wi-Fi keep-alive.
- **Dashboard motion**: Dashboard logos and title motion polished.

## [0.4.0] - 2026-10-25

_PyroWave codec._

### Android

#### Added
- **PyroWave**, a GPU wavelet codec, as a codec choice, with HDR10.
- **Statistics**: 1% low FPS and total latency.
- **Stream menu**: brightness for the stream.

#### Changed
- **Bitrate slider** steps of 1 Mbps.

#### Fixed
- **PyroWave**: A freeze with PyroWave.

## [0.3.0] - 2026-10-24

_Palettes, backgrounds, home row and on-screen controls polish._

### Android

#### Added
- **Palettes and backgrounds**: Three-colour palettes, new animated backgrounds and game colours taken from the cover.
- **Battery and controls**: A battery charging ring and an on-screen controls preview.

#### Changed
- **Home row** ordered by last played, with a springy wrap-around.
- **On-screen controls** in the Delos style.
- **Status bar** widths and gaps made steady.

## [0.2.0] - 2026-10-24

_Native Delos UI, profiles, settings, stream menu, SteamGridDB artwork._

### Android

#### Added
- **Native Delos UI**: A native Delos UI in Kotlin and Compose: home with the PC's library, game launch, first-launch, pairing, devices and start screens.
- **Profiles** with their own settings and stream profiles, and native settings.
- **Stream menu**: The Delos stream menu and statistics panel, replacing the Artemis options.
- **SteamGridDB artwork**.
- **Appearance settings**: Colour palettes, clock format and battery indicator.

#### Changed
- **Native UI**: The Delos UI is the only UI.
- **Frosted glass** for controls over the animated background.
- **Stream exit**: Leaving the stream through a portal back into home.

#### Removed
- **Legacy settings**: Four settings that did nothing useful, and Moonlight and Artemis leftovers.

## [0.1.0] - 2026-10-23

_Fork baseline: Moonlight 12.2 merge, Android 10 minimum, dead-code removal, Delos branding._

### Android

#### Added
- **Delos identity**, versioning, CI and English documentation.
- **Moonlight baseline**: Moonlight Android 12.2 merged, with moonlight-common-c at the Moonlight 12.2 pin.

#### Changed
- **Android compatibility**: Android 10 is the minimum; modern platform APIs.
- **Frame pacing** respected and the decoder render loop cleaned up.
- **Feature labels**: HDR, full range, AV1 and clipboard sync are no longer labelled Experimental.
- **English text**: English comments, logging and branding.

#### Removed
- **Dead-code removal**: SBS 3D, performance logging and other dead code.

[1.7.4]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.6.3...v1.7.0
[1.6.3]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.3.0...v1.3.2
[1.3.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.15.0...v1.0.0
[0.15.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/DELOS-STREAM/DELOS-android/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/DELOS-STREAM/DELOS-android/releases/tag/v0.1.0
