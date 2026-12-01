# About The EwA Buggy Insect-Plant Explorer

The **EwA Buggy Insect-Plant Explorer** presents arthropod–plant associations as an interactive network. Developed through a collaboration between **[Hansen Zheng](https://www.earthwiseaware.org/main/our-team/3/#Hansen)** (EwA Analytics Volunteer) and **[Claire O’Neill](https://www.earthwiseaware.org/main/our-team/2/#Claire)** (EwA Biodiversity and Climate Participatory Science Program Director), it offers a concise view of interaction patterns, observation frequency, and field-record structure.

The visualizer is built on [**EwA Buggy**](https://www.anecdata.org/projects/view/ewa-buggy), [Earthwise Aware](https://www.earthwiseaware.org/)’s field documentation system for recording arthropod–plant associations, including host plant use, activity, abundance, and developmental stage. Its purpose is to support structured ecological analysis of interaction networks.

Users can explore the network, geographic context, and raw records, with filters for arthropod group, arthropod taxon, developmental stage, activity, plant species, and host plant phenology. The dataset is generated through standardized protocols and careful documentation by knowledgeable participants, and it is intended for rigorous ecological analysis and interpretation. Readers are encouraged to review the EwA Buggy protocols for methodological context.

Questions or feedback? Contact [participatoryscience@earthwiseaware.org](mailto:participatoryscience@earthwiseaware.org)

## How to use

### 1. Load data
- The explorer opens with the bundled example sheet (`example-sheet-formatting.xlsx`) already loaded.
- To use your own data, click **Upload spreadsheet** in the header (it shows the current file name once a sheet is loaded) and choose an `.xlsx`, `.xls`, or `.csv` export from EwA Buggy (Anecdata). The first sheet is read.
- Columns are matched by name: Date, Lat, Lng, Observation URL, Host plant species, Arthropod taxon, Arthropod group, Developmental stage, Activity, Quantity, and Host plant phenology. Emoji and punctuation in headers are ignored.

### 2. Filter (left sidebar)
- Filters: year, arthropod group, arthropod taxon, life cycle / developmental stage, activity, plant species, and host plant phenology. Click a filter heading to expand it; use **Select all** to toggle every option.
- Every tab follows the same filters.
- Each option shows its number of observations under the other active filters, and options are sorted by that number, most first. The order and counts update as you filter.
- Options with no matching observations are grayed out.

### 3. Explore the tabs
- **Interaction map** — network of arthropod taxa (circles) and host plants (rounded squares); node size reflects number of observations. Scroll to zoom, drag the background to pan, and drag nodes to rearrange. Click a node to see its observations, connections, activity breakdown, and date range; click the background to clear. **Reset view** restores the default zoom.
- **Geographic map** — observation locations, colored by arthropod group (the 10 most observed groups in view get colors; the rest are gray "Other"). Switch between **Pins** and **Heatmap** in the top-right. Click a pin for details.
- **Clip Location** (Geographic map) — click **Clip Location** and drag a box on the map to limit every tab and the sidebar to observations inside it. **Clear Clip ✕** removes it.
- **PhenoActivity** — how arthropod activity relates to host plant phenology:
  - *Phenology × Activity* heatmap: switch between **Count**, **% of stage**, and **% of activity**; hover a cell for details, click it to list its observations.
  - *Activity mix by phenology stage*: share of each activity for each plant stage.
  - *Through the season*: phenology and activity by month on a shared axis.
  - A plant recorded in several phenology stages counts under each stage.
- **Raw data** — the uploaded spreadsheet rows matching the current filters, with a count of matching rows.

### 4. About
Click **About** in the header for project background and contact information.
