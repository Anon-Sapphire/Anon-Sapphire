<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3000&pause=800&color=3B82F6&center=true&vCenter=true&width=620&lines=sapphire+device+tree+maintainer;I+break+it%2C+debug+it%2C+ship+it.;Making+a+budget+Redmi+feel+like+a+flagship" alt="Typing intro" />

*Spends more time in logcat than on social media.*

<a href="https://github.com/Anon-Sapphire/device_xiaomi_sapphire"><img src="https://img.shields.io/badge/Device-Redmi%20Note%2013%204G%20(sapphire)-3B82F6?style=for-the-badge&logo=xiaomi&logoColor=white" /></a>
<img src="https://img.shields.io/badge/LineageOS-24%20%C2%B7%20Android%2017-167C80?style=for-the-badge&logo=lineageos&logoColor=white" />
<img src="https://img.shields.io/badge/SoC-Snapdragon%20685-E11D48?style=for-the-badge&logo=qualcomm&logoColor=white" />

</div>

---

### 🛠️ What I work on

I maintain the **LineageOS device tree for the Redmi Note 13 4G (`sapphire`)**: bring-up, bug hunting and performance work, always tested on real hardware.

| Project | What it does |
|---|---|
| ⚡ **libperfmgr power HAL** | Replaced the QTI power HAL with LineageOS libperfmgr and a sapphire `powerhint.json` tuned node by node on the device |
| 🎯 **ADPF hint sessions** | SurfaceFlinger, HWUI and SystemUI report frame times, so only the late thread gets boosted |
| 🔋 **KProfiles** | Battery / Balanced / Performance profiles without kernel support, from Settings and a Quick Settings tile; the profile drops while the screen is off |
| 👆 **UDFPS rework** | Event-driven under-display fingerprint handler; screen-off first-touch unlocks went from 1 in 4 to 9 in 10 |
| 🧹 **Tree cleanup** | Dead nodes, stale overlays and SELinux noise removed; every change checked on the phone first |

---

### 🧰 Tech I use

<p>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Shell-121011?style=flat-square&logo=gnubash&logoColor=white" />
<img src="https://img.shields.io/badge/AOSP-3DDC84?style=flat-square&logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/SELinux-CC0000?style=flat-square&logo=redhat&logoColor=white" />
<img src="https://img.shields.io/badge/Linux%20Kernel-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

`Soong / Make` · `init.rc` · `sepolicy` · `AIDL / HIDL HALs` · `Android NDK` · `adb / logcat / dmesg` · `KernelSU`

---

### 📈 How I work

```text
1. Measure on the phone    (logcat, dumpsys, sysfs nodes)
2. Find the real cause     (no guessing, no placebo tweaks)
3. Fix it small and clean  (one change per commit)
4. Test it on hardware     (boot, denials, battery, jank)
5. Ship it
```

---

### 📊 Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Anon-Sapphire&show_icons=true&hide_border=true&theme=tokyonight&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Anon-Sapphire&layout=compact&hide_border=true&theme=tokyonight" />

<img src="https://streak-stats.demolab.com?user=Anon-Sapphire&hide_border=true&theme=tokyonight" />

</div>

---

<div align="center">

**⭐ If my work made your sapphire smoother, star the [device tree](https://github.com/Anon-Sapphire/device_xiaomi_sapphire).**

<img src="https://komarev.com/ghpvc/?username=Anon-Sapphire&color=3B82F6&style=flat-square&label=Profile+views" />

</div>
