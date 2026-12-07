# Supabase-Sync einrichten (automatische Synchronisation, kein Token)

## Warum Supabase?

Bisher mussten Daten manuell mit GitHub geladen/hochgeladen werden und jede
Schreibperson brauchte ein eigenes GitHub-Token. Mit Supabase gilt:

- **Kein Token für niemanden.** Einmal pro Gerät meldet man sich mit der
  E-Mail-Adresse an (Magic-Link) – danach läuft alles automatisch.
- **Automatisch speichern:** Jede Änderung wird ~1,5 s später auf dem Server
  gespeichert.
- **Automatisch laden:** Beim Start und beim Wechsel zurück zum Browser-Tab
  holt die App den aktuellen Stand.

## Schritt 1: Projekt anlegen (5 Minuten)

1. https://supabase.com öffnen → «Start your project» → registrieren
   (z. B. mit der eigenen GitHub- oder Google-Identität).
2. «New project» → Organisation (Free reicht) → Name z. B. `wohnung-planung`
   → Datenbank-Passwort setzen (irgendwo notieren, wird später selten
   gebraucht) → Region z. B. «Central EU (Frankfurt)» → «Create new project».
3. Warten, bis das Projekt bereit ist (1–2 Minuten).

## Schritt 2: Tabelle anlegen

Im Supabase-Dashboard links «SQL Editor» öffnen, Folgendes einfügen und
«Run» klicken:

```sql
create table if not exists public.moebelplanung_data (
  id int primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.moebelplanung_data enable row level security;

-- Nur angemeldete Benutzer dürfen lesen/schreiben
create policy "auth read" on public.moebelplanung_data
  for select to authenticated using (true);
create policy "auth write" on public.moebelplanung_data
  for all to authenticated using (true) with check (true);

-- E-Mail-Logins ohne Beitritts-Zwang (alle dürfen sich mit jedem Login anmdelden)
insert into auth.config (key, value)
values ('enable_signup', true);
```

Wer sich anmeldet, muss zusätzlich in Supabase unter
**Authentication → Users → «Add user» → «Send invitation» bzw. die E-Mail
direkt bestätigen**: Am einfachsten in Authentication → Sign In / Providers
→ Email **「Confirm email» deaktivieren**, dann klappt der Login sofort.

## Schritt 3: Schlüssel in index.html eintragen

Im Supabase-Dashboard: **Project Settings → API**. Dort:

- **Project URL** kopieren → in `index.html` bei `SUPABASE_URL` einfügen.
- **anon public Key** kopieren → bei `SUPABASE_ANON_KEY` einfügen.

(Format: `SUPABASE_URL = "https://abcdxxxx.supabase.co";` und
`SUPABASE_ANON_KEY = "eyJhbGciOi...";`)

Danach committen und pushen, wie gewohnt mit `push_only.ps1`.

## Schritt 4: Anmelden (einmal pro Gerät/Gerät-Browser)

Seite öffnen → ⚙︎ Speichern → oben bei «Automatische Synchronisation»
E-Mail-Adresse eingeben → «Login-Link senden» → im Postfach anklicken.
Fertig – ab dann synchronisiert die App ohne weiteres Zutun.

Hinweis: Weil die Anwendung auf GitHub Pages läuft, landet der Link
normalerweise auf supabase.co und leitet zurück zur GitHub-Pages-Seite.
Falls der Link nicht zurückleitet: gleiche Seite noch einmal öffnen –
die Anmeldung bleibt im Browser gespeichert.

## Was mit dem GitHub-Sync geschieht

Der GitHub-Block («Vom GitHub laden» / «Zum GitHub hochladen») bleibt als
Fallback erhalten, solange die beiden Supabase-Variablen noch leer sind.
Sobald sie ausgefüllt sind, ruft die App keine GitHub-Daten mehr automatisch
ab – GitHub dient nur noch als Hosting der Seite selbst.

## Kosten / Grenzen

- Free-Stufe: 500 MB Datenbank, 50'000 monatliche aktive Benutzer – für
  diesen Anwendungsfall praktisch unbegrenzt.
- Gleichzeitig Schreiben von zwei Geräten: wie bisher gilt «wer zuletzt
speichert, gewinnt» (Last-Write-Wins). Bei Bedarf Fenster «Bearbeiten»
offen lassen – vor jedem Speichern wird der neueste Stand geladen.
