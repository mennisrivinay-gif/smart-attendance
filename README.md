# Smart Attendance · Biometric Vault

I built this Android prototype to track attendance by class period. A teacher can see which periods still need a roll call, select a period and review absences before exporting the daily report.

**Java · Capacitor · JavaScript · HTML/CSS · face-api.js · localStorage**

## A day in the classroom

| 1 · Check progress | 2 · Choose a period | 3 · Review absences |
|:---:|:---:|:---:|
| <a href="./attendance-dashboard.webp"><img src="./attendance-dashboard.webp" width="232" alt="Dashboard showing two enrolled students and zero completed periods"></a> | <a href="./attendance-periods.webp"><img src="./attendance-periods.webp" width="232" alt="Period four selected with face, fingerprint and manual controls"></a> | <a href="./attendance-reports.webp"><img src="./attendance-reports.webp" width="232" alt="Report showing periods where attendance has not been taken"></a> |

Select any screenshot to enlarge it. This example shows the start of a school day. **Not taken** means the teacher has not recorded attendance for that period. Keeping it separate from an absence prevents an unfinished roll call from looking like an empty class.

- **Attendance entry.** The example timetable has four morning and four afternoon periods. The teacher can select a period, start a face scan or mark the class present manually.
- **Reporting.** The app prepares an Excel workbook. The email action opens a draft so the teacher can attach the file, check the recipients and send it.
- **Local data.** The prototype uses browser local storage for student records, attendance and settings. The settings screen offers data export, daily clearing and reset controls.

<details>
<summary>Camera startup and report reminder settings</summary>

| Face scan · Camera starting | Reminder and data controls |
|:---:|:---:|
| <a href="./attendance-camera.webp"><img src="./attendance-camera.webp" width="232" alt="Camera starting in the student identification view with no face visible"></a> | <a href="./attendance-controls.webp"><img src="./attendance-controls.webp" width="232" alt="Reminder time, sound, haptic feedback and export controls"></a> |

The camera preview captures the start of a scan. No identification result is shown.

</details>

## How face matching works

```mermaid
flowchart TD
    A["Camera frames"] --> B["Face descriptors"]
    B --> C["Compare candidates"]
    C --> D{"Clear match across three frames?"}
    D -->|Yes| E["Attendance workflow"]
    D -->|No| F["Keep scanning"]
```

### Handling uncertain matches

Enrollment uses multiple samples. The matching logic checks both the distance to the closest candidate and the gap to the next candidate. It then requires agreement across three frames. These rules describe the decision process and do not establish an accuracy rate or prevent spoofing.

### Fingerprint support

The interface checks for an external scanner or device authentication. External scanner support depends on a compatible native plug-in and hardware. A device authentication success alone cannot identify a student. The face workflow loads model files from a CDN.

## Suggested demo checks

| Scenario | Expected behavior |
| --- | --- |
| Open a period before roll call | Its report shows “Not taken.” |
| Present an ambiguous camera frame | The app keeps scanning instead of accepting a single frame. |
| Record attendance for one period | Other periods retain their individual status. |
| Download a daily spreadsheet | The workbook reflects the selected date and marked periods. |

Use fictional records for reports and a consenting participant for camera demonstrations. The prototype has no published accuracy benchmark or verified external fingerprint reader test.

## Project scope

This walkthrough documents the interface and matching logic. The gallery excludes identifiable faces, fingerprint samples, rosters and email addresses.

[Sri Vinay Menni](https://github.com/mennisrivinay-gif) · [Portfolio](https://mennisrivinay-gif.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/menni-sri-vinay-95a76a35a/)
