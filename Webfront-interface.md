# Parallel.GAMIT Login Page

- Provide your credentials for login to Parallel.GAMIT
![image](https://github.com/user-attachments/assets/dbdb2bfa-0908-41e8-8605-0dde95324648)


#Home page map

## Parallel.GAMIT Map Interface

The Parallel.GAMIT platform includes an interactive map interface designed for monitoring and managing a network of stations.

### Key Features

- **Search Functionality**  
  At the top of the interface, a search bar labeled **"Search for station code"** allows users to locate specific stations by their unique codes, providing quick access to relevant data points. Filters can be applied to only show specific countries and / or station networks.

- **Map Controls**  
  Users can navigate the map using the **zoom-in** and **zoom-out** buttons located on the left side. These controls enable a detailed view of station locations and regional geography.

- **Station Markers**  
  The map displays multiple station markers:
  - **Green Square Icons**: Represent standard station locations.
  - **Red Triangular Icons**: Likely indicate stations with specific statuses or alerts, distinguishing them from regular stations.
  
  The presence of these icons helps users visually identify different station types or operational statuses across the monitored area.

- **Station List**  
  On the right side of the interface, there is a **"Station lists"** sidebar. This feature provides additional details for managing and viewing individual stations, making it easier for users to analyze data related to specific stations or regions.

- **Map Base**  
  The interface uses **OpenStreetMap** as the geographical base, ensuring accurate and up-to-date cartographic information for the regions displayed. This base map provides the necessary context for station positioning and regional navigation.

![image](https://github.com/user-attachments/assets/36e1166b-5b0f-4a8a-909f-b697cd91ec41)

This map interface is a core component of the Parallel.GAMIT platform, offering an accessible, visual way to monitor and interact with station data across the region.

To access a station's details, click on it's map icon:

![image](https://github.com/user-attachments/assets/75fb4351-35c2-4569-9965-d5b77809ec11)

If the station has a problem that needs to be addressed, the station's errors will be displayed on the pop up:

![image](https://github.com/user-attachments/assets/75346cc6-950e-4441-a3e9-ed59635c61d1)


## Station Detail Interface

The Station Detail interface in the Parallel.GAMIT platform provides in-depth information on individual stations, including location data, error status, visit history, and associated media. This interface is valuable for monitoring station-specific details and ensuring metadata accuracy.

### Key Features

- **Station Information Summary**  
  A summary box providing essential details about the station, including:
  - **Station Code**: four-letter identifier of the station (e.g., "auma").
  - **Network**: Network code (e.g., "sag").
  - **Country**: Country code (e.g., "ARG").
  - **Latitude and Longitude**: Geodetic coordinates.
  - **Height**: Ellipsoidal height.
  
  The summary also displays the **last gaps update** date and time which is the timestamp of the last time the station was checked for RINEX and metadata gaps.

- **Error Status**  
  The **Station errors** section provides a quick overview of any operational issues. In the example below, the status shows **"No errors"**, indicating that the station metadata has no issues.

- **Map Overview**  
  A map section displays the station's geographical location, using **OpenStreetMap** as the base layer. This feature provides context to the station's location within the surrounding area, with zoom-in and zoom-out controls on the left for navigation. This map also offers a an overview of the track that can be used to reach the station (that can be loaded in the Metadata section or individually for site each visit).

- **Photos**  
  A photo section on the right side of the interface displays images related to the station, such as site setup and equipment. Each photo is labeled with its filename and description (e.g., "antenna," "antenna + box"), helping users quickly identify the station's setup and environmental conditions.

### Sidebar Navigation

The left sidebar contains additional navigation options for further station-specific data:
- **Information**: Metadata (station information) for the station.
- **Metadata**: Additional station metadata details.
- **Visits**: Logs and records of site visits.
- **Rinex**: Data files in RINEX format.
- **People**: Information on personnel associated with the station.

![Screenshot from 2024-11-09 12-55-32](https://github.com/user-attachments/assets/e0209616-f70c-4c93-acfc-140bbf0591d0)

This Station Detail interface allows for comprehensive monitoring and management of each station's data, offering visual, geographical, and operational insights at a glance.

