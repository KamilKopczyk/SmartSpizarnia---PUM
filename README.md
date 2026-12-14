# 🥦 SmartSpiżarnia

> **Mobilny asystent zarządzania domową spiżarnią, kontroli dat ważności oraz planowania posiłków w duchu Zero Waste.**

![Status](https://img.shields.io/badge/Status-Projekt_Konceptowy_%2F_UI-success)
![Design](https://img.shields.io/badge/UI-Material_Design_3-green)
![Platform](https://img.shields.io/badge/Platform-Android_%2F_iOS-blue)

---

## 📖 O projekcie

**SmartSpiżarnia** to projekt aplikacji mobilnej stworzony w celu rozwiązania codziennych problemów współczesnych gospodarstw domowych: marnowania żywności, dublowania zakupów oraz braku pomysłów na posiłki z resztek zalegających w lodówce. 

Aplikacja zastępuje tradycyjne kartki na lodówce i rozproszone notatki jednym, zautomatyzowanym ekosystemem łączącym **szybkie wprowadzanie zapasów (OCR / EAN)**, **monitoring terminów przydatności**, **generator przepisów AI** oraz **wspólną listę zakupów** synchronizowaną w czasie rzeczywistym między domownikami.

### 🎯 Główne cele systemu
* **Ograniczenie marnowania żywności (Zero Waste):** Automatyczne wyłapywanie produktów o krótkim terminie ważności ($\le 3$ dni) oraz system powiadomień PUSH (24–48h przed końcem terminu).
* **Automatyzacja wprowadzania danych:** Masowy odczyt pozycji z paragonów fiskalnych (OCR) oraz skanowanie kodów kreskowych (EAN-13) połączone z otwartą bazą *Open Food Facts*.
* **Inteligentne planowanie posiłków:** Generowanie przepisów kulinarnych na podstawie aktualnego stanu spiżarni z priorytetyzacją składników wymagających szybkiego zużycia.
* **Współpraca domowników:** Współdzielenie stanu spiżarni oraz list zakupowych w ramach gospodarstw domowych lub grup (np. rodzina, mieszkanie studenckie).

---

## 📱 Finalna architektura widoków (UI / Material Design 3)

Interfejs aplikacji został zaprojektowany zgodnie z wytycznymi **Google Material Design 3 (Material You)**. Poniżej znajduje się pełna rozpiska ekranów wchodzących w skład finalnego projektu:

### 1. Moduł Spiżarni i Szybkiego Dodawania
* **Ekran główny (Spiżarnia / Pulpit):** Centralny widok aplikacji zawierający powitanie, pasek wyszukiwania (*Docked Search Bar*), karuzelę priorytetową **„Zjedz mnie jako pierwsze”** (karty produktów bliskich przeterminowania), baner szybkiego uruchamiania generatora przepisów z resztek oraz skróty do skanerów OCR i EAN.
* **Skaner paragonów (OCR):** Widok aparatu z ramką pomocniczą do kadrowania paragonu fiskalnego, przełącznikiem lampy błyskowej oraz dolnym panelem postępu rozpoznawania tekstu na żywo.
* **Kreator weryfikacji i dat ważności (Krok po kroku):** Ekran pozwalający na szybką korektę literówek w odczytanych z paragonu nazwach produktów oraz przypisanie im dat przydatności do spożycia.
* **Skaner kodów kreskowych (EAN):** Widok aparatu z celownikiem laserowym, automatycznie pobierający nazwę, kategorię i zdjęcie produktu z bazy *Open Food Facts* wraz z możliwością ustawienia ilości i miejsca przechowywania (Lodówka / Spiżarka).
* **Szczegóły produktu:** Ekran prezentujący pełne informacje o wybranym artykule (kategoria, ilość, data ważności, data zakupu, lokalizacja w kuchni) oraz szybkie akcje: wygenerowanie przepisu z tego składnika, zgłoszenie zużycia/wyrzucenia lub dodanie notatki.

### 2. Moduł Kulinarny (Zero Waste AI)
* **Wybierz składniki (Selekcja do przepisu):** Lista produktów ze spiżarni podzielona na sekcję **„Pilne (z bliską datą)”** oraz **„Pozostałe”**, umożliwiająca wielokrotny wybór składników (*Checkboxes*) do skomponowania posiłku.
* **Generator przepisów („Ugotuj z resztek”):** Widok prezentujący wybrane składniki (*Input Chips*), filtry dietetyczne i czasowe (*Filter Chips* – np. wegetariańskie, bez laktozy, do 20 min) oraz karty dopasowanych dań. Dla przepisów z brakującymi 1–2 składnikami udostępnia przycisk bezpośredniego dodania braków do listy zakupów.

### 3. Moduł Zakupów i Gospodarstw Domowych
* **Wspólna lista zakupów:** Lista synchronizowana w czasie rzeczywistym między domownikami, podzielona na sekcje **„Do kupienia”** oraz **„Kupione”**, wyposażona w pole szybkiego dodawania nowych pozycji oraz filtrowanie po członkach gospodarstwa.
* **Zarządzanie gospodarstwami i grupami:** Widok pozwalający tworzyć i przełączać się między różnymi grupami (np. *Dom Rodzinny*, *Mieszkanie z kolegami*, *Wyjazdy*), zarządzać uprawnieniami członków oraz generować czasowe kody zaproszeń (ważne 48h).

### 4. Moduł Analityczny, Subskrypcje i Konto
* **Statystyki oszczędności:** Pulpit podsumowujący efektywność użytkownika w duchu Zero Waste – prezentuje szacowaną zaoszczędzoną kwotę, procentowy udział uratowanych produktów względem wyrzuconych oraz tygodniowy wykres postępów.
* **Subskrypcja SmartSpiżarnia Premium:** Ekran prezentujący korzyści planu płatnego (zniesienie miesięcznego limitu 5 skanów paragonów OCR, nielimitowane przepisy AI, priorytetowe alerty) wraz z wyborem planu miesięcznego lub rocznego.
* **Profil użytkownika i Ustawienia:** Panel zarządzania kontem, danymi osobowymi, bezpieczeństwem (resetowanie hasła, weryfikacja dwuetapowa 2FA), preferencjami powiadomień oraz obsługą subskrypcji.

---

## 🛠️ Założenia technologiczne i integracje

* **Standard UI:** Material Design 3 (komponenty: *Navigation Bar, Top App Bar, Elevated/Filled Cards, Chips, Extended FAB, Linear Progress Indicator*).
* **Rozpoznawanie tekstu (OCR):** Integracja z zewnętrznym API chmurowym (np. *Google Cloud Vision API*) do parsowania pozycji z paragonów fiskalnych.
* **Baza produktów:** Integracja z otwartym API **Open Food Facts** (kody EAN-13).
* **Powiadomienia i synchronizacja:** Architektura chmurowa zapewniająca synchronizację stanu spiżarni w czasie rzeczywistym oraz powiadomienia PUSH (*Firebase Cloud Messaging*).
* **Tryb Offline:** Pełny dostęp do przeglądania zawartości spiżarni i odhaczania produktów na liście zakupów bez dostępu do Internetu.

---

## 📄 Autor

* **Kamil Kopczyk** – Projekt koncepcyjny, analiza biznesowa, modelowanie UML oraz projekt interfejsu użytkownika (UI/UX).
