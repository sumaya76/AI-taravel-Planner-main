# Wayfarer AI Travel Planner

Wayfarer is an AI-assisted travel-planning web application built with
Streamlit. It combines a LangGraph multi-agent workflow, live external
research, and PostgreSQL persistence to create practical, day-by-day travel
plans.

## Key Features

- **Personalized trip planning:** Destination, dates, travelers, trip duration,
  budget, currency, travel style, and custom preferences.
- **Quick-start options:** Popular destination cards and ready-made trip prompts.
- **Airport route search:** Departure and arrival IATA codes with route validation.
- **Flight research:** AviationStack live-route records, filtered for the
  selected departure and arrival airports.
- **Hotel discovery:** Tavily searches for relevant hotel options and sources.
- **AI itinerary generation:** Groq generates a morning, afternoon, and evening
  plan for every requested day.
- **Budget planning:** Automatically divides the total budget across flights,
  accommodation, food, local transport, and activities.
- **Saved trip history:** PostgreSQL stores plans separately by user/thread ID,
  with load and update support.
- **Interactive map:** Displays the destination and itinerary landmarks.
- **Weather forecast:** Open-Meteo data for departures within the next 16 days.
- **Multiple export formats:** Download the completed plan as PDF or Markdown.
- **Responsive interface:** Streamlit layout and custom styling for desktop and
  mobile screens.
- **Provider-safe handling:** The app reports failed or missing API searches
  instead of presenting unrelated or fabricated results.

Budget values are planning estimates, not live supplier quotes or confirmed
bookings. Weather forecasts are available only for supported forecast dates.

## Methodology

1. **Input collection**
   - The user provides trip requirements through the Streamlit form.
   - The app validates dates, IATA airport codes, destinations, traveler count,
     and budget values before invoking the workflow.

2. **Structured agent workflow**
   - LangGraph passes a shared travel state through a flight agent, hotel agent,
     itinerary agent, and final response agent.
   - State includes the user request, route details, departure date, flight
     results, hotel results, itinerary, messages, and call count.

3. **External research**
   - AviationStack provides route-matching flight records.
   - Tavily searches for hotel information and returns the most relevant sources.
   - Open-Meteo provides geocoding and forecast data when the trip date is
     within the available forecast window.
   - OpenStreetMap Nominatim resolves itinerary landmarks that need coordinates.

4. **AI planning**
   - Groq receives the exact trip details together with the flight and hotel
     research.
   - The model creates one Markdown-formatted itinerary day at a time and
     distinguishes estimates from verified search data.
   - A final agent consolidates the itinerary and supplied requirements into a
     concise travel summary.

5. **Post-processing and visualization**
   - The app calculates a fixed-category budget breakdown.
   - It extracts recognizable places from the itinerary and prepares map points.
   - It formats the itinerary into tabs, expansion panels, charts, maps, and
     weather cards.

6. **Persistence and export**
   - Trip details and generated research are saved to PostgreSQL.
   - Existing trips can be loaded and updated using the selected user/thread ID.
   - The final plan can be exported as PDF or Markdown.

## System Architecture

![Wayfarer AI Travel Planner architecture](assets/wayfarer-ai-travel-planner-architecture.png)

### Workflow Overview

![Wayfarer AI travel-planning workflow](assets/wayfarer-workflow-overview.png)

Editable Mermaid source:

```mermaid
flowchart TD
    USER[Traveler] --> UI[Streamlit UI<br/>Trip details and preferences]
    UI --> VALIDATE[Validate trip inputs]
    VALIDATE --> GRAPH[LangGraph workflow]

    subgraph AGENTS[AI travel-planning workflow]
        FLIGHT[Flight agent]
        HOTEL[Hotel agent]
        ITINERARY[Itinerary agent]
        FINAL[Final response agent]
        FLIGHT --> HOTEL --> ITINERARY --> FINAL
    end

    GRAPH --> FLIGHT
    FLIGHT --> AVIATION[AviationStack API]
    HOTEL --> TAVILY[Tavily Search API]
    ITINERARY --> GROQ[Groq language model]
    FINAL --> GROQ
    FINAL --> POST[Post-processing]

    POST --> BUDGET[Budget breakdown]
    POST --> GEO[Destination and landmark lookup]
    GEO --> OSM[OpenStreetMap / Nominatim]
    GEO --> WEATHER[Open-Meteo forecast]
    POST --> RESULTS[Itinerary, map, weather, and research views]
    RESULTS --> DOWNLOAD[PDF / Markdown download]

    UI --> DB[(PostgreSQL trip history)]
    GRAPH -. checkpoints .-> DB
```

## Project Structure

```text
frontend.py          Streamlit interface and result rendering
main.py              LangGraph agents, state, and graph definition
travel_features.py   Database, weather, maps, budget, and PDF helpers
tools/flight_tool.py AviationStack flight lookup
tools/tavily_tool.py Tavily hotel search
requirements.txt     Python dependencies
README.md            Setup and project documentation
```

## Requirements

- Python 3.10 or newer
- PostgreSQL
- Groq API key
- Tavily API key
- AviationStack API key
- Internet access for external research and geocoding

AviationStack Basic or a higher plan is required only when searching future
flight schedules. The included `/flights` lookup supports live route records,
not guaranteed schedules for an arbitrary future trip date.

## Windows setup

Open PowerShell in the project folder:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell prevents environment activation, run the environment's Python
directly instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Create a PostgreSQL database, for example `AI_travelPlaner`. On first app
startup, the application creates the `travel_plans` table and its index.
The LangGraph checkpointer also creates its own tables.

PostgreSQL example on Windows:

```sql
CREATE DATABASE "AI_travelPlaner";
```

## Environment variables

Create a `.env` file in the project folder. Replace the example values with
your own credentials and API keys:

```dotenv
DATABASE_URL=postgresql://postgres:YOUR_DATABASE_PASSWORD@localhost:5432/AI_travelPlaner
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
```

Keep `.env` private. It is listed in `.gitignore`; never commit passwords or
API keys to GitHub. If a key has been exposed, rotate it with its provider.
`GROQ_MODEL` is optional; when omitted, the app uses `openai/gpt-oss-120b`.
Flight search defaults to Dhaka's `DAC` airport code; enter the destination's
three-letter IATA code in the trip form (for example, `CDG` for Paris).
AviationStack's live flight results are filtered to that route, but they are
not schedules for a future trip date. Future schedules require AviationStack's
Basic or higher plan and a supported schedule endpoint. If no matching live
route records are available, the app says so rather than showing unrelated
flights.

## Run the app

```powershell
streamlit run frontend.py
```

Then open the local URL shown in the terminal, usually `http://localhost:8501`.

## External services

- **Groq** runs the travel-planning language model.
- **Tavily** searches for hotel information.
- **AviationStack** provides flight research.
- **Open-Meteo** provides geocoding and weather forecasts.
- **OpenStreetMap Nominatim** resolves itinerary landmarks for the map.

Live provider results depend on network access, service availability, and valid
API credentials. The app does not book flights or hotels.

## Using the Application

1. Enter or select a destination.
2. Choose departure and arrival IATA airports.
3. Set the departure date, travelers, duration, budget, currency, and travel style.
4. Optionally add custom preferences.
5. Select **Build my travel plan**.
6. Review the generated itinerary, budget, map, weather, and research tabs.
7. Download the plan as PDF or Markdown.
8. Enter a user/thread ID in the sidebar to load and update saved trips.

## Limitations

- AI itinerary and cost estimates may contain inaccuracies and should be verified.
- Flight lookup is route-based and does not guarantee availability or future schedules.
- Hotel search results are research references, not reservation confirmations.
- Weather coverage is limited to approximately the next 16 days.
- External services may be unavailable because of rate limits, network issues,
  or invalid credentials.
- The app does not perform payment processing or hotel/flight bookings.
