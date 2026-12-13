# RoboFleet

Symulator floty robotów magazynowych: aplikacja webowa do projektowania wirtualnego magazynu na siatce 20 × 20, zarządzania flotą 3–10 symulowanych robotów, tworzenia zleceń transportowych z automatycznym przydziałem i planowaniem tras bez kolizji, podglądu symulacji na żywo oraz statystyk przebiegów.

Projekt semestralny z przedmiotu **Inżynieria Oprogramowania**, Wydział Matematyki i Nauk Informacyjnych, Politechnika Warszawska.

## Zespół

- Anna Granos
- Mikołaj Zawrotniak
- Patrick Fongang
- Bartek Dźwigała

## Checkpointy

| Checkpoint | Zakres | Pliki |
|---|---|---|
| 1 | Historyjki użytkownika, diagramy przypadków użycia, karty historyjek i opisy przypadków użycia, diagramy klas | [Dokument](checkpoint1/RoboFleet_Checkpoint1.pdf) · [Prezentacja](checkpoint1/RoboFleet_Checkpoint1_slides.pdf) |
| 2 | Diagramy stanów kluczowych obiektów biznesowych, diagramy aktywności kluczowych funkcjonalności | [Dokument](checkpoint2/RoboFleet_Checkpoint2.pdf) · [Prezentacja](checkpoint2/RoboFleet_Checkpoint2_slides.pdf) · [Notatki do prezentacji](checkpoint2/Prezentacja_notatki.pdf) |
| 3 | Diagramy sekwencji komunikacji między komponentami, schematy wiadomości REST API i SignalR (OpenAPI 3.1) | [Dokument](checkpoint3/RoboFleet_Checkpoint3.pdf) · [Prezentacja](checkpoint3/RoboFleet_Checkpoint3_slides.pdf) |
| 4 | Prezentacja aplikacji w formie spotkania z inwestorami, przykładowy interfejs aplikacji | [Prezentacja](checkpoint4/RoboFleet_Checkpoint4.pdf) · [Interfejs](checkpoint4/RoboFleet_Interfejs.pdf) |
| 5 | Finalna specyfikacja systemu: cel i koncepcja, funkcjonalności z kryteriami akceptacji, struktura, kluczowe obiekty biznesowe, komunikacja i API | [Specyfikacja](checkpoint5/RoboFleet_Specyfikacja.pdf) · [Prezentacja](checkpoint5/RoboFleet_Checkpoint5_slides.pdf) |

## Technologie

- Backend: C# / ASP.NET Core 8, SignalR, Entity Framework Core, PostgreSQL
- Frontend: React + TypeScript, Canvas 2D
