# TeamDesk HR

Single-file HR system (`index.html`): employees, attendance, leave, payroll, documents, ID cards, HR letters, reports, backup.
Koi server nahi chahiye. Data Firebase (Authentication + Firestore) me save hota hai.

## Files
| File | Kaam |
|---|---|
| `index.html` | Poori app (hosting par upload karo) |
| `firestore.rules` | Firestore security rules (Firebase me publish karne hain) |
| `README.md` | Yeh guide |

## Setup (ek baar)
1. [Firebase Console](https://console.firebase.google.com) me project banao.
2. **Authentication > Sign-in method** me **Email/Password** enable karo.
   (Authenticator app 2-step login ke liye Authentication me TOTP MFA enable karna padega.)
3. **Firestore Database** banao (production mode).
4. **Project settings > Your apps > Web app** se config lo aur `index.html` ke aakhri `<script type="module">` me `CFG` me daalo.
5. **Firestore > Rules** me `firestore.rules` ka poora content paste karke **Publish** karo.
6. **Pehla Admin banana:**
   - Authentication > Users > *Add user* (email + password).
   - Us user ka **UID** copy karo.
   - Firestore me collection `users`, document ID = us UID, fields: `email` (string) aur `role` = `Admin`. (`active`/`verified` na daalo to chalega.)
7. `index.html` ko hosting par daalo (Firebase Hosting / Netlify / koi bhi static host) aur login karo.

Baaki users Admin ke login se **Settings > Add admin account** se banao (role: Admin / HR / Viewer).

## Roles
| Role | Access |
|---|---|
| Admin | Sab kuch, settings aur users ke saath |
| HR | Sab dekh sakta hai, naye records bana sakta hai, sirf apne banaye records badal sakta hai |
| Viewer | Sirf dekh sakta hai |

Note: CSV se import kiye employees par `by` nahi hota, isliye unhe sirf Admin edit kar sakta hai.

## Location required
Login ke baad browser location permission maangta hai. Allow na karne par app nahi khulti (user wapas sign out ho jata hai). Allow karne par login ki location Activity history me save hoti hai. Agar app chalte waqt location band ki jaye to automatic logout ho jata hai.
Geolocation ke liye site **HTTPS** par honi chahiye. Yeh check browser me hota hai, isliye fake-location tools se bachne ke liye pakka upay nahi hai.

## User management (Admin)
Settings > **Add admin account** me email, password aur role daalo. Neeche table me har user ke liye:
- **UID verification:** naya user banne par Firebase ek UID banata hai. Table me UID dikhta hai (Copy button), use **Paste UID here** box me paste karke **Verify** dabao. Verify hone tak user login nahi kar sakta.
- **Save role:** role (Admin / HR / Viewer) badlo.
- **Activate / Deactivate:** deactivate karte hi user login aur data access dono se bahar.
- **Reset password:** user ko password reset email jata hai.
- **Delete:** user ka access hata deta hai (Firebase Authentication se email alag se hatani ho to Console > Authentication me delete karo).

Rules update karne ke baad `firestore.rules` dobara Publish karna zaroori hai.

## Punching machine attendance
Attendance page > **Punching machine import**.
1. Machine ke software se punch log export karo (CSV / TXT / DAT).
2. Machine ka User ID = app me employee ka **Employee ID** rakho.
3. Shift time, late grace, OT, half-day hours set karo aur file import karo.

Rules: pehli punch = In, aakhri punch = Out; sirf ek punch ho to Out khali rehta hai; jis employee ki punch nahi use Absent mark hota hai (agar pehle record na ho).
Date format `YYYY-MM-DD` ya `DD/MM/YYYY` chalta hai.

Browser machine se seedha connect nahi ho sakta. Live/automatic sync ke liye alag bridge script chahiye jo punches Firebase me likhe.

## Security notes
- Firebase `apiKey` public hota hai, isliye asli suraksha **Firestore rules + login** se aati hai. Rules zaroor publish karo.
- Right-click / F12 block sirf casual users ko rokta hai, asli protection nahi.
- Admin accounts par Authenticator (2-step) enable karo aur kam se kam 8+ character ka password rakho.
- Demo mode (Firebase config ke bina) me data browser me save hota hai aur default login `admin / admin123` hota hai. Real use me kabhi mat chalao.
- Regular **Backup & Restore** se backup lete raho.
