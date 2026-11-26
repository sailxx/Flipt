[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Ελληνικά** · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — ρολόι αναστροφής και χρονόμετρο εστίασης για Windows σε καθαρή μαύρη οθόνη OLED">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Λήψη για Windows"></a>

</div>

<br>

Θέλετε να βλέπετε την ώρα μεγάλη και να παραμένετε συγκεντρωμένοι — αλλά το ρολόι του συστήματος είναι μικροσκοπικό και οι ιστότοποι του ρολογιού είναι γεμάτοι διαφημίσεις. **Flipt** είναι ένα μεγάλο ρολόι αναστροφής σε μια καθαρή μαύρη οθόνη συν ένα χρονόμετρο εστίασης 25 λεπτών. Χωρίς πρόγραμμα εγκατάστασης, χωρίς δίκτυο, χωρίς ακαταστασία.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Χαρακτηριστικά: ρολόι αναστροφής, χρονόμετρο εστίασης, μαύρο OLED, πλήρης οθόνη, μίνιμαλ, μικροσκοπικό">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB , 0 εξαρτήσεις, χρονόμετρο 25 λεπτών">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Πλήκτρα: F11 πλήρης οθόνη, M ρολόι ή χρονοδιακόπτης, έναρξη και παύση διαστήματος, βέλη ±5 λεπτά, R reset, H 12/24 ώρες, T πάντα στην κορυφή, Q έξοδος">

## Εγκαθιστώ

1. Λήψη [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) και βάλτε το σε μόνιμο φάκελο, π.χ. `%LOCALAPPDATA%\Flipt`.
2. Εκτελέστε το. Καρφιτσώστε το στην Έναρξη ή στη γραμμή εργασιών, αν θέλετε.

Απαιτεί Windows 10 ή 11: . Πλαίσιο NET Το 4.8 είναι ενσωματωμένο.

> Το Windows SmartScreen μπορεί να προειδοποιήσει για έναν άγνωστο εκδότη επειδή το αρχείο δεν είναι υπογεγραμμένο με πιστοποιητικό επί πληρωμή. Κάντε κλικ στο "Περισσότερες πληροφορίες → Εκτέλεση ούτως ή άλλως" ή δημιουργήστε το μόνοι σας.

<details>
<summary><b>Πώς να επαληθεύσετε ότι το exe δημιουργήθηκε από αυτόν τον κώδικα</b></summary>

Κάθε έκδοση δημιουργείται από τον GitHub Actions από την πηγή και το GitHub υπογράφει την προέλευση της κατασκευής:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Το άθροισμα ελέγχου SHA -256 αποστέλλεται δίπλα στο exe σε κάθε έκδοση (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Κατασκευή από την πηγή

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Ο μεταγλωττιστής C# αποστέλλεται με το Windows — τίποτα για εγκατάσταση.

| Αρχείο | Τι είναι μέσα |
|---|---|
| `Flipt.cs` | Παράθυρο, πλακάκια, χρονόμετρο, κουμπιά |
| `flipt.ico` | Εικονίδιο: ένα πλέγμα 3×3 κουκκίδων που σχηματίζει ένα F |
| `app.manifest` | Εκτελείται χωρίς δικαιώματα διαχειριστή |
| `tools/readme/` | Γεννήτρια εικόνας README (`npm install && node build.mjs`) |

## Πολιτική υπογραφής κώδικα

Δωρεάν υπογραφή κωδικού παρέχεται από [SignPath.io](https://signpath.io), πιστοποιητικό από [Ίδρυμα SignPath](https://signpath.org).

- **Τι υπογράφεται:** μόνο ο επίσημος `Flipt.exe` ότι το GitHub Actions δημιουργεί από αυτό το αποθετήριο όταν α `v*` πιέζεται η ετικέτα (βλ `.github/workflows/release.yml`). Οι κατασκευές από πιρούνια, κλαδιά ή τοπικά μηχανήματα δεν υπογράφονται ποτέ.
- **Ρόλοι ομάδας:** εντολοδόχος, ελεγκτής και έγκριση κάθε αιτήματος υπογραφής — [@sailxx](https://github.com/sailxx). Απαιτείται έλεγχος ταυτότητας δύο παραγόντων για τους λογαριασμούς GitHub και SignPath.
- **Μυστικότητα:** αυτό το πρόγραμμα δεν θα μεταφέρει καμία πληροφορία σε άλλα δικτυωμένα συστήματα εκτός εάν ζητηθεί συγκεκριμένα από τον χρήστη ή το άτομο που το εγκαθιστά ή το χειρίζεται.
- **Επαλήθευση:** Εκτός από την υπογραφή, κάθε έκδοση φέρει ένα αρχείο SHA -256 και μια βεβαίωση προέλευσης κατασκευής GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Αδεια

[MIT](LICENSE) © sailxx
