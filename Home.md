**Welcome to the Kirijo wiki!**

#_Kirijo Technical Overview_#

About

Kirijo is a modern offline wish journal application built using:

- Next.js
- TypeScript
- Capacitor
- Android SDK

The app is designed for Android devices with a minimal lo-fi inspired interface and smooth navigation experience.

---

Current Features

#Wish Management#

- Create wishes
- Edit wishes
- Delete wishes
- Archive wishes
- Mark wishes as important
- Mark wishes as fulfilled

#Search & Categories#

- Search saved wishes
- Filter by category
- View archived wishes

#Themes#

#Available themes:#

- Dark
- Midnight
- Forest
- Blossom
- Light

#Density layout#

- Airy
- Compact

#Font style#
 
- serif 
- mono

Data Management

- Export wishes as JSON
- Import wishes from JSON backup
- Local device storage

---

#Project Structure#

Frontend

Built using:

- Next.js
- React
- TypeScript

Mobile Packaging

Android app generated using:

- Capacitor

Styling

#UI built using:#

- CSS
- Custom animations
- Responsive layouts

---

#APK Distribution#

Kirijo APK releases are distributed through:

- GitHub Releases
- Direct APK download
- Planned F-Droid distribution

---

APK Signing

Release APKs are signed using a custom keystore.

Signing process:

- APK generated in release mode
- APK signed using "apksigner"
- Signature verified before release

Signed APKs allow:

- Secure installation
- App updates
- Release distribution support

---

Build Process

Web Build

`npm install`
`npm run build`

Android Sync

`npx cap sync android`

Android Release Build

`./gradlew assembleRelease`

APK Signing

`apksigner sign --ks kirijo.keystore app-release.apk`

---

Data Storage

Kirijo stores user data locally on the device using browser/device storage systems through Capacitor.

No online account is required.

---

Planned Improvements

- Better animations
- Improved search system
- More themes
- Better tablet support
- UI optimization
- Improved backup system
- F-Droid release support

---

#Repository#

Source code:
[Click here for source code](https://github.com/Bytewave-coder/Kirijo)

<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-03-48-037_com byteswave kirijo" src="https://github.com/user-attachments/assets/a9e445c7-1899-4788-892a-d8e8ef13421b" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-03-05-671_com byteswave kirijo" src="https://github.com/user-attachments/assets/59443258-8f64-499e-b12a-42b06857b684" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-56-978_com byteswave kirijo" src="https://github.com/user-attachments/assets/bed006f8-4e59-4c04-b1f8-fdea57bce09e" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-54-070_com byteswave kirijo" src="https://github.com/user-attachments/assets/c604334e-3720-4696-9eea-d20fb58dbc53" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-52-255_com byteswave kirijo" src="https://github.com/user-attachments/assets/beeb6c0a-4d55-46a3-8654-e0ad9372ac35" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-46-859_com byteswave kirijo" src="https://github.com/user-attachments/assets/9ff20c08-d8a9-4519-adf7-35418add3d05" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-42-581_com byteswave kirijo" src="https://github.com/user-attachments/assets/178b20b8-497a-456e-a0b8-1a593da69353" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-39-951_com byteswave kirijo" src="https://github.com/user-attachments/assets/5a27ffd1-c64e-41b9-946f-4f85b82eabcb" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-33-225_com byteswave kirijo" src="https://github.com/user-attachments/assets/e91b6962-7a47-4873-b4ff-70b4f11379b8" />
<img width="1080" height="2340" alt="Screenshot_2026-05-12-20-02-30-635_com byteswave kirijo" src="https://github.com/user-attachments/assets/60f72a49-a7d2-48ab-b1cd-563e807f8d84" />
