# Noctuai Labs

**Polski** · [English](https://github.com/noctuai-labs/.github/blob/main/profile/README.en.md)

> [!NOTE]
> **Szukasz aktualnej produkcyjnej platformy przemysłowej Noctuai?** To konto zawiera otwarte archiwum badawczo-rozwojowe projektu NCBR (`POIR.01.01.01-00-0611/20`). Aktualna platforma on-premise Noctuai, oficjalne pakiety wdrożeniowe Docker / VMS / MCP oraz darmowy 30-dniowy trial są dostępne na **[noctuai.com/pl](https://noctuai.com/pl/)**, **[noctuai.com/pl/pricing](https://noctuai.com/pl/pricing/)** oraz w organizacji **[github.com/Noctuai](https://github.com/Noctuai)**.

W Noctuai opracowaliśmy system, który analizuje obraz z kamer na urządzeniach brzegowych. Tutaj udostępniamy wyniki prac nad wykrywaniem **upadków osób** oraz **ognia i dymu**.

Projekt [POIR.01.01.01-00-0611/20](https://www.gov.pl/attachment/86f90eb4-9baa-45cd-b103-fd1207a024de#page=5) otrzymał dofinansowanie za pośrednictwem Narodowego Centrum Badań i Rozwoju (NCBR) w ramach Programu Operacyjnego Inteligentny Rozwój.

## Zbiory danych

[Wszystkie materiały na Dysku Google](https://drive.google.com/drive/folders/1M8r6p14EwQXQ1n--ThCsZk-4T4bJw6UL) są dostępne bez logowania. Aby sprawdzić format danych przed pobraniem pełnego zbioru, pobierz [próbkę 4 obrazów ognia i dymu z 15 adnotacjami](https://drive.google.com/file/d/1Z6xcr9sXA8WsvlGdYJMV2iT3J2EJRims/view).

| Zbiór | Zawartość | Pobierz |
|---|---|---|
| Upadki osób | 7 004 syntetyczne sekwencje wideo i 588 546 plików etykiet | [ZIP v1](https://drive.google.com/file/d/1jjTPWD-oKtJcc1Gje0cd3mx5q2c0qAJr/view) |
| Ogień i dym | 5 910 syntetycznych obrazów i 12 586 adnotacji w formacie COCO | [ZIP v1](https://drive.google.com/file/d/10sZZ3t_y-X5MN_s_pvIeMQkWfuCU9Y1D/view) |
| Zbiór testowy CNBOP-PIB | 40 klipów po 20 sekund z prób zarejestrowanych przez 7 kamer, bez rozpoznawalnych osób i bez dźwięku | [ZIP v1.1](https://drive.google.com/file/d/1kO1OdElhTzMm3mJlwT2p214OMDdOGN8i/view) |

## Wagi modeli

Pięć plików ONNX udostępniamy w dwóch pakietach.

- **[Wykrywanie upadków oraz ognia i dymu (ZIP v1.3)](https://drive.google.com/file/d/1zBVXZ7OatwIp7MXXmQ0dIoR3BqtA2-_1/view)** zawiera detektor osób YOLOX-S, klasyfikator upadków EfficientNetV2-B0 i dwa warianty klasyfikatora ognia i dymu. Jeden z nich zwraca także mapę aktywacji.
- **[Detektor ogólnego przeznaczenia YOLOX-S (ZIP v1)](https://drive.google.com/file/d/1O-65wiRU7u7salB7k_NyzFeUDBEy4lSZ/view)** zawiera model firmy Megvii, którego wejście i wyjście dostosowaliśmy do aplikacji VPA.

## Kod źródłowy

| Repozytorium | Rola w systemie |
|---|---|
| [vpa](https://github.com/noctuai-labs/vpa) | Analiza obrazu wideo, w tym wykrywanie upadków, ognia i dymu |
| [wpak](https://github.com/noctuai-labs/wpak) | Wykrywanie anomalii w strumieniach z kamer i ocena wyników eksperymentów |
| [backend](https://github.com/noctuai-labs/backend) | API do zarządzania strumieniami wideo, ustawieniami analizy i użytkownikami |
| [frontend](https://github.com/noctuai-labs/frontend) | Interfejs użytkownika do konfiguracji systemu i przeglądania zdarzeń |
| [reporting-service](https://github.com/noctuai-labs/reporting-service) | Obsługa i raportowanie zdarzeń alarmowych |
| [ptz-contol](https://github.com/noctuai-labs/ptz-contol) | Kierowanie kamery PTZ na miejsce wykrytego zdarzenia |

## Licencje

- Kod źródłowy Noctuai udostępniamy na licencji [GNU Affero General Public License, wersja 3](https://github.com/noctuai-labs/vpa/blob/main/LICENSE) (`AGPL-3.0-only`).
- Zbiory danych i próbkę udostępniamy na licencji [Creative Commons Uznanie autorstwa 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl) (CC BY 4.0).
- Wagi modeli udostępniamy na licencji [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Komponenty zewnętrzne zachowują własne licencje. Szczegóły znajdziesz w dokumentacji [VPA](https://github.com/noctuai-labs/vpa/blob/main/THIRD_PARTY_NOTICES.md) i [WPAK](https://github.com/noctuai-labs/wpak/blob/main/THIRD_PARTY_NOTICES.md).
