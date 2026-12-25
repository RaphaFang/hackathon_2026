# Kolding Pulse

A dashboard about the city centre of Kolding, made by a team at a hackathon for the municipality in May 2026. It shows how people move through the centre, how long they stay, which events take place, how full the car parks may be, and a forecast of arrivals.

**The parking numbers are a simulation based on street traffic.** Nobody counted the cars in the car parks hour by hour.

## My part

I (Si-Yu Fang) worked mainly on parking: the simulation, the normal range for each kind of day, and the stress levels.

A Saturday in the school holidays should not be compared with a plain Tuesday. So the days are split into four kinds, and each kind has its own normal day: the average for that hour, plus or minus two standard deviations.

## Running it

```bash
cd dashboard/backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Then open `dashboard/frontend/index.html` in a browser. The written insights and the chat need [Ollama](https://ollama.com) with `llama3:8b` on the same computer. The charts work without it.

## Folders

| Folder | Contents |
| --- | --- |
| `dashboard/` | The finished version: a FastAPI service and the pages in plain HTML, CSS and JavaScript |
| `parking_model/` | My notebooks for the parking simulation |
| `Holiday_data/`, `Location_data/`, `events_data/` | Notebooks that prepare the data |
| `koldi_Hack/`, `Kolding_hackathon/` | Earlier versions |

## Limits

- Every simulated day starts 15% full. Then 40% of the estimated vehicles from the last few hours count as parked, for 2 to 6 hours. These are assumptions and were not fitted to real parking data.
- The vehicles are estimated from one sensor zone.
- The data runs from 9 February to 8 May 2026. It is not live.
