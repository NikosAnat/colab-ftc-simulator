# COLAB FTC SIMULATOR

Προσομοιωτής για το FIRST Tech Challenge 2026-27, BIOBUZZ, από την ομάδα COLAB MAKERSPACE #32377 (Πάτρα). Τρέχει στον browser, χωρίς εγκατάσταση.

**Παίξτε:** https://nikosanat.github.io/colab-ftc-simulator/

*English below.*

## Τι κάνει

- Ολόκληρος αγώνας με AUTO, TELEOP, σκορ, RANKING POINTS και ποινές.
- 1 έως 4 παίκτες από διαφορετικούς υπολογιστές. Τις κενές θέσεις τις παίζουν bots.
- Το ρομπότ μας με turret, flywheel και κάμερα που διαβάζει τα AprilTags, και τα starter bots των goBILDA, REV, Studica και AndyMark.
- Πληκτρολόγιο, gamepad ή κουμπιά αφής. Ελληνικά και αγγλικά.
- [Λίστα με τις ποινές](poines.html) για μελέτη και εκτύπωση.

## Παιχνίδι με άλλους

1. Ένας πατάει «Άνοιγμα δωματίου» και στέλνει τον σύνδεσμο ή τον κωδικό.
2. Οι άλλοι ανοίγουν τον σύνδεσμο, γράφουν όνομα και πατούν «Μπείτε».
3. Ο αγώνας τρέχει στον υπολογιστή εκείνου που άνοιξε το δωμάτιο, άρα η σελίδα του μένει ανοιχτή.

Οι browsers συνδέονται απευθείας μεταξύ τους (WebRTC), άρα ο καθένας μπορεί να δει τη διεύθυνση IP των άλλων. Για να βρεθούν χρησιμοποιούν τον δημόσιο διακομιστή του PeerJS. Κάποια σχολικά δίκτυα κόβουν τέτοιες συνδέσεις.

## Τι δεν είναι

Δεν είναι επίσημο εργαλείο της *FIRST*. Οι διαστάσεις και οι πόντοι είναι από το Competition Manual (TU09). Η ταχύτητα και η ευστοχία των bots είναι εκτιμήσεις. Σε διαφωνία ισχύει το manual.

## In English

A browser simulator for FIRST Tech Challenge 2026-27, BIOBUZZ, by team COLAB MAKERSPACE #32377 (Patras, Greece). Full matches with AUTO, TELEOP, scoring, ranking points and fouls. One to four players on different computers, with bots in the empty seats. Press EN at the top for English. [List of fouls](fouls.html).

In a room, browsers connect directly to each other (WebRTC), so players can see each other's IP address. The public PeerJS server helps them find each other. This is not an official *FIRST* tool, and the manual wins any disagreement.

## Άδειες / Licences

three.js (MIT) και Commissioner (SIL OFL 1.1), στο [THIRD-PARTY.md](THIRD-PARTY.md).
