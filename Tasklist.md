
## Finished UI Pages
Move all UI to client-side rendering with REST-based communication to the service.
- :heavy_check_mark: Index
- :heavy_check_mark: Personal
  - :heavy_check_mark: Login
  - :heavy_check_mark: Overview
- :arrows_counterclockwise: Session
  - :heavy_check_mark: New
  - :heavy_check_mark: Move
  - :arrows_counterclockwise: Overview (Ordering Page)
  - :arrows_counterclockwise: Bill (Billing Page)
  - :heavy_check_mark: Bills (Overview of all Bills)
  - :heavy_check_mark: Order details
- :heavy_check_mark: Station
  - :heavy_check_mark: Login
  - :heavy_check_mark: Overview (Main Page)
- :arrows_counterclockwise: Admin
  - :heavy_check_mark: Login
  - :arrows_counterclockwise: Overview (Dashboard)
  - :arrows_counterclockwise: Statistics
  - :heavy_check_mark: Data Insight
  - :x: Data Source
  - :heavy_check_mark: Configuration

## ToDo Improvements

### General Improvements / Fixes
- :heavy_check_mark: Timestamps at start of order state change (processing, delivering, finished, canceled)
- :heavy_check_mark: Save who cancled an order
- :heavy_check_mark: Order states tied to station
- :heavy_check_mark: Update all UI to Bootstrap 5
- :arrows_counterclockwise: Move all requests to Ajax and REST
- :x: Optional: DB Optimizations and DB side caching
- :arrows_counterclockwise: Error Messages everywhere
  - :x: Admin UI
  - :x: Personal UI
  - :x: Station UI
  - :x: Table UI
- :heavy_check_mark: Backend Refactoring -> move to English
- :heavy_check_mark: Fix: Notification for recieved order
- :heavy_check_mark: Versioning
- :heavy_check_mark: Payment system overhaul -> generate real bills inside the DB
- :x: DB checks for consistancy
- :x: Fix DB tools
- :heavy_check_mark: Consistant express validation
  - :heavy_check_mark: Admin UI
  - :heavy_check_mark: Personal UI
  - :heavy_check_mark: Station UI
  - :heavy_check_mark: Table UI
- :heavy_check_mark: Session Management improvement
- :x: Multi-language support (english/german)

### Admin UI
- :x: Show state of the modules (DHCP, DNS, DB)
- :arrows_counterclockwise: All source data (Stammdaten, in german) is editable via UI
  - :heavy_check_mark: Add
  - :heavy_check_mark: Remove
  - :x: Modify
- :arrows_counterclockwise: Insight to orders by personal and detailed info for a order
- :x: DB config is read from file and editable via ui (IP,Port,User and PW)

### Personal UI
- :heavy_check_mark: Show details of an order
- :heavy_check_mark: Group finished/canceled orders by type/name
- :x: Reorder Button, Reorders a specific item
- :x: Close all open orders by type button e.g. close 5 drinks at once instead of 5times one

### New Features
- :x: Product States -> hidden, disabled, etc.
- :heavy_check_mark: More order states
- :heavy_check_mark: Package-to-Executable -> .exe
- :heavy_check_mark: Group by Product Categories for Personal -> (Alk, Anti, Grill, Kitchen)
- :heavy_check_mark: Product Variations -> Wine (Red or White)
- :x: PDF-Generator -> Generate PDF with stats per day or for all days incl. sold products, general load, details per station
- :x: DHCP-Server -> All-in-one with DNS for resolving the domain in unconfigurable networks
- :x: Full security audit