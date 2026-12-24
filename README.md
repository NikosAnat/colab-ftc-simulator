# COLAB FTC SIMULATOR

Προσομοιωτής για το FIRST Tech Challenge 2026-27, BIOBUZZ, από την ομάδα COLAB MAKERSPACE #32377 (Πάτρα). Τρέχει στον browser, χωρίς εγκατάσταση.

**Παίξτε:** https://nikosanat.github.io/colab-ftc-simulator/

[English](#in-english)

![Αγώνας στο AUTO, με την εικόνα της κάμερας κάτω δεξιά](screenshots/match.jpg)

## Τι κάνει

- Ολόκληρος αγώνας με AUTO, TELEOP, σκορ, RANKING POINTS και ποινές.
- 1 έως 4 παίκτες από διαφορετικούς υπολογιστές. Τις κενές θέσεις τις παίζουν bots.
- Το ρομπότ μας με turret, flywheel και κάμερα που διαβάζει τα AprilTags, και τα starter bots των goBILDA, REV, Studica και AndyMark.
- Πληκτρολόγιο, gamepad ή κουμπιά αφής. Ελληνικά και αγγλικά.
- [Λίστα με τις ποινές](poines.html) για μελέτη και εκτύπωση.

## Πρώτος αγώνας

1. Ανοίξτε το site σε υπολογιστή, με Chrome ή Edge.
2. Γράψτε το όνομά σας στην καρτέλα «Αγώνας», για να κρατιούνται τα στατιστικά σας.
3. Στα bots διαλέξτε «Παίζουν» και πατήστε «Έναρξη αγώνα».
4. Στο AUTO (30 δευτερόλεπτα) και στη μετάβαση (8) μην αγγίζετε τίποτα, αλλιώς σφυρίζεται ποινή.
5. Στο TELEOP μαζέψτε POLLEN με F και ρίξτε στο HIVE της συμμαχίας σας με Space.

Χωρίς «Έναρξη αγώνα» είστε στην εξάσκηση, χωρίς χρόνο.

| Πλήκτρο | Gamepad | Τι κάνει |
|---|---|---|
| W A S D | αριστερό stick | κίνηση |
| ← → | δεξί stick | στροφή |
| Shift | RB | αργή κίνηση |
| H | LB | στροφή προς το HIVE |
| Space | RT | βολή: κεντράρει, βάζει στροφές και hood, ρίχνει |
| F | LT | μάζεμα |
| R | B | ανάποδα |
| Z, X | A, Y | μπάρα κάτω, πάνω |

Τα υπόλοιπα πλήκτρα, και τα κουμπιά για 2 χειριστές, είναι στην καρτέλα «Οδήγηση». Σε οθόνη αφής βγαίνουν μοχλοί και κουμπιά πάνω στο γήπεδο.

![Η σκηνή της νίκης](screenshots/winner.jpg)

![Ο πίνακας με την ανάλυση των πόντων και οι ποινές του αγώνα](screenshots/results.jpg)

## Παιχνίδι με άλλους

1. Ένας πατάει «Άνοιγμα δωματίου» και στέλνει τον σύνδεσμο ή τον κωδικό.
2. Οι άλλοι ανοίγουν τον σύνδεσμο, γράφουν όνομα και πατούν «Μπείτε».
3. Ο αγώνας τρέχει στον υπολογιστή εκείνου που άνοιξε το δωμάτιο, άρα η σελίδα του μένει ανοιχτή.

Οι browsers συνδέονται απευθείας μεταξύ τους (WebRTC), άρα ο καθένας μπορεί να δει τη διεύθυνση IP των άλλων. Για να βρεθούν χρησιμοποιούν τον δημόσιο διακομιστή του PeerJS. Κάποια σχολικά δίκτυα κόβουν τέτοιες συνδέσεις.

## Χωρίς internet

Κατεβάστε το `index.html` και ανοίξτε το με διπλό κλικ. Παίζουν όλα εκτός από τα δωμάτια.

## Τι δεν είναι

Δεν είναι επίσημο εργαλείο της *FIRST*. Οι διαστάσεις και οι πόντοι είναι από το Competition Manual (TU09). Η ταχύτητα και η ευστοχία των bots είναι εκτιμήσεις. Σε διαφωνία ισχύει το manual.

## In English

A browser simulator for FIRST Tech Challenge 2026-27, BIOBUZZ, by team COLAB MAKERSPACE #32377 (Patras, Greece). Full matches with AUTO, TELEOP, scoring, ranking points and fouls. One to four players on different computers, with bots in the empty seats. Press EN at the top for English. [List of fouls](fouls.html).

**First match:** type your name in the Match tab, set Bots to Play and press Start match. Touch nothing during AUTO and the transition, or a foul is called. Then drive with W A S D and the arrow keys, pick up POLLEN with F, and shoot into your HIVE with Space. The Driving tab has all keys and gamepad buttons.

**With others:** press Open a room and send the link. The others open it, type a name and press Join. Keep the host's page open, because the match runs there.

In a room, browsers connect directly to each other (WebRTC), so players can see each other's IP address. The public PeerJS server helps them find each other. This is not an official *FIRST* tool, and the manual wins any disagreement.

## Άδειες / Licences

Ο κώδικάς μας έχει [άδεια MIT](LICENSE): μπορείτε να τον χρησιμοποιήσετε και να τον αλλάξετε, κρατώντας το κείμενο της άδειας. Our code is under the [MIT licence](LICENSE).

Περιέχει / Includes: three.js (MIT) και Commissioner (SIL OFL 1.1), στο [THIRD-PARTY.md](THIRD-PARTY.md).
