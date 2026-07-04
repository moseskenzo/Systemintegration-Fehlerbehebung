# Technischer Fallbericht: Behebung von Boot-Schleifen nach Komponenten-Upgrade

Dieses Dokument beschreibt die systematische Diagnose und Behebung eines kritischen Systemfehlers nach einem Hardware-Upgrade. Es dient als Nachweis meiner methodischen Herangehensweise an komplexe IT-Probleme im Support-Alltag.

---

## 🛑 Das Problem (Problemstellung)
Nach dem Austausch einer mechanischen Festplatte (HDD) gegen eine moderne NVMe M.2 SSD in einem Desktop-PC bootete das System nicht mehr ordnungsgemäß. 

* **Symptom:** Das System verblieb in einer permanenten Boot-Schleife (Boot Loop) und zeigte die Fehlermeldung: `INACCESSIBLE_BOOT_DEVICE`.
* **Ausgangslage:** Das Betriebssystem wurde zuvor erfolgreich geklont, jedoch verweigerte das Mainboard den Start von dem neuen Speichermedium.

---

## 🔍 Die Diagnose (Fehleranalyse)
Um die Fehlerquelle einzugrenzen, wurden folgende Prüfschritte durchgeführt:
1. **Hardware-Check:** Überprüfung des physischen Sitzes der NVMe SSD im M.2-Slot. Die SSD wurde im BIOS korrekt mit Name und Kapazität erkannt. -> *Hardware intakt.*
2. **Boot-Modus-Prüfung:** Das alte System lief im veralteten **Legacy/CSM-Modus**, während die neue SSD eine moderne **UEFI-Umgebung** voraussetzte.
3. **Partitionsschema-Analyse:** Die geklonte Partition lag noch im alten **MBR (Master Boot Record)**-Format vor. UEFI erfordert jedoch zwingend das **GPT (GUID Partition Table)**-Format.

---

## 🛠️ Die Lösung (Fehlerbehebung)
Da das System nicht bootete, wurde die Reparatur über ein externes Rettungsmedium (erstellt mit **Rufus**) und die Windows-Eingabeaufforderung (CMD) durchgeführt:

### Schritt 1: Konvertierung des Partitionsschemas (ohne Datenverlust)
Booten in die Eingabeaufforderung über den Windows-Installationsstick und Ausführung des MBR2GPT-Werkzeugs:
```bash
X:\Sources> mbr2gpt /validate /allowFullOS
# Ergebnis: Validation completed successfully.

X:\Sources> mbr2gpt /convert /allowFullOS
# Ergebnis: MBR2GPT: Conversion completed successfully.
```

### Schritt 2: Reparatur der EFI-Bootdaten
Nachdem die Festplatte nun im GPT-Format vorlag, musste der UEFI-Bootloader neu geschrieben werden. Dazu wurden die Boot-Dateien auf die versteckte EFI-Partition extrahiert:
```bash
X:\Sources> diskpart
diskpart> list volume
# Ermittlung des Laufwerksbuchstabens des OS (z.B. C:) und der EFI-Partition (z.B. Volume 3)
diskpart> select volume 3
diskpart> assign letter=V
diskpart> exit

X:\Sources> bcdboot C:\Windows /s V: /f UEFI
# Ergebnis: Boot files successfully created.
```

### Schritt 3: BIOS-Anpassung
1. Neustart des PCs und Aufruf des BIOS-Menüs.
2. Deaktivierung des **CSM (Compatibility Support Module)**.
3. Aktivierung von **Secure Boot**.
4. Festlegung des `Windows Boot Manager` (auf der neuen SSD) als primäre Boot-Priorität.

---

## 🎯 Das Ergebnis (Fazit)
Das System startete nach den Anpassungen in unter 10 Sekunden direkt in das Betriebssystem. Die Boot-Schleife wurde komplett behoben. 

* **Vorteil der Methode:** Das Problem wurde rein logisch über die Software-Ebene gelöst. Eine zeitaufwendige und für den Kunden ärgerliche Neuinstallation inklusive Datenverlust wurde erfolgreich vermieden.
