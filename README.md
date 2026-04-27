
# dbcmock
=======
# EDI Translator — Flutter/Android

A production-grade mobile EDI parser ported from the JavaScript reference implementation at `github.com/UnskipableAdss/EDI`.

---

## Architecture (Clean Architecture)

```
lib/
├── main.dart                         # App entry point
├── data/
│   └── edi_constants.dart            # Segment & element dictionary maps
├── domain/
│   └── edi_parser.dart               # Pure-Dart parsing engine (no Flutter deps)
├── application/
│   └── edi_bloc.dart                 # BLoC events / states / handler
└── presentation/
    └── main_screen.dart              # Full Material 3 UI

test/
└── edi_parser_test.dart              # 15 unit tests covering all spec requirements
```

---

## Core Features

### 1. Dynamic Delimiter Detection
The `EDIProcessor` reads delimiters directly from the `ISA` or `UNA` header at specific character positions — **never hardcoded**:

| Format | Element Sep | Seg Term | Comp Sep | Source |
|--------|-------------|----------|----------|--------|
| X12    | `ISA[3]`    | `ISA[105]` | `ISA[104]` | Fixed-width ISA |
| EDIFACT UNA | `UNA[4]` | `UNA[8]` | `UNA[3]` | Service string |
| EDIFACT (no UNA) | `+` | `'` | `:` | Defaults |

### 2. Three-Level Parse Pipeline
```
Raw String
  └─► Level 1: split(segmentTerminator)    → List<EDISegment>
        └─► Level 2: split(elementSep)      → List<EDIElement>
              └─► Level 3: split(componentSep) → List<String> (sub-elements)
```
Empty elements (e.g. `ST*850**0001~`) are **preserved at their index** and never shift subsequent elements.

### 3. Large File Handling (>1 MB)
- Files exceeding 1 MB trigger **client-side pagination** (100 segments/page).
- A `Stream<EDISegment>` API is available for progressive rendering without blocking the UI thread.

---

## State Machine

```
EDIInitial
    │
    ├─ EDIParseRequested / EDIFileLoaded
    ▼
EDIParsing (progress: 0.0 → 1.0)
    │
    ├─ success ──► EDISuccess (result, fileName, page)
    └─ failure ──► EDIError  (message)
```

---

## Setup

### Prerequisites
- Flutter SDK `>=3.3.0`
- Android SDK `>=21` (Android 5.0 Lollipop)
- Java 17

### Install

```bash
flutter pub get
```

### Run

```bash
flutter run
```

### Test

```bash
flutter test
```

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `file_picker` | ^8.1.2 | .edi / .txt / .dat file import |
| `google_fonts` | ^6.2.1 | Roboto Mono for data segments |
| `flutter_bloc` | ^8.1.6 | Input→Parsing→Success/Error state |
| `equatable` | ^2.0.5 | Value equality for BLoC states |
| `share_plus` | ^9.0.0 | Export parsed JSON |

---

## Sample EDI Input (850 Purchase Order)

```
ISA*00*          *00*          *ZZ*SENDERID       *ZZ*RECEIVERID     *240101*1200*^*00501*000000001*0*T*:~
GS*PO*SENDER*RECEIVER*20240101*1200*1*X*005010~
ST*850*0001~
BEG*00*SA*PO12345**20240101~
N1*BY*ACME CORP*92*123456~
N3*123 MAIN ST~
N4*ANYTOWN*CA*90210*US~
PO1*001*10*EA*25.00*PE*BP*WIDGET-A~
CTT*1~
SE*8*0001~
GE*1*1~
IEA*1*000000001~
```

---

## Error Handling

| Condition | Behaviour |
|-----------|-----------|
| Input doesn't start with `ISA`/`UNA`/`UNB` | `InvalidEDIException` → red SnackBar |
| ISA segment < 106 chars | `InvalidEDIException` |
| File > 1 MB | Pagination mode activated (100 seg/page) |
| Unknown segment ID | Displayed with empty name, no crash |
| Empty element value | Preserved at correct index, shown as `(empty)` |

