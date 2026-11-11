# Projekty

Trzy rzeczy, które zrobiłem od początku do końca — z tym, co poszło nie tak.

## 1. Serwer Linux w Oracle Cloud

**2026 — do dziś · Oracle Linux 10, ARM**

Własna maszyna w darmowym progu Oracle Cloud (A1.Flex, 2 OCPU, 12 GB RAM, 100 GB dysku). Utrzymuję ją sam: od konfiguracji po awarie.

- nginx jako reverse proxy przed Django i gunicornem, HTTP/2, gzip, osobne nagłówki cache dla zasobów wersjonowanych.
- SELinux w trybie enforcing — po skopiowaniu katalogu do `/opt` nginx zwracał 403; przyczyną były etykiety, naprawa przez `restorecon`.
- Timery systemd: metryki co minutę (7 dni), nocne kopie bazy i świata gry z sumami SHA-256 (14 dni).
- Powiększenie dysku na żywo: `growpart`, `pvresize`, `lvextend`.

`Oracle Linux` `nginx` `systemd` `SELinux` `Django`

## 2. Wdrożenie Zabbixa u klienta zewnętrznego

**2025–2026 · praktyki, UNIXsupport.PL**

Samodzielna instalacja i uruchomienie monitoringu w firmie spoza mojej organizacji: ustalenie wymagań, konfiguracja hostów, szablonów i triggerów, przekazanie wiedzy użytkownikom.

- Konfiguracja agentów i szablonów pod konkretne usługi klienta.
- Alerty i analiza logów — wskazywanie przyczyn, nie tylko objawów.
- Dokumentacja wdrożenia: procedury i opis konfiguracji.

`Zabbix` `RHEL` `monitoring`

## 3. ansible_zabbix — integracja monitoringu z Ansible

**2026 · repozytorium publiczne**

Próba połączenia Zabbixa z Ansiblem tak, żeby konfiguracja hostów i agentów działała z playbooka, a nie ręcznie. Projekt w trakcie rozwoju.

- Playbooki do instalacji i konfiguracji agentów.
- Inventory generowane na podstawie hostów z Zabbixa.
- Wnioski: co da się zautomatyzować, a co wymaga ręcznej decyzji.

`Ansible` `Zabbix` `bash`
